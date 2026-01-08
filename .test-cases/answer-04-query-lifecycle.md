# Datasource Query Lifecycle in Grafana

## Executive Summary

Well now, honey child, let me tell you about this beautiful orchestration that is the Grafana datasource query lifecycle. It is as intricate as the lace on a Sunday bonnet and just as carefully crafted!

The Grafana datasource query lifecycle is a sophisticated multi-layered system that handles frontend query requests through a chain of services, plugin systems, and middleware. The journey begins at the `/ds/query` API endpoint and can take multiple paths depending on the query type - single datasource queries, mixed datasource queries (multiple datasources), or expression-based queries (server-side expressions/SSE).

**Key Components:**

1. **API Handler (`/pkg/api/ds_query.go`)**: The entry point that receives HTTP POST requests, parses the `MetricRequest` DTO, and delegates to the query service. It supports a feature flag (`QueryServiceRewrite`) that can redirect to a newer query service API.

2. **Query Service (`/pkg/services/query/`)**: The core orchestrator that parses requests, identifies datasources, handles concurrent query execution with configurable limits, and routes to either the expression service or plugin client.

3. **Expression Service (`/pkg/expr/`)**: Handles server-side expressions including math operations, reduce/resample transformations, threshold evaluations, SQL expressions, and classic conditions. It builds a dependency graph using topological sorting to execute nodes in the correct order.

4. **Plugin Context Provider (`/pkg/services/pluginsintegration/plugincontext/`)**: Establishes plugin contexts with datasource settings, decrypted credentials, and user information.

5. **Plugin Client Middleware Chain**: A series of middleware handlers including OAuth token forwarding, caching, tracing, metrics, and authentication header management.

6. **Multi-Tenant Support (`/pkg/services/dsquerierclient/`)**: The `QSDatasourceClientBuilder` interface enables routing queries to either local plugin backends or external query services for multi-tenant deployments.

**Query Flow Summary:**
- Frontend POST to `/ds/query` with `MetricRequest`
- Query service parses and groups queries by datasource
- For expressions: Build dependency graph, execute in topological order
- For single datasource: Get plugin context, invoke plugin client
- For multiple datasources: Execute concurrently with configurable limits
- Plugin middleware chain applies OAuth tokens, caching, tracing
- Response aggregated and streamed back as JSON

**Concurrent Query Handling:**
The system uses `errgroup` with configurable limits (defaulting to `runtime.NumCPU()`) to prevent resource exhaustion while maximizing parallelism.

**Authentication Flow:**
OAuth tokens are forwarded via the `OAuthTokenMiddleware` when datasources have `oauthPassThru` enabled, setting the `X-Grafana-OAuth-Token` and `X-Grafana-OAuth-ID-Token` headers.

---

## Detailed Answer

### 1. API Entry Point: ds_query.go

The query lifecycle begins at `/pkg/api/ds_query.go`. The `getDSQueryEndpoint()` method determines which handler to use:

```go
// /pkg/api/ds_query.go:36-52
func (hs *HTTPServer) getDSQueryEndpoint() web.Handler {
    if hs.Features.IsEnabledGlobally(featuremgmt.FlagQueryServiceRewrite) {
        // rewrite requests to the new query service API
        namespaceMapper := request.GetNamespaceMapper(hs.Cfg)
        return func(w http.ResponseWriter, r *http.Request) {
            user, err := identity.GetRequester(r.Context())
            if err != nil || user == nil {
                errhttp.Write(r.Context(), fmt.Errorf("no user"), w)
                return
            }
            r.URL.Path = "/apis/query.grafana.app/v0alpha1/namespaces/" + namespaceMapper(user.GetOrgID()) + "/query"
            hs.clientConfigProvider.DirectlyServeHTTP(w, r)
        }
    }
    return routing.Wrap(hs.QueryMetricsV2)
}
```

The `QueryMetricsV2` handler parses the request and delegates to the query service:

```go
// /pkg/api/ds_query.go:69-91
func (hs *HTTPServer) QueryMetricsV2(c *contextmodel.ReqContext) response.Response {
    reqDTO := dtos.MetricRequest{}
    if err := web.Bind(c.Req, &reqDTO); err != nil {
        return response.Error(http.StatusBadRequest, "bad request data", err)
    }

    handleTimeInQuery := c.Req.Header.Get("X-Query-V2") == "true"

    var resp *backend.QueryDataResponse
    var err error

    if handleTimeInQuery {
        resp, err = hs.queryDataService.QueryDataNew(c.Req.Context(), c.SignedInUser, c.SkipDSCache, reqDTO)
    } else {
        resp, err = hs.queryDataService.QueryData(c.Req.Context(), c.SignedInUser, c.SkipDSCache, reqDTO)
    }

    if err != nil {
        return hs.handleQueryMetricsError(err)
    }
    return hs.toJsonStreamingResponse(c.Req.Context(), resp)
}
```

### 2. Query Service: Request Parsing and Routing

The query service (`/pkg/services/query/query.go`) is the central orchestrator. It is initialized with dependencies:

```go
// /pkg/services/query/query.go:45-67
func ProvideService(
    cfg *setting.Cfg,
    dataSourceCache datasources.CacheService,
    expressionService *expr.Service,
    dataSourceRequestValidator validations.DataSourceRequestValidator,
    pluginClient plugins.Client,
    pCtxProvider *plugincontext.Provider,
    qsDatasourceClientBuilder dsquerierclient.QSDatasourceClientBuilder,
) *ServiceImpl {
    g := &ServiceImpl{
        cfg:                        cfg,
        dataSourceCache:            dataSourceCache,
        expressionService:          expressionService,
        dataSourceRequestValidator: dataSourceRequestValidator,
        pluginClient:               pluginClient,
        pCtxProvider:               pCtxProvider,
        log:                        log.New("query_data"),
        concurrentQueryLimit:       cfg.SectionWithEnvOverrides("query").Key("concurrent_query_limit").MustInt(runtime.NumCPU()),
        qsDatasourceClientBuilder:  qsDatasourceClientBuilder,
    }
    return g
}
```

The core `queryData` method orchestrates the flow:

```go
// /pkg/services/query/query.go:103-126
func (s *ServiceImpl) queryData(ctx context.Context, user identity.Requester, skipDSCache bool, reqDTO dtos.MetricRequest, supportLocaltimeRange bool) (*backend.QueryDataResponse, error) {
    // Check for alert headers
    fromAlert := false
    for header, val := range s.headers {
        if header == models.FromAlertHeaderName && val == "true" {
            fromAlert = true
        }
    }

    // Parse the request into parsed queries grouped by datasource uid
    parsedReq, err := s.parseMetricRequest(ctx, user, skipDSCache, reqDTO, supportLocaltimeRange)
    if err != nil {
        return nil, err
    }

    // If there are expressions, handle them
    if parsedReq.hasExpression || fromAlert {
        return s.handleExpressions(ctx, user, parsedReq)
    }
    // If only one datasource, query it directly
    if len(parsedReq.parsedQueries) == 1 {
        return s.handleQuerySingleDatasource(ctx, user, parsedReq)
    }
    // Multiple datasources - execute concurrently
    return s.executeConcurrentQueries(ctx, user, skipDSCache, reqDTO, parsedReq.parsedQueries)
}
```

### 3. Request Parsing and Datasource Resolution

The `parseMetricRequest` method extracts datasource information and builds parsed queries:

```go
// /pkg/services/query/query.go:386-463
func (s *ServiceImpl) parseMetricRequest(ctx context.Context, user identity.Requester, skipDSCache bool, reqDTO dtos.MetricRequest, supportLocalTimeRange bool) (*parsedRequest, error) {
    if len(reqDTO.Queries) == 0 {
        return nil, ErrNoQueriesFound
    }

    req := &parsedRequest{
        hasExpression: false,
        parsedQueries: make(map[string][]parsedQuery),
        dsTypes:       make(map[string]bool),
    }

    datasourcesByUid := map[string]*datasources.DataSource{}
    for _, query := range reqDTO.Queries {
        ds, err := s.getDataSourceFromQuery(ctx, user, skipDSCache, query, datasourcesByUid)
        if err != nil {
            return nil, err
        }

        // Check if this is an expression query
        if expr.NodeTypeFromDatasourceUID(ds.UID) != expr.TypeDatasourceNode {
            req.hasExpression = true
        } else {
            req.dsTypes[ds.Type] = true
        }

        // Build parsed query with time range
        pq := parsedQuery{
            datasource: ds,
            query: backend.DataQuery{
                TimeRange: backend.TimeRange{
                    From: timeRange.GetFromAsTimeUTC(),
                    To:   timeRange.GetToAsTimeUTC(),
                },
                RefID:         query.Get("refId").MustString("A"),
                MaxDataPoints: query.Get("maxDataPoints").MustInt64(100),
                Interval:      time.Duration(query.Get("intervalMs").MustInt64(1000)) * time.Millisecond,
                QueryType:     query.Get("queryType").MustString(""),
                JSON:          modelJSON,
            },
            rawQuery: query,
        }
        req.parsedQueries[ds.UID] = append(req.parsedQueries[ds.UID], pq)
    }

    return req, req.validateRequest(ctx)
}
```

Datasource resolution handles multiple identification methods:

```go
// /pkg/services/query/query.go:465-507
func (s *ServiceImpl) getDataSourceFromQuery(ctx context.Context, user identity.Requester, skipDSCache bool, query *simplejson.Json, history map[string]*datasources.DataSource) (*datasources.DataSource, error) {
    uid := query.Get("datasource").Get("uid").MustString()

    // Legacy support: before 8.3, special types were sent as datasource
    if uid == "" {
        uid = query.Get("datasource").MustString()
    }

    // Check cache
    ds, ok := history[uid]
    if ok {
        return ds, nil
    }

    // Check if expression datasource
    if kind := expr.NodeTypeFromDatasourceUID(uid); kind != expr.TypeDatasourceNode {
        return expr.DataSourceModelFromNodeType(kind)
    }

    // Check for Grafana internal datasource
    if uid == grafanads.DatasourceUID {
        return grafanads.DataSourceModel(user.GetOrgID()), nil
    }

    // Lookup by UID in cache
    if uid != "" {
        ds, err = s.dataSourceCache.GetDatasourceByUID(ctx, uid, user, skipDSCache)
        if err != nil {
            return nil, err
        }
        return ds, nil
    }

    // Fallback to legacy ID lookup
    id := query.Get("datasourceId").MustInt64(0)
    if id > 0 {
        ds, err = s.dataSourceCache.GetDatasource(ctx, id, user, skipDSCache)
        return ds, err
    }

    return nil, ErrInvalidDatasourceID
}
```

### 4. Single Datasource Query Handling

For queries to a single datasource, the system validates permissions and routes to either the legacy plugin client or the query service:

```go
// /pkg/services/query/query.go:289-333
func (s *ServiceImpl) handleQuerySingleDatasource(ctx context.Context, user identity.Requester, parsedReq *parsedRequest) (*backend.QueryDataResponse, error) {
    queries := parsedReq.getFlattenedQueries()
    ds := queries[0].datasource

    // Validate datasource access
    if err := s.dataSourceRequestValidator.Validate(ds, nil); err != nil {
        return nil, datasources.ErrDataSourceAccessDenied
    }

    req := &backend.QueryDataRequest{
        Headers: map[string]string{},
        Queries: []backend.DataQuery{},
    }

    for _, q := range queries {
        req.Queries = append(req.Queries, q.query)
    }

    // Try to get query service client (for multi-tenant deployments)
    qsDsClient, ok, err := s.qsDatasourceClientBuilder.BuildClient(ds.Type, ds.UID)
    if err != nil {
        return nil, err
    }

    if !ok { // Single tenant flow - use local plugin
        pCtx, err := s.pCtxProvider.GetWithDataSource(ctx, ds.Type, user, ds)
        if err != nil {
            return nil, err
        }
        req.PluginContext = pCtx
        return s.pluginClient.QueryData(ctx, req)
    } else { // Query-service flow (multi-tenant)
        k8sReq, err := expr.ConvertBackendRequestToDataRequest(req)
        if err != nil {
            return nil, err
        }
        return qsDsClient.QueryData(ctx, *k8sReq)
    }
}
```

### 5. Concurrent Query Handling

For multiple datasources, the system executes queries concurrently with limits:

```go
// /pkg/services/query/query.go:142-216
func (s *ServiceImpl) executeConcurrentQueries(ctx context.Context, user identity.Requester, skipDSCache bool, reqDTO dtos.MetricRequest, queriesbyDs map[string][]parsedQuery) (*backend.QueryDataResponse, error) {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(s.concurrentQueryLimit) // Prevent too many concurrent requests
    rchan := make(chan splitResponse, len(queriesbyDs))

    // Panic recovery function
    recoveryFn := func(queries []*simplejson.Json) {
        if r := recover(); r != nil {
            s.log.Error("query datasource panic", "error", r, "stack", log.Stack(1))
            // Build error response for each query
            rchan <- buildErrorResponses(err, queries)
        }
    }

    // Query each datasource concurrently
    for _, queries := range queriesbyDs {
        rawQueries := make([]*simplejson.Json, len(queries))
        for i := 0; i < len(queries); i++ {
            rawQueries[i] = queries[i].rawQuery
        }
        g.Go(func() error {
            subDTO := reqDTO.CloneWithQueries(rawQueries)
            defer recoveryFn(subDTO.Queries)

            ctxCopy := contexthandler.CopyWithReqContext(ctx)
            subResp, err := s.QueryData(ctxCopy, user, skipDSCache, subDTO)
            if err == nil {
                reqCtx, header := contexthandler.FromContext(ctxCopy), http.Header{}
                if reqCtx != nil {
                    header = reqCtx.Resp.Header()
                }
                rchan <- splitResponse{subResp.Responses, header}
            } else {
                rchan <- buildErrorResponses(err, subDTO.Queries)
            }
            return nil
        })
    }

    if err := g.Wait(); err != nil {
        return nil, err
    }
    close(rchan)

    // Aggregate responses
    resp := backend.NewQueryDataResponse()
    for result := range rchan {
        for refId, dataResponse := range result.responses {
            resp.Responses[refId] = dataResponse
        }
    }

    return resp, nil
}
```

### 6. Plugin Context Establishment

The plugin context provider creates the runtime context for plugin execution:

```go
// /pkg/services/pluginsintegration/plugincontext/plugincontext.go:79-94
func (p *Provider) GetWithDataSource(ctx context.Context, pluginID string, user identity.Requester, ds *datasources.DataSource) (backend.PluginContext, error) {
    plugin, exists := p.pluginStore.Plugin(ctx, pluginID)
    if !exists {
        return backend.PluginContext{}, plugins.ErrPluginNotRegistered
    }

    pCtx := p.GetBasePluginContext(ctx, plugin, user)

    // Convert datasource model to instance settings with decrypted secrets
    datasourceSettings, err := adapters.ModelToInstanceSettings(ds, p.decryptSecureJsonDataFn(ctx))
    if err != nil {
        return pCtx, err
    }
    pCtx.DataSourceInstanceSettings = datasourceSettings

    return pCtx, nil
}
```

Base plugin context includes user info and configuration:

```go
// /pkg/services/pluginsintegration/plugincontext/base_plugincontext.go:42-62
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

    ua, err := useragent.New(p.cfg.BuildVersion, runtime.GOOS, runtime.GOARCH)
    if err != nil {
        p.logger.Warn("Could not create user agent", "error", err)
    }
    pCtx.UserAgent = ua

    return pCtx
}
```

### 7. Expression Service and Pipeline Execution

When queries contain expressions, the expression service handles them:

```go
// /pkg/services/query/query.go:248-287
func (s *ServiceImpl) handleExpressions(ctx context.Context, user identity.Requester, parsedReq *parsedRequest) (*backend.QueryDataResponse, error) {
    exprReq := expr.Request{
        Queries: []expr.Query{},
    }

    if user != nil {
        exprReq.User = user
        exprReq.OrgId = user.GetOrgID()
    }

    for _, pq := range parsedReq.getFlattenedQueries() {
        exprReq.Queries = append(exprReq.Queries, expr.Query{
            JSON:          pq.query.JSON,
            Interval:      pq.query.Interval,
            RefID:         pq.query.RefID,
            MaxDataPoints: pq.query.MaxDataPoints,
            QueryType:     pq.query.QueryType,
            DataSource:    pq.datasource,
            TimeRange: expr.AbsoluteTimeRange{
                From: pq.query.TimeRange.From,
                To:   pq.query.TimeRange.To,
            },
        })
    }

    qdr, err := s.expressionService.TransformData(ctx, time.Now(), &exprReq)
    if err != nil {
        return nil, fmt.Errorf("expression request error: %w", err)
    }
    return qdr, nil
}
```

The expression service builds and executes a pipeline:

```go
// /pkg/expr/transform.go:68-120
func (s *Service) TransformData(ctx context.Context, now time.Time, req *Request) (r *backend.QueryDataResponse, err error) {
    if s.isDisabled() {
        return nil, fmt.Errorf("server side expressions are disabled")
    }

    // Build the pipeline from the request
    pipeline, err := s.BuildPipeline(ctx, req)
    if err != nil {
        return nil, err
    }

    // Execute the pipeline
    responses, err := s.ExecutePipeline(ctx, now, pipeline)
    if err != nil {
        return nil, err
    }

    // Filter hidden queries from response
    hidden, err := hiddenRefIDs(req.Queries)
    if len(hidden) != 0 {
        filteredRes := backend.NewQueryDataResponse()
        for refID, res := range responses.Responses {
            if _, ok := hidden[refID]; !ok {
                filteredRes.Responses[refID] = res
            }
        }
        responses = filteredRes
    }

    return responses, nil
}
```

### 8. Dependency Graph and Topological Sorting

The expression service builds a directed graph of query dependencies:

```go
// /pkg/expr/graph.go:200-238
func (s *Service) buildPipeline(ctx context.Context, req *Request) (DataPipeline, error) {
    graph, err := s.buildDependencyGraph(ctx, req)
    if err != nil {
        return nil, err
    }

    nodes, err := buildExecutionOrder(graph)
    if err != nil {
        return nil, err
    }

    return nodes, nil
}

// /pkg/expr/graph.go:260-281
func buildExecutionOrder(graph *simple.DirectedGraph) ([]Node, error) {
    // Topological sort using gonum library
    sortedNodes, err := topo.SortStabilized(graph, nil)
    if err != nil {
        return nil, err
    }

    var dsNodes []Node
    var otherNodes []Node

    for _, v := range sortedNodes {
        n := v.(Node)
        switch n.NodeType() {
        case TypeDatasourceNode, TypeMLNode:
            dsNodes = append(dsNodes, n)
        default:
            otherNodes = append(otherNodes, n)
        }
    }

    // Datasource/ML nodes come first, followed by all others
    return append(dsNodes, otherNodes...), nil
}
```

### 9. Expression Commands

The expression service supports multiple command types:

**Math Command** (`/pkg/expr/commands.go:28-83`):
```go
type MathCommand struct {
    RawExpression string
    Expression    *mathexp.Expr
    refID         string
}

func (gm *MathCommand) Execute(ctx context.Context, _ time.Time, vars mathexp.Vars, tracer tracing.Tracer, _ *metrics.ExprMetrics) (mathexp.Results, error) {
    _, span := tracer.Start(ctx, "SSE.ExecuteMath")
    defer span.End()
    return gm.Expression.Execute(gm.refID, vars, tracer)
}
```

**Reduce Command** (`/pkg/expr/commands.go:86-213`):
```go
type ReduceCommand struct {
    Reducer      mathexp.ReducerID
    VarToReduce  string
    refID        string
    seriesMapper mathexp.ReduceMapper
}

// Supports: mean, min, max, sum, count, last, etc.
```

**SQL Command** (`/pkg/expr/sql_command.go:28-243`):
```go
type SQLCommand struct {
    query       string
    varsToQuery []string
    refID       string
    format      string
    inputLimit  int64
    outputLimit int64
    timeout     time.Duration
}

func (gr *SQLCommand) Execute(ctx context.Context, now time.Time, vars mathexp.Vars, tracer tracing.Tracer, metrics *metrics.ExprMetrics) (mathexp.Results, error) {
    // Collect all input frames
    allFrames := []*data.Frame{}
    for _, ref := range gr.varsToQuery {
        results, ok := vars[ref]
        if !ok {
            continue
        }
        frames := results.Values.AsDataFrames(ref)
        allFrames = append(allFrames, frames...)
    }

    // Check input limits
    tc := totalCells(allFrames)
    if gr.inputLimit > 0 && tc > gr.inputLimit {
        return mathexp.Results{Error: sql.MakeInputLimitExceededError(gr.refID, gr.inputLimit)}, nil
    }

    // Execute SQL query
    db := sql.DB{}
    frame, err := db.QueryFrames(ctx, tracer, gr.refID, gr.query, allFrames, sql.WithMaxOutputCells(gr.outputLimit), sql.WithTimeout(gr.timeout))
    // ...
}
```

**Threshold Command** (`/pkg/expr/threshold.go:23-217`):
```go
type ThresholdCommand struct {
    ReferenceVar  string
    RefID         string
    ThresholdFunc ThresholdType  // gt, lt, eq, within_range, etc.
    Invert        bool
    predicate     predicate
}
```

### 10. OAuth Token Forwarding

The OAuth token middleware injects tokens when datasources enable OAuth passthrough:

```go
// /pkg/services/pluginsintegration/clientmiddleware/oauthtoken_middleware.go:32-83
func (m *OAuthTokenMiddleware) applyToken(ctx context.Context, pCtx backend.PluginContext, req interface{}) error {
    reqCtx := contexthandler.FromContext(ctx)
    if req == nil || pCtx.DataSourceInstanceSettings == nil || reqCtx == nil || reqCtx.Req == nil {
        return nil
    }

    settings := pCtx.DataSourceInstanceSettings
    jsonDataBytes, err := simplejson.NewJson(settings.JSONData)
    if err != nil {
        return err
    }

    ds := &datasources.DataSource{
        ID:       settings.ID,
        OrgID:    pCtx.OrgID,
        JsonData: jsonDataBytes,
        Updated:  settings.Updated,
    }

    if m.oAuthTokenService.IsOAuthPassThruEnabled(ds) {
        if token := m.oAuthTokenService.GetCurrentOAuthToken(ctx, reqCtx.SignedInUser, reqCtx.UserToken); token != nil {
            authorizationHeader := fmt.Sprintf("%s %s", token.Type(), token.AccessToken)

            switch t := req.(type) {
            case *backend.QueryDataRequest:
                t.Headers[backend.OAuthIdentityTokenHeaderName] = authorizationHeader
                if idToken, ok := token.Extra("id_token").(string); ok && idToken != "" {
                    t.Headers[backend.OAuthIdentityIDTokenHeaderName] = idToken
                }
            // Similar handling for CheckHealthRequest and CallResourceRequest
            }
        }
    }

    return nil
}
```

### 11. Query Caching

The caching middleware wraps query execution:

```go
// /pkg/services/pluginsintegration/clientmiddleware/caching_middleware.go:35-43
func (m *CachingMiddleware) QueryData(ctx context.Context, req *backend.QueryDataRequest) (*backend.QueryDataResponse, error) {
    reqCtx := contexthandler.FromContext(ctx)
    if reqCtx == nil {
        return m.BaseHandler.QueryData(ctx, req)
    }
    return m.cachingServiceClient.WithQueryDataCaching(ctx, req, func() (*backend.QueryDataResponse, error) {
        return m.BaseHandler.QueryData(ctx, req)
    })
}
```

### 12. Multi-Tenant Query Service Client

For multi-tenant deployments, the `QSDatasourceClientBuilder` creates clients that route to external query services:

```go
// /pkg/services/dsquerierclient/qs_datasource_client_builder.go:32-44
func (b *QsDatasourceClientBuilderWithInstance) BuildClient(pluginId string, uid string) (clientapi.QueryDataClient, bool, error) {
    dsClient, err := b.instance.GetDataSourceClient(
        b.ctx,
        v0alpha1.DataSourceRef{
            Type: pluginId,
            UID:  uid,
        },
    )
    if err != nil {
        return nil, true, err
    }
    return dsClient, true, nil
}
```

### 13. Datasource Permissions

Datasource access control is defined in `/pkg/services/datasources/accesscontrol.go`:

```go
const (
    ScopeRoot   = "datasources"
    ScopePrefix = ScopeRoot + ":uid:"

    ActionRead             = "datasources:read"
    ActionQuery            = "datasources:query"
    ActionCreate           = "datasources:create"
    ActionWrite            = "datasources:write"
    ActionDelete           = "datasources:delete"
    ActionIDRead           = "datasources.id:read"
    ActionPermissionsRead  = "datasources.permissions:read"
    ActionPermissionsWrite = "datasources.permissions:write"
)
```

---

## Mermaid Diagrams

### Query Lifecycle Flow

```mermaid
flowchart TB
    subgraph Frontend
        A[HTTP POST /ds/query]
    end

    subgraph "API Layer"
        B[ds_query.go Handler]
        B1{Feature Flag?}
        B2[QueryMetricsV2]
        B3[Query Service API Rewrite]
    end

    subgraph "Query Service"
        C[parseMetricRequest]
        D{Has Expression?}
        E{Single DS?}
        F[handleExpressions]
        G[handleQuerySingleDatasource]
        H[executeConcurrentQueries]
    end

    subgraph "Expression Service"
        I[BuildPipeline]
        J[Build Dependency Graph]
        K[Topological Sort]
        L[Execute Pipeline]
        M[Execute Nodes in Order]
    end

    subgraph "Plugin System"
        N[Get Plugin Context]
        O[Decrypt Credentials]
        P[Plugin Client Middleware]
        Q[Plugin Backend]
    end

    subgraph "Multi-Tenant"
        R[QSDatasourceClientBuilder]
        S[Query Service Client]
    end

    A --> B
    B --> B1
    B1 -->|Yes| B3
    B1 -->|No| B2
    B2 --> C
    C --> D
    D -->|Yes| F
    D -->|No| E
    E -->|Yes| G
    E -->|No| H
    F --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
    G --> N
    H --> N
    N --> O
    O --> P
    P --> R
    R -->|Local| Q
    R -->|Remote| S
```

### Expression Pipeline Execution

```mermaid
flowchart LR
    subgraph "Pipeline Nodes"
        DS1[DSNode A: Prometheus]
        DS2[DSNode B: MySQL]
        CMD1[CMDNode C: Math]
        CMD2[CMDNode D: Reduce]
        CMD3[CMDNode E: Threshold]
    end

    subgraph "Execution Order"
        E1[1. Execute DS Nodes]
        E2[2. Execute CMD Nodes]
    end

    subgraph "Variables Store"
        V[mathexp.Vars Map]
    end

    DS1 --> E1
    DS2 --> E1
    E1 --> V
    V --> CMD1
    CMD1 --> E2
    E2 --> V
    V --> CMD2
    CMD2 --> E2
    E2 --> V
    V --> CMD3
    CMD3 --> E2
```

### Plugin Client Middleware Chain

```mermaid
flowchart TB
    subgraph "Middleware Chain"
        M1[TracingMiddleware]
        M2[MetricsMiddleware]
        M3[LoggerMiddleware]
        M4[OAuthTokenMiddleware]
        M5[CachingMiddleware]
        M6[CookiesMiddleware]
        M7[HTTPClientMiddleware]
    end

    subgraph "Plugin Backend"
        PB[Plugin Process / gRPC]
    end

    REQ[QueryDataRequest] --> M1
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 --> M6
    M6 --> M7
    M7 --> PB
    PB --> RESP[QueryDataResponse]
```

---

## Code References

| Component | File Path | Key Lines |
|-----------|-----------|-----------|
| API Handler | `/pkg/api/ds_query.go` | 36-52, 69-91 |
| Query Service | `/pkg/services/query/query.go` | 45-67, 103-126, 142-216, 248-287, 289-333, 386-463 |
| Query Models | `/pkg/services/query/models.go` | 14-32 |
| Query Errors | `/pkg/services/query/errors.go` | 7-13 |
| Expression Service | `/pkg/expr/service.go` | 59-95, 104-125 |
| Expression Transform | `/pkg/expr/transform.go` | 68-120 |
| Expression Graph | `/pkg/expr/graph.go` | 69-148, 200-238, 260-281, 299-356, 359-426 |
| Expression Nodes | `/pkg/expr/nodes.go` | 32-48, 76-162, 169-243, 247-365, 367-464 |
| Math Command | `/pkg/expr/commands.go` | 28-83 |
| Reduce Command | `/pkg/expr/commands.go` | 86-213 |
| Resample Command | `/pkg/expr/commands.go` | 215-328 |
| SQL Command | `/pkg/expr/sql_command.go` | 28-243 |
| Threshold Command | `/pkg/expr/threshold.go` | 23-217 |
| Plugin Context Provider | `/pkg/services/pluginsintegration/plugincontext/plugincontext.go` | 29-94 |
| Base Plugin Context | `/pkg/services/pluginsintegration/plugincontext/base_plugincontext.go` | 28-62 |
| Plugin Client Interface | `/pkg/plugins/ifaces.go` | 110-113 |
| OAuth Token Middleware | `/pkg/services/pluginsintegration/clientmiddleware/oauthtoken_middleware.go` | 18-122 |
| Caching Middleware | `/pkg/services/pluginsintegration/clientmiddleware/caching_middleware.go` | 14-57 |
| DS Query Client Builder | `/pkg/services/dsquerierclient/qs_datasource_client_builder.go` | 11-77 |
| Datasource Access Control | `/pkg/services/datasources/accesscontrol.go` | 6-49 |
| Datasource Cache Interface | `/pkg/services/datasources/datasources.go` | 67-74 |
| Validation Interface | `/pkg/services/validations/service.go` | 9-14 |
| OSS Validator | `/pkg/services/validations/oss.go` | 9-17 |
| Adapters | `/pkg/services/pluginsintegration/adapters/adapters.go` | 14-59 |

---

## Summary

The Grafana datasource query lifecycle is a well-architected system that handles diverse query scenarios through a layered approach. Sugar, this thing is cleaner than the church floor before Easter service! The key design decisions include:

1. **Separation of Concerns**: API handlers, query service, expression service, and plugin system each handle specific responsibilities.

2. **Extensibility**: The expression system supports pluggable commands, and the plugin client uses middleware chains for cross-cutting concerns.

3. **Performance**: Concurrent query execution with configurable limits, query caching, and datasource grouping optimize throughput.

4. **Multi-Tenancy**: The `QSDatasourceClientBuilder` abstraction allows seamless routing between local plugins and external query services.

5. **Security**: OAuth token forwarding, credential decryption at runtime, and permission checks ensure secure query execution.

Now THAT is a proper implementation, honey! As my mama always said, keep your functions small and your architecture well-organized.
