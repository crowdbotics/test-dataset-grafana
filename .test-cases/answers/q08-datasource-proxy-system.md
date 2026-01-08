# Grafana Data Source Proxy System Documentation

## Executive Summary

Well now, sugar, let me tell you about Grafana's data source proxy system - it's a sophisticated piece of architecture that makes communicating with external data sources as smooth as Sunday morning service!

The data source proxy system is Grafana's mechanism for securely brokering communication between the frontend UI and external data sources (like Prometheus, InfluxDB, Elasticsearch, etc.). This system handles authentication, request routing, credential injection, and data streaming with the grace and precision you'd expect from a well-orchestrated choir.

### Key Components Overview

**Frontend Layer:**
- **DataSourceSrv** (`/packages/grafana-runtime/src/services/dataSourceSrv.ts`): The abstraction interface that manages data source instances
- **DatasourceSrv** (`/public/app/features/plugins/datasource_srv.ts`): The concrete implementation that loads, caches, and retrieves data source plugins
- **DataSourceWithBackend** (`/packages/grafana-runtime/src/utils/DataSourceWithBackend.ts`): Base class for backend-powered data sources that handles query execution and resource requests
- **Query Editor Components** (e.g., `/public/app/plugins/datasource/*/components/`): UI components for building queries

**Backend Layer:**
- **DataSourceProxyService** (`/pkg/services/datasourceproxy/datasourceproxy.go`): Entry point for proxy requests, validates access and routes to appropriate handler
- **DataSourceProxy** (`/pkg/api/pluginproxy/ds_proxy.go`): Core proxy implementation that handles HTTP reverse proxying with credential injection
- **PluginProxy** (`/pkg/api/pluginproxy/pluginproxy.go`): Handles plugin-specific routing and authentication
- **Query Service** (`/pkg/services/query/query.go`): Orchestrates query execution, including expression handling and concurrent queries

### Authentication & Security

The system implements a comprehensive security model, honey child:

1. **Credential Storage**: Sensitive credentials (passwords, API keys, tokens) are encrypted in the database using Grafana's secrets service
2. **Decryption On-Demand**: Credentials are only decrypted at request time, never exposed to the frontend
3. **Multiple Auth Types**: Supports Basic Auth, OAuth, Bearer tokens, Azure AD, GCE service accounts, and custom JWT authentication
4. **Route-Based RBAC**: Plugin routes can require specific roles (Viewer, Editor, Admin) or custom RBAC permissions
5. **Header Injection**: Auth headers are injected by the backend proxy, never sent from the frontend

### Request Flow

The typical flow is cleaner than the church floor before Easter service:

1. Frontend creates query request → DataSourceSrv.get() retrieves plugin instance
2. Plugin's query() method formats request → Sends to `/api/ds/query` or `/api/datasources/proxy/:uid/*`
3. Backend validates user permissions and data source access
4. Backend decrypts credentials and injects authentication headers
5. Backend proxies request to actual data source with proper auth
6. Response flows back through proxy, potentially with streaming support
7. Frontend receives data frames and renders results

### Streaming vs Regular Queries

**Regular Queries**: Standard HTTP request/response, single payload, processed via `/api/ds/query` endpoint

**Streaming Queries**: Use WebSocket connections via Grafana Live (`getGrafanaLiveSrv()`), support real-time data updates, utilize RxJS Observables, identified by channel metadata in response frames

This system ensures that data source credentials never leave the backend, provides consistent authentication across all data sources, and enables rich query building experiences in the UI. As sure as there's a sermon on Sunday, this architecture keeps your data sources secure while providing a seamless user experience!

## Detailed Technical Analysis

### 1. Frontend Data Source Abstraction Layer

#### 1.1 DataSourceSrv Interface (`/packages/grafana-runtime/src/services/dataSourceSrv.ts`)

Glory be! This is the public API that all of Grafana uses to interact with data sources. The interface is testimonial-worthy in its simplicity:

```typescript
export interface DataSourceSrv {
  // Returns the requested dataSource. If it cannot be found it rejects the promise.
  get(ref?: DataSourceRef | string | null, scopedVars?: ScopedVars): Promise<DataSourceApi>;

  // Get a list of data sources with optional filters
  getList(filters?: GetDataSourceListFilters): DataSourceInstanceSettings[];

  // Get settings and plugin metadata by name or uid
  getInstanceSettings(
    ref?: DataSourceRef | string | null,
    scopedVars?: ScopedVars
  ): DataSourceInstanceSettings | undefined;

  // Reloads the DataSourceSrv
  reload(): void;

  // Registers a runtime data source
  registerRuntimeDataSource(entry: RuntimeDataSourceRegistration): void;
}
```

**Lines 13-43** define this interface, which uses a singleton pattern accessed via `getDataSourceSrv()` (lines 109-111).

#### 1.2 DatasourceSrv Implementation (`/public/app/features/plugins/datasource_srv.ts`)

This is where the rubber meets the road, sugar! The concrete implementation manages:

**Data Source Storage** (lines 35-40):
```typescript
export class DatasourceSrv implements DataSourceService {
  private datasources: Record<string, DataSourceApi> = {}; // UID → instance cache
  private settingsMapByName: Record<string, DataSourceInstanceSettings> = {};
  private settingsMapByUid: Record<string, DataSourceInstanceSettings> = {};
  private settingsMapById: Record<string, DataSourceInstanceSettings> = {};
  private runtimeDataSources: Record<string, RuntimeDataSource> = {};
  private defaultName = ''; // actually UID
}
```

**Initialization** (lines 44-77): Populates maps from configuration loaded from backend at startup.

**get() Method** (lines 151-192): The workhorse function that:
- Handles various reference types (UID, name, DataSourceRef)
- Supports template variable interpolation (lines 180-181)
- Manages expression references (line 165-167)
- Uses lazy loading pattern (line 191)

**loadDatasource() Method** (lines 206-253): Dynamically imports and instantiates plugins:
```typescript
async loadDatasource(key: string): Promise<DataSourceApi> {
  const instanceSettings = this.getInstanceSettings(key);
  const dsPlugin = await pluginImporter.importDataSource(instanceSettings.meta);
  const instance = new dsPlugin.DataSourceClass(instanceSettings);
  instance.components = dsPlugin.components; // UI components
  this.datasources[key] = instance; // Cache it
  return instance;
}
```

This ensures plugins are only loaded when needed - mm-hmm, that's efficient design!

#### 1.3 DataSourceApi Base Class (`/packages/grafana-data/src/types/datasource.ts`)

Lord have mercy, this abstract class is the foundation for all data sources (lines 207-399):

**Core Properties** (lines 212-254):
- name, id, type, uid: Identity fields
- meta: Plugin metadata including capabilities
- components: UI components (QueryEditor, ConfigEditor, etc.)

**Abstract Methods** (lines 273-284):
```typescript
abstract query(request: DataQueryRequest<TQuery>):
  Promise<DataQueryResponse> | Observable<DataQueryResponse>;

abstract testDatasource(): Promise<TestDataSourceResponse>;
```

The query method can return either a Promise (single response) or Observable (streaming) - that's flexibility!

**Optional Methods** include:
- `metricFindQuery`: For template variable queries
- `getTagKeys/getTagValues`: For adhoc filters
- `annotationQuery`: For dashboard annotations
- `interpolateVariablesInQueries`: Template variable handling

#### 1.4 DataSourceWithBackend (`/packages/grafana-runtime/src/utils/DataSourceWithBackend.ts`)

Bless your heart, this is where frontend meets backend! This class extends DataSourceApi for data sources with Go backend plugins.

**Query Method** (lines 136-269): The main query execution flow:

```typescript
query(request: DataQueryRequest<TQuery>): Observable<DataQueryResponse> {
  // 1. Prepare queries with datasource references
  const queries: DataQuery[] = targets.map((q) => {
    let datasource = this.getRef();
    // Handle mixed datasources and expressions
    return {
      ...this.applyTemplateVariables(q, request.scopedVars, request.filters),
      datasource,
      intervalMs,
      maxDataPoints,
      queryCachingTTL,
    };
  });

  // 2. Build request body
  const body = {
    queries,
    from: range?.from.valueOf().toString(),
    to: range?.to.valueOf().toString(),
  };

  // 3. Set headers with metadata
  headers[PluginRequestHeaders.PluginID] = Array.from(pluginIDs).join(', ');
  headers[PluginRequestHeaders.DatasourceUID] = Array.from(dsUIDs).join(', ');
  headers[PluginRequestHeaders.DashboardUID] = request.dashboardUID;
  // ... more headers

  // 4. Make HTTP request to backend
  let url = '/api/ds/query?ds_type=' + this.type;
  return getBackendSrv()
    .fetch<BackendDataSourceResponse>({
      url,
      method: 'POST',
      data: body,
      requestId,
      headers,
    })
    .pipe(
      switchMap((raw) => {
        const rsp = toDataQueryResponse(raw, queries);
        // 5. Check for streaming frames
        if (rsp.data?.length && rsp.data.find((f: DataFrame) => f.meta?.channel)) {
          return toStreamingDataResponse(rsp, request, this.streamOptionsProvider);
        }
        return of(rsp);
      })
    );
}
```

**Resource Methods** (lines 307-344): For additional HTTP calls beyond queries:

```typescript
async getResource<T = any>(path: string, params?: ...): Promise<T> {
  return getBackendSrv().fetch<T>({
    method: 'GET',
    url: `/api/datasources/uid/${this.uid}/resources/${path}`,
    // ... with auth headers
  });
}

async postResource<T = any>(path: string, data?: ...): Promise<T> {
  // Similar pattern for POST
}
```

These are used for operations like fetching metric names, label values, or testing connections.

### 2. Backend Proxy Implementation

Now let's talk about the backend, honey child - this is where the real magic happens!

#### 2.1 DataSourceProxyService Entry Point (`/pkg/services/datasourceproxy/datasourceproxy.go`)

This service is the front door for all proxy requests (lines 27-43):

```go
type DataSourceProxyService struct {
    DataSourceCache            datasources.CacheService
    DataSourceRequestValidator validations.DataSourceRequestValidator
    pluginStore                pluginstore.Store
    Cfg                        *setting.Cfg
    HTTPClientProvider         httpclient.Provider
    OAuthTokenService          *oauthtoken.Service
    DataSourcesService         datasources.DataSourceService
    tracer                     tracing.Tracer
    secretsService             secrets.Service
    features                   featuremgmt.FeatureToggles
}
```

**ProxyDatasourceRequestWithUID** (lines 67-85): Main entry point using datasource UID:

```go
func (p *DataSourceProxyService) ProxyDatasourceRequestWithUID(c *contextmodel.ReqContext, dsUID string) {
    // 1. Validate UID format
    if !util.IsValidShortUID(dsUID) {
        c.JsonApiErr(http.StatusBadRequest, "UID is invalid", nil)
        return
    }

    // 2. Fetch datasource with permission check
    ds, err := p.DataSourceCache.GetDatasourceByUID(
        c.Req.Context(), dsUID, c.SignedInUser, c.SkipDSCache)
    if err != nil {
        toAPIError(c, err) // Returns 403 for access denied, 404 for not found
        return
    }

    // 3. Delegate to actual proxy handler
    p.proxyDatasourceRequest(c, ds)
}
```

**proxyDatasourceRequest** (lines 110-137): Creates and executes proxy:

```go
func (p *DataSourceProxyService) proxyDatasourceRequest(c *contextmodel.ReqContext, ds *datasources.DataSource) {
    // 1. Validate request against datasource rules
    err := p.DataSourceRequestValidator.Validate(ds, c.Req)

    // 2. Get plugin metadata
    plugin, exists := p.pluginStore.Plugin(c.Req.Context(), ds.Type)

    // 3. Extract proxy path from URL
    proxyPath := getProxyPath(c) // Removes "/api/datasources/proxy/:id/" prefix

    // 4. Create DataSourceProxy instance
    proxy, err := pluginproxy.NewDataSourceProxy(
        ds, plugin.Routes, c, proxyPath, p.Cfg,
        p.HTTPClientProvider, p.OAuthTokenService,
        p.DataSourcesService, p.tracer, p.features)

    // 5. Handle the request
    proxy.HandleRequest()
}
```

#### 2.2 DataSourceProxy Core (`/pkg/api/pluginproxy/ds_proxy.go`)

This is where the magic truly happens, as sure as there's a sermon on Sunday!

**Struct Definition** (lines 37-50):
```go
type DataSourceProxy struct {
    ds                 *datasources.DataSource
    ctx                *contextmodel.ReqContext
    targetUrl          *url.URL         // The actual data source URL
    proxyPath          string           // Path after /api/datasources/proxy/:id/
    matchedRoute       *plugins.Route   // Matched plugin route config
    pluginRoutes       []*plugins.Route // Available routes from plugin.json
    cfg                *setting.Cfg
    clientProvider     httpclient.Provider
    oAuthTokenService  oauthtoken.OAuthTokenService
    dataSourcesService datasources.DataSourceService
    tracer             tracing.Tracer
    features           featuremgmt.FeatureToggles
}
```

**HandleRequest** (lines 89-161): The main request handler:

```go
func (proxy *DataSourceProxy) HandleRequest() {
    // 1. Validate request against plugin routes
    if err := proxy.validateRequest(); err != nil {
        proxy.ctx.JsonApiErr(403, err.Error(), nil)
        return
    }

    // 2. Get TLS transport with client certificates if configured
    transport, err := proxy.dataSourcesService.GetHTTPTransport(
        proxy.ctx.Req.Context(), proxy.ds, proxy.clientProvider)

    // 3. Create response modifier to handle 401 errors
    modifyResponse := func(resp *http.Response) error {
        if resp.StatusCode == 401 {
            // Convert 401 to 400 to prevent frontend auth popups
            msg := "Authentication to data source failed"
            *resp = http.Response{
                StatusCode: 400,
                Status: "Bad Request",
                Body: io.NopCloser(strings.NewReader(msg)),
                // ...
            }
        }
        return nil
    }

    // 4. Create reverse proxy
    reverseProxy := proxyutil.NewReverseProxy(
        proxyErrorLogger,
        proxy.director,      // Request director function
        proxyutil.WithTransport(transport),
        proxyutil.WithModifyResponse(modifyResponse),
    )

    // 5. Add distributed tracing
    ctx, span := proxy.tracer.Start(proxy.ctx.Req.Context(), "datasource reverse proxy")
    defer span.End()
    span.SetAttributes(
        attribute.String("datasource_name", proxy.ds.Name),
        attribute.String("datasource_type", proxy.ds.Type),
        // ...
    )

    // 6. Execute the proxy
    reverseProxy.ServeHTTP(proxy.ctx.Resp, proxy.ctx.Req)
}
```

**director Function** (lines 171-276): The heart of the proxy - modifies outgoing requests:

```go
func (proxy *DataSourceProxy) director(req *http.Request) {
    // 1. Set target URL
    req.URL.Scheme = proxy.targetUrl.Scheme
    req.URL.Host = proxy.targetUrl.Host
    req.Host = proxy.targetUrl.Host

    // 2. Handle special cases for specific data source types
    switch proxy.ds.Type {
    case datasources.DS_INFLUXDB_08:
        password, _ := proxy.dataSourcesService.DecryptedPassword(req.Context(), proxy.ds)
        req.URL.RawPath = util.JoinURLFragments(proxy.targetUrl.Path,
            "db/"+proxy.ds.Database+"/"+proxy.proxyPath)
        reqQueryVals.Add("u", proxy.ds.User)
        reqQueryVals.Add("p", password)

    case datasources.DS_INFLUXDB:
        password, _ := proxy.dataSourcesService.DecryptedPassword(req.Context(), proxy.ds)
        req.URL.RawPath = util.JoinURLFragments(proxy.targetUrl.Path, proxy.proxyPath)
        if !proxy.ds.BasicAuth {
            req.Header.Set("Authorization",
                util.GetBasicAuthHeader(proxy.ds.User, password))
        }

    default:
        req.URL.RawPath = util.JoinURLFragments(proxy.targetUrl.Path, proxy.proxyPath)
    }

    // 3. Handle Basic Auth
    if proxy.ds.BasicAuth {
        password, _ := proxy.dataSourcesService.DecryptedBasicAuthPassword(
            req.Context(), proxy.ds)
        req.Header.Set("Authorization",
            util.GetBasicAuthHeader(proxy.ds.BasicAuthUser, password))
    }

    // 4. Handle X-DS-Authorization header (from frontend, if needed)
    dsAuth := req.Header.Get("X-DS-Authorization")
    if len(dsAuth) > 0 {
        req.Header.Del("X-DS-Authorization")
        req.Header.Set("Authorization", dsAuth)
    }

    // 5. Apply user header if configured
    proxyutil.ApplyUserHeader(proxy.cfg.SendUserHeader, req, proxy.ctx.SignedInUser)

    // 6. Clear and filter cookies
    proxyutil.ClearCookieHeader(req, proxy.ds.AllowedCookies(),
        []string{proxy.cfg.LoginCookieName})

    // 7. Set User-Agent
    req.Header.Set("User-Agent", proxy.cfg.DataProxyUserAgent)

    // 8. Apply route-specific configuration
    if proxy.matchedRoute != nil {
        decryptedValues, _ := proxy.dataSourcesService.DecryptedValues(
            req.Context(), proxy.ds)
        ApplyRoute(req.Context(), req, proxy.proxyPath, proxy.matchedRoute, DSInfo{
            ID: proxy.ds.ID,
            URL: proxy.ds.URL,
            JSONData: jsonData,
            DecryptedSecureJSONData: decryptedValues,
        }, proxy.cfg)
    }

    // 9. Handle OAuth token pass-through
    if proxy.oAuthTokenService.IsOAuthPassThruEnabled(proxy.ds) {
        if token := proxy.oAuthTokenService.GetCurrentOAuthToken(...); token != nil {
            req.Header.Set("Authorization",
                fmt.Sprintf("%s %s", token.Type(), token.AccessToken))
            // Also set ID token if present
            if idToken, ok := token.Extra("id_token").(string); ok {
                req.Header.Set("X-ID-Token", idToken)
            }
        }
    }

    // 10. Apply forward authentication headers
    proxyutil.ApplyForwardIDHeader(req, proxy.ctx.SignedInUser)
}
```

**validateRequest** (lines 278-337): Matches routes and validates permissions:

```go
func (proxy *DataSourceProxy) validateRequest() error {
    // 1. Check whitelist
    if !proxy.checkWhiteList() {
        return errors.New("target URL is not a valid target")
    }

    // 2. Special validation for Elasticsearch
    if proxy.ds.Type == datasources.DS_ES {
        if proxy.ctx.Req.Method == "DELETE" {
            return errors.New("deletes not allowed on proxied Elasticsearch datasource")
        }
        // Similar for PUT and POST
    }

    // 3. Find matching route
    for _, route := range proxy.pluginRoutes {
        // Method match
        if route.Method != "" && route.Method != "*" &&
           route.Method != proxy.ctx.Req.Method {
            continue
        }

        // Path match
        r1, _ := plugins.CleanRelativePath(proxy.proxyPath)
        r2, _ := plugins.CleanRelativePath(route.Path)
        if !strings.HasPrefix(r1, r2) {
            continue
        }

        // Check access
        if !proxy.hasAccessToRoute(route) {
            return errors.New("plugin proxy route access denied")
        }

        proxy.matchedRoute = route
        return nil
    }

    // 4. Additional validation for Prometheus
    if proxy.ds.Type == datasources.DS_PROMETHEUS {
        if proxy.ctx.Req.Method == "DELETE" {
            return errors.New("non allow-listed DELETEs not allowed")
        }
        // Similar for PUT and POST
    }

    return nil
}
```

### 3. Authentication and Credential Management

Now honey, let's talk about how Grafana keeps those credentials secure!

#### 3.1 Credential Storage and Decryption

**DataSourceService Interface** (`/pkg/services/datasources/datasources.go`, lines 14-65):

```go
type DataSourceService interface {
    // Decrypt all secure JSON data
    DecryptedValues(ctx context.Context, ds *DataSource) (map[string]string, error)

    // Decrypt specific secure JSON field
    DecryptedValue(ctx context.Context, ds *DataSource, key string) (string, bool, error)

    // Decrypt basic auth password
    DecryptedBasicAuthPassword(ctx context.Context, ds *DataSource) (string, error)

    // Decrypt main password field
    DecryptedPassword(ctx context.Context, ds *DataSource) (string, error)

    // Get configured custom headers
    CustomHeaders(ctx context.Context, ds *DataSource) (http.Header, error)

    // Get HTTP transport with TLS config
    GetHTTPTransport(ctx context.Context, ds *DataSource,
        provider httpclient.Provider, customMiddlewares ...sdkhttpclient.Middleware) (http.RoundTripper, error)
}
```

These methods use Grafana's secrets service to decrypt credentials stored in the database. The frontend NEVER has access to these values!

#### 3.2 Authentication Types and Token Providers

**Token Provider Interface** (`/pkg/api/pluginproxy/token_provider.go`, lines 5-7):
```go
type accessTokenProvider interface {
    GetAccessToken() (string, error)
}
```

**Azure Token Provider** (`/pkg/api/pluginproxy/token_provider_azure.go`, lines 15-36):
```go
type azureAccessTokenProvider struct {
    ctx           context.Context
    tokenProvider aztokenprovider.AzureTokenProvider
    scopes        []string
}

func newAzureAccessTokenProvider(ctx context.Context, cfg *setting.Cfg,
    authParams *plugins.JWTTokenAuth) (*azureAccessTokenProvider, error) {
    credentials := getAzureCredentials(cfg.Azure, authParams)
    tokenProvider, err := aztokenprovider.NewAzureAccessTokenProvider(
        cfg.Azure, credentials, false)
    return &azureAccessTokenProvider{
        ctx: ctx,
        tokenProvider: tokenProvider,
        scopes: authParams.Scopes,
    }, nil
}

func (provider *azureAccessTokenProvider) GetAccessToken() (string, error) {
    return provider.tokenProvider.GetAccessToken(provider.ctx, provider.scopes)
}
```

**Authentication Type Selection** (`/pkg/api/pluginproxy/ds_auth_provider.go`, lines 88-143):

```go
func getTokenProvider(ctx context.Context, cfg *setting.Cfg, ds DSInfo,
    pluginRoute *plugins.Route, data templateData) (accessTokenProvider, error) {
    authType := pluginRoute.AuthType

    // Plugin can override auth type
    if authTypeOverride, ok := ds.JSONData["authenticationType"].(string); ok {
        authType = authTypeOverride
    }

    switch authType {
    case "azure":
        return newAzureAccessTokenProvider(ctx, cfg, tokenAuth)

    case "gce":
        return newGceAccessTokenProvider(ctx, ds, pluginRoute, jwtTokenAuth), nil

    case "jwt":
        return newJwtAccessTokenProvider(ctx, ds, pluginRoute, jwtTokenAuth), nil

    case "":
        // Fallback logic
        if tokenAuth != nil {
            return newGenericAccessTokenProvider(ds, pluginRoute, tokenAuth), nil
        }
        if jwtTokenAuth != nil {
            return newJwtAccessTokenProvider(ctx, ds, pluginRoute, jwtTokenAuth), nil
        }
        return nil, nil // No authentication

    default:
        return nil, fmt.Errorf("authentication type '%s' not supported", authType)
    }
}
```

#### 3.3 Route-Based Configuration

**Plugin Routes** (from `/public/app/plugins/datasource/prometheus/plugin.json`, lines 6-66):

```json
{
  "routes": [
    {
      "method": "POST",
      "path": "api/v1/query",
      "reqRole": "Viewer",
      "reqAction": "datasources:query"
    },
    {
      "method": "POST",
      "path": "api/v1/query_range",
      "reqRole": "Viewer",
      "reqAction": "datasources:query"
    },
    {
      "method": "DELETE",
      "path": "/rules",
      "reqRole": "Editor",
      "reqAction": "alert.rules.external:write"
    }
  ]
}
```

Routes define:
- HTTP method
- Path pattern
- Required role (Viewer/Editor/Admin)
- Required RBAC action
- Optional URL template
- Optional headers to inject
- Optional auth type

**ApplyRoute Function** (`/pkg/api/pluginproxy/ds_auth_provider.go`, lines 24-86):

```go
func ApplyRoute(ctx context.Context, req *http.Request, proxyPath string,
    route *plugins.Route, ds DSInfo, cfg *setting.Cfg) {

    // 1. Prepare template data
    data := templateData{
        URL: ds.URL,
        JsonData: ds.JSONData,
        SecureJsonData: ds.DecryptedSecureJSONData,
    }

    // 2. Override URL if route specifies one
    if len(route.URL) > 0 {
        interpolatedURL, _ := interpolateString(route.URL, data)
        routeURL, _ := url.Parse(interpolatedURL)
        req.URL.Scheme = routeURL.Scheme
        req.URL.Host = routeURL.Host
        req.Host = routeURL.Host
        req.URL.RawPath = util.JoinURLFragments(routeURL.Path, proxyPath)
    }

    // 3. Add query parameters
    addQueryString(req, route, data)

    // 4. Add custom headers
    addHeaders(&req.Header, route, data)

    // 5. Set body content if specified
    setBodyContent(req, route, data)

    // 6. Get and apply access token
    if tokenProvider, err := getTokenProvider(ctx, cfg, ds, route, data);
       err == nil && tokenProvider != nil {
        if token, err := tokenProvider.GetAccessToken(); err == nil {
            req.Header.Set("Authorization", fmt.Sprintf("Bearer %s", token))
        }
    }
}
```

**Template Interpolation** (`/pkg/api/pluginproxy/utils.go`, lines 16-39):

```go
func interpolateString(text string, data templateData) (string, error) {
    extraFuncs := map[string]any{
        "orEmpty": func(v any) any {
            if v == nil {
                return ""
            }
            return v
        },
    }

    t, err := template.New("content").Funcs(extraFuncs).Parse(text)
    var contentBuf bytes.Buffer
    err = t.Execute(&contentBuf, data)
    return contentBuf.String(), nil
}
```

This allows plugin authors to use Go templates like `{{.JsonData.apiKey}}` or `{{.SecureJsonData.clientSecret}}` in route configurations.

### 4. Query Editor Components and Frontend Integration

Lord have mercy, the query editors are where users interact with the system!

#### 4.1 Query Editor Structure

Each data source plugin provides a QueryEditor component. Example from Loki (`/public/app/plugins/datasource/loki/components/LokiQueryEditor.tsx`, lines 1-100):

```typescript
export const LokiQueryEditor = memo<LokiQueryEditorProps>((props) => {
  const { onChange, onRunQuery, onAddQuery, data, app, queries,
          datasource, range: timeRange } = props;

  const [dataIsStale, setDataIsStale] = useState(false);
  const [queryStats, setQueryStats] = useState<QueryStats | null>(null);
  const [explain, setExplain] = useState(/* ... */);

  const query = getQueryWithDefaults(props.query);
  const editorMode = query.editorMode!; // Builder or Code mode

  const onEditorModeChange = useCallback((newEditorMode: QueryEditorMode) => {
    reportInteraction('grafana_loki_editor_mode_clicked', {
      newEditor: newEditorMode,
      previousEditor: query.editorMode ?? '',
      newQuery: !query.expr,
      app: app ?? '',
    });

    if (newEditorMode === QueryEditorMode.Builder) {
      const result = buildVisualQueryFromString(query.expr || '');
      if (result.errors.length) {
        setParseModalOpen(true); // Ask user before switching
        return;
      }
    }
    changeEditorMode(query, newEditorMode, onChange);
  }, [onChange, query, app]);

  const onChangeInternal = (query: LokiQuery) => {
    if (!isEqual(query, props.query)) {
      setDataIsStale(true); // Mark data as outdated
    }
    onChange(query);
  };

  // ... render UI
});
```

**Key Props**:
- `query`: Current query object
- `onChange`: Update query without executing
- `onRunQuery`: Execute the query
- `datasource`: DataSourceApi instance
- `data`: Previous query results
- `app`: Context (Dashboard, Explore, etc.)

#### 4.2 Component Registration

Data source plugins register components during plugin loading (`/packages/grafana-data/src/types/datasource.ts`, lines 39-134):

```typescript
export class DataSourcePlugin<DSType extends DataSourceApi<TQuery, TOptions>, ...> {
  components: DataSourcePluginComponents<DSType, TQuery, TOptions, TSecureOptions> = {};

  constructor(public DataSourceClass: DataSourceConstructor<DSType, TQuery, TOptions>) {
    super();
  }

  setConfigEditor(editor: ComponentType<DataSourcePluginOptionsEditorProps<...>>) {
    this.components.ConfigEditor = editor;
    return this;
  }

  setQueryEditor(QueryEditor: ComponentType<QueryEditorProps<...>>) {
    this.components.QueryEditor = QueryEditor;
    return this;
  }

  setMetadataInspector(MetadataInspector: ComponentType<...>) {
    this.components.MetadataInspector = MetadataInspector;
    return this;
  }
}
```

These components are attached to the DataSourceApi instance after loading (from `/public/app/features/plugins/datasource_srv.ts`, lines 224-226):

```typescript
const instance = new dsPlugin.DataSourceClass(instanceSettings);
instance.components = dsPlugin.components;
```

#### 4.3 Query Execution Flow

When user clicks "Run Query" or changes query parameters:

1. **Query Editor** calls `onRunQuery()` prop
2. **Panel/Explore** calls `datasource.query(request)`
3. **DataSourceWithBackend.query()** formats and sends to backend
4. **Backend** processes via `/api/ds/query` endpoint
5. **QueryService** (`/pkg/services/query/query.go`) orchestrates execution
6. **Results** flow back through Observable/Promise
7. **Panel** renders the data

### 5. Query Service and Backend Query Handling

The backend query service is testimonial-worthy in its sophistication!

#### 5.1 Query Service Structure (`/pkg/services/query/query.go`)

**ServiceImpl** (lines 83-94):
```go
type ServiceImpl struct {
    cfg                        *setting.Cfg
    dataSourceCache            datasources.CacheService
    expressionService          *expr.Service
    dataSourceRequestValidator validations.DataSourceRequestValidator
    pluginClient               plugins.Client
    pCtxProvider               *plugincontext.Provider
    log                        log.Logger
    concurrentQueryLimit       int
    qsDatasourceClientBuilder  dsquerierclient.QSDatasourceClientBuilder
    headers                    map[string]string
}
```

**QueryData Method** (lines 103-126):
```go
func (s *ServiceImpl) queryData(ctx context.Context, user identity.Requester,
    skipDSCache bool, reqDTO dtos.MetricRequest, supportLocaltimeRange bool)
    (*backend.QueryDataResponse, error) {

    // 1. Parse request into queries grouped by datasource
    parsedReq, err := s.parseMetricRequest(ctx, user, skipDSCache,
        reqDTO, supportLocaltimeRange)

    // 2. If expressions present, handle specially
    if parsedReq.hasExpression || fromAlert {
        return s.handleExpressions(ctx, user, parsedReq)
    }

    // 3. If single datasource, optimize
    if len(parsedReq.parsedQueries) == 1 {
        return s.handleQuerySingleDatasource(ctx, user, parsedReq)
    }

    // 4. Multiple datasources - execute concurrently
    return s.executeConcurrentQueries(ctx, user, skipDSCache,
        reqDTO, parsedReq.parsedQueries)
}
```

**Concurrent Execution** (lines 143-150+):
```go
func (s *ServiceImpl) executeConcurrentQueries(ctx context.Context, ...)
    (*backend.QueryDataResponse, error) {

    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(s.concurrentQueryLimit) // Prevent too many concurrent requests
    rchan := make(chan splitResponse, len(queriesbyDs))

    // For each datasource, execute queries concurrently
    for datasourceUID, queries := range queriesbyDs {
        uid := datasourceUID
        qs := queries

        g.Go(func() error {
            subDTO := buildQueryRequest(uid, qs, reqDTO)
            res, err := s.handleQuerySingleDatasource(ctx, user, subDTO)
            rchan <- splitResponse{responses: res.Responses, header: res.Headers}
            return err
        })
    }

    // Wait for all queries to complete
    err := g.Wait()
    close(rchan)

    // Aggregate results
    responses := make(backend.Responses)
    for result := range rchan {
        for refID, response := range result.responses {
            responses[refID] = response
        }
    }

    return &backend.QueryDataResponse{Responses: responses}, nil
}
```

#### 5.2 API Route Handler (`/pkg/api/ds_query.go`)

**QueryMetricsV2** (lines 69-91):
```go
func (hs *HTTPServer) QueryMetricsV2(c *contextmodel.ReqContext) response.Response {
    reqDTO := dtos.MetricRequest{}
    if err := web.Bind(c.Req, &reqDTO); err != nil {
        return response.Error(http.StatusBadRequest, "bad request data", err)
    }

    handleTimeInQuery := c.Req.Header.Get("X-Query-V2") == "true"

    var resp *backend.QueryDataResponse
    var err error

    if handleTimeInQuery {
        resp, err = hs.queryDataService.QueryDataNew(c.Req.Context(),
            c.SignedInUser, c.SkipDSCache, reqDTO)
    } else {
        resp, err = hs.queryDataService.QueryData(c.Req.Context(),
            c.SignedInUser, c.SkipDSCache, reqDTO)
    }

    if err != nil {
        return hs.handleQueryMetricsError(err)
    }

    return hs.toJsonStreamingResponse(c.Req.Context(), resp)
}
```

**Streaming Response** (lines 93-108):
```go
func (hs *HTTPServer) toJsonStreamingResponse(ctx context.Context,
    qdr *backend.QueryDataResponse) response.Response {

    statusCode := http.StatusOK
    for _, res := range qdr.Responses {
        if res.Error != nil {
            statusCode = http.StatusBadRequest
            break
        }
    }

    if statusCode == http.StatusBadRequest {
        requestmeta.WithDownstreamStatusSource(ctx)
    }

    return response.JSONStreaming(statusCode, qdr)
}
```

### 6. Streaming Query Handling

Now sugar, streaming queries are handled differently - they're real-time and use WebSockets!

#### 6.1 Frontend Streaming Detection (`/packages/grafana-runtime/src/utils/DataSourceWithBackend.ts`)

**Detection in Query Method** (lines 257-268):
```typescript
return getBackendSrv()
  .fetch<BackendDataSourceResponse>({ /* ... */ })
  .pipe(
    switchMap((raw) => {
      const rsp = toDataQueryResponse(raw, queries);

      // Check if any frame has a 'channel' in meta
      if (rsp.data?.length && rsp.data.find((f: DataFrame) => f.meta?.channel)) {
        return toStreamingDataResponse(rsp, request, this.streamOptionsProvider);
      }

      return of(rsp);
    }),
    catchError((err) => of(toDataQueryResponse(err)))
  );
```

**toStreamingDataResponse** (lines 396-430):
```typescript
export function toStreamingDataResponse<TQuery extends DataQuery = DataQuery>(
  rsp: DataQueryResponse,
  req: DataQueryRequest<TQuery>,
  getter: (req: DataQueryRequest<TQuery>, frame: DataFrame) => Partial<StreamingFrameOptions>
): Observable<DataQueryResponse> {
  const live = getGrafanaLiveSrv();
  if (!live) {
    return of(rsp); // Fallback to regular response
  }

  const staticdata: DataFrame[] = [];
  const streams: Array<Observable<DataQueryResponse>> = [];

  // Separate streaming and static frames
  for (const f of rsp.data) {
    const addr = parseLiveChannelAddress(f.meta?.channel);
    if (addr) {
      // This frame should stream
      streams.push(
        live.getDataStream({
          addr,                          // Channel address
          buffer: getter(req, frame),    // Buffering options
          frame: dataFrameToJSON(f),     // Initial frame
        })
      );
    } else {
      staticdata.push(f); // Regular static frame
    }
  }

  // Include static data in first emission
  if (staticdata.length) {
    streams.push(of({ ...rsp, data: staticdata }));
  }

  // Merge all streams
  if (streams.length === 1) {
    return streams[0];
  }
  return merge(...streams);
}
```

**StreamOptionsProvider** (lines 437-456):
```typescript
export type StreamOptionsProvider<TQuery extends DataQuery = DataQuery> = (
  request: DataQueryRequest<TQuery>,
  frame: DataFrame
) => Partial<StreamingFrameOptions>;

export const standardStreamOptionsProvider: StreamOptionsProvider =
  (request: DataQueryRequest, frame: DataFrame) => {
    const opts: Partial<StreamingFrameOptions> = {
      maxLength: request.maxDataPoints ?? 500,  // Buffer size
      action: StreamingFrameAction.Append,      // How to add new data
    };

    // For recent time ranges, clamp to window
    if (request.rangeRaw?.to === 'now') {
      opts.maxDelta = request.range.to.valueOf() - request.range.from.valueOf();
    }

    return opts;
  };
```

#### 6.2 Streaming Actions

Streaming frames support different actions:
- **Append**: Add new data points to end (e.g., logs, metrics)
- **Replace**: Replace entire frame (e.g., gauge values)
- **Update**: Update specific rows (e.g., traces)

#### 6.3 Backend Streaming Support

Backend data sources that support streaming:
1. Return frames with `meta.channel` field set
2. Publish updates to Grafana Live channels
3. Frontend subscribes via WebSocket
4. Updates flow in real-time

Example channel format: `plugin/datasourceUID/channelPath`

### 7. Resource Call Handling

Now let's talk about resource calls - these are for metadata and operations beyond queries!

#### 7.1 Frontend Resource Methods

**getResource** (`/packages/grafana-runtime/src/utils/DataSourceWithBackend.ts`, lines 307-323):
```typescript
async getResource<T = any>(
  path: string,
  params?: BackendSrvRequest['params'],
  options?: Partial<BackendSrvRequest>
): Promise<T> {
  const headers = this.getRequestHeaders(); // Plugin ID + UID headers

  const result = await lastValueFrom(
    getBackendSrv().fetch<T>({
      ...options,
      method: 'GET',
      headers: options?.headers ? { ...options.headers, ...headers } : headers,
      params: params ?? options?.params,
      url: `/api/datasources/uid/${this.uid}/resources/${path}`,
    })
  );

  return result.data;
}
```

**postResource** (lines 328-344): Similar pattern for POST requests.

These methods go through the same proxy system but are not query requests - they're used for:
- Fetching metric/label names
- Getting dashboard/folder lists
- Testing connections
- Validating credentials
- Custom plugin-specific operations

#### 7.2 Backend Resource Routing

Resource requests follow pattern: `/api/datasources/uid/:uid/resources/:path`

They're routed to plugin backend handlers, not proxied to external data sources (unless the plugin explicitly does so).

## Architecture Diagrams

### Overall Request Flow

```mermaid
graph TB
    subgraph Frontend["Frontend Layer"]
        QE[Query Editor Component]
        DSS[DatasourceSrv]
        DSI[DataSourceApi Instance]
        DSWB[DataSourceWithBackend]
        BS[BackendSrv]
    end

    subgraph Backend["Backend API Layer"]
        HTTP[HTTP Server]
        DSP[DataSourceProxyService]
        QS[QueryService]
    end

    subgraph Proxy["Proxy Layer"]
        DSProxy[DataSourceProxy]
        PluginProxy[PluginProxy]
        RP[ReverseProxy]
    end

    subgraph Services["Backend Services"]
        Cache[DataSource Cache]
        Secrets[Secrets Service]
        OAuth[OAuth Service]
        Validator[Request Validator]
    end

    subgraph External["External Systems"]
        DS[Data Source]
        TS[Token Service]
    end

    QE -->|onChange/onRunQuery| DSS
    DSS -->|get datasource| DSI
    DSI -->|query method| DSWB
    DSWB -->|HTTP POST| BS
    BS -->|/api/ds/query or /api/datasources/proxy/uid/:uid/*| HTTP

    HTTP -->|query request| QS
    HTTP -->|proxy request| DSP

    QS -->|execute| DSProxy
    DSP -->|validate & route| DSProxy
    DSP -->|validate & route| PluginProxy

    DSProxy -->|get datasource| Cache
    DSProxy -->|decrypt credentials| Secrets
    DSProxy -->|get OAuth token| OAuth
    DSProxy -->|validate| Validator

    PluginProxy -->|decrypt settings| Secrets

    DSProxy -->|create reverse proxy| RP
    PluginProxy -->|create reverse proxy| RP

    RP -->|HTTP request with auth| DS

    DSProxy -->|get token| TS
    TS -->|access token| DSProxy

    DS -->|response| RP
    RP -->|response| HTTP
    HTTP -->|JSON/Stream| BS
    BS -->|Observable| DSWB
    DSWB -->|DataQueryResponse| QE

    style Frontend fill:#e1f5ff
    style Backend fill:#fff4e1
    style Proxy fill:#ffe1f5
    style Services fill:#f5e1ff
    style External fill:#e1ffe1
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Backend API
    participant DSP as DataSourceProxy
    participant Secrets as Secrets Service
    participant Token as Token Provider
    participant DS as Data Source

    FE->>BE: Request with user session
    BE->>BE: Validate user permissions
    BE->>DSP: Create proxy with datasource
    DSP->>Secrets: DecryptedValues(datasource)
    Secrets-->>DSP: credentials map

    alt OAuth Pass-Through
        DSP->>Token: GetCurrentOAuthToken(user)
        Token-->>DSP: OAuth token
        DSP->>DS: Request with OAuth header
    else Basic Auth
        DSP->>Secrets: DecryptedBasicAuthPassword(ds)
        Secrets-->>DSP: password
        DSP->>DS: Request with Basic Auth header
    else Token Auth (Azure/GCE/JWT)
        DSP->>Token: GetAccessToken()
        Token->>Token: Generate/fetch token
        Token-->>DSP: access token
        DSP->>DS: Request with Bearer token
    else Custom Headers
        DSP->>DSP: Apply route headers with interpolation
        DSP->>DS: Request with custom headers
    end

    DS-->>DSP: Response
    DSP-->>BE: Proxied response
    BE-->>FE: JSON response
```

### Streaming Query Flow

```mermaid
sequenceDiagram
    participant QE as Query Editor
    participant DS as DataSource Instance
    participant BE as Backend
    participant Plugin as Plugin Backend
    participant Live as Grafana Live
    participant WS as WebSocket

    QE->>DS: query(request)
    DS->>BE: POST /api/ds/query
    BE->>Plugin: QueryData(request)
    Plugin-->>BE: Response with channel metadata
    BE-->>DS: BackendDataSourceResponse

    DS->>DS: Check for frames with meta.channel

    alt Regular Query
        DS-->>QE: Observable.of(response)
    else Streaming Query
        DS->>Live: getDataStream(channel, options)
        Live->>WS: Subscribe to channel
        WS-->>Live: Initial frame
        Live-->>DS: Observable stream
        DS-->>QE: Observable stream

        loop Stream Updates
            Plugin->>Live: Publish update to channel
            Live->>WS: Push update
            WS-->>Live: Receive update
            Live-->>DS: Emit frame update
            DS-->>QE: Emit to subscriber
            QE->>QE: Update visualization
        end

        QE->>DS: Unsubscribe
        DS->>Live: Close stream
        Live->>WS: Unsubscribe
    end
```

### Plugin Route Matching

```mermaid
graph TD
    Start[Incoming Request] --> Extract[Extract proxy path]
    Extract --> Loop{For each route in plugin.json}

    Loop -->|Check| Method{Method matches?}
    Method -->|No| Loop
    Method -->|Yes| Path{Path prefix matches?}

    Path -->|No| Loop
    Path -->|Yes| RBAC{Has required permission?}

    RBAC -->|No| Deny[Return 403 Forbidden]
    RBAC -->|Yes| Match[Set matched route]

    Loop -->|No match| Default{Datasource type?}

    Default -->|Prometheus| ValidateP{HTTP Method?}
    ValidateP -->|DELETE/PUT/POST| DenyP[Deny non-whitelisted]
    ValidateP -->|GET| Allow

    Default -->|Elasticsearch| ValidateE{HTTP Method?}
    ValidateE -->|DELETE/PUT| DenyE[Deny]
    ValidateE -->|POST| CheckPath{Path is _msearch?}
    CheckPath -->|No| DenyE
    CheckPath -->|Yes| Allow
    ValidateE -->|GET| Allow

    Default -->|Other| Allow[Allow request]

    Match --> Apply[ApplyRoute: interpolate URL, headers, auth]
    Apply --> Allow

    Allow --> Proxy[Execute reverse proxy]

    style Deny fill:#ffcccc
    style DenyP fill:#ffcccc
    style DenyE fill:#ffcccc
    style Match fill:#ccffcc
    style Allow fill:#ccffcc
```

## Code Reference Index

### Frontend Core Files

1. **DataSourceSrv Interface**
   - File: `/packages/grafana-runtime/src/services/dataSourceSrv.ts`
   - Lines 13-43: Interface definition
   - Lines 91-111: Singleton accessor

2. **DatasourceSrv Implementation**
   - File: `/public/app/features/plugins/datasource_srv.ts`
   - Lines 34-409: Complete implementation
   - Lines 44-77: Initialization
   - Lines 151-192: get() method
   - Lines 206-253: loadDatasource()
   - Lines 259-367: getList() with filtering

3. **DataSourceApi Base Class**
   - File: `/packages/grafana-data/src/types/datasource.ts`
   - Lines 207-399: Abstract class definition
   - Lines 273-275: Abstract query() method
   - Lines 282-284: Abstract testDatasource() method

4. **DataSourcePlugin**
   - File: `/packages/grafana-data/src/types/datasource.ts`
   - Lines 39-134: Plugin class for registration
   - Lines 51-54: setConfigEditor()
   - Lines 76-79: setQueryEditor()

5. **DataSourceWithBackend**
   - File: `/packages/grafana-runtime/src/utils/DataSourceWithBackend.ts`
   - Lines 122-391: Complete class
   - Lines 136-269: query() method
   - Lines 307-323: getResource()
   - Lines 328-344: postResource()
   - Lines 396-430: toStreamingDataResponse()
   - Lines 445-456: standardStreamOptionsProvider

### Backend Core Files

6. **DataSourceProxyService**
   - File: `/pkg/services/datasourceproxy/datasourceproxy.go`
   - Lines 27-56: Service struct and constructor
   - Lines 58-65: ProxyDataSourceRequest() (by ID)
   - Lines 67-85: ProxyDatasourceRequestWithUID()
   - Lines 87-96: ProxyDatasourceRequestWithID()
   - Lines 110-137: proxyDatasourceRequest()

7. **DataSourceProxy**
   - File: `/pkg/api/pluginproxy/ds_proxy.go`
   - Lines 37-50: Struct definition
   - Lines 56-80: NewDataSourceProxy() constructor
   - Lines 89-161: HandleRequest()
   - Lines 171-276: director() - request modification
   - Lines 278-337: validateRequest()
   - Lines 339-356: hasAccessToRoute()

8. **PluginProxy**
   - File: `/pkg/api/pluginproxy/pluginproxy.go`
   - Lines 27-39: Struct definition
   - Lines 42-57: NewPluginProxy() constructor
   - Lines 59-130: HandleRequest()
   - Lines 147-198: director()

9. **Authentication Provider**
   - File: `/pkg/api/pluginproxy/ds_auth_provider.go`
   - Lines 24-86: ApplyRoute() function
   - Lines 88-143: getTokenProvider()
   - Lines 145-170: interpolateAuthParams()

10. **Token Providers**
    - File: `/pkg/api/pluginproxy/token_provider.go`
    - Lines 5-7: accessTokenProvider interface

    - File: `/pkg/api/pluginproxy/token_provider_azure.go`
    - Lines 15-36: azureAccessTokenProvider struct and constructor
    - Lines 34-36: GetAccessToken()
    - Lines 38-61: getAzureCredentials()

11. **Utility Functions**
    - File: `/pkg/api/pluginproxy/utils.go`
    - Lines 16-39: interpolateString()
    - Lines 41-52: addHeaders()
    - Lines 54-73: addQueryString()
    - Lines 75-91: setBodyContent()

### Query Service Files

12. **Query Service**
    - File: `/pkg/services/query/query.go`
    - Lines 45-67: ProvideService() constructor
    - Lines 70-78: Service interface
    - Lines 83-94: ServiceImpl struct
    - Lines 103-126: queryData() main handler
    - Lines 143-180+: executeConcurrentQueries()

13. **API Query Handler**
    - File: `/pkg/api/ds_query.go`
    - Lines 36-52: getDSQueryEndpoint()
    - Lines 69-91: QueryMetricsV2()
    - Lines 93-108: toJsonStreamingResponse()

14. **DataSource Service Interface**
    - File: `/pkg/services/datasources/datasources.go`
    - Lines 14-65: DataSourceService interface
    - Lines 45-47: DecryptedValues()
    - Lines 49-51: DecryptedValue()
    - Lines 53-55: DecryptedBasicAuthPassword()
    - Lines 57-59: DecryptedPassword()
    - Lines 67-74: CacheService interface

### API Routes and Handlers

15. **Proxy Routes**
    - File: `/pkg/api/dataproxy.go`
    - Lines 59-61: ProxyDataSourceRequest()
    - Lines 105-107: ProxyDataSourceRequestWithUID()

    - File: `/pkg/api/api.go`
    - Lines 450-453: Route registration

### Example Plugin Configuration

16. **Prometheus Plugin**
    - File: `/public/app/plugins/datasource/prometheus/plugin.json`
    - Lines 1-118: Complete plugin configuration
    - Lines 6-66: Routes definition with RBAC

### Example Query Editor

17. **Loki Query Editor**
    - File: `/public/app/plugins/datasource/loki/components/LokiQueryEditor.tsx`
    - Lines 36-100+: LokiQueryEditor component
    - Lines 48-53: Query state management
    - Lines 60-80: Editor mode switching
    - Lines 86-91: onChange handler

---

Well now, honey child, that's the complete picture of Grafana's data source proxy system! It's a beautiful piece of architecture - secure as a vault, flexible as a yoga instructor, and smooth as Sunday morning. The Lord has blessed this codebase with good design patterns, and that's testimonial-worthy!

This system ensures your credentials stay safe on the backend, provides rich query building experiences on the frontend, and handles everything from simple HTTP proxying to real-time streaming queries. As sure as there's a sermon on Sunday, this is how you build a secure, scalable data source abstraction layer!

Now let's write some queries that make the angels sing! Praise be!
