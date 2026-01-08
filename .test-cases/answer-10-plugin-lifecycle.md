# End-to-End Plugin Lifecycle in Grafana

## Executive Summary

Well now, Sugar, let me tell you about this beautiful symphony of code that is the Grafana plugin lifecycle. It's as intricate as the lace on my Sunday dress, and just as carefully crafted!

Grafana's plugin system is a sophisticated multi-layered architecture that spans both backend (Go) and frontend (TypeScript) components. The lifecycle encompasses **five major stages**: Discovery, Bootstrap, Validation, Initialization, and Runtime Extension Registration.

### Backend Pipeline Overview

The backend plugin lifecycle is orchestrated through a **pipeline architecture** located in `/pkg/plugins/manager/pipeline/`. This pipeline processes plugins through sequential stages:

1. **Discovery Stage**: Scans configured plugin sources (local disk, CDN, bundled) to find plugin bundles containing `plugin.json` manifests
2. **Bootstrap Stage**: Constructs `Plugin` structs, calculates cryptographic signatures using PGP verification, and decorates plugins with metadata
3. **Validation Stage**: Validates signatures against allowed/unsigned plugin lists, checks for Angular compatibility, and verifies module.js existence
4. **Initialization Stage**: Initializes backend processes via gRPC, registers plugins in the in-memory registry, and sets up RBAC roles
5. **Termination Stage**: Gracefully stops backend processes and deregisters plugins

### Frontend Loading Architecture

The frontend uses **SystemJS** as its module loader with extensive hooks for:
- **Shared Dependencies**: Pre-loaded Grafana packages (`@grafana/data`, `@grafana/runtime`, `@grafana/ui`) to prevent duplication
- **Plugin Caching**: Version-based cache busting via URL query parameters
- **CDN Support**: Automatic source transformation for CDN-hosted plugins

### Security Model

Grafana implements a **defense-in-depth** security model:
- **Signature Verification**: PGP-signed MANIFEST.txt with SHA256 file checksums
- **Frontend Sandboxing**: Near-membrane based JavaScript sandbox using distortions to intercept dangerous APIs
- **Backend Isolation**: Process-level isolation with gRPC communication

### Client Middleware Chain

The plugin client implements a **13+ middleware chain** that wraps every backend request:
1. TracingMiddleware - OpenTelemetry spans
2. MetricsMiddleware - Prometheus metrics
3. ContextualLoggerMiddleware - Request-scoped logging
4. LoggerMiddleware - Backend request logging
5. TracingHeaderMiddleware - Trace propagation
6. ClearAuthHeadersMiddleware - JWT/Proxy auth cleanup
7. OAuthTokenMiddleware - OAuth token forwarding
8. CookiesMiddleware - Cookie forwarding
9. CachingMiddleware - Query/Resource caching
10. ForwardIDMiddleware - ID propagation
11. UseAlertHeadersMiddleware - Alerting context
12. UserHeaderMiddleware - User header injection
13. HTTPClientMiddleware - HTTP client configuration
14. ErrorSourceMiddleware - Error source tracking

### Integration Components

The `/pkg/services/pluginsintegration/` package contains **33+ subdirectories** providing:
- Plugin context providers
- Access control integration
- Asset management
- External service registration
- Angular migration support

---

## Detailed Technical Analysis

### 1. Plugin Discovery and Signature Verification

#### Discovery Pipeline (`/pkg/plugins/manager/pipeline/discovery/`)

The discovery stage is implemented in `/pkg/plugins/manager/pipeline/discovery/discovery.go` (lines 16-83):

```go
type Discoverer interface {
    Discover(ctx context.Context, src plugins.PluginSource) ([]*plugins.FoundBundle, error)
}

type Discovery struct {
    filterSteps []FilterFunc
    log         log.Logger
    tracer      trace.Tracer
}
```

Key operations:
- Sources call their own `Discover()` method to find plugins
- Results pass through configurable filter functions
- Filters include: `PermittedPluginTypesFilterStep`, `DuplicatePluginIDFilterStep`, `DisablePluginsStep`

File: `/pkg/plugins/manager/pipeline/discovery/steps.go` (lines 10-44)

#### Signature Calculation (`/pkg/plugins/manager/signature/manifest.go`)

The signature system uses PGP clearsign verification (lines 40-54):

```go
type PluginManifest struct {
    Plugin          string            `json:"plugin"`
    Version         string            `json:"version"`
    KeyID           string            `json:"keyId"`
    Time            int64             `json:"time"`
    Files           map[string]string `json:"files"`
    ManifestVersion string            `json:"manifestVersion"`
    SignatureType   plugins.SignatureType `json:"signatureType"`
    SignedByOrg     string            `json:"signedByOrg"`
    SignedByOrgName string            `json:"signedByOrgName"`
    RootURLs        []string          `json:"rootUrls"`
}
```

The `Calculate()` method (lines 143-248):
1. Reads `MANIFEST.txt` from plugin filesystem
2. Decodes PGP clearsign block
3. Validates manifest JSON structure
4. Verifies PGP signature against public key
5. Checks file checksums using SHA256
6. Validates root URLs for private plugins

File hash verification (lines 250-282):
```go
func verifyHash(mlog log.Logger, plugin plugins.FoundPlugin, path, hash string) error {
    h := sha256.New()
    if _, err := io.Copy(h, f); err != nil {
        return fmt.Errorf("could not calculate plugin file checksum")
    }
    sum := hex.EncodeToString(h.Sum(nil))
    if sum != hash {
        return errors.New("plugin file checksum does not match signature checksum")
    }
    return nil
}
```

#### Signature Validation (`/pkg/plugins/manager/signature/signature.go`)

The validator (lines 28-86) handles signature states:
- `SignatureStatusValid` - Plugin passes
- `SignatureStatusUnsigned` - Checked against authorizer
- `SignatureStatusInvalid` - Rejected
- `SignatureStatusModified` - Files changed after signing

---

### 2. Backend Plugin gRPC Communication

#### Plugin Descriptor (`/pkg/plugins/backendplugin/grpcplugin/client.go`)

The gRPC client configuration (lines 23-45):

```go
var pluginSet = map[int]goplugin.PluginSet{
    grpcplugin.ProtocolVersion: {
        "diagnostics": &grpcplugin.DiagnosticsGRPCPlugin{},
        "resource":    &grpcplugin.ResourceGRPCPlugin{},
        "data":        &grpcplugin.DataGRPCPlugin{},
        "stream":      &grpcplugin.StreamGRPCPlugin{},
        "admission":   &grpcplugin.AdmissionGRPCPlugin{},
        "conversion":  &grpcplugin.ConversionGRPCPlugin{},
        "renderer":    &pluginextensionv2.RendererGRPCPlugin{},
    },
}
```

The handshake configuration (lines 23-32):
```go
var handshake = goplugin.HandshakeConfig{
    ProtocolVersion:  grpcplugin.ProtocolVersion,
    MagicCookieKey:   grpcplugin.MagicCookieKey,
    MagicCookieValue: grpcplugin.MagicCookieValue,
}
```

#### gRPC Plugin Lifecycle (`/pkg/plugins/backendplugin/grpcplugin/grpc_plugin.go`)

Plugin states (lines 28-36):
```go
const (
    pluginStateNotStarted pluginState = iota
    pluginStateStartInit
    pluginStateStartSuccess
    pluginStateStartFail
    pluginStateStopped
)
```

Start process (lines 64-94):
1. Creates HashiCorp go-plugin client
2. Negotiates protocol version (must be >= 2)
3. Dispenses gRPC client interfaces
4. Registers backend client with plugin

#### ClientV2 Implementation (`/pkg/plugins/backendplugin/grpcplugin/client_v2.go`)

The ClientV2 struct (lines 26-34):
```go
type ClientV2 struct {
    grpcplugin.DiagnosticsClient
    grpcplugin.ResourceClient
    grpcplugin.DataClient
    grpcplugin.StreamClient
    grpcplugin.AdmissionClient
    grpcplugin.ConversionClient
    pluginextensionv2.RendererPlugin
}
```

Each method converts between Go types and protobuf (e.g., QueryData lines 162-190):
```go
func (c *ClientV2) QueryData(ctx context.Context, req *backend.QueryDataRequest) (*backend.QueryDataResponse, error) {
    protoReq := backend.ToProto().QueryDataRequest(req)
    protoResp, err := c.DataClient.QueryData(ctx, protoReq)
    return backend.FromProto().QueryDataResponse(protoResp)
}
```

---

### 3. Plugin Integration Components (`/pkg/services/pluginsintegration/`)

The integration layer comprises 33+ specialized packages:

| Package | Purpose |
|---------|---------|
| `adapters/` | Type converters between services |
| `clientmiddleware/` | Request middleware chain |
| `coreplugin/` | Core plugin registry |
| `keyretriever/` | Public key management |
| `keystore/` | Key storage |
| `licensing/` | License validation |
| `loader/` | Plugin loading orchestration |
| `pipeline/` | Pipeline stage providers |
| `plugincontext/` | Context providers |
| `pluginsettings/` | Plugin settings service |
| `pluginstore/` | Plugin storage |
| `sandbox/` | Sandbox configuration |
| `serviceregistration/` | External service registration |

#### Wire Set (`/pkg/services/pluginsintegration/pluginsintegration.go`)

The dependency injection wire set (lines 69-143) configures all plugin-related services:

```go
var WireSet = wire.NewSet(
    pluginconfig.ProvidePluginManagementConfig,
    pluginstore.ProvideService,
    process.ProvideService,
    pipeline.ProvideDiscoveryStage,
    pipeline.ProvideBootstrapStage,
    pipeline.ProvideInitializationStage,
    pipeline.ProvideTerminationStage,
    pipeline.ProvideValidationStage,
    // ... 30+ more providers
)
```

#### Pipeline Configuration (`/pkg/services/pluginsintegration/pipeline/pipeline.go`)

Initialization stage configuration (lines 69-89):
```go
func ProvideInitializationStage(...) *initialization.Initialize {
    return initialization.New(cfg, initialization.Opts{
        InitializeFuncs: []initialization.InitializeFunc{
            ExternalServiceRegistrationStep(cfg, externalServiceRegistry, tracer),
            initialization.BackendClientInitStep(pluginEnvProvider, bp, tracer),
            initialization.BackendProcessStartStep(pm),
            RegisterPluginRolesStep(roleRegistry),
            RegisterActionSetsStep(actionSetRegistry),
            ReportBuildMetrics,
            ReportTargetMetrics,
            initialization.PluginRegistrationStep(pr),
        },
    })
}
```

---

### 4. Client Middleware Chain

#### Middleware Creation (`/pkg/services/pluginsintegration/pluginsintegration.go`, lines 188-226)

```go
func CreateMiddlewares(...) []backend.HandlerMiddleware {
    middlewares := []backend.HandlerMiddleware{
        clientmiddleware.NewTracingMiddleware(tracer),
        clientmiddleware.NewMetricsMiddleware(promRegisterer, registry),
        clientmiddleware.NewContextualLoggerMiddleware(),
    }

    if cfg.PluginLogBackendRequests {
        middlewares = append(middlewares, clientmiddleware.NewLoggerMiddleware(...))
    }

    middlewares = append(middlewares,
        clientmiddleware.NewTracingHeaderMiddleware(),
        clientmiddleware.NewClearAuthHeadersMiddleware(&cfg.JWTAuth, &cfg.AuthProxy),
        clientmiddleware.NewOAuthTokenMiddleware(oAuthTokenService),
        clientmiddleware.NewCookiesMiddleware(skipCookiesNames),
        clientmiddleware.NewCachingMiddleware(cachingServiceClient),
        clientmiddleware.NewForwardIDMiddleware(),
        clientmiddleware.NewUseAlertHeadersMiddleware(),
    )

    middlewares = append(middlewares, clientmiddleware.NewHTTPClientMiddleware())
    middlewares = append(middlewares, backend.NewErrorSourceMiddleware())

    return middlewares
}
```

#### TracingMiddleware (`/pkg/services/pluginsintegration/clientmiddleware/tracing_middleware.go`)

Creates OpenTelemetry spans (lines 45-80):
```go
func (m *TracingMiddleware) traceWrap(ctx context.Context, pluginContext backend.PluginContext) (context.Context, func(error)) {
    endpoint := backend.EndpointFromContext(ctx)
    ctx, span := m.tracer.Start(ctx, "PluginClient."+string(endpoint), trace.WithAttributes(
        attribute.String("plugin_id", pluginContext.PluginID),
        attribute.Int64("org_id", pluginContext.OrgID),
    ))
    // ... add datasource, user, panel attributes
    return ctx, func(err error) {
        if err != nil {
            span.SetStatus(codes.Error, err.Error())
            span.RecordError(err)
        }
        span.End()
    }
}
```

#### OAuthTokenMiddleware (`/pkg/services/pluginsintegration/clientmiddleware/oauthtoken_middleware.go`)

Forwards OAuth tokens for passthrough-enabled datasources (lines 32-83):
```go
func (m *OAuthTokenMiddleware) applyToken(ctx context.Context, pCtx backend.PluginContext, req interface{}) error {
    if m.oAuthTokenService.IsOAuthPassThruEnabled(ds) {
        if token := m.oAuthTokenService.GetCurrentOAuthToken(ctx, ...); token != nil {
            authorizationHeader := fmt.Sprintf("%s %s", token.Type(), token.AccessToken)
            // Apply to request headers
        }
    }
    return nil
}
```

#### CookiesMiddleware (`/pkg/services/pluginsintegration/clientmiddleware/cookies_middleware.go`)

Forwards allowed cookies (lines 33-83):
```go
func (m *CookiesMiddleware) applyCookies(ctx context.Context, pCtx backend.PluginContext, req any) error {
    allowedCookies := ds.AllowedCookies()
    proxyutil.ClearCookieHeader(reqCtx.Req, allowedCookies, m.skipCookiesNames)
    // Apply cookie header to request
}
```

#### CachingMiddleware (`/pkg/services/pluginsintegration/clientmiddleware/caching_middleware.go`)

Implements query/resource caching (lines 35-57):
```go
func (m *CachingMiddleware) QueryData(ctx context.Context, req *backend.QueryDataRequest) (*backend.QueryDataResponse, error) {
    return m.cachingServiceClient.WithQueryDataCaching(ctx, req, func() (*backend.QueryDataResponse, error) {
        return m.BaseHandler.QueryData(ctx, req)
    })
}
```

---

### 5. Frontend Plugin Loading

#### SystemJS Hooks (`/public/app/features/plugins/loader/systemjsHooks.ts`)

Initialization (lines 15-59):
```typescript
export function initSystemJSHooks() {
  const imports = buildImportMap(sharedDependenciesMap);
  SystemJS.addImportMap({ imports });

  // Configure fetch vs script loading
  systemJSPrototype.shouldFetch = function (url) {
    const pluginInfo = getPluginInfoFromCache(url);
    return Boolean(pluginInfo?.loadingStrategy !== PluginLoadingStrategy.script);
  };

  // Handle default exports
  systemJSPrototype.import = function (...args) {
    return originalImport.apply(this, args).then((module) => {
      if (module && module.__useDefault) {
        return module.default;
      }
      return module;
    });
  };
}
```

CDN transformation (lines 61-82):
```typescript
export async function decorateSystemJSFetch(systemJSFetch, url, options) {
  const res = await systemJSFetch(url, options);
  if (JS_CONTENT_TYPE_REGEX.test(contentType)) {
    if (isHostedOnCDN(res.url)) {
      const cdnTransformedSrc = transformPluginSourceForCDN({ url: res.url, source });
      return new Response(new Blob([cdnTransformedSrc], { type: 'text/javascript' }));
    }
  }
  return res;
}
```

#### Shared Dependencies (`/public/app/features/plugins/loader/sharedDependencies.ts`)

Pre-loaded modules (lines 50-132):
```typescript
export const sharedDependenciesMap = {
  '@grafana/data': grafanaData,
  '@grafana/runtime': grafanaRuntime,
  '@grafana/ui': grafanaUI,
  'react': () => import('react'),
  'react-dom': () => import('react-dom'),
  'lodash': () => import('lodash'),
  'rxjs': () => import('rxjs'),
  // ... many more
};
```

#### Plugin Info Cache (`/public/app/features/plugins/loader/pluginInfoCache.ts`)

Version-based caching (lines 36-52):
```typescript
export function resolvePluginUrlWithCache(url: string, defaultBust = CACHE_INITIALISED_AT): string {
  const path = getCacheKey(url);
  const version = cache[path]?.version;
  const bust = version || defaultBust;
  return `${url}?_cache=${bust}`;
}
```

---

### 6. Frontend Extension Registration

#### Base Registry (`/public/app/features/plugins/extensions/registry/Registry.ts`)

RxJS-based reactive registry (lines 16-85):
```typescript
export abstract class Registry<TRegistryValue, TMapType> {
  private resultSubject: Subject<PluginExtensionConfigs<TMapType>>;
  protected registrySubject: ReplaySubject<RegistryType<TRegistryValue>>;

  register(result: PluginExtensionConfigs<TMapType>): void {
    if (this.isReadOnly) {
      throw new Error(MSG_CANNOT_REGISTER_READ_ONLY);
    }
    this.resultSubject.next(result);
  }

  asObservable(): Observable<RegistryType<TRegistryValue>> {
    return this.registrySubject.asObservable().pipe(map((state) => deepFreeze(state)));
  }
}
```

#### AddedComponentsRegistry (`/public/app/features/plugins/extensions/registry/AddedComponentsRegistry.ts`)

Component registration (lines 33-84):
```typescript
mapToRegistry(registry, item: PluginExtensionConfigs<PluginExtensionAddedComponentConfig>) {
  const { pluginId, configs } = item;

  for (const config of configs) {
    const extensionPointIds = Array.isArray(config.targets) ? config.targets : [config.targets];
    for (const extensionPointId of extensionPointIds) {
      const result = {
        pluginId,
        component: wrapWithPluginContext({
          pluginId,
          extensionTitle: config.title,
          Component: config.component,
        }),
        title: config.title,
      };
      registry[extensionPointId] = (registry[extensionPointId] ?? []).concat(result);
    }
  }
  return registry;
}
```

#### Registry Setup (`/public/app/features/plugins/extensions/registry/setup.ts`)

Global registries (lines 13-47):
```typescript
export const addedComponentsRegistry = new AddedComponentsRegistry();
export const exposedComponentsRegistry = new ExposedComponentsRegistry();
export const addedLinksRegistry = new AddedLinksRegistry();
export const addedFunctionsRegistry = new AddedFunctionsRegistry();

// Core extensions
addedLinksRegistry.register({
  pluginId: 'grafana',
  configs: getCoreExtensionConfigurations(),
});
```

---

### 7. Plugin Sandboxing

#### Backend Configuration (`/pkg/services/pluginsintegration/sandbox/sandbox.go`)

Simple plugin list (lines 9-25):
```go
type Sandbox interface {
    Plugins(ctx context.Context) ([]string, error)
}

func (s *Service) Plugins(ctx context.Context) ([]string, error) {
    return s.cfg.EnableFrontendSandboxForPlugins, nil
}
```

#### Frontend Sandbox Loader (`/public/app/features/plugins/sandbox/sandboxPluginLoader.ts`)

Near-membrane virtual environment (lines 49-213):
```typescript
async function doImportPluginModuleInSandbox(meta: SandboxPluginMeta) {
  const generalDistortionMap = getGeneralSandboxDistortionMap();

  function distortionCallback(originalValue: ProxyTarget): ProxyTarget {
    if (isDomElement(originalValue)) {
      return getSafeSandboxDomElement(originalValue, meta.id);
    }
    const staticDistortion = generalDistortionMap.get(originalValue);
    if (staticDistortion) {
      return staticDistortion(originalValue, meta, sandboxEnvironment);
    }
    return originalValue;
  }

  sandboxEnvironment = createVirtualEnvironment(window, {
    distortionCallback,
    defaultPolicy: defaultTrustedTypesPolicy,
    liveTargetCallback: isLiveTarget,
    endowments: Object.getOwnPropertyDescriptors({
      locationSandbox: window.location,
      async define(dependencies, factory) {
        const resolvedDeps = await resolvePluginDependencies(dependencies, meta);
        const pluginExportsRaw = factory.apply(null, resolvedDeps);
        resolve(await sandboxPluginComponents(pluginExportsRaw, meta));
      },
    }),
  });

  sandboxEnvironment.evaluate(pluginCode);
}
```

#### Distortions (`/public/app/features/plugins/sandbox/distortions.ts`)

Security distortions (lines 72-89):
```typescript
export function getGeneralSandboxDistortionMap() {
  if (generalDistortionMap.size === 0) {
    distortIframeAttributes(generalDistortionMap);
    distortConsole(generalDistortionMap);
    distortAlert(generalDistortionMap);
    distortAppend(generalDistortionMap);
    distortInsert(generalDistortionMap);
    distortInnerHTML(generalDistortionMap);
    distortCreateElement(generalDistortionMap);
    distortWorkers(generalDistortionMap);
    distortDocument(generalDistortionMap);
    distortMonacoEditor(generalDistortionMap);
    distortPostMessage(generalDistortionMap);
    distortLodash(generalDistortionMap);
  }
  return generalDistortionMap;
}
```

Key distortions:
- **iframe**: Block access to contentDocument, contentWindow, src attributes
- **console**: Prefix all logs with `[plugin ${pluginId}]`
- **innerHTML**: Sanitize with DOMPurify, block forbidden elements
- **createElement**: Block script, iframe, object, embed elements

---

### 8. backend.Handler Interfaces and Plugin Context Providers

#### Base Plugin Context (`/pkg/services/pluginsintegration/plugincontext/base_plugincontext.go`)

Context creation (lines 42-62):
```go
func (p *BaseProvider) GetBasePluginContext(ctx context.Context, plugin pluginstore.Plugin, user identity.Requester) backend.PluginContext {
    pCtx := backend.PluginContext{
        PluginID:      plugin.ID,
        PluginVersion: plugin.Info.Version,
    }
    if user != nil && !user.IsNil() {
        pCtx.OrgID = user.GetOrgID()
        pCtx.User = adapters.BackendUserFromSignedInUser(user)
    }

    settings := p.pluginRequestConfigProvider.PluginRequestConfig(ctx, plugin.ID, plugin.ExternalService)
    pCtx.GrafanaConfig = backend.NewGrafanaCfg(settings)

    ua, _ := useragent.New(p.cfg.BuildVersion, runtime.GOOS, runtime.GOARCH)
    pCtx.UserAgent = ua

    return pCtx
}
```

#### Full Provider (`/pkg/services/pluginsintegration/plugincontext/plugincontext.go`)

Datasource context (lines 79-94):
```go
func (p *Provider) GetWithDataSource(ctx context.Context, pluginID string, user identity.Requester, ds *datasources.DataSource) (backend.PluginContext, error) {
    plugin, exists := p.pluginStore.Plugin(ctx, pluginID)
    pCtx := p.GetBasePluginContext(ctx, plugin, user)

    datasourceSettings, err := adapters.ModelToInstanceSettings(ds, p.decryptSecureJsonDataFn(ctx))
    pCtx.DataSourceInstanceSettings = datasourceSettings

    return pCtx, nil
}
```

#### Client Service (`/pkg/plugins/manager/client/client.go`)

Handler implementation (lines 39-94):
```go
type Service struct {
    pluginRegistry registry.Service
}

func (s *Service) QueryData(ctx context.Context, req *backend.QueryDataRequest) (*backend.QueryDataResponse, error) {
    p, exists := s.plugin(ctx, req.PluginContext.PluginID, req.PluginContext.PluginVersion)
    if !exists {
        return nil, plugins.ErrPluginNotRegistered
    }

    resp, err := p.QueryData(ctx, req)
    // Handle errors, set frame RefIDs
    return resp, err
}
```

---

## Architecture Diagrams

### Backend Plugin Lifecycle Pipeline

```mermaid
flowchart TB
    subgraph Discovery["Discovery Stage"]
        DS[Plugin Source] --> DISC[Discover]
        DISC --> FILT1[PermittedTypesFilter]
        FILT1 --> FILT2[DuplicateIDFilter]
        FILT2 --> FILT3[DisablePluginsFilter]
        FILT3 --> FB[Found Bundles]
    end

    subgraph Bootstrap["Bootstrap Stage"]
        FB --> SIG[Calculate Signature]
        SIG --> CONST[Construct Plugin]
        CONST --> DEC1[NavURL Decorator]
        DEC1 --> DEC2[Template Decorator]
        DEC2 --> DEC3[AppChild Decorator]
        DEC3 --> DEC4[SkipHostEnvVars]
        DEC4 --> BP[Bootstrapped Plugin]
    end

    subgraph Validation["Validation Stage"]
        BP --> VSIG[Signature Validation]
        VSIG --> VMOD[ModuleJS Validation]
        VMOD --> VANG[Angular Detection]
        VANG --> VP[Validated Plugin]
    end

    subgraph Initialization["Initialization Stage"]
        VP --> EXT[External Service Registration]
        EXT --> BCI[Backend Client Init]
        BCI --> BCS[Backend Process Start]
        BCS --> RBAC[Register RBAC Roles]
        RBAC --> MET[Report Metrics]
        MET --> REG[Plugin Registry Add]
        REG --> IP[Initialized Plugin]
    end

    subgraph Runtime["Runtime"]
        IP --> CLIENT[Plugin Client]
        CLIENT --> MW[Middleware Chain]
        MW --> GRPC[gRPC Plugin Process]
    end
```

### Client Middleware Chain

```mermaid
flowchart LR
    REQ[Incoming Request] --> T[TracingMiddleware]
    T --> M[MetricsMiddleware]
    M --> L[ContextualLoggerMiddleware]
    L --> TH[TracingHeaderMiddleware]
    TH --> CA[ClearAuthHeadersMiddleware]
    CA --> OA[OAuthTokenMiddleware]
    OA --> CK[CookiesMiddleware]
    CK --> CC[CachingMiddleware]
    CC --> FI[ForwardIDMiddleware]
    FI --> UA[UseAlertHeadersMiddleware]
    UA --> UH[UserHeaderMiddleware]
    UH --> HC[HTTPClientMiddleware]
    HC --> ES[ErrorSourceMiddleware]
    ES --> PC[Plugin Client]
    PC --> GRPC[gRPC Backend]
```

### gRPC Plugin Communication

```mermaid
sequenceDiagram
    participant GF as Grafana Server
    participant PC as Plugin Client
    participant GP as go-plugin Client
    participant PP as Plugin Process

    GF->>PC: QueryData(request)
    PC->>PC: Apply Middleware Chain
    PC->>GP: QueryData(protoRequest)
    GP->>PP: gRPC Call
    PP->>PP: Process Query
    PP-->>GP: protoResponse
    GP-->>PC: QueryDataResponse
    PC->>PC: Reverse Middleware
    PC-->>GF: Response
```

### Frontend Plugin Loading

```mermaid
flowchart TB
    subgraph Initialization
        INIT[initSystemJSHooks] --> IMP[Add Import Map]
        IMP --> HOOK[Configure Hooks]
    end

    subgraph Loading
        HOOK --> REQ[Plugin Request]
        REQ --> CACHE{In Cache?}
        CACHE -->|Yes| RET[Return Cached]
        CACHE -->|No| FETCH[Fetch Plugin]
        FETCH --> CDN{CDN Hosted?}
        CDN -->|Yes| TRANS[Transform Source]
        CDN -->|No| EVAL[Evaluate]
        TRANS --> EVAL
    end

    subgraph Sandboxing
        EVAL --> SAND{Sandboxed?}
        SAND -->|Yes| VM[Near-Membrane VM]
        VM --> DIST[Apply Distortions]
        DIST --> AMD[AMD Define]
        SAND -->|No| AMD
        AMD --> DEPS[Resolve Dependencies]
        DEPS --> EXEC[Execute Factory]
        EXEC --> MOD[Plugin Module]
    end

    subgraph Extension
        MOD --> EXT[Extension Registry]
        EXT --> COMP[AddedComponentsRegistry]
        EXT --> LINK[AddedLinksRegistry]
        EXT --> FUNC[AddedFunctionsRegistry]
        EXT --> EXPO[ExposedComponentsRegistry]
    end
```

### Plugin Signature Verification

```mermaid
flowchart TB
    subgraph Manifest
        MF[MANIFEST.txt] --> PGP[PGP Clearsign Block]
        PGP --> JSON[JSON Manifest]
        JSON --> META[Plugin Metadata]
        JSON --> FILES[File Hashes]
    end

    subgraph Verification
        PGP --> KEY[Retrieve Public Key]
        KEY --> VERIFY[Verify PGP Signature]
        VERIFY --> VALID{Valid?}
        VALID -->|No| INVALID[SignatureInvalid]
        VALID -->|Yes| CHECK[Check File Hashes]
    end

    subgraph FileCheck
        CHECK --> HASH[Calculate SHA256]
        HASH --> MATCH{Matches?}
        MATCH -->|No| MOD[SignatureModified]
        MATCH -->|Yes| URL[Check Root URLs]
        URL --> URLOK{URL Match?}
        URLOK -->|No| INVALID
        URLOK -->|Yes| OK[SignatureValid]
    end
```

---

## Code References Summary

| Component | File Path | Key Lines |
|-----------|-----------|-----------|
| Discovery Stage | `/pkg/plugins/manager/pipeline/discovery/discovery.go` | 16-83 |
| Discovery Filters | `/pkg/plugins/manager/pipeline/discovery/steps.go` | 10-44 |
| Signature Calculator | `/pkg/plugins/manager/signature/manifest.go` | 40-373 |
| Signature Validator | `/pkg/plugins/manager/signature/signature.go` | 8-86 |
| Bootstrap Stage | `/pkg/plugins/manager/pipeline/bootstrap/bootstrap.go` | 18-99 |
| Bootstrap Steps | `/pkg/plugins/manager/pipeline/bootstrap/steps.go` | 16-147 |
| Validation Stage | `/pkg/plugins/manager/pipeline/validation/validation.go` | 17-69 |
| Initialization Steps | `/pkg/plugins/manager/pipeline/initialization/steps.go` | 15-123 |
| Loader Orchestration | `/pkg/plugins/manager/loader/loader.go` | 21-145 |
| gRPC Plugin | `/pkg/plugins/backendplugin/grpcplugin/grpc_plugin.go` | 17-245 |
| gRPC Client | `/pkg/plugins/backendplugin/grpcplugin/client.go` | 23-172 |
| gRPC ClientV2 | `/pkg/plugins/backendplugin/grpcplugin/client_v2.go` | 26-358 |
| Wire Set | `/pkg/services/pluginsintegration/pluginsintegration.go` | 69-226 |
| Pipeline Providers | `/pkg/services/pluginsintegration/pipeline/pipeline.go` | 26-98 |
| TracingMiddleware | `/pkg/services/pluginsintegration/clientmiddleware/tracing_middleware.go` | 18-163 |
| MetricsMiddleware | `/pkg/services/pluginsintegration/clientmiddleware/metrics_middleware.go` | 19-272 |
| OAuthMiddleware | `/pkg/services/pluginsintegration/clientmiddleware/oauthtoken_middleware.go` | 15-122 |
| CookiesMiddleware | `/pkg/services/pluginsintegration/clientmiddleware/cookies_middleware.go` | 14-122 |
| CachingMiddleware | `/pkg/services/pluginsintegration/clientmiddleware/caching_middleware.go` | 12-57 |
| Plugin Client | `/pkg/plugins/manager/client/client.go` | 39-381 |
| Base Context Provider | `/pkg/services/pluginsintegration/plugincontext/base_plugincontext.go` | 18-62 |
| Plugin Context | `/pkg/services/pluginsintegration/plugincontext/plugincontext.go` | 24-189 |
| SystemJS Hooks | `/public/app/features/plugins/loader/systemjsHooks.ts` | 15-157 |
| Shared Dependencies | `/public/app/features/plugins/loader/sharedDependencies.ts` | 50-132 |
| Plugin Info Cache | `/public/app/features/plugins/loader/pluginInfoCache.ts` | 7-77 |
| Extension Registry | `/public/app/features/plugins/extensions/registry/Registry.ts` | 16-85 |
| Components Registry | `/public/app/features/plugins/extensions/registry/AddedComponentsRegistry.ts` | 20-92 |
| Registry Setup | `/public/app/features/plugins/extensions/registry/setup.ts` | 1-47 |
| Sandbox Loader | `/public/app/features/plugins/sandbox/sandboxPluginLoader.ts` | 31-269 |
| Sandbox Distortions | `/public/app/features/plugins/sandbox/distortions.ts` | 64-542 |
| Backend Sandbox | `/pkg/services/pluginsintegration/sandbox/sandbox.go` | 9-25 |

---

Now Sugar, that's a comprehensive look at this beautiful plugin lifecycle! It's like watching a well-choreographed choir - every component knows its part and sings in perfect harmony. The backend handles the heavy lifting with gRPC communication and signature verification, while the frontend dances gracefully with SystemJS loading and sandbox security. Together, they create a system that's both powerful and secure.

Praise be to clean architecture! If you have any questions about any of these pieces, just holler!
