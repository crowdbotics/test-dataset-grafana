# Grafana Authentication and Authorization Pipeline: Complete Technical Analysis

## Executive Summary

Grafana implements a sophisticated, layered authentication and authorization system designed to support diverse deployment scenarios from single-instance installations to multi-tenant cloud environments. The architecture separates authentication (authn) from authorization (authz), with the system currently transitioning from a traditional Role-Based Access Control (RBAC) model to a modern relationship-based access control system powered by Zanzana (built on OpenFGA).

### Authentication Layer (authn)

The authentication service (`pkg/services/authn`) implements a pluggable client architecture supporting **14+ authentication methods**:

1. **API Key** (`api_key.go`) - Legacy API key authentication
2. **Session** (`session.go`) - Browser session-based authentication
3. **JWT** (`jwt.go`) - JSON Web Token authentication with configurable claims
4. **OAuth** (`oauth.go`) - Generic OAuth2/OIDC authentication (supports multiple providers)
5. **Proxy** (`proxy.go`) - Authentication proxy for reverse proxy setups
6. **LDAP** (`ldap.go`) - LDAP/Active Directory authentication
7. **Render** (`render.go`) - Render service authentication for dashboard snapshots
8. **Basic Auth** (`basic.go`) - HTTP Basic authentication
9. **Anonymous** (`anonymous.go`) - Anonymous user access
10. **Service Account Token** - Service account authentication
11. **Grafana.com** - Cloud authentication integration
12. **SAML** (Enterprise) - SAML 2.0 authentication
13. **Extended JWT** (`ext_jwt.go`) - Extended JWT with additional claims
14. **Password Client** (`password.go`) - Password-based authentication

Each client implements the `authn.Client` interface with methods for `Name()`, `Authenticate()`, `IsEnabled()`, and priority-based selection via `Priority()`.

### Authorization Layer (authz)

Authorization is handled through two parallel systems during the transition period:

1. **Legacy RBAC** (`pkg/services/accesscontrol`) - Traditional role-based access control with:
   - Evaluators for permission checking
   - Resolvers for scope attribute mutation
   - SQL-based permission filtering
   - Hierarchical folder permission inheritance

2. **Zanzana** (`pkg/services/authz/zanzana`) - Modern OpenFGA-based authorization:
   - Relationship-based access control (ReBAC)
   - Graph-based permission evaluation
   - Native support for hierarchical structures
   - Improved scalability and consistency

### Request Flow

1. HTTP request arrives at Grafana
2. **ContextHandler middleware** creates request context
3. **Authn Service** authenticates via priority-ordered client chain
4. **Identity resolution** determines user type (user, service account, anonymous, render service)
5. **Sync hooks** populate permissions based on roles and team memberships
6. **AccessControl service** evaluates permissions using evaluators
7. Resource access is granted or denied based on permission evaluation

### Key Design Principles

- **Separation of Concerns**: Authentication and authorization are distinct services
- **Pluggable Architecture**: Easy addition of new auth methods
- **Caching**: Multi-level permission caching for performance (60-second TTL)
- **Backward Compatibility**: Dual-write reconciler ensures RBAC/Zanzana consistency
- **Namespace Isolation**: Multi-tenant support through namespace-aware authorization

---

## Detailed Technical Analysis

### 1. Authentication Service Architecture

#### 1.1 Core Interfaces and Types

The authentication system is defined in `pkg/services/authn/authn.go`:

```go
// Location: pkg/services/authn/authn.go:26-76
type Client interface {
    Name() string
    Authenticate(ctx context.Context, r *Request) (*Identity, error)
}

type ContextAwareClient interface {
    Client
    Test(ctx context.Context, r *Request) bool
    Priority() uint
}
```

The `Identity` structure captures all authentication information:

```go
// Location: pkg/services/authn/identity.go:15-60
type Identity struct {
    ID              string
    UID             string
    Type            claims.IdentityType
    OrgID           int64
    OrgRoles        map[int64]org.RoleType
    Login           string
    Name            string
    Email           string
    AuthenticatedBy string
    AuthID          string
    IsGrafanaAdmin  *bool
    Permissions     map[int64]map[string][]string
    Teams           []int64
    Groups          []string
    OAuthToken      *oauth2.Token
    ClientParams    ClientParams
    // ... additional fields
}
```

#### 1.2 Service Implementation

The authentication service (`pkg/services/authn/authnimpl/service.go`) orchestrates client registration and authentication flow:

```go
// Location: pkg/services/authn/authnimpl/service.go:45-80
type Service struct {
    log            log.Logger
    cfg            *setting.Cfg
    clients        map[string]authn.Client
    clientQueue    *queue[authn.ContextAwareClient]
    tracer         tracing.Tracer
    sessionService auth.UserTokenService

    // Post-authentication hooks
    postAuthHooks *hook[authn.PostAuthHookFn]
    postLoginHooks *hook[authn.PostLoginHookFn]
    preLogoutHooks *hook[authn.PreLogoutHookFn]
}

func (s *Service) Authenticate(ctx context.Context, r *authn.Request) (*authn.Identity, error) {
    ctx, span := s.tracer.Start(ctx, "authn.Authenticate")
    defer span.End()

    // Iterate through priority-ordered clients
    for _, item := range s.clientQueue.items {
        if item.v.Test(ctx, r) {
            identity, err := s.authenticate(ctx, item.v, r)
            if err != nil {
                return nil, err
            }
            return identity, nil
        }
    }
    return nil, errNoAuthClient
}
```

#### 1.3 Client Registration

Clients are registered in `pkg/services/authn/authnimpl/registration.go`:

```go
// Location: pkg/services/authn/authnimpl/registration.go:40-150
func (s *Service) RegisterClient(c authn.Client) {
    s.clients[c.Name()] = c
    if cac, ok := c.(authn.ContextAwareClient); ok {
        s.clientQueue.insert(cac, cac.Priority())
    }
}
```

Client priorities determine authentication order (lower = higher priority):
- Render: 10
- JWT: 20
- Session: 40
- API Key: 50
- OAuth: 60
- Basic: 70
- Anonymous: 100

#### 1.4 Authentication Client Examples

**API Key Client** (`pkg/services/authn/clients/api_key.go:38-90`):
```go
func (c *APIKey) Authenticate(ctx context.Context, r *authn.Request) (*authn.Identity, error) {
    key, err := c.getAPIKey(ctx, getTokenFromRequest(r))
    if err != nil {
        return nil, err
    }

    return &authn.Identity{
        ID:              strconv.FormatInt(key.ID, 10),
        Type:            claims.TypeAPIKey,
        OrgID:           key.OrgID,
        OrgRoles:        map[int64]org.RoleType{key.OrgID: key.Role},
        AuthenticatedBy: login.APIKeyAuthModule,
        ClientParams:    authn.ClientParams{SyncPermissions: true},
    }, nil
}
```

**Session Client** (`pkg/services/authn/clients/session.go:35-80`):
```go
func (c *Session) Authenticate(ctx context.Context, r *authn.Request) (*authn.Identity, error) {
    token, err := c.sessionService.LookupToken(ctx, unhashedToken)
    if err != nil {
        return nil, errSessionNotFound.Errorf("session not found: %w", err)
    }

    return &authn.Identity{
        ID:              strconv.FormatInt(token.UserId, 10),
        Type:            claims.TypeUser,
        SessionToken:    token,
        AuthenticatedBy: login.SessionAuthModule,
        ClientParams: authn.ClientParams{
            FetchSyncedUser: true,
            SyncPermissions: true,
        },
    }, nil
}
```

**Render Service Client** (`pkg/services/authn/clients/render.go:36-67`):
```go
func (c *Render) Authenticate(ctx context.Context, r *authn.Request) (*authn.Identity, error) {
    renderUsr, ok := c.renderService.GetRenderUser(ctx, key)
    if !ok {
        return nil, errInvalidRenderKey
    }

    if renderUsr.UserID <= 0 {
        identityType := claims.TypeAnonymous
        if org.RoleType(renderUsr.OrgRole) == org.RoleAdmin {
            identityType = claims.TypeRenderService
        }
        return &authn.Identity{
            Type:            identityType,
            OrgID:           renderUsr.OrgID,
            AuthenticatedBy: login.RenderModule,
        }, nil
    }
    // ... user-based render
}
```

### 2. Context Handler Middleware

The `ContextHandler` (`pkg/services/contexthandler/contexthandler.go`) establishes the request context for all authenticated requests:

```go
// Location: pkg/services/contexthandler/contexthandler.go:30-100
type ContextHandler struct {
    cfg           *setting.Cfg
    authnService  authn.Service
    tracer        tracing.Tracer
}

func (h *ContextHandler) Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx, span := h.tracer.Start(r.Context(), "contexthandler.Middleware")
        defer span.End()

        // Create request context with identity
        reqCtx := h.getRequestContext(ctx, w, r)

        // Authenticate the request
        identity, err := h.authnService.Authenticate(ctx, &authn.Request{
            HTTPRequest: r,
        })

        if err == nil {
            reqCtx.SignedInUser = identity.SignedInUser()
            reqCtx.IsSignedIn = true
        }

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

The `ReqContext` model (`pkg/services/contexthandler/model/model.go`) holds authenticated user information:

```go
// Location: pkg/services/contexthandler/model/model.go:15-50
type ReqContext struct {
    *web.Context
    SignedInUser     identity.Requester
    UserToken        *auth.UserToken
    IsSignedIn       bool
    AllowAnonymous   bool
    SkipCache        bool
    PerfmonTimer     prometheus.Summary
    Logger           log.Logger
}
```

### 3. Access Control Service

#### 3.1 Core Interface

The access control system is defined in `pkg/services/accesscontrol/accesscontrol.go`:

```go
// Location: pkg/services/accesscontrol/accesscontrol.go:30-80
type AccessControl interface {
    Evaluate(ctx context.Context, user identity.Requester, evaluator Evaluator) (bool, error)
    RegisterScopeAttributeResolver(prefix string, resolver ScopeAttributeResolver)
}

type Service interface {
    GetUserPermissions(ctx context.Context, user identity.Requester, options Options) ([]Permission, error)
    SearchUsersPermissions(ctx context.Context, user identity.Requester, options SearchOptions) (map[int64][]Permission, error)
    DeclareFixedRoles(registrations ...RoleRegistration) error
    RegisterFixedRoles(ctx context.Context) error
}
```

#### 3.2 Permission Evaluation

The `AccessControl` implementation (`pkg/services/accesscontrol/acimpl/accesscontrol.go`) handles permission evaluation:

```go
// Location: pkg/services/accesscontrol/acimpl/accesscontrol.go:41-87
func (a *AccessControl) Evaluate(ctx context.Context, user identity.Requester, evaluator Evaluator) (bool, error) {
    permissions := user.GetPermissions()
    if user.GetOrgID() == accesscontrol.NoOrgID {
        permissions = user.GetGlobalPermissions()
    }

    // Test evaluation without scope resolver first
    if evaluator.Evaluate(permissions) {
        return true, nil
    }

    // Resolve scopes and re-evaluate
    resolvedEvaluator, err := evaluator.MutateScopes(ctx, a.resolvers.GetScopeAttributeMutator(user.GetOrgID()))
    if err != nil {
        return false, err
    }

    return resolvedEvaluator.Evaluate(permissions), nil
}
```

#### 3.3 Evaluators

Evaluators (`pkg/services/accesscontrol/evaluator.go`) implement the permission checking logic:

```go
// Location: pkg/services/accesscontrol/evaluator.go:15-120
type Evaluator interface {
    Evaluate(permissions map[string][]string) bool
    MutateScopes(ctx context.Context, mutator ScopeAttributeMutator) (Evaluator, error)
    GoString() string
}

// Permission evaluator for single action check
type permissionEvaluator struct {
    Action string
    Scopes []string
}

func (p permissionEvaluator) Evaluate(permissions map[string][]string) bool {
    scopes, ok := permissions[p.Action]
    if !ok {
        return false
    }

    if len(p.Scopes) == 0 {
        return true
    }

    for _, scope := range p.Scopes {
        if slices.Contains(scopes, scope) || hasWildcard(scopes, scope) {
            return true
        }
    }
    return false
}

// AND evaluator - all conditions must pass
type allEvaluator struct {
    Evaluators []Evaluator
}

func (a allEvaluator) Evaluate(permissions map[string][]string) bool {
    for _, e := range a.Evaluators {
        if !e.Evaluate(permissions) {
            return false
        }
    }
    return true
}

// OR evaluator - any condition passes
type anyEvaluator struct {
    Evaluators []Evaluator
}

func (a anyEvaluator) Evaluate(permissions map[string][]string) bool {
    for _, e := range a.Evaluators {
        if e.Evaluate(permissions) {
            return true
        }
    }
    return false
}
```

#### 3.4 Scope Resolvers

Resolvers (`pkg/services/accesscontrol/resolvers.go`) translate abstract scopes to concrete resource identifiers:

```go
// Location: pkg/services/accesscontrol/resolvers.go:15-80
type Resolvers struct {
    log      log.Logger
    resolvers map[string]ScopeAttributeResolver
}

type ScopeAttributeResolver func(ctx context.Context, orgID int64, scope string) ([]string, error)

func (r *Resolvers) GetScopeAttributeMutator(orgID int64) ScopeAttributeMutator {
    return func(ctx context.Context, scope string) ([]string, error) {
        prefix := getScopePrefix(scope)
        resolver, ok := r.resolvers[prefix]
        if !ok {
            return nil, ErrResolverNotFound
        }
        return resolver(ctx, orgID, scope)
    }
}
```

#### 3.5 Authorization Middleware

The middleware (`pkg/services/accesscontrol/middleware.go`) enforces authorization on API routes:

```go
// Location: pkg/services/accesscontrol/middleware.go:20-90
func Middleware(ac AccessControl) func(Evaluator) web.Handler {
    return func(evaluator Evaluator) web.Handler {
        return func(c *contextmodel.ReqContext) {
            if !c.IsSignedIn {
                c.JsonApiErr(http.StatusUnauthorized, "Not authenticated", nil)
                return
            }

            hasAccess, err := ac.Evaluate(c.Req.Context(), c.SignedInUser, evaluator)
            if err != nil {
                c.JsonApiErr(http.StatusInternalServerError, "Failed to evaluate permissions", err)
                return
            }

            if !hasAccess {
                c.JsonApiErr(http.StatusForbidden, "Access denied", nil)
                return
            }
        }
    }
}
```

### 4. Permission Caching

#### 4.1 Legacy RBAC Caching

The service (`pkg/services/accesscontrol/acimpl/service.go`) implements multi-level caching:

```go
// Location: pkg/services/accesscontrol/acimpl/service.go:251-343
const cacheTTL = 60 * time.Second

func (s *Service) getCachedUserPermissions(ctx context.Context, user identity.Requester, options Options) ([]Permission, error) {
    // Cache basic role permissions
    permissions, err := s.getCachedBasicRolesPermissions(ctx, user, options)
    if err != nil {
        return nil, err
    }

    // Cache team permissions
    teamsPermissions, err := s.getCachedTeamsPermissions(ctx, user, options)
    if err != nil {
        return nil, err
    }
    permissions = append(permissions, teamsPermissions...)

    // Cache user direct permissions
    userManagedPermissions, err := s.getCachedUserDirectPermissions(ctx, user, options)
    if err != nil {
        return nil, err
    }
    permissions = append(permissions, userManagedPermissions...)

    return permissions, nil
}

func (s *Service) getCachedPermissions(ctx context.Context, key string, getPermissionsFn getPermissionsFunc, options Options) ([]Permission, error) {
    if !options.ReloadCache {
        if permissions, ok := s.cache.Get(key); ok {
            return permissions.([]Permission), nil
        }
    }

    permissions, err := getPermissionsFn(ctx)
    if err != nil {
        return nil, err
    }

    s.cache.Set(key, permissions, cacheTTL)
    return permissions, nil
}
```

#### 4.2 Zanzana RBAC Service Caching

The new RBAC service (`pkg/services/authz/rbac/service.go`) implements similar caching:

```go
// Location: pkg/services/authz/rbac/service.go:33-106
const (
    shortCacheTTL = 30 * time.Second
    longCacheTTL  = 2 * time.Minute
)

type Service struct {
    idCache         cacheWrap[store.UserIdentifiers]
    permCache       cacheWrap[map[string]bool]
    permDenialCache cacheWrap[bool]
    userTeamCache   cacheWrap[[]int64]
    basicRoleCache  cacheWrap[store.BasicRole]
    folderCache     cacheWrap[folderTree]
    teamIDCache     cacheWrap[map[int64]string]
    sf              *singleflight.Group
}
```

### 5. Folder Hierarchy and Permission Inheritance

#### 5.1 Folder Tree Structure

Permissions are inherited through folder hierarchies (`pkg/services/authz/rbac/service.go:665-748`):

```go
// Location: pkg/services/authz/rbac/service.go:665-702
func (s *Service) checkInheritedPermissions(ctx context.Context, scopeMap map[string]bool, req *checkRequest) (bool, error) {
    if req.ParentFolder == "" {
        return false, nil
    }

    tree, ok := s.getCachedFolderTree(ctx, req.Namespace)
    if !ok || !s.isFolderInTree(tree, req.ParentFolder) {
        tree, err = s.buildFolderTree(ctx, req.Namespace)
        if err != nil {
            return false, err
        }
    }

    // Check direct folder permission
    if scopeMap["folders:uid:"+req.ParentFolder] {
        return true, nil
    }

    // Check ancestor folder permissions
    for n := range tree.Ancestors(req.ParentFolder) {
        if scopeMap["folders:uid:"+n.UID] {
            return true, nil
        }
    }

    return false, nil
}

func (s *Service) buildFolderTree(ctx context.Context, ns types.NamespaceInfo) (folderTree, error) {
    folders, err := s.folderStore.ListFolders(ctx, ns)
    if err != nil {
        return folderTree{}, err
    }

    tree := newFolderTree(folders)
    s.folderCache.Set(ctx, folderCacheKey(ns.Value), tree)
    return tree, nil
}
```

#### 5.2 Inherited Scopes Solver

The folder permissions service (`pkg/services/accesscontrol/ossaccesscontrol/folder.go`) provides scope inheritance:

```go
// Location: pkg/services/accesscontrol/ossaccesscontrol/folder.go:131-134
InheritedScopesSolver: func(ctx context.Context, orgID int64, resourceID string) ([]string, error) {
    ctx, _ = identity.WithServiceIdentity(ctx, orgID)
    return dashboards.GetInheritedScopes(ctx, orgID, resourceID, folderService)
}
```

### 6. Zanzana (OpenFGA-based) Authorization

#### 6.1 Server Architecture

The Zanzana server (`pkg/services/authz/zanzana/server/server.go`) wraps OpenFGA:

```go
// Location: pkg/services/authz/zanzana/server/server.go:35-75
type Server struct {
    authzv1.UnimplementedAuthzServiceServer
    authzextv1.UnimplementedAuthzExtentionServiceServer

    openfga       OpenFGAServer
    openfgaClient openfgav1.OpenFGAServiceClient
    cfg           setting.ZanzanaServerSettings
    stores        map[string]storeInfo
    cache         *localcache.CacheService
    logger        log.Logger
    tracer        tracing.Tracer
}

func NewServer(cfg setting.ZanzanaServerSettings, openfga OpenFGAServer, logger log.Logger, tracer tracing.Tracer, reg prometheus.Registerer) (*Server, error) {
    channel := &inprocgrpc.Channel{}
    openfgav1.RegisterOpenFGAServiceServer(channel, openfga)
    openFGAClient := openfgav1.NewOpenFGAServiceClient(channel)

    return &Server{
        openfga:       openfga,
        openfgaClient: openFGAClient,
        stores:        make(map[string]storeInfo),
        cache:         localcache.New(cfg.CacheSettings.CheckQueryCacheTTL, cacheCleanInterval),
        logger:        logger,
    }, nil
}
```

#### 6.2 Check Implementation

The check flow (`pkg/services/authz/zanzana/server/server_check.go`):

```go
// Location: pkg/services/authz/zanzana/server/server_check.go:18-78
func (s *Server) Check(ctx context.Context, r *authzv1.CheckRequest) (*authzv1.CheckResponse, error) {
    store, err := s.getStoreInfo(ctx, r.GetNamespace())
    if err != nil {
        return nil, err
    }

    relation := common.VerbMapping[r.GetVerb()]
    contextuals, err := s.getContextuals(r.GetSubject())
    resource := common.NewResourceInfoFromCheck(r)

    // Check group resource access first
    res, err := s.checkGroupResource(ctx, r.GetSubject(), relation, resource, contextuals, store)
    if res.GetAllowed() {
        return res, nil
    }

    // Check specific resource access
    if resource.IsGeneric() {
        return s.checkGeneric(ctx, r.GetSubject(), relation, resource, contextuals, store)
    }

    return s.checkTyped(ctx, r.GetSubject(), relation, resource, contextuals, store)
}

func (s *Server) openfgaCheck(ctx context.Context, store *storeInfo, subject, relation, object string, contextuals *openfgav1.ContextualTupleKeys, resourceCtx *structpb.Struct) (*openfgav1.CheckResponse, error) {
    return s.openfga.Check(ctx, &openfgav1.CheckRequest{
        StoreId:              store.ID,
        AuthorizationModelId: store.ModelID,
        TupleKey: &openfgav1.CheckRequestTupleKey{
            User:     subject,
            Relation: relation,
            Object:   object,
        },
        Context:          resourceCtx,
        ContextualTuples: contextuals,
    })
}
```

#### 6.3 Dual-Write Reconciler

The reconciler (`pkg/services/accesscontrol/dualwrite/reconciler.go`) maintains consistency:

```go
// Location: pkg/services/accesscontrol/dualwrite/reconciler.go:29-119
type ZanzanaReconciler struct {
    cfg         *setting.Cfg
    client      zanzana.Client
    lock        *serverlock.ServerLockService
    reconcilers []resourceReconciler
}

func ProvideZanzanaReconciler(...) *ZanzanaReconciler {
    return &ZanzanaReconciler{
        reconcilers: []resourceReconciler{
            newResourceReconciler("team memberships", teamMembershipCollector(store), ...),
            newResourceReconciler("folder tree", folderTreeCollector(folderService), ...),
            newResourceReconciler("managed folder permissions", managedPermissionsCollector(store, zanzana.KindFolders), ...),
            newResourceReconciler("managed dashboard permissions", managedPermissionsCollector(store, zanzana.KindDashboards), ...),
            newResourceReconciler("role permissions", rolePermissionsCollector(store), ...),
            newResourceReconciler("basic role bindings", basicRoleBindingsCollector(store), ...),
            newResourceReconciler("role bindings", roleBindingsCollector(store), ...),
        },
    }
}

func (r *ZanzanaReconciler) Reconcile(ctx context.Context) error {
    r.waitForBasicRolesSeeded(ctx)
    r.reconcile(ctx)

    ticker := time.NewTicker(r.cfg.RBAC.ZanzanaReconciliationInterval)
    for {
        select {
        case <-ticker.C:
            r.reconcile(ctx)
        case <-ctx.Done():
            return ctx.Err()
        }
    }
}
```

### 7. Identity Type Handling

#### 7.1 Supported Identity Types

The system supports multiple identity types (`pkg/services/authz/rbac/service.go:347-365`):

```go
// Location: pkg/services/authz/rbac/service.go:347-365
func (s *Service) validateSubject(ctx context.Context, subject string) (string, types.IdentityType, error) {
    identityType, userUID, err := types.ParseTypeID(subject)
    if err != nil {
        return "", "", err
    }

    // Supported identity types
    if !types.IsIdentityType(identityType,
        types.TypeUser,
        types.TypeServiceAccount,
        types.TypeAnonymous,
        types.TypeRenderService) {
        return "", "", status.Error(codes.PermissionDenied, "unsupported identity type")
    }

    return userUID, identityType, nil
}
```

#### 7.2 Identity-Specific Permission Handling

```go
// Location: pkg/services/authz/rbac/service.go:388-402
func (s *Service) getIdentityPermissions(ctx context.Context, ns types.NamespaceInfo, idType types.IdentityType, userID, action string, actionSets []string) (map[string]bool, error) {
    switch idType {
    case types.TypeAnonymous:
        return s.getAnonymousPermissions(ctx, ns, action, actionSets)
    case types.TypeRenderService:
        return s.getRendererPermissions(ctx, action)
    case types.TypeUser, types.TypeServiceAccount:
        return s.getUserPermissions(ctx, ns, userID, action, actionSets)
    default:
        return nil, fmt.Errorf("unsupported identity type: %s", idType)
    }
}

// Renderer service has special read-only dashboard/folder/datasource access
func (s *Service) getRendererPermissions(ctx context.Context, action string) (map[string]bool, error) {
    if action == "dashboards:read" || action == "folders:read" || action == "datasources:read" {
        return map[string]bool{"*": true}, nil
    }
    return map[string]bool{}, nil
}
```

### 8. RBAC Sync Hooks

The sync system (`pkg/services/authn/authnimpl/sync/rbac_sync.go`) populates permissions post-authentication:

```go
// Location: pkg/services/authn/authnimpl/sync/rbac_sync.go:47-83
func (s *RBACSync) SyncPermissionsHook(ctx context.Context, ident *authn.Identity, _ *authn.Request) error {
    if !ident.ClientParams.SyncPermissions {
        return nil
    }

    permissions, err := s.fetchPermissions(ctx, ident)
    if err != nil {
        return err
    }

    grouped := accesscontrol.GroupScopesByActionContext(ctx, permissions)

    // Filter by restricted actions if specified
    actionsLookup := ident.ClientParams.FetchPermissionsParams.RestrictedActions
    if len(actionsLookup) > 0 {
        filtered := make(map[string][]string, len(actionsLookup))
        for _, action := range actionsLookup {
            if scopes, ok := grouped[action]; ok {
                filtered[action] = scopes
            }
        }
        grouped = filtered
    }
    ident.Permissions[ident.OrgID] = grouped

    return nil
}
```

---

## Architecture Diagrams

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant ContextHandler
    participant AuthnService
    participant ClientQueue
    participant AuthClient
    participant SyncHooks
    participant Identity

    Client->>ContextHandler: HTTP Request
    ContextHandler->>AuthnService: Authenticate(request)
    AuthnService->>ClientQueue: Get priority-ordered clients

    loop For each client by priority
        ClientQueue->>AuthClient: Test(request)
        alt Test passes
            AuthClient->>AuthnService: Authenticate(request)
            AuthnService->>SyncHooks: Run post-auth hooks
            SyncHooks->>Identity: Populate permissions
            Identity-->>ContextHandler: Authenticated Identity
        else Test fails
            AuthClient-->>ClientQueue: Try next client
        end
    end

    ContextHandler-->>Client: Response with context
```

### Authorization Flow

```mermaid
sequenceDiagram
    participant Handler
    participant ACMiddleware
    participant AccessControl
    participant Evaluator
    participant Resolvers
    participant RBAC/Zanzana

    Handler->>ACMiddleware: Request with evaluator
    ACMiddleware->>AccessControl: Evaluate(user, evaluator)
    AccessControl->>Evaluator: Get user permissions

    alt Direct evaluation succeeds
        Evaluator-->>AccessControl: true
    else Need scope resolution
        AccessControl->>Resolvers: MutateScopes(evaluator)
        Resolvers->>RBAC/Zanzana: Resolve scopes
        RBAC/Zanzana-->>Resolvers: Resolved scopes
        Resolvers->>Evaluator: Evaluate with resolved scopes
        Evaluator-->>AccessControl: true/false
    end

    AccessControl-->>ACMiddleware: Access decision
    ACMiddleware-->>Handler: Allow/Deny
```

### Permission Caching Architecture

```mermaid
flowchart TD
    subgraph "Cache Layers"
        BC[Basic Role Cache<br/>60s TTL]
        TC[Team Cache<br/>60s TTL]
        UC[User Direct Cache<br/>60s TTL]
        FC[Folder Tree Cache<br/>30s-2min TTL]
    end

    subgraph "Permission Sources"
        RAM[In-Memory Roles<br/>Fixed/Plugin Roles]
        DB[(Database<br/>Managed Permissions)]
    end

    subgraph "Cache Flow"
        REQ[Permission Request]
        REQ --> BC
        REQ --> TC
        REQ --> UC

        BC -->|Cache Miss| RAM
        BC -->|Cache Miss| DB
        TC -->|Cache Miss| DB
        UC -->|Cache Miss| DB
    end

    subgraph "Folder Inheritance"
        FI[Folder Permission Check]
        FI --> FC
        FC -->|Build Tree| DB
        FC --> ANC[Check Ancestors]
    end
```

### RBAC to Zanzana Transition

```mermaid
flowchart LR
    subgraph "Current State"
        RBAC[Legacy RBAC<br/>SQL-based]
        ZAN[Zanzana<br/>OpenFGA-based]
    end

    subgraph "Reconciler"
        REC[ZanzanaReconciler]
        TM[Team Memberships]
        FT[Folder Tree]
        MP[Managed Permissions]
        RB[Role Bindings]
    end

    subgraph "Data Flow"
        DB[(Grafana DB)]
        OFG[(OpenFGA Store)]
    end

    DB --> RBAC
    DB --> REC
    REC --> TM --> OFG
    REC --> FT --> OFG
    REC --> MP --> OFG
    REC --> RB --> OFG
    OFG --> ZAN

    RBAC -.->|Feature Flag| ZAN
```

### Identity Types and Permission Sources

```mermaid
flowchart TD
    subgraph "Identity Types"
        USER[User]
        SA[Service Account]
        ANON[Anonymous]
        RENDER[Render Service]
        APIKEY[API Key]
    end

    subgraph "Permission Resolution"
        BR[Basic Roles<br/>Viewer/Editor/Admin]
        TEAM[Team Roles]
        DIRECT[Direct Permissions]
        FIXED[Fixed Roles]
    end

    subgraph "Special Handling"
        ANON_ROLE[Anonymous Org Role<br/>Default: Viewer]
        RENDER_PERMS[Render Permissions<br/>Read-only dashboards/folders]
    end

    USER --> BR
    USER --> TEAM
    USER --> DIRECT
    SA --> BR
    SA --> DIRECT
    ANON --> ANON_ROLE
    RENDER --> RENDER_PERMS
    APIKEY --> BR
```

---

## Code References Summary

| Component | File Path | Key Lines |
|-----------|-----------|-----------|
| Authn Service Interface | `/pkg/services/authn/authn.go` | 26-76 |
| Authn Service Implementation | `/pkg/services/authn/authnimpl/service.go` | 45-150 |
| Client Registration | `/pkg/services/authn/authnimpl/registration.go` | 40-150 |
| Identity Definition | `/pkg/services/authn/identity.go` | 15-60 |
| Context Handler | `/pkg/services/contexthandler/contexthandler.go` | 30-100 |
| Access Control Interface | `/pkg/services/accesscontrol/accesscontrol.go` | 30-80 |
| Access Control Implementation | `/pkg/services/accesscontrol/acimpl/accesscontrol.go` | 41-106 |
| Permission Service | `/pkg/services/accesscontrol/acimpl/service.go` | 55-400 |
| Evaluators | `/pkg/services/accesscontrol/evaluator.go` | 15-200 |
| Resolvers | `/pkg/services/accesscontrol/resolvers.go` | 15-80 |
| AC Middleware | `/pkg/services/accesscontrol/middleware.go` | 20-90 |
| SQL Filter | `/pkg/services/accesscontrol/filter.go` | 30-130 |
| Zanzana Server | `/pkg/services/authz/zanzana/server/server.go` | 35-120 |
| Zanzana Check | `/pkg/services/authz/zanzana/server/server_check.go` | 18-226 |
| RBAC Service (New) | `/pkg/services/authz/rbac/service.go` | 38-850 |
| Dual-Write Reconciler | `/pkg/services/accesscontrol/dualwrite/reconciler.go` | 29-303 |
| RBAC Sync Hooks | `/pkg/services/authn/authnimpl/sync/rbac_sync.go` | 29-290 |
| Folder Permissions | `/pkg/services/accesscontrol/ossaccesscontrol/folder.go` | 25-157 |
| API Key Client | `/pkg/services/authn/clients/api_key.go` | 38-90 |
| Session Client | `/pkg/services/authn/clients/session.go` | 35-80 |
| JWT Client | `/pkg/services/authn/clients/jwt.go` | 35-233 |
| OAuth Client | `/pkg/services/authn/clients/oauth.go` | 74-416 |
| Render Client | `/pkg/services/authn/clients/render.go` | 24-91 |
| Proxy Client | `/pkg/services/authn/clients/proxy.go` | Full file |

---

## Conclusion

Grafana's authentication and authorization system represents a mature, enterprise-grade implementation that balances flexibility with security. The current transition from legacy RBAC to Zanzana demonstrates the project's commitment to scalability and modern authorization patterns.

Key strengths include:
- Highly modular authentication with 14+ pluggable clients
- Comprehensive caching strategy for performance
- Graceful transition path between authorization systems
- Support for diverse identity types and deployment scenarios
- Rich permission inheritance through folder hierarchies

The dual-write reconciler ensures data consistency during the transition, allowing organizations to adopt Zanzana incrementally while maintaining backward compatibility with existing RBAC configurations.
