# Grafana Codebase - Deep Analysis Questions

These 10 questions were selected to rigorously test an AI system's ability to reason over the entire Grafana codebase (~1.9M LOC, TypeScript 53% + Go 44%).

## Selection Criteria
- Spans multiple parts of the codebase (frontend/backend, multiple packages)
- Requires understanding multiple programming languages (Go, TypeScript)
- Cannot be answered without deep code analysis (500k+ tokens)
- Requires both architectural understanding AND implementation details
- Would take a human 2+ weeks to research and document

---

## Question 1: Authentication and Authorization Pipeline with Zanzana Transition

**How does the complete authentication and authorization pipeline work from HTTP request inception through to final resource access, including all client types, identity resolution, permission evaluation, and the transition between legacy RBAC and the new Zanzana (OpenFGA-based) authorization system?**

Specifically address:
- The authn service with its 14+ client types (API key, session, JWT, LDAP, OAuth, proxy, SAML, passwordless, etc.)
- The contexthandler middleware that establishes request context
- The accesscontrol service with its evaluators, resolvers, and filters
- The emerging authz/zanzana and authz/rbac services implementing OpenFGA-style authorization
- How permissions are cached, inherited through folder hierarchies, and resolved across namespaces
- How the system handles different identity types (users, service accounts, anonymous, render service)

**Packages involved:** `/pkg/services/authn/`, `/pkg/services/authz/`, `/pkg/services/accesscontrol/`, `/pkg/services/contexthandler/`, `/pkg/middleware/`, `/pkg/apimachinery/identity/`

---

## Question 2: Unified Alerting System (ngalert) Architecture

**Document the complete data flow and architecture of the unified alerting system (ngalert), from alert rule definition through evaluation scheduling, state management, notification routing, and integration with Alertmanager, including how it handles multi-instance deployments with state synchronization.**

Specifically address:
- Rule storage and provisioning mechanisms
- The scheduler that manages alert rule evaluation with jitter and retry logic
- The eval package that runs queries against datasources
- The state manager that tracks alert states with historian backends (Loki, annotations, SQL)
- The notifier/Alertmanager integration for routing and sending notifications
- Recording rules implementation
- Multi-org support and HA with Redis peer discovery

**Packages involved:** `/pkg/services/ngalert/` (schedule, state, notifier, eval, models, api, provisioning, store), `/pkg/expr/`, `/public/app/features/alerting/unified/`

---

## Question 3: Kubernetes-Style API Server Implementation

**Explain the complete architecture of Grafana's Kubernetes-style API server implementation, including how resources are stored in the unified storage layer, how the apiserver integrates with the existing HTTP API, how migrations work, and how the system handles dual-writing to both legacy SQL and the new resource store.**

Specifically address:
- The apiserver package implementing Kubernetes API machinery patterns (registry, storage, REST handlers)
- The storage/unified layer providing SQL and other backends
- The registry/apis/ that register various resources (datasources, dashboards, preferences)
- Migration logic in storage/unified/migrations/
- The aggregator for API discovery
- How the legacy API in /pkg/api/ coexists with the new K8s-style API
- How resources transition from legacy SQL to unified storage

**Packages involved:** `/pkg/apiserver/`, `/pkg/storage/unified/`, `/pkg/registry/apis/`, `/pkg/aggregator/`, `/pkg/services/apiserver/`, `/pkg/api/`

---

## Question 4: Datasource Query Lifecycle

**Trace the complete lifecycle of a datasource query from the frontend request through the backend, including how plugin contexts are established, how authentication credentials are forwarded or injected, how query caching works, how expressions are evaluated, and how the system routes to either local plugins or the query service with multi-tenant support.**

Specifically address:
- The /pkg/api/ds_query.go handlers and /pkg/services/query/ service
- The plugin system for establishing plugin contexts and invoking plugin backends
- The expression service (/pkg/expr/) for server-side expressions including math, reduce, and SQL
- How OAuth tokens are forwarded through the middleware chain
- How datasource permissions are checked
- The query service client (dsquerierclient) for multi-tenant deployments
- Concurrent query handling with limits

**Packages involved:** `/pkg/services/query/`, `/pkg/api/`, `/pkg/services/datasources/`, `/pkg/services/pluginsintegration/`, `/pkg/plugins/`, `/pkg/expr/`, `/pkg/tsdb/`

---

## Question 5: Secrets Management Architecture

**Document the complete secrets management architecture in Grafana, including how datasource credentials and other sensitive data are encrypted, how the encryption key rotation and migration process works, how the secrets are distributed to plugins, and how the new secure value handling integrates with the unified storage system.**

Specifically address:
- The /pkg/services/secrets/ service with encryption manager, key rotation, and migration tools
- KMS providers system (/pkg/services/kmsproviders/)
- The secrets kvstore for secure storage
- The /pkg/storage/secret/ layer for the new unified approach
- How datasource secure JSON data is handled
- How OAuth tokens are encrypted in /pkg/services/oauthtoken/
- Envelope encryption, key derivation, provider fallback chains
- How secrets are securely passed to plugins without exposure

**Packages involved:** `/pkg/services/secrets/`, `/pkg/services/encryption/`, `/pkg/services/kmsproviders/`, `/pkg/storage/secret/`, `/pkg/services/datasources/`, `/pkg/services/oauthtoken/`, `/pkg/services/pluginsintegration/`

---

## Question 6: Query to Panel Rendering Data Flow

**Document the complete end-to-end data flow in Grafana's frontend, starting from when a user modifies a query in a panel, through the runRequest mechanism, the PanelQueryRunner, the DataFrame transformation pipeline, field override processing, all the way to final visualization rendering.**

Specifically address:
- The runRequest mechanism in /public/app/features/query/state/runRequest.ts
- PanelQueryRunner in /public/app/features/query/state/PanelQueryRunner.ts
- The DataFrame transformation pipeline in /packages/grafana-data/src/transformations/
- Field override processing in /packages/grafana-data/src/field/fieldOverrides.ts
- How caching, streaming data via StreamingDataFrame, and error handling work
- The reactive RxJS Observable patterns coordinating across layers
- How LoadingState propagates and partial results stream through

**Packages involved:** `/public/app/features/query/state/`, `/packages/grafana-data/src/dataframe/`, `/packages/grafana-data/src/transformations/`, `/packages/grafana-data/src/field/`, `/packages/grafana-runtime/src/services/`, `/public/app/features/panel/`

---

## Question 7: Plugin Extension System and Registry Architecture

**Provide a comprehensive analysis of Grafana's plugin extension system, including how plugins register and expose components through the various registries, the complete lifecycle of a plugin extension from registration through hooks, how extension points are validated, and how the plugin sandbox isolates plugin code.**

Specifically address:
- AddedComponentsRegistry, AddedLinksRegistry, AddedFunctionsRegistry, ExposedComponentsRegistry
- Plugin extension hooks (usePluginComponents, usePluginLinks, usePluginFunctions)
- Extension point validation (validateExtensionPoint.ts)
- PluginContext providing runtime context
- Plugin sandbox isolation mechanism
- Observable-based registry slices
- Integration with the plugin loader using systemjsHooks

**Packages involved:** `/public/app/features/plugins/extensions/`, `/public/app/features/plugins/loader/`, `/public/app/features/plugins/sandbox/`, `/packages/grafana-data/src/context/plugins/`, `/packages/grafana-runtime/src/`

---

## Question 8: Dashboard Scene Architecture and Serialization

**Document the complete architecture of Grafana's Scene-based dashboard system, including how DashboardScene manages state through the @grafana/scenes library patterns, how bidirectional serialization works between Scene objects and dashboard JSON models (V1 and V2 schemas), how URL synchronization is handled, and how the change tracking system determines what needs to be saved.**

Specifically address:
- DashboardScene in /public/app/features/dashboard-scene/scene/DashboardScene.tsx
- Bidirectional serialization in /public/app/features/dashboard-scene/serialization/
- URL synchronization via DashboardSceneUrlSync.ts
- Layout managers (default grid, auto-grid, rows, tabs)
- Change tracking system in /public/app/features/dashboard-scene/saving/
- How the Scene architecture differs from the legacy dashboard model

**Packages involved:** `/public/app/features/dashboard-scene/scene/`, `/public/app/features/dashboard-scene/serialization/`, `/public/app/features/dashboard-scene/saving/`, `/public/app/features/dashboard-scene/pages/`, `/public/app/features/dashboard-scene/variables/`

---

## Question 9: Variable System Architecture

**Document the complete architecture of Grafana's variable system, including how variable adapters are registered, how each variable type implements its adapter pattern, how the VariableQueryRunner executes queries, how variable values are interpolated into queries, and how the Scene-based variable system maintains compatibility with the legacy system.**

Specifically address:
- Variable adapters registration in /public/app/features/variables/adapters.ts
- Each variable type's adapter (query, custom, textbox, constant, datasource, interval, adhoc, system)
- VariableQueryRunner execution mechanism
- Variable value interpolation through ScopedVars and the template service
- Variable state management in /public/app/features/variables/state/
- Scene-based variable system in /public/app/features/dashboard-scene/variables/
- How variables cascade and multi-value selections are handled

**Packages involved:** `/public/app/features/variables/`, `/public/app/features/dashboard-scene/variables/`, `/packages/grafana-data/src/types/`, `/public/app/features/templating/`

---

## Question 10: End-to-End Plugin Lifecycle (Frontend and Backend)

**How does the end-to-end plugin lifecycle work across frontend and backend, from plugin discovery and signature validation through loading, initialization, gRPC communication, client middleware chain execution, to runtime extension point registration?**

Specifically address:
- Plugin discovery and signature verification in /pkg/plugins/manager/
- Backend plugin gRPC communication in /pkg/plugins/backendplugin/grpcplugin/
- The 38+ integration components in /pkg/services/pluginsintegration/
- The 13+ client middlewares (caching, tracing, OAuth, cookies, etc.)
- Frontend plugin loading in /public/app/features/plugins/loader/
- Frontend extension registration in /public/app/features/plugins/extensions/
- Plugin sandboxing for security isolation
- backend.Handler interfaces and plugin context providers

**Packages involved:** `/pkg/plugins/`, `/pkg/plugins/backendplugin/grpcplugin/`, `/pkg/services/pluginsintegration/`, `/pkg/services/pluginsintegration/clientmiddleware/`, `/public/app/features/plugins/`, `/packages/grafana-runtime/src/services/`, `/packages/grafana-data/src/context/plugins/`

---

## Summary

| # | Question Topic | Primary Languages | Scope |
|---|----------------|-------------------|-------|
| 1 | Authentication/Authorization Pipeline | Go | Backend (8+ packages) |
| 2 | Unified Alerting System | Go, TypeScript | Full-stack |
| 3 | Kubernetes-Style API Server | Go | Backend (6+ packages) |
| 4 | Datasource Query Lifecycle | Go | Backend (7+ packages) |
| 5 | Secrets Management | Go | Backend (7+ packages) |
| 6 | Query to Panel Data Flow | TypeScript | Frontend (6+ packages) |
| 7 | Plugin Extension System | TypeScript | Frontend (5+ packages) |
| 8 | Dashboard Scene Architecture | TypeScript | Frontend (5+ packages) |
| 9 | Variable System | TypeScript | Frontend (4+ packages) |
| 10 | Plugin Lifecycle E2E | Go, TypeScript | Full-stack (7+ packages) |
