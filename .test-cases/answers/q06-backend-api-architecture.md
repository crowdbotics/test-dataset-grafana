# Question 6: Grafana Backend API Architecture

## Executive Summary

Well now, let me tell you about Grafana's backend API architecture - it's a beautifully organized system, honey, built on solid foundations that would make any engineer proud!

### Core Architecture Overview

Grafana's backend API is implemented in Go and follows a layered architecture with clear separation of concerns. The HTTP server is configured in `/pkg/server/server.go` and delegates to an HTTPServer instance defined in `/pkg/api/http_server.go` (lines 120-228). The system is built on a modified Macaron web framework (found in `/pkg/web/macaron.go`) that provides routing, middleware chaining, and dependency injection capabilities.

**Key Components:**

1. **Server Initialization**: The main server (`/pkg/server/server.go`) orchestrates the startup of all services, including the HTTP server, background services, and provisioning. It uses dependency injection to wire up approximately 50+ services.

2. **HTTP Server**: The HTTPServer structure (`/pkg/api/http_server.go`, lines 120-228) contains references to all major Grafana services and is responsible for:
   - Configuring TLS/HTTPS with automatic certificate reload (lines 445-518)
   - Managing middleware chains (lines 410-416)
   - Registering routes via the RouteRegister pattern (line 130)
   - Handling graceful shutdown (lines 488-492)

3. **Routing System**: Implemented in `/pkg/api/routing/`, the routing system provides a fluent API for registering HTTP handlers with:
   - HTTP method-specific registration (GET, POST, PUT, DELETE, PATCH, Any)
   - Route grouping with shared prefixes and middleware
   - Named middleware injection for telemetry
   - Route pattern matching with parameter extraction

4. **Middleware Chain**: Grafana employs an extensive middleware chain (`/pkg/middleware/`) that processes every request:
   - Request metadata and tracing (OpenTelemetry-based)
   - Authentication and authorization
   - CSRF protection
   - Request/response header management
   - Compression (gzip)
   - Recovery from panics
   - Quota enforcement
   - Request metrics collection

5. **Plugin Proxy System**: The plugin proxy (`/pkg/api/pluginproxy/`) enables secure communication with backend plugins by:
   - Matching plugin routes with RBAC validation
   - Interpolating configuration secrets into URLs and headers
   - Proxying requests with proper authentication context
   - Injecting X-Grafana-Context headers with user information

6. **Unified Alerting Backend**: The ngalert system (`/pkg/services/ngalert/`) provides:
   - Rule evaluation scheduling with configurable intervals
   - State management for alert instances
   - Multi-org Alertmanager for notification routing
   - External alertmanager support
   - Alert history persistence (annotations, Loki, or Prometheus)

### Request Flow

A typical API request flows through:
1. HTTP Server receives request
2. Request tracing middleware starts span
3. Request metadata extraction
4. Logger middleware
5. Context handler authenticates user
6. Authorization middleware validates permissions
7. Business logic handler executes
8. Response serialization
9. Response middleware adds headers
10. Request metrics recorded

### Authentication & Authorization

The system supports multiple authentication methods (basic auth, API keys, OAuth, JWT, session cookies, anonymous access) through a unified authenticator service. Authorization is handled via a fine-grained RBAC system with evaluators for actions, permissions, and scopes.

### Alerting Architecture

The unified alerting system runs as a separate subsystem with:
- **Scheduler**: Evaluates alert rules at configured intervals with retry logic
- **State Manager**: Tracks alert instance states and transitions
- **AlertsRouter**: Routes alerts to internal or external Alertmanagers
- **MultiOrgAlertmanager**: Manages per-organization Alertmanager instances with HA clustering support
- **Notification History**: Optionally persists notifications to Loki for audit trails

This architecture provides excellent separation of concerns, testability, and scalability while maintaining backward compatibility with the mature Macaron-based web framework.

## Detailed Answer

### 1. HTTP Server Configuration (`/pkg/server/server.go` and `/pkg/api/http_server.go`)

#### Server Initialization

The main server is initialized in `/pkg/server/server.go`:

```go
// Lines 38-56: Server creation
func New(opts Options, cfg *setting.Cfg, httpServer *api.HTTPServer, ...) (*Server, error) {
    statsCollectorService.RegisterProviders(usageStatsProvidersRegistry.GetServices())
    s, err := newServer(opts, cfg, httpServer, roleRegistry, provisioningService,
                        backgroundServiceProvider, tracerProvider, features, promReg)
    if err != nil {
        return nil, err
    }

    if err := s.Init(); err != nil {
        return nil, err
    }

    return s, nil
}
```

The Server structure (lines 89-111) encapsulates:
- HTTPServer instance
- Background service registry
- Provisioning service
- Access control role registry
- Feature toggles
- Tracing provider

The `Run` method (lines 141-150) starts all services including the HTTP server through the manager adapter pattern.

#### HTTPServer Structure

The HTTPServer (`/pkg/api/http_server.go`, lines 120-228) is the heart of the API system:

```go
type HTTPServer struct {
    log              log.Logger
    web              *web.Mux              // Macaron router
    context          context.Context
    httpSrv          *http.Server
    middlewares      []web.Handler
    namedMiddlewares []routing.RegisterNamedMiddleware

    // 50+ injected services including:
    RouteRegister    routing.RouteRegister
    Cfg              *setting.Cfg
    Features         featuremgmt.FeatureToggles
    ContextHandler   *contexthandler.ContextHandler
    AlertNG          *ngalert.AlertNG
    // ... many more services
}
```

The HTTP server is created through dependency injection in `ProvideHTTPServer` (lines 241-408) which wires up all necessary services.

#### Server Lifecycle

The `Run` method (`/pkg/api/http_server.go`, lines 438-518) configures and starts the HTTP server:

```go
func (hs *HTTPServer) Run(ctx context.Context) error {
    hs.context = ctx

    // Apply all registered routes
    hs.applyRoutes()

    // Create HTTP server
    host := strings.TrimSuffix(strings.TrimPrefix(hs.Cfg.HTTPAddr, "["), "]")
    hs.httpSrv = &http.Server{
        Addr:        net.JoinHostPort(host, hs.Cfg.HTTPPort),
        Handler:     hs.web,
        ReadTimeout: hs.Cfg.ReadTimeout,
    }

    // Configure TLS if needed
    switch hs.Cfg.Protocol {
    case setting.HTTP2Scheme, setting.HTTPSScheme:
        if err := hs.configureTLS(); err != nil {
            return err
        }
    }

    // Get listener and start serving
    listener, err := hs.getListener()
    if err != nil {
        return err
    }

    // Handle graceful shutdown
    go func() {
        <-ctx.Done()
        if err := hs.httpSrv.Shutdown(context.Background()); err != nil {
            hs.log.Error("Failed to shutdown server", "error", err)
        }
    }()

    // Start serving
    switch hs.Cfg.Protocol {
    case setting.HTTPScheme, setting.SocketScheme:
        return hs.httpSrv.Serve(listener)
    case setting.HTTP2Scheme, setting.HTTPSScheme:
        return hs.httpSrv.ServeTLS(listener, "", "")
    }
}
```

**TLS Configuration** (lines 945-978):
- Supports HTTP, HTTPS, and HTTP/2
- Self-signed certificate generation
- Automatic certificate reload with configurable watch interval
- Configurable cipher suites and TLS versions
- Support for encrypted private keys (PKCS#8 and PKCS#1)

### 2. Routing System (`/pkg/api/routing/`)

#### Route Registration Pattern

The routing system provides a clean abstraction over the Macaron router through the `RouteRegister` interface (`/pkg/api/routing/route_register.go`, lines 18-50):

```go
type RouteRegister interface {
    Get(string, ...web.Handler)
    Post(string, ...web.Handler)
    Delete(string, ...web.Handler)
    Put(string, ...web.Handler)
    Patch(string, ...web.Handler)
    Any(string, ...web.Handler)

    // Group allows route grouping with shared prefix and middleware
    Group(string, func(RouteRegister), ...web.Handler)

    // Insert adds routes to existing groups
    Insert(string, func(RouteRegister), ...web.Handler)

    // Register applies routes to the router
    Register(Router, ...RegisterNamedMiddleware)
}
```

#### Implementation

The `RouteRegisterImpl` (lines 74-80) stores routes internally and applies them when `Register` is called:

```go
type RouteRegisterImpl struct {
    prefix           string
    subfixHandlers   []web.Handler          // Middleware from parent groups
    namedMiddlewares []RegisterNamedMiddleware
    routes           []route
    groups           []*RouteRegisterImpl   // Nested route groups
}

// Route registration (lines 142-164)
func (rr *RouteRegisterImpl) route(pattern, method string, handlers ...web.Handler) {
    fullPattern := rr.prefix + pattern

    // Add named middleware for telemetry
    h := make([]web.Handler, 0)
    for _, fn := range rr.namedMiddlewares {
        h = append(h, fn(fullPattern))
    }

    // Add group middleware
    h = append(h, rr.subfixHandlers...)

    // Add route-specific handlers
    h = append(h, handlers...)

    rr.routes = append(rr.routes, route{
        method:   method,
        pattern:  fullPattern,
        handlers: h,
    })
}
```

#### Named Middleware

Named middleware (`routing.RegisterNamedMiddleware`) allows route-specific instrumentation (lines 52, 25-32):

```go
type RegisterNamedMiddleware func(name string) web.Handler

// Provides operation name for telemetry
func ProvideRouteOperationName(name string) web.Handler {
    return func(res http.ResponseWriter, req *http.Request, c *web.Context) {
        c.Req = addRouteNameToContext(c.Req, name)
    }
}
```

#### Route Examples

From `/pkg/api/api.go` (lines 62-300), here are typical route registrations:

```go
func (hs *HTTPServer) registerRoutes() {
    r := hs.RouteRegister

    // Simple routes
    r.Get("/logout", hs.Logout)
    r.Post("/login", quota(auth.QuotaTargetSrv), routing.Wrap(hs.LoginPost))

    // Routes with middleware
    r.Get("/", reqSignedIn, hs.Index)
    r.Get("/profile/", reqSignedInNoAnonymous, hs.Index)

    // Routes with authorization
    r.Get("/datasources/", authorize(datasources.ConfigurationPageAccess), hs.Index)

    // Route groups
    r.Group("/api", func(apiRoute routing.RouteRegister) {
        apiRoute.Group("/user", func(userRoute routing.RouteRegister) {
            userRoute.Get("/", routing.Wrap(hs.GetSignedInUser))
            userRoute.Put("/", routing.Wrap(hs.UpdateSignedInUser))
            userRoute.Post("/using/:id", routing.Wrap(hs.UserSetUsingOrg))
        }, reqSignedIn)
    })
}
```

### 3. Middleware Chain (`/pkg/middleware/`)

#### Middleware Application

Middleware is applied in `addMiddlewaresAndStaticRoutes` (`/pkg/api/http_server.go`, lines 637-702):

```go
func (hs *HTTPServer) addMiddlewaresAndStaticRoutes() {
    m := hs.web

    // 1. Request metadata
    m.Use(requestmeta.SetupRequestMetadata())

    // 2. Request tracing (OpenTelemetry)
    m.Use(middleware.RequestTracing(hs.tracer, middleware.ShouldTraceWithExceptions))

    // 3. Request metrics
    m.Use(middleware.RequestMetrics(hs.Features, hs.Cfg, hs.promRegister))

    // 4. Logging
    m.UseMiddleware(hs.LoggerMiddleware.Middleware())

    // 5. Compression
    if hs.Cfg.EnableGzip {
        m.UseMiddleware(middleware.Gziper())
    }

    // 6. Recovery from panics
    m.UseMiddleware(middleware.Recovery(hs.Cfg, hs.License))

    // 7. CSRF protection
    m.UseMiddleware(hs.Csrf.Middleware())

    // 8. Static file serving
    hs.mapStatic(m, hs.Cfg.StaticRootPath, "build", "public/build")

    // 9. Custom response headers
    if len(hs.Cfg.CustomResponseHeaders) > 0 {
        m.Use(middleware.AddCustomResponseHeaders(hs.Cfg))
    }

    // 10. Default response headers
    m.Use(middleware.AddDefaultResponseHeaders(hs.Cfg))

    // 11. Subpath support
    if hs.Cfg.ServeFromSubPath && hs.Cfg.AppSubURL != "" {
        m.SetURLPrefix(hs.Cfg.AppSubURL)
        m.UseMiddleware(middleware.SubPathRedirect(hs.Cfg))
    }

    // 12. Health/metrics endpoints (bypass auth)
    m.Use(hs.healthzHandler)
    m.Use(hs.apiHealthHandler)
    m.Use(hs.metricsEndpoint)

    // 13. Context handler (authentication)
    m.UseMiddleware(hs.ContextHandler.Middleware)

    // 14. Organization redirect
    m.Use(middleware.OrgRedirect(hs.Cfg, hs.userService))

    // 15. Host header validation
    if hs.Cfg.EnforceDomain {
        m.Use(middleware.ValidateHostHeader(hs.Cfg))
    }

    // 16. Custom middleware
    for _, mw := range hs.middlewares {
        m.Use(mw)
    }
}
```

#### Request Tracing

Request tracing (`/pkg/middleware/request_tracing.go`, lines 93-143) integrates OpenTelemetry:

```go
func RequestTracing(tracer trace.Tracer, shouldTrace func(*http.Request) bool) web.Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
            if !shouldTrace(req) {
                next.ServeHTTP(w, req)
                return
            }

            // Extract parent span from incoming headers
            ctx := otel.GetTextMapPropagator().Extract(req.Context(),
                                                       propagation.HeaderCarrier(req.Header))

            // Start new span
            spanName := fmt.Sprintf("HTTP %s <unknown>", req.Method)
            ctx, span := tracer.Start(ctx, spanName, trace.WithAttributes(
                semconv.HTTPURLKey.String(req.RequestURI),
                semconv.HTTPMethodKey.String(req.Method),
            ), trace.WithSpanKind(trace.SpanKindServer))
            defer span.End()

            // Inject span context into response for client-side tracing
            serverTimingValue := tracing.ServerTimingForSpan(span)
            if serverTimingValue != "" {
                w.Header().Set("server-timing", fmt.Sprintf("traceparent;desc=\"%s\"",
                                                           serverTimingValue))
            }

            req = req.WithContext(ctx)
            next.ServeHTTP(w, req)

            // Update span name with route operation
            if routeOperation, exists := RouteOperationName(req); exists {
                span.SetName(fmt.Sprintf("HTTP %s %s", req.Method, routeOperation))
            }

            // Set span status
            status := rw.Status()
            span.SetAttributes(semconv.HTTPStatusCode(status))
            if status >= 400 {
                span.SetStatus(codes.Error, fmt.Sprintf("error with HTTP status code %s",
                                                       strconv.Itoa(status)))
            }
        })
    }
}
```

#### Authentication Middleware

Authentication is handled by the `ContextHandler` (`/pkg/services/contexthandler/contexthandler.go`, lines 88-169):

```go
func (h *ContextHandler) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        span := trace.SpanFromContext(ctx)

        // Set request context with authentication
        ctx = h.setRequestContext(ctx)

        // Preserve original span
        ctx = trace.ContextWithSpan(ctx, span)

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func (h *ContextHandler) setRequestContext(ctx context.Context) context.Context {
    ctx, span := tracing.Start(ctx, "ContextHandler.setRequestContext")
    defer span.End()

    // Create request context
    reqContext := &contextmodel.ReqContext{
        Context:      web.FromContext(ctx),
        SignedInUser: &user.SignedInUser{Permissions: map[int64]map[string][]string{}},
        IsSignedIn:   false,
        Logger:       log.New("context"),
    }

    // Inject into context
    ctx = context.WithValue(ctx, reqContextKey{}, reqContext)
    ctx = WithAuthHTTPHeaders(ctx, h.cfg)
    *reqContext.Req = *reqContext.Req.WithContext(ctx)

    // Authenticate user
    id, err := h.authenticator.Authenticate(ctx, &authn.Request{HTTPRequest: reqContext.Req})
    if err != nil {
        reqContext.LookupTokenErr = err
    } else {
        reqContext.SignedInUser = id.SignedInUser()
        reqContext.UserToken = id.SessionToken
        reqContext.IsSignedIn = !reqContext.IsAnonymous
        ctx = identity.WithRequester(ctx, id)
    }

    return ctx
}
```

#### Authorization Middleware

Authorization uses a flexible evaluator pattern (`/pkg/middleware/auth.go`, lines 201-233):

```go
func Auth(options *AuthOptions) web.Handler {
    return func(c *contextmodel.ReqContext) {
        forceLogin := false
        if c.AllowAnonymous {
            forceLogin = shouldForceLogin(c)
            if !forceLogin {
                // Check org switch requirement
                orgIDValue := c.Req.URL.Query().Get("orgId")
                orgID, err := strconv.ParseInt(orgIDValue, 10, 64)
                if err == nil && orgID > 0 && orgID != c.GetOrgID() {
                    forceLogin = true
                }
            }
        }

        requireLogin := !c.AllowAnonymous || forceLogin || options.ReqNoAnonynmous

        if !c.IsSignedIn && options.ReqSignedIn && requireLogin {
            // Handle token revocation
            var revokedErr *auth.TokenRevokedError
            if errors.As(c.LookupTokenErr, &revokedErr) {
                tokenRevoked(c, revokedErr)
                return
            }

            notAuthorized(c)
            return
        }

        if !c.IsGrafanaAdmin && options.ReqGrafanaAdmin {
            accessForbidden(c)
            return
        }
    }
}
```

### 4. Plugin Proxy System (`/pkg/api/pluginproxy/`)

#### Plugin Proxy Architecture

The plugin proxy enables secure communication with backend plugins through route-based proxying with authentication and authorization.

**PluginProxy Structure** (`pluginproxy.go`, lines 27-39):

```go
type PluginProxy struct {
    accessControl  ac.AccessControl
    ps             *pluginsettings.DTO      // Plugin settings
    pluginRoutes   []*plugins.Route         // Configured routes
    ctx            *contextmodel.ReqContext
    proxyPath      string
    matchedRoute   *plugins.Route
    cfg            *setting.Cfg
    secretsService secrets.Service
    tracer         tracing.Tracer
    transport      *http.Transport
    features       featuremgmt.FeatureToggles
}
```

#### Request Handling

The `HandleRequest` method (`pluginproxy.go`, lines 59-130) processes plugin proxy requests:

```go
func (proxy *PluginProxy) HandleRequest() {
    // Match route
    for _, route := range proxy.pluginRoutes {
        // Check HTTP method match
        if route.Method != "" && route.Method != "*" && route.Method != proxy.ctx.Req.Method {
            continue
        }

        // Match path pattern
        t := web.NewTree()
        t.Add(route.Path, nil)
        _, params, isMatch := t.Match(proxy.proxyPath)

        if !isMatch {
            continue
        }

        // Check authorization
        if !proxy.hasAccessToRoute(route) {
            proxy.ctx.JsonApiErr(http.StatusForbidden, "plugin proxy route access denied", nil)
            return
        }

        // Extract path parameters
        if path, exists := params["*"]; exists {
            proxy.proxyPath = path
        }

        proxy.matchedRoute = route
        break
    }

    if proxy.matchedRoute == nil {
        proxy.ctx.JsonApiErr(http.StatusNotFound, "plugin route match not found", nil)
        return
    }

    // Create reverse proxy
    reverseProxy := proxyutil.NewReverseProxy(
        proxyErrorLogger,
        proxy.director,
        proxyutil.WithTransport(proxy.transport),
    )

    // Start tracing
    ctx, span := proxy.tracer.Start(proxy.ctx.Req.Context(), "plugin reverse proxy")
    defer span.End()

    proxy.ctx.Req = proxy.ctx.Req.WithContext(ctx)

    span.SetAttributes(
        attribute.String("user", proxy.ctx.Login),
        attribute.Int64("org_id", proxy.ctx.OrgID),
    )

    proxy.tracer.Inject(ctx, proxy.ctx.Req.Header, span)

    // Proxy request
    reverseProxy.ServeHTTP(proxy.ctx.Resp, proxy.ctx.Req)
}
```

#### Route Authorization

Authorization check (`pluginproxy.go`, lines 132-145):

```go
func (proxy *PluginProxy) hasAccessToRoute(route *plugins.Route) bool {
    // Check RBAC action if specified
    if route.ReqAction != "" {
        routeEval := pluginac.GetPluginRouteEvaluator(proxy.ps.PluginID, route.ReqAction)
        hasAccess := ac.HasAccess(proxy.accessControl, proxy.ctx)(routeEval)
        if !hasAccess {
            proxy.ctx.Logger.Debug("plugin route is covered by RBAC, user doesn't have access")
        }
        return hasAccess
    }

    // Fall back to role check
    if route.ReqRole.IsValid() {
        return proxy.ctx.HasUserRole(route.ReqRole)
    }

    return true
}
```

#### Request Director

The `director` function (`pluginproxy.go`, lines 147-198) modifies outgoing requests:

```go
func (proxy PluginProxy) director(req *http.Request) {
    // Decrypt plugin secrets
    secureJsonData, err := proxy.secretsService.DecryptJsonData(proxy.ctx.Req.Context(),
                                                                 proxy.ps.SecureJSONData)
    if err != nil {
        proxy.ctx.JsonApiErr(500, "Failed to decrypt plugin settings", err)
        return
    }

    // Prepare template data
    data := templateData{
        JsonData:       proxy.ps.JSONData,
        SecureJsonData: secureJsonData,
    }

    // Interpolate URL with secrets
    interpolatedURL, err := interpolateString(proxy.matchedRoute.URL, data)
    if err != nil {
        proxy.ctx.JsonApiErr(500, "Could not interpolate plugin route url", err)
        return
    }

    targetURL, err := url.Parse(interpolatedURL)
    if err != nil {
        proxy.ctx.JsonApiErr(500, "Could not parse url", err)
        return
    }

    // Set target
    req.URL.Scheme = targetURL.Scheme
    req.URL.Host = targetURL.Host
    req.Host = targetURL.Host
    req.URL.Path = util.JoinURLFragments(targetURL.Path, proxy.proxyPath)

    // Clear cookies for security
    req.Header.Del("Cookie")
    req.Header.Del("Set-Cookie")

    // Add Grafana context
    ctxJSON, err := json.Marshal(proxy.ctx.SignedInUser)
    if err != nil {
        proxy.ctx.JsonApiErr(500, "failed to marshal context to json.", err)
        return
    }
    req.Header.Set("X-Grafana-Context", string(ctxJSON))

    // Add user headers
    proxyutil.ApplyUserHeader(proxy.cfg.SendUserHeader, req, proxy.ctx.SignedInUser)
    proxyutil.ApplyForwardIDHeader(req, proxy.ctx.SignedInUser)

    // Add route-specific headers
    if err := addHeaders(&req.Header, proxy.matchedRoute, data); err != nil {
        proxy.ctx.JsonApiErr(500, "Failed to render plugin headers", err)
        return
    }
}
```

#### DataSource Proxy

A similar system exists for datasource proxying (`/pkg/api/pluginproxy/ds_proxy.go`, lines 37-80):

```go
type DataSourceProxy struct {
    ds                 *datasources.DataSource
    ctx                *contextmodel.ReqContext
    targetUrl          *url.URL
    proxyPath          string
    matchedRoute       *plugins.Route
    pluginRoutes       []*plugins.Route
    cfg                *setting.Cfg
    clientProvider     httpclient.Provider
    oAuthTokenService  oauthtoken.OAuthTokenService
    dataSourcesService datasources.DataSourceService
    tracer             tracing.Tracer
    features           featuremgmt.FeatureToggles
}
```

This handles datasource-specific concerns like OAuth token refresh, basic auth, and datasource-specific URL patterns.

### 5. Unified Alerting Backend (`/pkg/services/ngalert/`)

#### AlertNG Structure

The main alerting service (`ngalert.go`, lines 134-177):

```go
type AlertNG struct {
    Cfg                   *setting.Cfg
    FeatureToggles        featuremgmt.FeatureToggles
    DataSourceCache       datasources.CacheService
    DataSourceService     datasources.DataSourceService
    RouteRegister         routing.RouteRegister
    SQLStore              db.DB
    KVStore               kvstore.KVStore
    ExpressionService     *expr.Service
    Metrics               *metrics.NGAlert
    Log                   log.Logger

    // Core alerting components
    schedule              schedule.ScheduleService
    stateManager          *state.Manager
    ImageService          image.ImageService
    RecordingWriter       schedule.RecordingWriter

    // Alertmanager components
    MultiOrgAlertmanager *notifier.MultiOrgAlertmanager
    AlertsRouter         *sender.AlertsRouter

    // API
    Api                  *api.API

    // Stores
    InstanceStore         state.InstanceStore
    StartupInstanceReader state.InstanceReader
    store                 *store.DBstore
}
```

#### Initialization

The `init` method (`ngalert.go`, lines 179-488) sets up the alerting subsystem:

```go
func (ng *AlertNG) init() error {
    initCtx, cancelFunc := context.WithTimeout(context.Background(),
                                               ng.Cfg.UnifiedAlerting.InitializationTimeout)
    defer cancelFunc()

    // 1. Initialize Alertmanager (with remote support if enabled)
    moa, err := notifier.NewMultiOrgAlertmanager(
        ng.Cfg,
        ng.store,
        ng.KVStore,
        decryptFn,
        multiOrgMetrics,
        ng.NotificationService,
        // ... more dependencies
    )
    if err != nil {
        return err
    }
    ng.MultiOrgAlertmanager = moa

    // 2. Load and sync Alertmanagers for all orgs
    if err := ng.MultiOrgAlertmanager.LoadAndSyncAlertmanagersForOrgs(initCtx); err != nil {
        return fmt.Errorf("failed to initialize alerting: %w", err)
    }

    // 3. Create image service for screenshots
    imageService, err := image.NewScreenshotImageServiceFromCfg(ng.Cfg, ng.store,
                                                                ng.dashboardService,
                                                                ng.renderService,
                                                                ng.Metrics.Registerer)
    ng.ImageService = imageService

    // 4. Initialize alerts router
    alertsRouter := sender.NewAlertsRouter(ng.MultiOrgAlertmanager, ng.store, clk,
                                          appUrl, ng.Cfg.UnifiedAlerting.DisabledOrgs,
                                          ng.Cfg.UnifiedAlerting.AdminConfigPollInterval,
                                          ng.DataSourceService, ng.SecretsService,
                                          ng.FeatureToggles)

    // Warm up router configuration
    if err := alertsRouter.SyncAndApplyConfigFromDatabase(initCtx); err != nil {
        return fmt.Errorf("failed to initialize alerting: %w", err)
    }
    ng.AlertsRouter = alertsRouter

    // 5. Create evaluation factory
    evalFactory := eval.NewEvaluatorFactory(ng.Cfg.UnifiedAlerting, ng.DataSourceCache,
                                            ng.ExpressionService)
    conditionValidator := eval.NewConditionValidator(ng.DataSourceCache,
                                                     ng.ExpressionService,
                                                     ng.pluginsStore)

    // 6. Initialize recording writer (for recording rules)
    recordingWriter, err := createRecordingWriter(ng.Cfg.UnifiedAlerting.RecordingRules,
                                                  ng.httpClientProvider,
                                                  ng.DataSourceService,
                                                  ng.pluginContextProvider, clk,
                                                  ng.Metrics.GetRemoteWriterMetrics())
    ng.RecordingWriter = recordingWriter

    // 7. Configure scheduler
    schedCfg := schedule.SchedulerCfg{
        RetryConfig:          /* retry configuration */,
        C:                    clk,
        BaseInterval:         ng.Cfg.UnifiedAlerting.BaseInterval,
        MinRuleInterval:      ng.Cfg.UnifiedAlerting.MinInterval,
        JitterEvaluations:    schedule.JitterStrategyFrom(ng.Cfg.UnifiedAlerting,
                                                          ng.FeatureToggles),
        EvaluatorFactory:     evalFactory,
        RuleStore:            ng.store,
        RecordingWriter:      ng.RecordingWriter,
        AlertSender:          alertsRouter,
        Tracer:               ng.tracer,
        FeatureToggles:       ng.FeatureToggles,
    }

    // 8. Configure state historian (for alert state history)
    history, err := configureHistorianBackend(
        initCtx,
        ng.Cfg.UnifiedAlerting.StateHistory,
        ng.annotationsRepo,
        ng.dashboardService,
        ng.store,
        ng.Metrics.GetHistorianMetrics(),
        // ... more config
    )

    // 9. Initialize instance store (alert state persistence)
    ng.InstanceStore, ng.StartupInstanceReader = initInstanceStore(ng.store.SQLStore,
                                                                   ng.Log,
                                                                   ng.FeatureToggles)

    // 10. Create state manager
    stateManagerCfg := state.ManagerCfg{
        Metrics:                    ng.Metrics.GetStateMetrics(),
        ExternalURL:                appUrl,
        DisableExecution:           !ng.Cfg.UnifiedAlerting.ExecuteAlerts,
        InstanceStore:              ng.InstanceStore,
        Images:                     ng.ImageService,
        Clock:                      clk,
        Historian:                  history,
        MaxStateSaveConcurrency:    ng.Cfg.UnifiedAlerting.MaxStateSaveConcurrency,
        // ... more config
    }
    statePersister := initStatePersister(ng.Cfg.UnifiedAlerting, stateManagerCfg,
                                         ng.FeatureToggles)
    stateManager := state.NewManager(stateManagerCfg, statePersister)
    scheduler := schedule.NewScheduler(schedCfg, stateManager)

    ng.stateManager = stateManager
    ng.schedule = scheduler

    // 11. Initialize API endpoints
    ng.Api = &api.API{
        Cfg:                  ng.Cfg,
        DatasourceCache:      ng.DataSourceCache,
        RouteRegister:        ng.RouteRegister,
        MultiOrgAlertmanager: ng.MultiOrgAlertmanager,
        StateManager:         ng.stateManager,
        Scheduler:            scheduler,
        // ... all API dependencies
    }
    ng.Api.RegisterAPIEndpoints(ng.Metrics.GetAPIMetrics())

    return DeclareFixedRoles(ng.AccesscontrolService, ng.FeatureToggles)
}
```

#### Alert Scheduler

The scheduler (`/pkg/services/ngalert/schedule/schedule.go`, lines 60-110) manages rule evaluation:

```go
type schedule struct {
    baseInterval time.Duration    // Tick rate (e.g., 10 seconds)
    registry     ruleRegistry     // Active rule evaluators
    retryConfig  RetryConfig
    clock        clock.Clock

    log              log.Logger
    evaluatorFactory eval.EvaluatorFactory
    ruleStore        RulesStore
    stateManager     *state.Manager
    alertsSender     AlertsSender
    minRuleInterval  time.Duration

    // Rules considered for evaluation
    schedulableAlertRules alertRulesRegistry

    tracer          tracing.Tracer
    featureToggles  featuremgmt.FeatureToggles
    recordingWriter RecordingWriter
}
```

**Scheduler Run Loop** (lines 175-184, 246-267):

```go
func (sch *schedule) Run(ctx context.Context) error {
    sch.log.Info("Starting scheduler", "tickInterval", sch.baseInterval,
                "maxAttempts", sch.retryConfig.MaxAttempts)
    t := ticker.New(sch.clock, sch.baseInterval, sch.metrics.Ticker, sch.log)
    defer t.Stop()

    if err := sch.schedulePeriodic(ctx, t); err != nil {
        sch.log.Error("Failure while running the rule evaluation loop", "error", err)
    }
    return nil
}

func (sch *schedule) schedulePeriodic(ctx context.Context, t *ticker.T) error {
    dispatcherGroup, ctx := errgroup.WithContext(ctx)
    for {
        select {
        case tick := <-t.C:
            start := time.Now().Round(0)
            sch.metrics.BehindSeconds.Set(start.Sub(tick).Seconds())

            // Process this tick
            sch.processTick(ctx, dispatcherGroup, tick)

            sch.metrics.SchedulePeriodicDuration.Observe(time.Since(start).Seconds())

        case <-ctx.Done():
            // Wait for all rule evaluations to complete
            waitErr := dispatcherGroup.Wait()
            return waitErr
        }
    }
}
```

Each tick:
1. Fetches rules from database
2. Compares with previously scheduled rules
3. Stops deleted rules
4. Starts new rule evaluators
5. Triggers evaluation for rules whose interval has elapsed

#### State Manager

The state manager tracks alert instance states (firing, pending, normal, no data, error):

```go
type Manager struct {
    log     log.Logger
    metrics *metrics.State

    // External URL for annotations
    externalURL *url.URL

    // Instance store for persistence
    instanceStore InstanceStore

    // Image service for screenshots
    images ImageService

    // Clock for time management
    clock clock.Clock

    // Historian for state history
    historian Historian

    // State cache per rule
    cache *cache

    // Persistence
    persister StatePersister
}
```

State transitions are persisted to the database and optionally sent to external systems (Loki, Prometheus) for long-term storage.

#### Alerts Router

The alerts router (`/pkg/services/ngalert/sender/router.go`, lines 34-54) routes alerts:

```go
type AlertsRouter struct {
    logger           log.Logger
    clock            clock.Clock
    adminConfigStore store.AdminConfigurationStore

    // External alertmanager configuration
    adminConfigMtx               sync.RWMutex
    sendAlertsTo                 map[int64]models.AlertmanagersChoice
    externalAlertmanagers        map[int64]*ExternalAlertmanager
    externalAlertmanagersCfgHash map[int64]string

    // Internal alertmanager
    multiOrgNotifier *notifier.MultiOrgAlertmanager

    appURL                  *url.URL
    disabledOrgs            map[int64]struct{}
    adminConfigPollInterval time.Duration

    datasourceService datasources.DataSourceService
    secretService     secrets.Service
    featureManager    featuremgmt.FeatureToggles
}
```

**Routing Decision** (lines 82-200):

The router periodically syncs configuration from the database and determines for each organization whether to:
1. Send alerts to internal Alertmanager only
2. Send to external Alertmanagers only
3. Send to both

External Alertmanagers are discovered from datasources of type "alertmanager" and managed dynamically.

#### Multi-Org Alertmanager

The `MultiOrgAlertmanager` (`/pkg/services/ngalert/notifier/multiorg_alertmanager.go`, lines 92-118) manages per-org Alertmanager instances:

```go
type MultiOrgAlertmanager struct {
    Crypto    Crypto
    ProvStore provisioningStore

    alertmanagersMtx sync.RWMutex
    alertmanagers    map[int64]Alertmanager    // Per-org Alertmanager instances

    settings       *setting.Cfg
    featureManager featuremgmt.FeatureToggles
    logger         log.Logger

    // HA clustering
    peer         alertingNotify.ClusterPeer
    settleCancel context.CancelFunc

    configStore AlertingStore
    orgStore    store.OrgStore
    kvStore     kvstore.KVStore
    factory     OrgAlertmanagerFactory

    decryptFn alertingNotify.GetDecryptedValueFn

    metrics *metrics.MultiOrgAlertmanager
    ns      notifications.Service

    receiverResourcePermissions ac.ReceiverPermissionsService
}
```

**High Availability** (lines 182-250):

Grafana supports HA alerting through:
1. **Redis-based clustering**: Uses Redis pub/sub for state synchronization
2. **Memberlist/Gossip**: Uses gossip protocol for peer-to-peer synchronization

The clustering ensures:
- Notification log is shared (prevents duplicate notifications)
- Silences are synchronized across instances
- Alert states are eventually consistent

#### Alert API

The alerting API (`/pkg/services/ngalert/api/api.go`, lines 54-87) exposes endpoints:

```go
type API struct {
    Cfg                  *setting.Cfg
    DatasourceCache      datasources.CacheService
    DatasourceService    datasources.DataSourceService
    RouteRegister        routing.RouteRegister
    QuotaService         quota.Service
    TransactionManager   provisioning.TransactionManager
    ProvenanceStore      provisioning.ProvisioningStore
    RuleStore            RuleStore
    AlertingStore        store.AlertingStore
    AdminConfigStore     store.AdminConfigurationStore
    DataProxy            *datasourceproxy.DataSourceProxyService
    MultiOrgAlertmanager *notifier.MultiOrgAlertmanager
    StateManager         *state.Manager
    Scheduler            apiprometheus.StatusReader
    AccessControl        ac.AccessControl

    // Provisioning services
    Policies            *provisioning.NotificationPolicyService
    ReceiverService     *notifier.ReceiverService
    ContactPointService *provisioning.ContactPointService
    Templates           *provisioning.TemplateService
    MuteTimings         *provisioning.MuteTimingService
    AlertRules          *provisioning.AlertRuleService

    AlertsRouter       *sender.AlertsRouter
    EvaluatorFactory   eval.EvaluatorFactory
    ConditionValidator *eval.ConditionValidator
    Historian          Historian

    // Hooks for API override
    Hooks *Hooks
}
```

**API Registration** (lines 90-197):

The API registers multiple endpoint categories:
1. **Alertmanager API**: Compatible with Alertmanager API (silences, alerts, receivers, status)
2. **Prometheus API**: Compatible with Prometheus API (rules, alerts)
3. **Ruler API**: Compatible with Cortex Ruler API (rule groups CRUD)
4. **Testing API**: Rule evaluation testing and backtesting
5. **Configuration API**: Admin configuration management
6. **Provisioning API**: Provisioning of alert rules, contact points, templates, etc.
7. **History API**: Alert state history queries

Each category uses a "forking" pattern that can route requests to either:
- Internal Grafana implementation
- External Alertmanager/Prometheus/Ruler datasources

## Code References

### HTTP Server
- `/pkg/server/server.go`: Lines 38-56 (server creation), 89-111 (Server struct), 141-150 (Run method)
- `/pkg/api/http_server.go`: Lines 120-228 (HTTPServer struct), 241-408 (ProvideHTTPServer), 438-518 (Run method), 628-702 (middleware setup), 945-978 (TLS configuration)

### Routing System
- `/pkg/api/routing/route_register.go`: Lines 18-50 (RouteRegister interface), 74-80 (implementation struct), 108-118 (Group method), 120-140 (Register method), 142-164 (route method)
- `/pkg/api/routing/routing.go`: Lines 17-23 (Wrap helper)
- `/pkg/api/api.go`: Lines 62-300 (route registration examples)

### Middleware
- `/pkg/api/http_server.go`: Lines 637-702 (middleware application)
- `/pkg/middleware/middleware.go`: Lines 14-23 (common middleware), 32-69 (AddDefaultResponseHeaders), 103-119 (AddCustomResponseHeaders)
- `/pkg/middleware/auth.go`: Lines 26-30 (AuthOptions), 201-233 (Auth middleware), 186-199 (RoleAuth)
- `/pkg/middleware/request_tracing.go`: Lines 93-143 (RequestTracing), 76-87 (ShouldTraceWithExceptions)
- `/pkg/services/contexthandler/contexthandler.go`: Lines 31-45 (ContextHandler struct), 88-100 (Middleware method), 102-169 (setRequestContext)

### Plugin Proxy
- `/pkg/api/pluginproxy/pluginproxy.go`: Lines 27-39 (PluginProxy struct), 42-57 (NewPluginProxy), 59-130 (HandleRequest), 132-145 (hasAccessToRoute), 147-198 (director)
- `/pkg/api/pluginproxy/ds_proxy.go`: Lines 37-80 (DataSourceProxy struct), 89-161 (HandleRequest), 171-198 (director)

### Unified Alerting
- `/pkg/services/ngalert/ngalert.go`: Lines 134-177 (AlertNG struct), 179-488 (init method), 563-595 (Run method)
- `/pkg/services/ngalert/schedule/schedule.go`: Lines 60-110 (schedule struct), 142-173 (NewScheduler), 175-184 (Run method), 246-267 (schedulePeriodic)
- `/pkg/services/ngalert/sender/router.go`: Lines 34-54 (AlertsRouter struct), 56-80 (NewAlertsRouter), 82-200 (SyncAndApplyConfigFromDatabase)
- `/pkg/services/ngalert/notifier/multiorg_alertmanager.go`: Lines 92-118 (MultiOrgAlertmanager struct), 130-180 (NewMultiOrgAlertmanager), 182-250 (setupClustering)
- `/pkg/services/ngalert/api/api.go`: Lines 54-87 (API struct), 90-197 (RegisterAPIEndpoints)

### Web Framework
- `/pkg/web/macaron.go`: Lines 57-63 (Macaron struct), 67-72 (New), 104-109 (UseMiddleware), 153-167 (createContext), 169-175 (ServeHTTP)
- `/pkg/web/web.go`: Line 3 (Mux alias)

## Architecture Diagrams

### Request Flow Through Middleware Chain

```mermaid
graph TB
    A[HTTP Request] --> B[Request Metadata]
    B --> C[Request Tracing<br/>OpenTelemetry]
    C --> D[Request Metrics]
    D --> E[Logger Middleware]
    E --> F[Gzip Compression]
    F --> G[Recovery<br/>Panic Handler]
    G --> H[CSRF Protection]
    H --> I[Static File Check]
    I --> J{Static File?}
    J -->|Yes| K[Serve Static File]
    J -->|No| L[Custom Headers]
    L --> M[Default Headers]
    M --> N[Subpath Redirect]
    N --> O[Health/Metrics<br/>Bypass Auth]
    O --> P{Health/Metrics?}
    P -->|Yes| Q[Return Response]
    P -->|No| R[Context Handler<br/>Authentication]
    R --> S[Org Redirect]
    S --> T[Host Validation]
    T --> U[Action URL Validation]
    U --> V[CSP Headers]
    V --> W[Custom Middleware]
    W --> X[Route Handler]
    X --> Y[Authorization Middleware]
    Y --> Z[Business Logic]
    Z --> AA[Response]
```

### Routing System Architecture

```mermaid
graph TB
    A[HTTPServer.registerRoutes] --> B[RouteRegister]
    B --> C{Route Type}
    C -->|Simple| D[Get/Post/Put/Delete]
    C -->|Grouped| E[Group with Prefix]
    C -->|Nested| F[Nested Groups]

    D --> G[Add to routes array]
    E --> H[Create child RouteRegister]
    H --> I[Add prefix to child routes]
    I --> G
    F --> J[Recursive group creation]
    J --> I

    G --> K[HTTPServer.applyRoutes]
    K --> L[Add Middlewares]
    K --> M[RouteRegister.Register]
    M --> N{HTTP Method}
    N -->|GET| O[Router.Get<br/>Supports HEAD]
    N -->|Other| P[Router.Handle]

    O --> Q[Macaron Router]
    P --> Q
    Q --> R[HTTP Server Ready]
```

### Plugin Proxy Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant GS as Grafana Server
    participant PP as Plugin Proxy
    participant Auth as Authorization
    participant SS as Secrets Service
    participant BP as Backend Plugin

    C->>GS: HTTP Request<br/>/api/plugins/:id/resources/*
    GS->>PP: Route to Plugin Proxy
    PP->>PP: Match Plugin Route<br/>Pattern Matching
    PP->>Auth: Check Access<br/>hasAccessToRoute()
    Auth-->>PP: Access Granted
    PP->>SS: Decrypt Plugin Settings<br/>DecryptJsonData()
    SS-->>PP: Decrypted Secrets
    PP->>PP: Interpolate URL & Headers<br/>with Secrets
    PP->>PP: Add X-Grafana-Context<br/>User Information
    PP->>BP: Proxy HTTP Request<br/>Modified Request
    BP-->>PP: Plugin Response
    PP-->>GS: Forward Response
    GS-->>C: HTTP Response
```

### Unified Alerting System Architecture

```mermaid
graph TB
    subgraph "Alert Evaluation"
        A[Scheduler] --> B[Rule Registry]
        B --> C[Rule Evaluators]
        C --> D[Evaluation Factory]
        D --> E[Expression Service]
        D --> F[Datasource Query]
        C --> G[State Manager]
    end

    subgraph "State Management"
        G --> H[Instance Store<br/>Database]
        G --> I[State Historian]
        I --> J[Annotations]
        I --> K[Loki]
        I --> L[Prometheus]
        G --> M[Image Service]
    end

    subgraph "Alert Routing"
        G --> N[Alerts Router]
        N --> O{Routing Decision}
        O -->|Internal| P[MultiOrg Alertmanager]
        O -->|External| Q[External Alertmanager<br/>via Datasource]
        O -->|Both| P
        O -->|Both| Q
        P --> R[Notification Service]
        R --> S[Email/Slack/etc]
    end

    subgraph "High Availability"
        P --> T[Clustering Peer]
        T --> U{HA Mode}
        U -->|Redis| V[Redis Pub/Sub]
        U -->|Gossip| W[Memberlist]
        V --> X[State Sync]
        W --> X
    end

    subgraph "API Layer"
        Y[Alerting API] --> P
        Y --> G
        Y --> A
        Y --> Z[Provisioning Services]
        Z --> AA[Alert Rules]
        Z --> AB[Contact Points]
        Z --> AC[Templates]
        Z --> AD[Mute Timings]
    end
```

### Alert Scheduler Processing Flow

```mermaid
sequenceDiagram
    participant T as Ticker
    participant S as Scheduler
    participant DB as Rule Store
    participant RE as Rule Evaluator
    participant SM as State Manager
    participant AR as Alerts Router

    loop Every Base Interval (e.g., 10s)
        T->>S: Tick
        S->>DB: GetAlertRulesForScheduling()
        DB-->>S: Rules List
        S->>S: Compare with Previous State<br/>Identify Changes

        par For Each Deleted Rule
            S->>RE: Stop Rule Evaluator
        end

        par For Each New Rule
            S->>RE: Create Rule Evaluator
        end

        par For Each Rule Due for Evaluation
            S->>RE: Trigger Evaluation
            RE->>RE: Query Datasources<br/>Evaluate Expressions
            RE->>SM: Update State
            SM->>SM: Determine State Transitions

            alt State Changed to Firing
                SM->>AR: Send Alerts
                AR->>AR: Route to Alertmanagers
            end

            alt State History Enabled
                SM->>SM: Persist to Historian
            end

            SM->>DB: Save Instance State
        end
    end
```

### Multi-Org Alertmanager Architecture

```mermaid
graph TB
    subgraph "Multi-Org Alertmanager"
        A[MultiOrgAlertmanager] --> B{Per-Org Instances}
        B -->|Org 1| C1[Alertmanager 1]
        B -->|Org 2| C2[Alertmanager 2]
        B -->|Org N| CN[Alertmanager N]
    end

    subgraph "Alertmanager Instance"
        C1 --> D1[Configuration]
        D1 --> E1[Alertmanager Config]
        D1 --> F1[Contact Points]
        D1 --> G1[Notification Policies]
        D1 --> H1[Templates]

        C1 --> I1[State]
        I1 --> J1[Silences]
        I1 --> K1[Notification Log<br/>nflog]

        C1 --> L1[Alert Processing]
        L1 --> M1[Route Matching]
        M1 --> N1[Inhibition]
        N1 --> O1[Silencing]
        O1 --> P1[Grouping]
        P1 --> Q1[Notification]
    end

    subgraph "Storage"
        E1 --> R[(Database)]
        J1 --> S[(KV Store)]
        K1 --> S
    end

    subgraph "HA Clustering"
        C1 --> T[Cluster Peer]
        C2 --> T
        CN --> T
        T --> U{Peer Type}
        U -->|Redis| V[Redis Client]
        U -->|Gossip| W[Memberlist]
        V --> X[Sync State]
        W --> X
    end

    subgraph "Notification Channels"
        Q1 --> Y1[Email Notifier]
        Q1 --> Y2[Slack Notifier]
        Q1 --> Y3[PagerDuty Notifier]
        Q1 --> Y4[Webhook Notifier]
        Q1 --> YN[Custom Notifiers]
    end
```

---

Glory be, that's the complete architecture of Grafana's backend API system! From the HTTP server configuration all the way through the sophisticated unified alerting backend, every component works together like a well-rehearsed choir on Sunday morning. The system demonstrates excellent engineering practices with clear separation of concerns, comprehensive middleware chains, flexible routing, secure plugin communication, and a robust alerting platform that can scale across multiple organizations with high availability support. Now THAT's what I'm talking about!

