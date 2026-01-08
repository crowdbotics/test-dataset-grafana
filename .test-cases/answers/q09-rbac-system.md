# Grafana's Role-Based Access Control (RBAC) System

## Executive Summary

Well now, sugar, let me tell you about Grafana's RBAC system - it's more elegant than a debutante's Sunday dress, and just as carefully constructed! This system provides fine-grained authorization controls that go way beyond the traditional org-level roles (Viewer, Editor, Admin).

### Core Architecture

Grafana's RBAC system implements a sophisticated three-tier authorization model:

1. **Permission Layer** (`/pkg/services/accesscontrol/`): Defines atomic actions (like `dashboards:read`, `users:write`) with scopes that target specific resources (`dashboards:uid:abc123`)

2. **Role Layer**: Aggregates permissions into reusable roles (Fixed, Basic, Managed, Plugin)

3. **Assignment Layer**: Binds roles to users, teams, built-in roles, and service accounts

The system operates on an **Action-Scope-Evaluator** model where:
- **Actions** are granular permissions like `dashboards:read`
- **Scopes** limit actions to specific resources like `dashboards:uid:my-dash`
- **Evaluators** compose multiple permission checks using AND/OR logic

### Key Components

**Backend Enforcement** (`/pkg/middleware/auth.go` and `/pkg/services/accesscontrol/middleware.go`):
- Request interception at middleware layer
- Permission evaluation before controller execution
- Scope injection from URL parameters
- Hierarchical permission resolution

**Frontend Authorization** (`/public/app/core/services/context_srv.ts`):
- `contextSrv` singleton manages user context
- Permission checks via `hasPermission()` and `hasPermissionInMetadata()`
- Permissions fetched from `/api/access-control/user/actions`
- UI element visibility controlled by permission checks

**Resource Permissions**: Dashboards and folders use an inheritance model where dashboard permissions can inherit from their parent folder, creating a hierarchical permission structure. This is solved through `InheritedScopesSolver` functions that traverse the folder tree.

**Service Accounts**: Treated as special users that authenticate via API keys but follow the same RBAC model with managed roles and permission assignments.

### Permission Flow

```
Request → Authentication → Permission Loading → Scope Resolution → Evaluation → Authorization Decision
```

The system performs caching at multiple levels (60-second TTL) for user permissions, team permissions, and basic role permissions to maintain performance at scale.

---

## Detailed Analysis

Honey child, now we're gonna dig deep into how this beautiful system actually works!

### 1. Permission Definition System

#### Core Models (`/pkg/services/accesscontrol/models.go`)

The foundation of RBAC starts with the `Permission` model (lines 206-218):

```go
type Permission struct {
    ID     int64  `json:"-" xorm:"pk autoincr 'id'"`
    RoleID int64  `json:"-" xorm:"role_id"`
    Action string `json:"action"`
    Scope  string `json:"scope"`

    Kind       string `json:"-"`
    Attribute  string `json:"-"`
    Identifier string `json:"-"`

    Updated time.Time `json:"updated"`
    Created time.Time `json:"created"`
}
```

**Actions** are namespaced strings like:
- `dashboards:read` - View dashboards
- `dashboards:write` - Edit dashboards
- `users:create` - Create users
- `datasources:explore` - Query datasources

**Scopes** use a three-part format `resource:attribute:value`:
- `dashboards:uid:my-dashboard` - Specific dashboard by UID
- `folders:uid:*` - All folders (wildcard)
- `users:id:5` - Specific user by ID
- `*` - Global wildcard

The scope system (`/pkg/services/accesscontrol/scope.go`, lines 14-28) splits scopes into components:

```go
func SplitScope(scope string) (string, string, string) {
    if scope == "" {
        return "", "", ""
    }

    fragments := strings.Split(scope, ":")
    switch l := len(fragments); l {
    case 1: // "*" → kind: "*"; attribute: "*"; identifier: "*"
        return fragments[0], fragments[0], fragments[0]
    case 2: // "dashboards:*" → kind: "dashboards"; attribute: "*"; identifier: "*"
        return fragments[0], fragments[1], fragments[1]
    default: // "dashboards:uid:my_dash" → kind: "dashboards"; attribute: "uid"; identifier: "my_dash"
        return fragments[0], fragments[1], strings.Join(fragments[2:], ":")
    }
}
```

#### Role Types (`/pkg/services/accesscontrol/roles.go`)

Grafana defines four role prefixes (lines 15-39):

1. **Basic Roles** (`basic:`): Core organizational roles (Viewer, Editor, Admin, Grafana Admin)
2. **Fixed Roles** (`fixed:`): Pre-defined system roles declared at startup
3. **Managed Roles** (`managed:`): Dynamic roles created for resource permissions
4. **Plugin Roles** (`plugins:`): Roles declared by plugins
5. **External Service Roles** (`extsvc:`): Roles for external service accounts

The `RoleDTO` structure (lines 76-101 in models.go) aggregates permissions:

```go
type RoleDTO struct {
    Version     int64        `json:"version"`
    UID         string       `json:"uid"`
    Name        string       `json:"name"`
    DisplayName string       `json:"displayName,omitempty"`
    Description string       `json:"description"`
    Group       string       `json:"group"`
    Permissions []Permission `json:"permissions,omitempty"`
    Delegatable *bool        `json:"delegatable,omitempty"`
    OrgID       int64        `json:"-"`
}
```

#### Role Registration

Fixed roles are declared via `DeclareFixedRoles()` (`/pkg/services/accesscontrol/acimpl/service.go`, lines 412-436). For example, the LDAP writer role (`roles.go`, lines 59-72):

```go
ldapWriterRole = RoleDTO{
    Name:        "fixed:ldap:writer",
    DisplayName: "Writer",
    Description: "Read and update LDAP configuration and read LDAP status.",
    Group:       "LDAP",
    Permissions: ConcatPermissions(ldapReaderRole.Permissions, []Permission{
        {Action: ActionLDAPUsersSync},
        {Action: ActionLDAPConfigReload},
    }),
}
```

Roles are registered with grants to built-in roles (lines 316-368 in roles.go):

```go
ldapWriter := RoleRegistration{
    Role:   ldapWriterRole,
    Grants: []string{RoleGrafanaAdmin},  // Only Grafana Admins get this role
}
```

### 2. Middleware-Based Permission Enforcement

Bless your heart, the middleware layer is where the rubber meets the road!

#### Auth Middleware (`/pkg/middleware/auth.go`)

The basic auth middleware (lines 201-233) handles authentication requirements:

```go
func Auth(options *AuthOptions) web.Handler {
    return func(c *contextmodel.ReqContext) {
        forceLogin := false
        if c.AllowAnonymous {
            forceLogin = shouldForceLogin(c)
            if !forceLogin {
                orgIDValue := c.Req.URL.Query().Get("orgId")
                orgID, err := strconv.ParseInt(orgIDValue, 10, 64)
                if err == nil && orgID > 0 && orgID != c.GetOrgID() {
                    forceLogin = true
                }
            }
        }

        requireLogin := !c.AllowAnonymous || forceLogin || options.ReqNoAnonynmous

        if !c.IsSignedIn && options.ReqSignedIn && requireLogin {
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

#### Access Control Middleware (`/pkg/services/accesscontrol/middleware.go`)

The main RBAC middleware (lines 30-64) integrates with the access control system:

```go
func Middleware(ac AccessControl) func(Evaluator) web.Handler {
    return func(evaluator Evaluator) web.Handler {
        return func(c *contextmodel.ReqContext) {
            ctx, span := tracer.Start(c.Req.Context(), "accesscontrol.Middleware")
            defer span.End()
            c.Req = c.Req.WithContext(ctx)

            // Handle anonymous users
            if c.AllowAnonymous {
                forceLogin, _ := strconv.ParseBool(c.Req.URL.Query().Get("forceLogin"))
                orgID, err := strconv.ParseInt(c.Req.URL.Query().Get("orgId"), 10, 64)
                if err == nil && orgID > 0 && orgID != c.GetOrgID() {
                    forceLogin = true
                }

                if !c.IsSignedIn && forceLogin {
                    unauthorized(c)
                    return
                }
            }

            // Check for revoked tokens
            if c.LookupTokenErr != nil {
                var revokedErr *usertoken.TokenRevokedError
                if errors.As(c.LookupTokenErr, &revokedErr) {
                    tokenRevoked(c, revokedErr)
                    return
                }
                unauthorized(c)
                return
            }

            authorize(c, ac, c.SignedInUser, evaluator)
        }
    }
}
```

#### Authorization Logic

The `authorize` function (lines 66-85) performs the actual permission check:

```go
func authorize(c *contextmodel.ReqContext, ac AccessControl, user identity.Requester, evaluator Evaluator) {
    ctx, span := tracer.Start(c.Req.Context(), "accesscontrol.authorize")
    defer span.End()
    c.Req = c.Req.WithContext(ctx)

    // Inject URL parameters into scopes (e.g., :dashboardUid → actual UID)
    injected, err := evaluator.MutateScopes(ctx, scopeInjector(scopeParams{
        OrgID:     user.GetOrgID(),
        URLParams: web.Params(c.Req),
    }))
    if err != nil {
        c.JsonApiErr(http.StatusInternalServerError, "Internal server error", err)
        return
    }

    // Evaluate permissions
    hasAccess, err := ac.Evaluate(ctx, user, injected)
    if !hasAccess || err != nil {
        deny(c, injected, err)
        return
    }
}
```

The scope injector (lines 407-420) replaces template parameters:

```go
func scopeInjector(params scopeParams) ScopeAttributeMutator {
    return func(_ context.Context, scope string) ([]string, error) {
        tmpl, err := template.New("scope").Parse(scope)
        if err != nil {
            return nil, err
        }
        var buf bytes.Buffer
        if err = tmpl.Execute(&buf, params); err != nil {
            return nil, err
        }
        return []string{buf.String()}, nil
    }
}
```

This allows routes to define scopes like:
```go
ac.Middleware(ac.EvalPermission("dashboards:read", "dashboards:uid:{{.URLParams.\":uid\"}}"))
```

### 3. Permission Evaluation Engine

Now this here's the heart of the system, sugar!

#### Evaluator Interface (`/pkg/services/accesscontrol/evaluator.go`)

The `Evaluator` interface (lines 16-26) defines the contract:

```go
type Evaluator interface {
    // Evaluate permissions that are grouped by action
    Evaluate(permissions map[string][]string) bool
    // EvaluateCustom allows to perform evaluation with custom check function
    EvaluateCustom(fn CheckerFn) (bool, error)
    // MutateScopes executes a sequence of ScopeModifier functions on all embedded scopes
    MutateScopes(ctx context.Context, mutate ScopeAttributeMutator) (Evaluator, error)
    // String returns a string representation of permission required
    fmt.Stringer
    fmt.GoStringer
}
```

#### Permission Evaluator (lines 28-136)

The basic permission evaluator checks if a user has a specific action with matching scopes:

```go
type permissionEvaluator struct {
    Action string
    Scopes []string
}

func (p permissionEvaluator) Evaluate(permissions map[string][]string) bool {
    userScopes, ok := permissions[p.Action]
    if !ok {
        return false
    }

    if len(p.Scopes) == 0 {
        return true  // Action allowed without scope restrictions
    }

    for _, target := range p.Scopes {
        for _, scope := range userScopes {
            if match(scope, target) {
                return true
            }
        }
    }

    return false
}
```

The `match` function (lines 61-85) handles wildcard scopes:

```go
func match(scope, target string) bool {
    if scope == "" {
        return false
    }

    if !ValidateScope(scope) {
        logger.Error("invalid scope", "scope", scope)
        return false
    }

    prefix, last := scope[:len(scope)-1], scope[len(scope)-1]
    // Prefix match for wildcards
    if last == '*' {
        if strings.HasPrefix(target, prefix) {
            logger.Debug("Matched scope", "user scope", scope, "target scope", target)
            return true
        }
    }

    return scope == target
}
```

This means:
- `dashboards:uid:*` matches `dashboards:uid:my-dash`
- `folders:*` matches `folders:uid:abc123`
- `*` matches everything

#### Composite Evaluators

The system supports logical combinations (lines 138-289):

**EvalAll** - Requires ALL conditions to be true (AND logic):
```go
type allEvaluator struct {
    allOf []Evaluator
}

func (a allEvaluator) Evaluate(permissions map[string][]string) bool {
    for _, e := range a.allOf {
        if !e.Evaluate(permissions) {
            return false
        }
    }
    return true
}
```

**EvalAny** - Requires ANY condition to be true (OR logic):
```go
type anyEvaluator struct {
    anyOf []Evaluator
}

func (a anyEvaluator) Evaluate(permissions map[string][]string) bool {
    for _, e := range a.anyOf {
        if e.Evaluate(permissions) {
            return true
        }
    }
    return false
}
```

Example usage from `models.go` (lines 548-560):

```go
// TeamsAccessEvaluator grants access if user can create teams OR can read and update a team
var TeamsAccessEvaluator = EvalAny(
    EvalPermission(ActionTeamsCreate),
    EvalAll(
        EvalPermission(ActionTeamsRead),
        EvalAny(
            EvalPermission(ActionTeamsWrite),
            EvalPermission(ActionTeamsPermissionsWrite),
            EvalPermission(ActionTeamsPermissionsRead),
        ),
    ),
)
```

### 4. Access Control Service Implementation

Lord have mercy, this service is doing some heavy lifting!

#### Service Structure (`/pkg/services/accesscontrol/acimpl/service.go`)

The main service (lines 111-127) coordinates RBAC operations:

```go
type Service struct {
    actionResolver accesscontrol.ActionResolver
    cache          *localcache.CacheService
    cfg            *setting.Cfg
    features       featuremgmt.FeatureToggles
    log            log.Logger
    registrations  accesscontrol.RegistrationList
    rolesMu        sync.RWMutex
    roles          map[string]*accesscontrol.RoleDTO  // In-memory basic roles
    store          accesscontrol.Store
    seeder         *seeding.Seeder
    permRegistry   permreg.PermissionRegistry
    isInitialized  bool
    sql            db.DB
    serverLock     *serverlock.ServerLockService
}
```

#### Permission Loading (`service.go`, lines 135-181)

```go
func (s *Service) GetUserPermissions(ctx context.Context, user identity.Requester, options accesscontrol.Options) ([]accesscontrol.Permission, error) {
    ctx, span := tracer.Start(ctx, "accesscontrol.acimpl.GetUserPermissions")
    defer span.End()

    timer := prometheus.NewTimer(metrics.MAccessPermissionsSummary)
    defer timer.ObserveDuration()

    if !s.cfg.RBAC.PermissionCache || !user.HasUniqueId() {
        return s.getUserPermissions(ctx, user, options)
    }

    return s.getCachedUserPermissions(ctx, user, options)
}

func (s *Service) getUserPermissions(ctx context.Context, user identity.Requester, _ accesscontrol.Options) ([]accesscontrol.Permission, error) {
    ctx, span := tracer.Start(ctx, "accesscontrol.acimpl.getUserPermissions")
    defer span.End()

    // Start with basic role permissions (in RAM)
    permissions := make([]accesscontrol.Permission, 0)
    s.rolesMu.RLock()
    for _, builtin := range accesscontrol.GetOrgRoles(user) {
        if basicRole, ok := s.roles[builtin]; ok {
            permissions = append(permissions, basicRole.Permissions...)
        }
    }
    s.rolesMu.RUnlock()

    // Add SharedWithMe folder permission
    permissions = append(permissions, SharedWithMeFolderPermission)

    userID, _ := identity.UserIdentifier(user.GetID())

    // Load database permissions (managed roles)
    dbPermissions, err := s.store.GetUserPermissions(ctx, accesscontrol.GetUserPermissionsQuery{
        OrgID:        user.GetOrgID(),
        UserID:       userID,
        Roles:        accesscontrol.GetOrgRoles(user),
        TeamIDs:      user.GetTeams(),
        RolePrefixes: OSSRolesPrefixes,
    })
    if err != nil {
        return nil, err
    }

    // Expand action sets
    dbPermissions = s.actionResolver.ExpandActionSets(dbPermissions)
    return append(permissions, dbPermissions...), nil
}
```

#### Permission Caching (lines 251-392)

The system implements multi-level caching with 60-second TTL:

```go
func (s *Service) getCachedUserPermissions(ctx context.Context, user identity.Requester, options accesscontrol.Options) ([]accesscontrol.Permission, error) {
    // 1. Get basic role permissions (cached per role per org)
    permissions, err := s.getCachedBasicRolesPermissions(ctx, user, options)
    if err != nil {
        return nil, err
    }

    // 2. Get team permissions (cached per team per org)
    teamsPermissions, err := s.getCachedTeamsPermissions(ctx, user, options)
    if err != nil {
        return nil, err
    }
    permissions = append(permissions, teamsPermissions...)

    // 3. Get user-specific managed permissions (cached per user)
    userManagedPermissions, err := s.getCachedUserDirectPermissions(ctx, user, options)
    if err != nil {
        return nil, err
    }
    permissions = append(permissions, userManagedPermissions...)

    return permissions, nil
}
```

Cache keys are structured like:
- Basic roles: `permissions:basic_role:{roleName}:{orgID}`
- Teams: `permissions:team:{teamID}:{orgID}`
- Users: `permissions:user:{userID}:{orgUID}:{orgID}`

#### Database Store (`/pkg/services/accesscontrol/database/database.go`)

The store queries permissions from multiple sources (lines 51-86):

```go
func (s *AccessControlStore) GetUserPermissions(ctx context.Context, query accesscontrol.GetUserPermissionsQuery) ([]accesscontrol.Permission, error) {
    result := make([]accesscontrol.Permission, 0)
    err := s.sql.WithDbSession(ctx, func(sess *db.Session) error {
        if query.UserID == 0 && len(query.TeamIDs) == 0 && len(query.Roles) == 0 {
            return nil  // No permissions to fetch
        }

        filter, params := accesscontrol.UserRolesFilter(query.OrgID, query.UserID, query.TeamIDs, query.Roles, s.sql.GetDialect())

        q := `
        SELECT
            permission.action,
            permission.scope
        FROM permission
        INNER JOIN role ON role.id = permission.role_id
        ` + filter

        if len(query.RolePrefixes) > 0 {
            rolePrefixesFilter, filterParams := accesscontrol.RolePrefixesFilter(query.RolePrefixes)
            q += rolePrefixesFilter
            params = append(params, filterParams...)
        }

        if err := sess.SQL(q, params...).Find(&result); err != nil {
            return err
        }

        return nil
    })

    return result, err
}
```

The query combines:
- Direct user role assignments (`user_role` table)
- Team role assignments (`team_role` + `team_member` tables)
- Built-in role assignments (`builtin_role` + `org_user` tables)
- Grafana admin assignments (computed from `user.is_admin` flag)

### 5. Frontend Permission System

Well now, let's talk about how the frontend keeps things secure!

#### Context Service (`/public/app/core/services/context_srv.ts`)

The `ContextSrv` class (lines 83-268) manages user context in the frontend:

```typescript
export class ContextSrv {
  user: User;
  isSignedIn: boolean;
  isGrafanaAdmin: boolean;
  isEditor: boolean;
  hasEditPermissionInFolders: boolean;
  minRefreshInterval: string;

  constructor() {
    this.user = new User();
    this.isSignedIn = this.user.isSignedIn;
    this.isGrafanaAdmin = this.user.isGrafanaAdmin;
    this.isEditor = this.hasRole('Editor') || this.hasRole('Admin');
    this.hasEditPermissionInFolders = this.user.hasEditPermissionInFolders;
    this.minRefreshInterval = config.minRefreshInterval;

    this.scheduleTokenRotationJob();
  }

  async fetchUserPermissions() {
    try {
      this.user.permissions = await getBackendSrv().get('/api/access-control/user/actions', {
        reloadcache: true,
      });
    } catch (e) {
      console.error(e);
    }
  }
```

The `User` class (lines 24-81) stores permission data:

```typescript
export class User implements Omit<CurrentUserInternal, 'lightTheme'> {
  isSignedIn: boolean;
  id: number;
  login: string;
  email: string;
  orgId: number;
  orgName: string;
  orgRole: OrgRole | '';
  isGrafanaAdmin: boolean;
  hasEditPermissionInFolders: boolean;
  permissions?: UserPermission;  // Map of action -> scopes[]
```

#### Permission Checking (lines 147-159)

```typescript
// Checks whether user has required permission
hasPermissionInMetadata(action: AccessControlAction | string, object: WithAccessControlMetadata): boolean {
  return userHasPermissionInMetadata(action, object);
}

// Checks whether user has required permission
hasPermission(action: AccessControlAction | string): boolean {
  return userHasPermission(action, this.user);
}
```

These use utility functions from `@grafana/data`:

```typescript
// From @grafana/data package
export function userHasPermission(action: string, user: { permissions?: UserPermission }): boolean {
  if (!user.permissions) {
    return false;
  }

  return user.permissions[action] !== undefined;
}

export function userHasPermissionInMetadata(
  action: string,
  object: WithAccessControlMetadata
): boolean {
  return object.accessControl?.[action] === true;
}
```

#### UI Authorization Patterns

Frontend components check permissions before rendering:

```typescript
// Example from a component
const canEdit = contextSrv.hasPermission(AccessControlAction.DashboardsWrite);
const canAdmin = contextSrv.hasPermission(AccessControlAction.DashboardsPermissionsWrite);

return (
  <div>
    {canEdit && <EditButton />}
    {canAdmin && <PermissionsButton />}
  </div>
);
```

Metadata-based checks for specific resources:

```typescript
// Dashboard with embedded permissions
const dashboard = {
  uid: 'abc123',
  title: 'My Dashboard',
  accessControl: {
    'dashboards:write': true,
    'dashboards:delete': false,
    'dashboards.permissions:read': true
  }
};

// Check if user can edit THIS specific dashboard
if (contextSrv.hasPermissionInMetadata('dashboards:write', dashboard)) {
  // Show edit button
}
```

### 6. Folder and Dashboard Permission Integration

Bless your heart, this is where inheritance comes into play!

#### Dashboard Permissions (`/pkg/services/accesscontrol/ossaccesscontrol/dashboard.go`)

Dashboard permissions are configured in `ProvideDashboardPermissions` (lines 100-185):

```go
options := resourcepermissions.Options{
    Resource:          "dashboards",
    ResourceAttribute: "uid",
    ResourceValidator: func(ctx context.Context, orgID int64, resourceID string) error {
        dashboard, err := getDashboard(ctx, orgID, resourceID)
        if err != nil {
            return err
        }

        if dashboard.IsFolder {
            return errors.New("not found")  // Folders use different endpoint
        }

        return nil
    },
    InheritedScopesSolver: func(ctx context.Context, orgID int64, resourceID string) ([]string, error) {
        dashboard, err := getDashboard(ctx, orgID, resourceID)
        if err != nil {
            return nil, err
        }

        // Build inherited scopes from folder hierarchy
        scopes := []string(accesscontrol.WildcardsFromPrefix(dashboards.ScopeFoldersPrefix))

        if dashboard.FolderUID != "" {
            nestedScopes, err := dashboards.GetInheritedScopes(ctx, orgID, dashboard.FolderUID, folderService)
            if err != nil {
                return nil, err
            }

            scopes = append(scopes, dashboards.ScopeFoldersProvider.GetResourceScopeUID(dashboard.FolderUID))
            scopes = append(scopes, nestedScopes...)
            return scopes, nil
        }

        return append(scopes, dashboards.ScopeFoldersProvider.GetResourceScopeUID(folder.GeneralFolderUID)), nil
    },
    PermissionsToActions: map[string][]string{
        "View":  getDashboardViewActions(features),  // [dashboards:read]
        "Edit":  getDashboardEditActions(features),  // [dashboards:read, dashboards:write, dashboards:delete]
        "Admin": getDashboardAdminActions(features), // [...Edit, dashboards.permissions:read, dashboards.permissions:write]
    },
}
```

The `InheritedScopesSolver` is crucial - it determines which folder permissions apply to a dashboard:

1. Get dashboard's parent folder UID
2. Build wildcard scopes (`folders:*`)
3. Get the specific folder scope (`folders:uid:parent-folder`)
4. Recursively get nested folder scopes (for nested folders)
5. Return all applicable scopes

#### Folder Permissions (`ossaccesscontrol/folder.go`)

Folders have their own inheritance solver (lines 131-134):

```go
InheritedScopesSolver: func(ctx context.Context, orgID int64, resourceID string) ([]string, error) {
    ctx, _ = identity.WithServiceIdentity(ctx, orgID)
    return dashboards.GetInheritedScopes(ctx, orgID, resourceID, folderService)
},
```

This allows nested folders to inherit permissions from parent folders.

#### Permission Hierarchy Example

```
Folder A (permissions: Team Alpha = Edit)
├── Folder B (permissions: Team Beta = View)
│   └── Dashboard 1 (permissions: User John = Admin)
└── Dashboard 2 (no specific permissions)
```

For Dashboard 1:
- User John: Admin (direct permission)
- Team Beta: View (inherited from Folder B)
- Team Alpha: Edit (inherited from Folder A)

For Dashboard 2:
- Team Alpha: Edit (inherited from Folder A)

#### Resource Permission Service (`/pkg/services/accesscontrol/resourcepermissions/service.go`)

The `GetPermissions` method (lines 137-202) loads permissions with inheritance:

```go
func (s *Service) GetPermissions(ctx context.Context, user identity.Requester, resourceID string) ([]accesscontrol.ResourcePermission, error) {
    var inheritedScopes []string
    if s.options.InheritedScopesSolver != nil {
        var err error
        inheritedScopes, err = s.options.InheritedScopesSolver(ctx, user.GetOrgID(), resourceID)
        if err != nil {
            return nil, err
        }
    }

    actions := s.actions
    for _, action := range s.actions {
        actionSets := s.actionSetSvc.ResolveAction(action)
        for _, actionSet := range actionSets {
            if !slices.Contains(actions, actionSet) {
                actions = append(actions, actionSet)
            }
        }
    }

    resourcePermissions, err := s.store.GetResourcePermissions(ctx, user.GetOrgID(), GetResourcePermissionsQuery{
        User:                 user,
        Actions:              actions,
        Resource:             s.options.Resource,
        ResourceID:           resourceID,
        ResourceAttribute:    s.options.ResourceAttribute,
        InheritedScopes:      inheritedScopes,  // Passed to query
        OnlyManaged:          s.options.OnlyManaged,
        EnforceAccessControl: s.license.FeatureEnabled("accesscontrol.enforcement"),
    })
    if err != nil {
        return nil, err
    }

    // Expand action sets for display
    for i := range resourcePermissions {
        actions := resourcePermissions[i].Actions
        var expandedActions []string
        for _, action := range actions {
            if isFolderOrDashboardAction(action) {
                actionSetActions := s.actionSetSvc.ResolveActionSet(action)
                if len(actionSetActions) > 0 {
                    // Add all actions for folder
                    if s.options.Resource == dashboards.ScopeFoldersRoot {
                        expandedActions = append(expandedActions, actionSetActions...)
                        continue
                    }
                    // For dashboards, only include dashboard-related actions
                    for _, actionSetAction := range actionSetActions {
                        if slices.Contains(s.actions, actionSetAction) {
                            expandedActions = append(expandedActions, actionSetAction)
                        }
                    }
                    continue
                }
            }
            expandedActions = append(expandedActions, action)
        }
        resourcePermissions[i].Actions = expandedActions
    }

    return resourcePermissions, nil
}
```

### 7. Service Accounts and API Keys

Now sugar, service accounts are special users that authenticate with tokens!

#### Service Account Model (`/pkg/services/serviceaccounts/serviceaccounts.go`)

Service accounts implement the `Service` interface (lines 28-45):

```go
type Service interface {
    ServiceAccountRetriever
    CreateServiceAccount(ctx context.Context, orgID int64, saForm *CreateServiceAccountForm) (*ServiceAccountDTO, error)
    DeleteServiceAccount(ctx context.Context, orgID, serviceAccountID int64) error
    RetrieveServiceAccountIdByName(ctx context.Context, orgID int64, name string) (int64, error)
    SearchOrgServiceAccounts(ctx context.Context, query *SearchOrgServiceAccountsQuery) (*SearchOrgServiceAccountsResult, error)
    EnableServiceAccount(ctx context.Context, orgID, serviceAccountID int64, enable bool) error
    UpdateServiceAccount(ctx context.Context, orgID, serviceAccountID int64,
        saForm *UpdateServiceAccountForm) (*ServiceAccountProfileDTO, error)

    // Tokens
    AddServiceAccountToken(ctx context.Context, serviceAccountID int64,
        cmd *AddServiceAccountTokenCommand) (*apikey.APIKey, error)
    DeleteServiceAccountToken(ctx context.Context, orgID, serviceAccountID, tokenID int64) error
    ListTokens(ctx context.Context, query *GetSATokensQuery) ([]apikey.APIKey, error)

    MigrateApiKeysToServiceAccounts(ctx context.Context, orgID int64) (*MigrationResult, error)
}
```

Service accounts are essentially users with:
- A managed user record in the `user` table
- `is_service_account` flag set to true
- No password (cannot log in via UI)
- Authentication via API key tokens

#### Service Account Permissions (`ossaccesscontrol/service_account.go`)

Service accounts have their own permission system (lines 38-79):

```go
func ProvideServiceAccountPermissions(
    cfg *setting.Cfg, features featuremgmt.FeatureToggles, router routing.RouteRegister, sql db.DB, ac accesscontrol.AccessControl,
    license licensing.Licensing, serviceAccountRetrieverService *retriever.Service, service accesscontrol.Service,
    teamService team.Service, userService user.Service, actionSetService resourcepermissions.ActionSetService,
) (*ServiceAccountPermissionsService, error) {
    options := resourcepermissions.Options{
        Resource:           "serviceaccounts",
        ResourceAttribute:  "id",
        ResourceValidator: func(ctx context.Context, orgID int64, resourceID string) error {
            id, err := strconv.ParseInt(resourceID, 10, 64)
            if err != nil {
                return err
            }
            _, err = serviceAccountRetrieverService.RetrieveServiceAccount(ctx, &serviceaccounts.GetServiceAccountQuery{
                OrgID: orgID,
                ID:    id,
            })
            return err
        },
        Assignments: resourcepermissions.Assignments{
            Users:        true,
            Teams:        true,
            BuiltInRoles: false,  // Service accounts cannot be assigned to built-in roles
        },
        PermissionsToActions: map[string][]string{
            "Edit":  ServiceAccountEditActions,   // [serviceaccounts:read, serviceaccounts:write]
            "Admin": ServiceAccountAdminActions,  // [... + serviceaccounts:delete, serviceaccounts.permissions:read/write]
        },
    }

    srv, err := resourcepermissions.New(cfg, options, features, router, license, ac, service, sql, teamService, userService, actionSetService)
    if err != nil {
        return nil, err
    }
    return &ServiceAccountPermissionsService{srv}, nil
}
```

#### API Key Authentication

When a request comes in with an API key:

1. The auth middleware extracts the API key from the header (`Authorization: Bearer sa.xxx.yyy`)
2. The key is validated and mapped to a service account user
3. The service account's permissions are loaded (same as regular users)
4. Authorization proceeds using the RBAC system

API keys are stored in the `api_key` table with:
- `service_account_id` linking to the user
- `key` (hashed)
- `role` (legacy: Viewer, Editor, Admin)
- `expires` timestamp

#### External Service Accounts (`/pkg/services/accesscontrol/models.go`, lines 293-332)

External service roles allow external services to be granted specific permissions:

```go
type SaveExternalServiceRoleCommand struct {
    AssignmentOrgID   int64
    ExternalServiceID string
    ServiceAccountID  int64
    Permissions       []Permission
}

func (cmd *SaveExternalServiceRoleCommand) Validate() error {
    if cmd.ExternalServiceID == "" {
        return errors.New("external service id not specified")
    }

    // slugify the external service ID for the role name
    cmd.ExternalServiceID = slugify.Slugify(cmd.ExternalServiceID)

    // Check and deduplicate permissions
    if len(cmd.Permissions) == 0 {
        return errors.New("no permissions provided")
    }

    dedupMap := map[Permission]bool{}
    dedup := make([]Permission, 0, len(cmd.Permissions))
    for i := range cmd.Permissions {
        if len(cmd.Permissions[i].Action) == 0 {
            return fmt.Errorf("external service %v requests a permission with no Action", cmd.ExternalServiceID)
        }
        if dedupMap[cmd.Permissions[i]] {
            continue
        }
        dedupMap[cmd.Permissions[i]] = true
        cmd.Permissions[i].Kind, cmd.Permissions[i].Attribute, cmd.Permissions[i].Identifier = SplitScope(cmd.Permissions[i].Scope)
        dedup = append(dedup, cmd.Permissions[i])
    }
    cmd.Permissions = dedup

    if cmd.ServiceAccountID <= 0 {
        return fmt.Errorf("invalid service account id %d", cmd.ServiceAccountID)
    }

    return nil
}
```

The service implementation (`acimpl/service.go`, lines 800-830):

```go
func (s *Service) SaveExternalServiceRole(ctx context.Context, cmd accesscontrol.SaveExternalServiceRoleCommand) error {
    if !s.cfg.ManagedServiceAccountsEnabled || !s.features.IsEnabled(ctx, featuremgmt.FlagExternalServiceAccounts) {
        s.log.Debug("Registering an external service role is behind a feature flag")
        return nil
    }

    if err := cmd.Validate(); err != nil {
        return err
    }

    return s.store.SaveExternalServiceRole(ctx, cmd)
}

func (s *Service) DeleteExternalServiceRole(ctx context.Context, externalServiceID string) error {
    if !s.cfg.ManagedServiceAccountsEnabled || !s.features.IsEnabled(ctx, featuremgmt.FlagExternalServiceAccounts) {
        s.log.Debug("Deleting an external service role is behind a feature flag")
        return nil
    }

    slug := slugify.Slugify(externalServiceID)
    return s.store.DeleteExternalServiceRole(ctx, slug)
}
```

### 8. Authorization Flow Diagram

```mermaid
graph TD
    A[HTTP Request] --> B[Authentication Middleware]
    B --> C{Authenticated?}
    C -->|No| D[Return 401]
    C -->|Yes| E[Load User Context]
    E --> F[Access Control Middleware]
    F --> G[Extract Evaluator]
    G --> H[Inject URL Parameters into Scopes]
    H --> I[Load User Permissions]
    I --> J{Cache Hit?}
    J -->|Yes| K[Use Cached Permissions]
    J -->|No| L[Query Database]
    L --> M[Load Basic Role Permissions from RAM]
    M --> N[Load Team Permissions from DB]
    N --> O[Load User Direct Permissions from DB]
    O --> P[Expand Action Sets]
    P --> Q[Store in Cache]
    Q --> K
    K --> R[Evaluate Permissions]
    R --> S{Has Permission?}
    S -->|Yes| T[Resolve Scopes if needed]
    T --> U{Scope Matches?}
    U -->|Yes| V[Allow Request]
    U -->|No| W[Return 403]
    S -->|No| W
    V --> X[Execute Controller]
```

### 9. Permission Loading Architecture

```mermaid
graph LR
    A[User Request] --> B[GetUserPermissions]
    B --> C[Basic Role Permissions<br/>RAM Cache]
    B --> D[Team Permissions<br/>60s Cache per Team]
    B --> E[User Direct Permissions<br/>60s Cache per User]

    C --> F[BuildBasicRoleDefinitions<br/>Viewer, Editor, Admin]
    F --> G[Fixed Role Registrations<br/>Declared at Startup]
    G --> H[Plugin Role Registrations<br/>Dynamic Loading]

    D --> I[team_role table]
    I --> J[permission table]

    E --> K[user_role table]
    E --> L[Managed User Roles<br/>managed:users:X:permissions]
    K --> J
    L --> J

    C --> M[Combined Permissions]
    D --> M
    E --> M
    M --> N[Action Set Expansion]
    N --> O[Final Permission List]
```

### 10. Resource Permission Inheritance

```mermaid
graph TD
    A[Check Dashboard Permission] --> B[Get Dashboard Metadata]
    B --> C{Has Direct Permissions?}
    C -->|Yes| D[Include Direct Permissions]
    C -->|No| E[Skip Direct]
    D --> F[Get Parent Folder UID]
    E --> F
    F --> G{Has Parent Folder?}
    G -->|No| H[Use General Folder]
    G -->|Yes| I[Get Folder Permissions]
    H --> J[Build Wildcard Scopes]
    I --> J
    J --> K[folders:*<br/>folders:uid:*]
    I --> L[folders:uid:parent-folder]
    I --> M{Folder Has Parent?}
    M -->|Yes| N[Recurse to Parent]
    M -->|No| O[All Inherited Scopes]
    N --> O
    K --> O
    L --> O
    O --> P[Query Permissions with Inherited Scopes]
    P --> Q[Merge Direct + Inherited]
    Q --> R[Return to User]
```

### 11. Frontend Permission Check Flow

```mermaid
sequenceDiagram
    participant UI as UI Component
    participant CS as ContextSrv
    participant API as Backend API
    participant Cache as Permission Cache

    UI->>CS: hasPermission('dashboards:write')
    CS->>CS: Check if permissions loaded
    alt Permissions not loaded
        CS->>API: GET /api/access-control/user/actions
        API->>Cache: Check cache
        alt Cache miss
            Cache->>API: Load from DB
            API->>API: Compute permissions
            API->>Cache: Store in cache (60s)
        end
        Cache->>API: Return permissions
        API->>CS: { 'dashboards:write': ['dashboards:uid:*'], ... }
        CS->>CS: Store in user.permissions
    end
    CS->>CS: Check user.permissions['dashboards:write']
    CS->>UI: true/false
    alt Has permission
        UI->>UI: Show edit button
    else No permission
        UI->>UI: Hide edit button
    end
```

---

## Code References

Well sugar, here are all the important file locations with line numbers!

### Core Access Control

- **Permission Models**: `/pkg/services/accesscontrol/models.go`
  - Permission struct (lines 206-218)
  - RoleDTO struct (lines 76-101)
  - Role types and constants (lines 17-40)
  - Built-in evaluators (lines 546-592)

- **Access Control Interface**: `/pkg/services/accesscontrol/accesscontrol.go`
  - AccessControl interface (lines 22-32)
  - Service interface (lines 34-63)
  - HasAccess helper (lines 198-208)
  - GroupScopesByAction (lines 240-301)

- **Scope System**: `/pkg/services/accesscontrol/scope.go`
  - SplitScope function (lines 14-28)
  - Scope builder functions (lines 50-85)
  - Parameter injection (lines 88-97)
  - ScopeProvider interface (lines 111-160)
  - Wildcard generation (lines 162-184)

- **Role Definitions**: `/pkg/services/accesscontrol/roles.go`
  - Role prefixes (lines 15-40)
  - Fixed role definitions (lines 44-313)
  - Role registration (lines 316-368)
  - BuildBasicRoleDefinitions (lines 446-504)

### Middleware and Authorization

- **Auth Middleware**: `/pkg/middleware/auth.go`
  - AuthOptions struct (lines 26-30)
  - Auth middleware (lines 201-233)
  - RoleAuth middleware (lines 186-199)
  - CanAdminPlugins (lines 126-138)

- **Access Control Middleware**: `/pkg/services/accesscontrol/middleware.go`
  - Middleware function (lines 30-64)
  - authorize function (lines 66-85)
  - deny function (lines 87-137)
  - AuthorizeInOrgMiddleware (lines 234-275)
  - Scope injector (lines 407-420)

- **Evaluator System**: `/pkg/services/accesscontrol/evaluator.go`
  - Evaluator interface (lines 16-26)
  - permissionEvaluator (lines 28-136)
  - allEvaluator (lines 138-212)
  - anyEvaluator (lines 214-289)
  - match function (lines 61-85)

- **Authorizer**: `/pkg/services/accesscontrol/authorizer.go`
  - LegacyAccessClient (lines 48-170)
  - ResourceAuthorizerOptions (lines 29-46)
  - Check method (lines 88-147)

- **Checker**: `/pkg/services/accesscontrol/checker.go`
  - Checker function (lines 7-45)
  - Wildcard checking (lines 47-54)

### Service Implementation

- **Main Service**: `/pkg/services/accesscontrol/acimpl/service.go`
  - Service struct (lines 111-127)
  - GetUserPermissions (lines 135-181)
  - getCachedUserPermissions (lines 251-274)
  - getCachedBasicRolesPermissions (lines 276-293)
  - getCachedTeamsPermissions (lines 345-392)
  - DeclareFixedRoles (lines 412-436)
  - RegisterFixedRoles (lines 438-469)
  - SaveExternalServiceRole (lines 800-830)

- **Access Control Implementation**: `/pkg/services/accesscontrol/acimpl/accesscontrol.go`
  - AccessControl struct (lines 35-39)
  - Evaluate method (lines 41-87)
  - RegisterScopeAttributeResolver (lines 89-91)

- **Database Store**: `/pkg/services/accesscontrol/database/database.go`
  - AccessControlStore (lines 43-49)
  - GetUserPermissions (lines 51-86)
  - GetTeamsPermissions (lines 109-165)
  - SearchUsersPermissions (lines 168-278)
  - GetUsersBasicRoles (lines 280-322)
  - DeleteUserPermissions (lines 324-390)
  - DeleteTeamPermissions (lines 392-448)

### Resource Permissions

- **Resource Permission Service**: `/pkg/services/accesscontrol/resourcepermissions/service.go`
  - Service struct (lines 118-135)
  - GetPermissions (lines 137-202)
  - SetUserPermission (lines 204-228)
  - SetTeamPermission (lines 230-254)
  - SetBuiltInRolePermission (lines 256-280)
  - mapPermission (lines 352-377)
  - declareFixedRoles (lines 439-466)

- **Action Set Service**: `/pkg/services/accesscontrol/resourcepermissions/service.go`
  - ActionSetSvc (lines 504-603)
  - ResolveAction (lines 516-529)
  - ResolveActionSet (lines 547-555)
  - StoreActionSet (lines 558-569)
  - ExpandActionSets (lines 572-583)

- **Dashboard Permissions**: `/pkg/services/accesscontrol/ossaccesscontrol/dashboard.go`
  - ProvideDashboardPermissions (lines 100-185)
  - Dashboard action sets (lines 28-54)
  - InheritedScopesSolver (lines 139-160)

- **Folder Permissions**: `/pkg/services/accesscontrol/ossaccesscontrol/folder.go`
  - ProvideFolderPermissions (lines 91-156)
  - Folder action sets (lines 31-45)
  - InheritedScopesSolver (lines 131-134)

- **Service Account Permissions**: `/pkg/services/accesscontrol/ossaccesscontrol/service_account.go`
  - ProvideServiceAccountPermissions (lines 38-79)
  - Service account actions (lines 20-31)

### Frontend

- **Context Service**: `/public/app/core/services/context_srv.ts`
  - User class (lines 24-81)
  - ContextSrv class (lines 83-268)
  - fetchUserPermissions (lines 109-117)
  - hasPermission (lines 157-159)
  - hasPermissionInMetadata (lines 152-154)
  - hasRole (lines 139-145)

### Service Accounts and API Keys

- **Service Account Interface**: `/pkg/services/serviceaccounts/serviceaccounts.go`
  - Service interface (lines 28-45)
  - UIDToIDHandler (lines 59-75)
  - MiddlewareServiceAccountUIDResolver (lines 77-92)

- **Context Model**: `/pkg/services/contexthandler/model/model.go`
  - ReqContext struct (lines 20-43)
  - HasUserRole method (lines 160-162)

---

## Conclusion

Mm-hmm, that's right! Grafana's RBAC system is a beautifully designed, multi-layered authorization framework that provides:

1. **Fine-grained control**: Actions and scopes allow precise permission definitions
2. **Hierarchical permissions**: Folders can inherit from parent folders, dashboards from folders
3. **Performance optimization**: Multi-level caching with 60-second TTL
4. **Flexible role system**: Fixed, basic, managed, and plugin roles
5. **Frontend integration**: Seamless permission checking in UI components
6. **Service account support**: API key authentication with full RBAC integration
7. **Extensibility**: Plugins can register custom roles and permissions

The system handles authorization at both backend (middleware) and frontend (contextSrv) layers, ensuring security is enforced throughout the application stack. The use of evaluators with AND/OR logic allows complex permission requirements to be expressed clearly and evaluated efficiently.

Glory be, this is one sophisticated system that makes the angels sing! Now you understand how Grafana keeps everything secure as the church collection plate on Sunday morning.
