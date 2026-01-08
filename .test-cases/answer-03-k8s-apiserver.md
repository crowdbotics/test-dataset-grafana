# Grafana Kubernetes-Style API Server Architecture

## Executive Summary

Grafana has implemented a comprehensive Kubernetes-style API server architecture that modernizes how resources (dashboards, folders, datasources, etc.) are stored and accessed. This architecture brings Kubernetes API machinery patterns to Grafana, enabling kubectl-compatible resource management while maintaining backward compatibility with the legacy SQL-based storage system.

### Key Architectural Components

1. **API Server Service** (`/pkg/services/apiserver/service.go`): The core service that initializes and runs the Kubernetes-style API server within Grafana, exposing `/apis/*` endpoints that follow Kubernetes conventions.

2. **Unified Storage Layer** (`/pkg/storage/unified/`): A new storage abstraction that provides generic storage for Kubernetes-style objects, supporting SQL databases (MySQL, PostgreSQL, SQLite) and optional etcd backends.

3. **API Group Builders** (`/pkg/registry/apis/`): Resource-specific implementations that register dashboards, folders, datasources, and other Grafana resources as Kubernetes API groups.

4. **Dual-Writer System** (`/pkg/apiserver/rest/dualwriter.go`): A sophisticated migration mechanism that enables gradual transition from legacy SQL storage to unified storage through six configurable modes (0-5).

5. **Aggregator** (`/pkg/aggregator/`): Implements Kubernetes API discovery patterns, allowing plugin-provided APIs to be dynamically registered and discovered.

### Migration Strategy

The system implements a progressive migration approach:
- **Mode 0**: Legacy only (unified storage disabled)
- **Mode 1**: Legacy primary with best-effort unified writes
- **Mode 2**: Legacy primary with synchronous unified writes
- **Mode 3**: Unified primary with legacy fallback (requires successful sync)
- **Mode 4**: Unified only after sync completion
- **Mode 5**: Unified only, bypassing sync requirements

### Integration Points

The K8s-style API coexists with the legacy HTTP API (`/pkg/api/`). Routes are registered under `/apis/*` and proxy through Grafana's existing HTTP server. This allows:
- Existing dashboards, alerts, and integrations to continue working
- New kubectl-based workflows for infrastructure-as-code
- Gradual migration without breaking changes

### Storage Architecture

The unified storage uses two main tables:
- `resource`: Current state of all objects
- `resource_history`: Complete revision history for all objects

This enables Kubernetes-style watch operations, resource versioning, and consistent list/get semantics.

---

## Detailed Architecture

### 1. API Server Package: Kubernetes API Machinery Patterns

The API server implementation (`/pkg/services/apiserver/service.go`, lines 78-121) follows Kubernetes patterns:

```go
type service struct {
    services.NamedService
    options    *grafanaapiserveroptions.Options
    restConfig *clientrest.Config
    scheme     *runtime.Scheme
    codecs     serializer.CodecFactory
    // ... storage and authentication components
    unified            resource.ResourceClient
    dualWriter         dualwrite.Service
    aggregatorRunner   aggregatorrunner.AggregatorRunner
}
```

**Key Implementation Details:**

- **Scheme Registration**: Each API group builder registers its types with the runtime scheme (`InstallSchema` method)
- **REST Options**: Storage configuration flows through `generic.RESTOptionsGetter`
- **Handler Chain**: Custom handler chain adds Grafana-specific filters (requester context, tracing, path rewriting)

The service registers routes at startup (`service.go`, lines 186-229):
```go
s.rr.Group("/apis", proxyHandler)
s.rr.Group("/livez", proxyHandler)
s.rr.Group("/readyz", proxyHandler)
s.rr.Group("/healthz", proxyHandler)
s.rr.Group("/openapi", proxyHandler)
```

### 2. Storage/Unified Layer: SQL and Other Backends

The unified storage layer (`/pkg/storage/unified/`) provides:

#### Core Components

**ResourceClient Interface** (`/pkg/storage/unified/resource/`):
- CRUD operations (Create, Read, Update, Delete)
- Watch support for real-time updates
- List with pagination and filtering
- Bulk operations for migrations

**SQL Backend** (`/pkg/storage/unified/sql/backend.go`, lines 53-57):
```go
type Backend interface {
    resource.StorageBackend
    resourcepb.DiagnosticsServer
    resource.LifecycleHooks
}
```

**Database Schema** (from README.md):
- `resource` table: Current state storage
- `resource_history` table: Revision history for auditing and rollback

**Storage Modes** (`/pkg/services/apiserver/options/`):
- `StorageTypeEtcd`: Uses etcd for storage (Kubernetes-native)
- `StorageTypeUnified`: Uses SQL database
- `StorageTypeUnifiedGrpc`: Remote unified storage via gRPC
- `StorageTypeLegacy`: Traditional Grafana SQL tables

#### API Store Implementation

The `apistore.Storage` (`/pkg/storage/unified/apistore/store.go`, lines 80-100) implements `storage.Interface`:

```go
type Storage struct {
    gr           schema.GroupResource
    codec        runtime.Codec
    store        resource.ResourceClient
    versioner    storage.Versioner
    opts         StorageOptions
}
```

It provides all standard Kubernetes storage operations:
- `Create`, `Get`, `GetList`, `Delete`
- `GuaranteedUpdate` for optimistic concurrency
- `Watch` for real-time event streaming

### 3. Registry/APIs: Resource Registration

Resources are registered through builder patterns in `/pkg/registry/apis/`:

#### Registration Flow (`/pkg/registry/apis/wireset.go`):

```go
var WireSet = wire.NewSet(
    ProvideRegistryServiceSink,
    dashboardinternal.RegisterAPIService,
    datasource.RegisterAPIService,
    folders.RegisterAPIService,
    iam.RegisterAPIService,
    // ... more services
)
```

#### Dashboard API Builder Example (`/pkg/registry/apis/dashboard/register.go`):

```go
type DashboardsAPIBuilder struct {
    // Implements multiple interfaces
    _ builder.APIGroupBuilder
    _ builder.APIGroupVersionsProvider
    _ builder.OpenAPIPostProcessor
    _ builder.APIGroupRouteProvider
    _ builder.APIGroupMutation
    _ builder.APIGroupValidation
}
```

**Key Methods:**

1. `InstallSchema(scheme *runtime.Scheme)` - Registers types (lines 264-286)
2. `UpdateAPIGroupInfo()` - Configures storage and routes (lines 559-656)
3. `GetAuthorizer()` - Returns authorization handler
4. `Validate()` / `Mutate()` - Admission control

#### Supported Resources

| Resource | Group | Package |
|----------|-------|---------|
| Dashboards | dashboard.grafana.app | `/pkg/registry/apis/dashboard/` |
| Folders | folder.grafana.app | `/pkg/registry/apis/folders/` |
| Datasources | datasource.grafana.app | `/pkg/registry/apis/datasource/` |
| Preferences | preferences.grafana.app | `/pkg/registry/apis/preferences/` |
| IAM | iam.grafana.app | `/pkg/registry/apis/iam/` |
| Query | query.grafana.app | `/pkg/registry/apis/query/` |
| Secrets | secret.grafana.app | `/pkg/registry/apis/secret/` |

### 4. Migration Logic

The migration system (`/pkg/storage/unified/migrations/`) handles data transfer from legacy to unified storage.

#### UnifiedMigrator Interface (`migrator.go`, lines 20-21):
```go
type UnifiedMigrator interface {
    Migrate(ctx context.Context, opts legacy.MigrateOptions) (*resourcepb.BulkResponse, error)
}
```

#### ResourceMigration (`resource_migration.go`):
- Iterates through all organizations
- Streams resources to unified storage via gRPC
- Validates migration results

#### Validators (`validator.go`):

1. **CountValidator**: Ensures resource counts match between legacy and unified storage
2. **FolderTreeValidator**: Validates folder parent-child relationships are preserved

### 5. Aggregator for API Discovery

The aggregator (`/pkg/aggregator/apiserver/apiserver.go`) enables dynamic API registration:

```go
type GrafanaAggregator struct {
    GenericAPIServer      *genericapiserver.GenericAPIServer
    RegistrationInformers informers.SharedInformerFactory
    proxyHandlers         map[string]*dataPlaneServiceHandler
    handledGroupVersions  map[string]sets.Set[string]
}
```

**Features:**
- Plugin-provided APIs can register as `DataPlaneService` resources
- Discovery handler exposes available API groups
- Proxy handlers route requests to plugin backends

### 6. Legacy API Coexistence

The legacy API (`/pkg/api/`) continues to operate alongside the K8s-style API:

**Coexistence Strategy:**
1. Legacy endpoints remain at `/api/*`
2. K8s-style endpoints at `/apis/*`
3. DualWriter bridges both storage systems
4. Feature flags control which system is primary

**Route Registration** (`service.go`, lines 186-229):
```go
// K8s-style routes
s.rr.Group("/apis", proxyHandler)

// Legacy routes continue in /pkg/api/api.go
// Dashboard CRUD, alerting, admin endpoints, etc.
```

### 7. Dual-Writing and Resource Transition

The dual-writer system (`/pkg/apiserver/rest/dualwriter.go`) manages the transition:

#### Mode Definitions (lines 48-67):
```go
const (
    Mode0 DualWriterMode = iota  // Legacy only
    Mode1                         // Legacy primary + best-effort unified
    Mode2                         // Legacy primary + sync unified
    Mode3                         // Unified primary + legacy sync
    Mode4                         // Unified only (after sync)
    Mode5                         // Unified only (force)
)
```

#### Dynamic Dual-Write Service (`/pkg/storage/legacysql/dualwrite/service.go`):

```go
func (m *service) NewStorage(gr schema.GroupResource, legacy rest.Storage, unified rest.Storage) (rest.Storage, error) {
    status, err := m.Status(context.Background(), gr)
    // Returns appropriate storage based on status
}
```

**Runtime Storage Selection:**
- Tracks migration status per resource type
- Database-backed state management
- Supports runtime mode transitions

---

## Architecture Diagrams

### Overall System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        kubectl[kubectl]
        grafana_ui[Grafana UI]
        api_clients[API Clients]
    end

    subgraph "Grafana HTTP Server"
        legacy_api[Legacy API<br/>/api/*]
        k8s_api[K8s-style API<br/>/apis/*]
    end

    subgraph "API Server"
        service[API Server Service]
        aggregator[Aggregator]
        builders[API Group Builders]
    end

    subgraph "Storage Layer"
        dual_writer[Dual Writer]
        legacy_sql[Legacy SQL<br/>dashboard, folder tables]
        unified[Unified Storage<br/>resource, resource_history]
    end

    subgraph "Migration"
        migrator[UnifiedMigrator]
        validators[Validators]
    end

    kubectl --> k8s_api
    grafana_ui --> legacy_api
    grafana_ui --> k8s_api
    api_clients --> legacy_api
    api_clients --> k8s_api

    k8s_api --> service
    service --> aggregator
    service --> builders
    builders --> dual_writer
    dual_writer --> legacy_sql
    dual_writer --> unified

    migrator --> legacy_sql
    migrator --> unified
    validators --> unified
```

### Dual-Writer Mode Transitions

```mermaid
stateDiagram-v2
    [*] --> Mode0: Initial State
    Mode0 --> Mode1: Enable unified writes
    Mode1 --> Mode2: Require sync writes
    Mode2 --> Mode3: Background sync complete
    Mode3 --> Mode4: Full migration verified
    Mode4 --> Mode5: Force unified only

    Mode0: Legacy Only
    Mode1: Legacy Primary<br/>Best-effort Unified
    Mode2: Legacy Primary<br/>Sync Unified
    Mode3: Unified Primary<br/>Legacy Fallback
    Mode4: Unified Only<br/>Post-sync
    Mode5: Unified Only<br/>Force
```

### Request Flow for K8s-style API

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Route Handler
    participant A as API Server
    participant B as Builder
    participant D as DualWriter
    participant L as Legacy Storage
    participant U as Unified Storage

    C->>R: GET /apis/dashboard.grafana.app/v1/namespaces/default/dashboards/xyz
    R->>A: Forward to API Server
    A->>B: Route to DashboardsAPIBuilder
    B->>D: Get via DualWriter

    alt Mode 0-2 (Legacy Primary)
        D->>L: Read from Legacy
        L-->>D: Dashboard data
    else Mode 3-5 (Unified Primary)
        D->>U: Read from Unified
        U-->>D: Dashboard data
    end

    D-->>B: Return dashboard
    B-->>A: Serialize response
    A-->>R: HTTP Response
    R-->>C: JSON/YAML response
```

### Migration Data Flow

```mermaid
flowchart LR
    subgraph "Legacy Storage"
        dashboard_table[(dashboard table)]
        folder_table[(folder table)]
    end

    subgraph "Migration Process"
        accessor[MigrationDashboardAccessor]
        migrator[UnifiedMigrator]
        stream[BulkProcess Stream]
    end

    subgraph "Unified Storage"
        resource[(resource table)]
        history[(resource_history)]
    end

    subgraph "Validation"
        count[CountValidator]
        tree[FolderTreeValidator]
    end

    dashboard_table --> accessor
    folder_table --> accessor
    accessor --> migrator
    migrator --> stream
    stream --> resource
    stream --> history
    resource --> count
    resource --> tree
```

---

## Code References

### Core API Server
| File | Lines | Description |
|------|-------|-------------|
| `/pkg/services/apiserver/service.go` | 78-121 | Service struct definition |
| `/pkg/services/apiserver/service.go` | 123-234 | ProvideService constructor |
| `/pkg/services/apiserver/service.go` | 265-526 | Server startup and initialization |
| `/pkg/services/apiserver/builder/common.go` | 27-47 | APIGroupBuilder interface |
| `/pkg/services/apiserver/builder/helper.go` | 269-417 | InstallAPIs function |

### Unified Storage
| File | Lines | Description |
|------|-------|-------------|
| `/pkg/storage/unified/apistore/store.go` | 80-100 | Storage struct |
| `/pkg/storage/unified/apistore/store.go` | 218-270 | Create operation |
| `/pkg/storage/unified/apistore/store.go` | 349-387 | Watch implementation |
| `/pkg/storage/unified/sql/backend.go` | 53-57 | Backend interface |
| `/pkg/storage/unified/sql/backend.go` | 74-100 | NewBackend constructor |

### Registry/APIs
| File | Lines | Description |
|------|-------|-------------|
| `/pkg/registry/apis/apis.go` | 1-37 | API registry service sink |
| `/pkg/registry/apis/wireset.go` | 51-77 | Wire dependency injection |
| `/pkg/registry/apis/dashboard/register.go` | 100-128 | DashboardsAPIBuilder struct |
| `/pkg/registry/apis/dashboard/register.go` | 559-656 | UpdateAPIGroupInfo |

### Dual-Writer
| File | Lines | Description |
|------|-------|-------------|
| `/pkg/apiserver/rest/dualwriter.go` | 41-67 | DualWriter interface and modes |
| `/pkg/apiserver/rest/dualwriter.go` | 78-164 | SetDualWritingMode function |
| `/pkg/storage/legacysql/dualwrite/service.go` | 44-87 | ProvideService |
| `/pkg/storage/legacysql/dualwrite/service.go` | 94-123 | NewStorage decision logic |

### Migration
| File | Lines | Description |
|------|-------|-------------|
| `/pkg/storage/unified/migrations/migrator.go` | 20-21 | UnifiedMigrator interface |
| `/pkg/storage/unified/migrations/migrator.go` | 108-155 | Migrate implementation |
| `/pkg/storage/unified/migrations/resource_migration.go` | 37-50 | NewResourceMigration |
| `/pkg/storage/unified/migrations/resource_migration.go` | 60-95 | Exec method |
| `/pkg/storage/unified/migrations/validator.go` | 55-176 | CountValidator |
| `/pkg/storage/unified/migrations/validator.go` | 178-405 | FolderTreeValidator |

### Aggregator
| File | Lines | Description |
|------|-------|-------------|
| `/pkg/aggregator/apiserver/apiserver.go` | 58-66 | GrafanaAggregator struct |
| `/pkg/aggregator/apiserver/apiserver.go` | 81-137 | NewWithDelegate |
| `/pkg/aggregator/apiserver/apiserver.go` | 149-174 | AddDataPlaneService |

---

## Configuration

### Enabling Unified Storage

```ini
[grafana-apiserver]
storage_type = unified

[unified_storage.dashboards.dashboard.grafana.app]
dualWriterMode = 4

[unified_storage.folders.folder.grafana.app]
dualWriterMode = 4
```

### Feature Flags

| Flag | Purpose |
|------|---------|
| `kubernetesPlaylists` | Store playlists in K8s-style storage |
| `kubernetesDashboards` | Enable dashboard K8s API |
| `kubernetesFolders` | Enable folder K8s API |
| `grafanaAPIServerWithExperimentalAPIs` | Enable v0alpha1 experimental APIs |
| `kubernetesAggregator` | Enable API aggregation |
| `dataPlaneAggregator` | Enable dataplane service aggregation |
| `managedDualWriter` | Enable runtime dual-writer management |

---

## Summary

Grafana's Kubernetes-style API server implementation represents a significant architectural evolution, bringing cloud-native patterns to traditional monitoring infrastructure. The dual-writer system enables safe, gradual migration while the unified storage layer provides a solid foundation for future Kubernetes-native workflows.

Key takeaways:
1. **Compatibility**: Maintains backward compatibility through dual-writing
2. **Flexibility**: Supports multiple storage backends (SQL, etcd, gRPC)
3. **Extensibility**: Plugin-provided APIs via aggregator
4. **Observability**: Comprehensive metrics and validation
5. **Migration Safety**: Progressive mode transitions with data validation
