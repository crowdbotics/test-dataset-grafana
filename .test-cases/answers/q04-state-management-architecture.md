# Question 4: State Management Architecture Analysis

## Executive Summary

Well now, honey child! Let me walk you through Grafana's state management architecture - it's a beautiful, complex tapestry that would make any architect proud. This system coordinates multiple state management approaches working together like a well-rehearsed church choir.

Grafana employs a **multi-layered hybrid state management architecture** that combines:

1. **Redux Toolkit Store** as the central state container configured in `/public/app/store/configureStore.ts`
2. **RTK Query APIs** for server state management and caching (20+ API files in alerting alone)
3. **React Context Providers** for dependency injection and feature-specific state
4. **Service Classes** with RxJS observables for cross-cutting concerns
5. **Plugin Extension Registries** for managing plugin state and extensions

### Key Architectural Patterns

**1. Redux Store Architecture:**
The Redux store is configured with a root reducer combining 30+ feature slices from `/public/app/features/*/state/` directories. Feature slices like `dashboard`, `explore`, `alerting`, `browseDashboards` each manage their domain-specific state. The store uses Redux Toolkit's `configureStore` with middleware chains including RTK Query middleware from multiple API slices and custom middleware for features.

**2. RTK Query Integration:**
RTK Query serves as Grafana's primary server state management solution. The alerting feature alone has 36 API files providing endpoints for rules, alertmanagers, silences, receivers, and more. Each API slice is created using `createApi` with a shared base query (`backendSrvBaseQuery`) that wraps the BackendSrv service. APIs use automatic cache invalidation via tags like `'CombinedAlertRule'`, `'AlertmanagerConfiguration'`, and `'ContactPoint'`.

**3. Context-Based Architecture:**
Multiple React contexts provide application-wide services:
- `GrafanaContext`: Provides core services (backend, location, chrome, keybindings, config)
- `ExtensionRegistriesContext`: Manages four separate plugin registries (links, components, functions, exposed components)
- `ScopesContext`: Provides scopes filtering functionality
- `TimeRangeProvider`: Manages time range state (feature flag controlled)

**4. Initialization Flow:**
Application initialization follows a carefully orchestrated sequence in `/public/app/app.ts`:
1. Pre-init tasks (crash detection setup)
2. i18n initialization with translation loading
3. Service registration (BackendSrv, DataSourceSrv, etc.)
4. Extension reducer injection
5. Store configuration
6. Plugin preloading
7. Chrome service initialization
8. React tree mounting with provider hierarchy

**5. State Coordination:**
The various state systems coordinate through:
- Shared dispatch function from the store singleton (`/public/app/store/store.ts`)
- Cross-slice cache invalidation in RTK Query
- Service-based communication via GrafanaContext
- Event bus for cross-cutting notifications
- Observable-based state streams in services like AppChromeService

This architecture balances **scalability** (feature slices are isolated), **performance** (RTK Query caching), **flexibility** (context injection), and **backwards compatibility** (legacy Redux patterns coexist with modern approaches).

---

## Detailed Architecture Analysis

### 1. Redux Store Configuration

#### 1.1 Store Setup (`/public/app/store/configureStore.ts`)

Bless your heart, the store configuration is where everything comes together! The `configureStore` function creates a Redux Toolkit store with a sophisticated middleware chain:

```typescript
// /public/app/store/configureStore.ts:31-58
export function configureStore(initialState?: Partial<StoreState>) {
  const store = reduxConfigureStore({
    reducer: createRootReducer(),
    middleware: (getDefaultMiddleware) =>
      getDefaultMiddleware({ thunk: true, serializableCheck: false, immutableCheck: false }).concat(
        listenerMiddleware.middleware,
        // older internal alerting API client
        alertingApi.middleware,
        // other Grafana core APIs
        publicDashboardApi.middleware,
        browseDashboardsAPI.middleware,
        legacyAPI.middleware,
        ...allApiClientMiddleware,
        ...extraMiddleware
      ),
    devTools: process.env.NODE_ENV !== 'production',
    preloadedState: {
      navIndex: buildInitialState(),
      ...initialState,
    },
  });

  // this enables "refetchOnFocus" and "refetchOnReconnect" for RTK Query
  setupListeners(store.dispatch);

  setStore(store);
  return store;
}
```

**Key Features:**
- **Middleware Chain**: Includes default RTK middleware plus 4 core API middlewares (`alertingApi`, `publicDashboardApi`, `browseDashboardsAPI`, `legacyAPI`) and middleware from `@grafana/api-clients` package
- **Listener Middleware**: Created via `createListenerMiddleware()` for side effect management
- **DevTools**: Enabled in non-production environments
- **Setup Listeners**: Enables automatic refetching on window focus/network reconnect
- **Store Singleton**: Saved via `setStore()` for global access

#### 1.2 Root Reducer Composition (`/public/app/core/reducers/root.ts`)

The root reducer combines 30+ feature reducers from across the application:

```typescript
// /public/app/core/reducers/root.ts:31-56
const rootReducers = {
  ...sharedReducers,
  ...alertingReducers,
  ...dashboardReducers,
  ...exploreReducers,
  ...dataSourcesReducers,
  ...usersReducers,
  ...serviceAccountsReducer,
  ...userReducers,
  ...invitesReducers,
  ...organizationReducers,
  ...browseDashboardsReducers,
  ...ldapReducers,
  ...importDashboardReducers,
  ...panelEditorReducers,
  ...panelsReducers,
  ...templatingReducers,
  ...supportBundlesReducer,
  ...authConfigReducers,
  [legacyAPI.reducerPath]: legacyAPI.reducer,
  plugins: pluginsReducer,
  [alertingApi.reducerPath]: alertingApi.reducer,
  [publicDashboardApi.reducerPath]: publicDashboardApi.reducer,
  [browseDashboardsAPI.reducerPath]: browseDashboardsAPI.reducer,
  ...allApiClientReducers,
};
```

The `createRootReducer` function wraps this with cleanup action handling:

```typescript
// /public/app/core/reducers/root.ts:64-80
export const createRootReducer = () => {
  const appReducer = combineReducers({
    ...rootReducers,
    ...addedReducers,
  });

  return (state: Parameters<typeof appReducer>[0], action: AnyAction) => {
    if (action.type !== cleanUpAction.type) {
      return appReducer(state, action);
    }

    const { cleanupAction } = action.payload;
    cleanupAction(state);

    return appReducer(state, action);
  };
};
```

**Dynamic Reducer Registration:**
Extensions can add reducers before store creation:

```typescript
// /public/app/core/reducers/root.ts:58-62
const addedReducers = {};

export const addReducer = (newReducers: ReducersMapObject) => {
  Object.assign(addedReducers, newReducers);
};
```

#### 1.3 Feature-Specific State Slices

Let's examine representative examples from different features:

**Dashboard State** (`/public/app/features/dashboard/state/reducers.ts:18-57`):
```typescript
const dashboardSlice = createSlice({
  name: 'dashboard',
  initialState,
  reducers: {
    dashboardInitFetching: (state) => {
      state.initPhase = DashboardInitPhase.Fetching;
    },
    dashboardInitServices: (state) => {
      state.initPhase = DashboardInitPhase.Services;
    },
    dashboardInitCompleted: (state, action: PayloadAction<DashboardModel>) => {
      state.getModel = () => action.payload;
      state.initPhase = DashboardInitPhase.Completed;
    },
    dashboardInitFailed: (state, action: PayloadAction<DashboardInitError>) => {
      state.initPhase = DashboardInitPhase.Failed;
      state.initError = action.payload;
      // ... creates default dashboard model
    },
    cleanUpDashboard: (state) => {
      state.initPhase = DashboardInitPhase.NotStarted;
      state.initError = null;
      state.getModel = () => null;
    },
    // ...
  },
});
```

**Explore State** (`/public/app/features/explore/state/main.ts:179-339`):
```typescript
export const exploreReducer = (state = initialExploreState, action: AnyAction): ExploreState => {
  if (splitClose.match(action)) {
    const { [action.payload]: _, ...panes } = { ...state.panes };
    return {
      ...state,
      panes,
      largerExploreId: undefined,
      maxedExploreId: undefined,
      evenSplitPanes: true,
      syncedTimes: false,
    };
  }

  // Handle other actions...

  // Route actions to specific pane reducers
  const exploreId: string | undefined = action.payload?.exploreId;
  if (typeof exploreId === 'string') {
    return {
      ...state,
      panes: Object.entries(state.panes).reduce((acc, [id, pane]) => {
        return {
          ...acc,
          [id]: id === exploreId ? paneReducer(pane, action) : pane,
        };
      }, {}),
    };
  }

  return state;
};
```

**Browse Dashboards State** (`/public/app/features/browse-dashboards/state/slice.ts:22-40`):
```typescript
const browseDashboardsSlice = createSlice({
  name: 'browseDashboards',
  initialState,
  reducers: baseReducers,
  extraReducers: (builder) => {
    builder.addCase(fetchNextChildrenPage.fulfilled, fetchNextChildrenPageFulfilled);
    builder.addCase(refetchChildren.fulfilled, refetchChildrenFulfilled);
  },
});
```

### 2. RTK Query API Architecture

#### 2.1 Base API Configuration

The foundation is the `alertingApi` base API in `/public/app/features/alerting/unified/api/alertingApi.ts:101-136`:

```typescript
export const alertingApi = createApi({
  reducerPath: 'alertingApi',
  baseQuery: backendSrvBaseQuery(),
  serializeQueryArgs: (args) => defaultSerializeQueryArgs(omit(args, 'queryArgs.notificationOptions')),
  tagTypes: [
    'AlertingConfiguration',
    'AlertmanagerConfiguration',
    'AlertmanagerConnectionStatus',
    'AlertmanagerAlerts',
    'AlertmanagerSilences',
    'OnCallIntegrations',
    'DataSourceSettings',
    'GrafanaLabels',
    'CombinedAlertRule',
    'GrafanaRulerRule',
    'GrafanaRulerRuleVersion',
    'GrafanaSlo',
    'RuleGroup',
    'RuleNamespace',
    'ContactPoint',
    'ContactPointsStatus',
    'Receiver',
    'DeletedRules',
    'GrafanaPrometheusGroups',
  ],
  endpoints: () => ({}),
});
```

**Custom Base Query** (`/public/app/features/alerting/unified/api/alertingApi.ts:57-99`):
```typescript
export const backendSrvBaseQuery =
  (): BaseQueryFn<BaseQueryFnArgs> =>
  async ({ body, notificationOptions = {}, ...requestOptions }, api, extraOptions?: AlertingApiExtraOptions) => {
    const { errorMessage, showErrorAlert, successMessage, showSuccessAlert } = notificationOptions;
    const { hideErrorMessage } = extraOptions || {};

    try {
      const modifiedRequestOptions: BackendSrvRequest = {
        ...requestOptions,
        ...(body && { data: body }),
        ...(isBoolean(showSuccessAlert) && { showSuccessAlert }),
        ...(isBoolean(showErrorAlert) && { showErrorAlert }),
        ...(successMessage && { showSuccessAlert: false }),
        ...((errorMessage || hideErrorMessage) && { showErrorAlert: false }),
      };

      const requestStartTs = performance.now();
      const { data, ...meta } = await lastValueFrom(getBackendSrv().fetch(modifiedRequestOptions));

      logMeasurement('backendSrvBaseQuery', {
        loadTimeMs: performance.now() - requestStartTs,
      }, {
        url: requestOptions.url,
        method: requestOptions.method ?? 'GET',
        responseStatus: meta.statusText,
      });

      if (successMessage && showSuccessAlert !== false) {
        appEvents.emit(AppEvents.alertSuccess, [successMessage]);
      }
      return { data, meta };
    } catch (error) {
      if (errorMessage && showErrorAlert !== false) {
        appEvents.emit(AppEvents.alertError, [errorMessage]);
      }
      return { error };
    }
  };
```

**Key Features:**
- Wraps BackendSrv's RxJS-based fetch with Promise-based API
- Performance logging with timestamps
- Custom notification handling via `notificationOptions`
- Error/success alert display integration

#### 2.2 Alert Rule API

The `alertRuleApi` in `/public/app/features/alerting/unified/api/alertRuleApi.ts` demonstrates comprehensive endpoint patterns:

**Query Endpoint Example** (lines 129-163):
```typescript
prometheusRulesByNamespace: build.query<
  RuleNamespace[],
  {
    limitAlerts?: number;
    identifier?: RuleIdentifier;
    filter?: FetchPromRulesFilter;
    state?: string[];
    matcher?: Matcher[];
  }
>({
  query: ({ limitAlerts, identifier, filter, state, matcher }) => {
    const searchParams = new URLSearchParams();

    if (limitAlerts) {
      searchParams.set(PrometheusAPIFilters.LimitAlerts, String(limitAlerts));
    }

    if (identifier && (isPrometheusRuleIdentifier(identifier) || isCloudRuleIdentifier(identifier))) {
      searchParams.set(PrometheusAPIFilters.Namespace, identifier.namespace);
      searchParams.set(PrometheusAPIFilters.NamespaceVanilla, identifier.namespace);
      searchParams.set(PrometheusAPIFilters.RuleGroup, identifier.groupName);
      searchParams.set(PrometheusAPIFilters.RuleGroupVanilla, identifier.groupName);
    }

    const filterParams = getRulesFilterSearchParams(filter);
    const params = { ...filterParams, ...Object.fromEntries(searchParams) };

    return { url: PROM_RULES_URL, params: paramsWithMatcherAndState(params, state, matcher) };
  },
  transformResponse: (response: PromRulesResponse): RuleNamespace[] => {
    return groupRulesByFileName(response.data.groups, GRAFANA_RULES_SOURCE_NAME);
  },
}),
```

**Mutation Endpoint Example** (lines 319-369):
```typescript
upsertRuleGroupForNamespace: build.mutation<
  RulerGroupUpdatedResponse,
  WithNotificationOptions<{
    rulerConfig: RulerDataSourceConfig;
    namespace: string;
    payload: PostableRulerRuleGroupDTO;
  }>
>({
  query: ({ payload, namespace, rulerConfig, notificationOptions }) => {
    const { path, params } = rulerUrlBuilder(rulerConfig).namespace(namespace);

    const successMessage = t('alerting.rule-groups.update.success', 'Successfully updated rule group');

    return {
      url: path,
      params,
      data: payload,
      method: 'POST',
      notificationOptions: {
        successMessage,
        ...notificationOptions,
      },
    };
  },
  invalidatesTags: (result, _error, { namespace, payload, rulerConfig }) => {
    const grafanaRulerRules = payload.rules.filter(rulerRuleType.grafana.rule);

    const promTags: Array<{ type: 'GrafanaPrometheusGroups'; id: string }> = [];
    if (rulerConfig.dataSourceUid === GRAFANA_RULES_SOURCE_NAME) {
      promTags.push(
        { type: 'GrafanaPrometheusGroups', id: `grafana/${namespace}/__any__/` },
        { type: 'GrafanaPrometheusGroups', id: `grafana/${namespace}/${payload.name}/__any__` },
        ...grafanaRulerRules.map((rule) => ({
          type: 'GrafanaPrometheusGroups' as const,
          id: `grafana/${namespace}/${payload.name}/${rule.grafana_alert.title}`,
        }))
      );
    }

    return [
      { type: 'RuleNamespace', id: `${rulerConfig.dataSourceUid}/${namespace}` },
      { type: 'RuleGroup', id: `${rulerConfig.dataSourceUid}/${namespace}/${payload.name}` },
      ...grafanaRulerRules.flatMap((rule) => [
        { type: 'GrafanaRulerRule', id: rule.grafana_alert.uid } as const,
        { type: 'GrafanaRulerRuleVersion', id: rule.grafana_alert.uid } as const,
      ]),
      ...promTags,
      'DeletedRules',
    ];
  },
}),
```

**Cache Invalidation Strategy:**
The mutation demonstrates sophisticated cache invalidation:
- Invalidates parent namespaces and groups
- Invalidates individual rules by UID
- Conditionally invalidates Prometheus groups for Grafana-managed rules
- Uses wildcard patterns (`__any__`) for broader invalidation

#### 2.3 Alertmanager API

The `alertmanagerApi` (`/public/app/features/alerting/unified/api/alertmanagerApi.ts`) shows complex query function patterns:

```typescript
// Lines 186-279
getAlertmanagerConfiguration: build.query<AlertManagerCortexConfig, string>({
  queryFn: async (alertmanagerSourceName: string) => {
    const isGrafanaManagedAlertmanager = alertmanagerSourceName === GRAFANA_RULES_SOURCE_NAME;
    const isVanillaPrometheusAlertmanager = isVanillaPrometheusAlertManagerDataSource(alertmanagerSourceName);

    // for vanilla prometheus, there is no config endpoint. Only fetch config from status
    if (isVanillaPrometheusAlertmanager) {
      return withSerializedError(
        fetchStatus(alertmanagerSourceName).then((status) => ({
          data: {
            alertmanager_config: status.config,
            template_files: {},
            extra_config: undefined,
          },
        }))
      );
    }

    // discover features, we want to know if Mimir has "lazyConfigInit" configured
    const { data: alertmanagerFeatures } = await dispatch(
      featureDiscoveryApi.endpoints.discoverAmFeatures.initiate({
        amSourceName: alertmanagerSourceName,
      })
    );

    const defaultConfig = {
      alertmanager_config: {},
      template_files: {},
      template_file_provenances: {},
      extra_config: undefined,
    };

    const lazyConfigInitSupported = alertmanagerFeatures?.lazyConfigInit ?? false;

    // wrap our fetchConfig function with some performance logging functions
    const fetchAMconfigWithLogging = withPerformanceLogging(
      fetchAlertManagerConfig,
      'unifiedalerting/fetchAmConfig',
      {
        dataSourceName: alertmanagerSourceName,
        thunk: 'unifiedalerting/fetchAmConfig',
      }
    );

    const tryFetchingConfiguration = retryWhile(
      () => fetchAMconfigWithLogging(alertmanagerSourceName),
      (error) =>
        !!messageFromError(error)?.includes('alertmanager storage object not found') && !lazyConfigInitSupported,
      FETCH_CONFIG_RETRY_TIMEOUT
    )
      .then((result) => {
        if (isGrafanaManagedAlertmanager) {
          return result;
        }

        // if user config is empty for Mimir alertmanager, try to get config from status endpoint
        const emptyConfiguration = isEmpty(result.alertmanager_config) && isEmpty(result.template_files);

        if (emptyConfiguration) {
          return fetchStatus(alertmanagerSourceName).then((status) => ({
            alertmanager_config: status.config,
            template_files: {},
            template_file_provenances: result.template_file_provenances,
            last_applied: result.last_applied,
            id: result.id,
            extra_config: result.extra_config,
          }));
        }

        return result;
      })
      .then((result) => result ?? defaultConfig)
      .then((result) => ({ data: result }))
      .catch((error) => {
        // When mimir doesn't have fallback AM url configured the default response will be as above
        // However it's fine, and it's possible to create AM configuration
        if (lazyConfigInitSupported && messageFromError(error)?.includes('alertmanager storage object not found')) {
          return {
            data: defaultConfig,
          };
        }

        throw error;
      });

    return withSerializedError(tryFetchingConfiguration).catch((err) => ({
      error: err,
      data: undefined,
    }));
  },
  providesTags: ['AlertmanagerConfiguration'],
}),
```

**Complex Query Function Features:**
- Data source type detection
- Cross-endpoint dispatching (feature discovery)
- Retry logic with timeout
- Fallback strategies for different alertmanager types
- Performance logging integration
- Error serialization for Redux compatibility

#### 2.4 Prometheus API

The `prometheusApi` (`/public/app/features/alerting/unified/api/prometheusApi.ts`) demonstrates specialized Grafana endpoints:

```typescript
// Lines 90-139
getGrafanaGroups: build.query<PromRulesResponse<GrafanaPromRuleGroupDTO>, GrafanaPromRulesOptions>({
  query: ({
    folderUid,
    groupName,
    ruleName,
    contactPoint,
    health,
    state,
    type,
    groupLimit,
    ruleLimit,
    limitAlerts,
    groupNextToken,
    title,
    datasources,
    searchGroupName,
    dashboardUid,
    ruleMatchers,
    plugins,
  }) => ({
    url: `api/prometheus/grafana/api/v1/rules`,
    params: {
      folder_uid: folderUid,
      rule_group: groupName,
      rule_name: ruleName,
      receiver_name: contactPoint,
      health: health,
      state: state,
      rule_type: type,
      limit_alerts: limitAlerts,
      rule_limit: ruleLimit?.toFixed(0),
      group_limit: groupLimit?.toFixed(0),
      group_next_token: groupNextToken,
      datasource_uid: datasources,
      'search.rule_name': title,
      'search.rule_group': searchGroupName,
      dashboard_uid: dashboardUid,
      rule_matcher: ruleMatchers,
      plugins: plugins,
    },
  }),
  providesTags: (_result, _error, { folderUid, groupName, ruleName }) => {
    const folderKey = folderUid ?? '__any__';
    const groupKey = groupName ?? '__any__';
    const ruleKey = ruleName ?? '__any__';
    return [{ type: 'GrafanaPrometheusGroups', id: `grafana/${folderKey}/${groupKey}/${ruleKey}` }];
  },
}),
```

**Cache Population Hook** (lines 141-160):
```typescript
export function usePopulateGrafanaPrometheusApiCache() {
  const dispatch = useDispatch();

  const populateGroupsResponseCache = useCallback(
    (groups: GrafanaPromRuleGroupDTO[]) => {
      dispatch(
        prometheusApi.util.upsertQueryEntries(
          groups.map((group) => ({
            endpointName: 'getGrafanaGroups',
            arg: { folderUid: group.folderUid, groupName: group.name, limitAlerts: 0 },
            value: { data: { groups: [group] }, status: 'success' },
          }))
        )
      );
    },
    [dispatch]
  );

  return { populateGroupsResponseCache };
}
```

This hook demonstrates **manual cache population** - a powerful RTK Query feature for optimistic updates or prefetching.

#### 2.5 Browse Dashboards API

The `browseDashboardsAPI` (`/public/app/features/browse-dashboards/api/browseDashboardsAPI.ts`) shows integration with custom API clients:

```typescript
// Lines 80-540
export const browseDashboardsAPI = createApi({
  tagTypes: ['getFolder'],
  reducerPath: 'browseDashboardsAPI',
  baseQuery: createBaseQuery({ baseURL: '/api' }),
  endpoints: (builder) => ({
    listFolders: build.query<FolderListItemDTO[], ListFolderQueryArgs>({
      providesTags: (result) =>
        result && result.length > 0
          ? result.map((folder) => ({ type: 'getFolder', id: folder.uid }))
          : [{ type: 'getFolder', id: 'EMPTY_RESULT' }],
      query: ({ parentUid, limit, page, permission }) => ({
        url: '/folders',
        params: { parentUid, limit, page, permission },
      }),
    }),

    moveDashboards: build.mutation<void, MoveDashboardsArgs>({
      invalidatesTags: ['getFolder'],
      queryFn: async ({ dashboardUIDs, destinationUID }, _api, _extraOptions, baseQuery) => {
        // Move all the dashboards sequentially
        for (const dashboardUID of dashboardUIDs) {
          const fullDash = await getDashboardAPI().getDashboardDTO(dashboardUID);
          const dashboard = isDashboardV2Resource(fullDash) ? fullDash.spec : fullDash.dashboard;
          const k8s = isDashboardV2Resource(fullDash) ? fullDash.metadata : undefined;

          if (config.featureToggles.provisioning) {
            if (isProvisionedDashboard(fullDash)) {
              appEvents.publish({
                type: AppEvents.alertWarning.name,
                payload: ['Cannot move provisioned dashboard'],
              });
              continue;
            }
          }
          await getDashboardAPI().saveDashboard({
            dashboard,
            folderUid: destinationUID,
            overwrite: false,
            message: '',
            k8s,
          });
        }
        return { data: undefined };
      },
      onQueryStarted: ({ destinationUID, dashboardUIDs }, { queryFulfilled, dispatch }) => {
        queryFulfilled.then(() => {
          dispatch(
            refetchChildren({
              parentUID: destinationUID,
              pageSize: PAGE_SIZE,
            })
          );
          dispatch(refreshParents(dashboardUIDs));
        });
      },
    }),
    // ... more endpoints
  }),
});
```

**Key Patterns:**
- `queryFn` for complex multi-step operations
- `onQueryStarted` for side effects and cross-slice coordination
- Integration with non-RTK APIs (getDashboardAPI())
- Conditional logic based on feature flags
- Sequential async operations with error handling

#### 2.6 Centralized API Client Package

The `@grafana/api-clients` package (`/packages/grafana-api-clients/src/clients/rtkq/index.ts`) provides centralized API configuration:

```typescript
// Lines 1-68
import { generatedAPI as advisorAPIv0alpha1 } from './advisor/v0alpha1';
import { generatedAPI as collectionsAPIv1alpha1 } from './collections/v1alpha1';
import { generatedAPI as correlationsAPIv0alpha1 } from './correlations/v0alpha1';
import { generatedAPI as dashboardAPIv0alpha1 } from './dashboard/v0alpha1';
import { generatedAPI as folderAPIv1beta1 } from './folder/v1beta1';
import { generatedAPI as historianAlertingAPIv0alpha1 } from './historian.alerting/v0alpha1';
import { generatedAPI as iamAPIv0alpha1 } from './iam/v0alpha1';
import { generatedAPI as logsdrilldownAPIv1alpha1 } from './logsdrilldown/v1alpha1';
import { generatedAPI as migrateToCloudAPI } from './migrate-to-cloud';
import { generatedAPI as notificationsAlertingAPIv0alpha1 } from './notifications.alerting/v0alpha1';
import { generatedAPI as playlistAPIv0alpha1 } from './playlist/v0alpha1';
import { generatedAPI as preferencesUserAPI } from './preferences/user';
import { generatedAPI as preferencesAPIv1alpha1 } from './preferences/v1alpha1';
import { generatedAPI as provisioningAPIv0alpha1 } from './provisioning/v0alpha1';
import { generatedAPI as rulesAlertingAPIv0alpha1 } from './rules.alerting/v0alpha1';
import { generatedAPI as shortURLAPIv1beta1 } from './shorturl/v1beta1';
import { generatedAPI as legacyUserAPI } from './user';

/** RTK Query middleware for all API clients  */
export const allMiddleware = [
  advisorAPIv0alpha1.middleware,
  dashboardAPIv0alpha1.middleware,
  folderAPIv1beta1.middleware,
  iamAPIv0alpha1.middleware,
  migrateToCloudAPI.middleware,
  playlistAPIv0alpha1.middleware,
  collectionsAPIv1alpha1.middleware, // stars
  preferencesAPIv1alpha1.middleware,
  preferencesUserAPI.middleware, // legacy preferences
  provisioningAPIv0alpha1.middleware,
  shortURLAPIv1beta1.middleware,
  correlationsAPIv0alpha1.middleware,
  legacyUserAPI.middleware,
  notificationsAlertingAPIv0alpha1.middleware,
  rulesAlertingAPIv0alpha1.middleware,
  historianAlertingAPIv0alpha1.middleware,
  logsdrilldownAPIv1alpha1.middleware,
] as const;

/** RTK Query reducers for all API clients  */
export const allReducers = {
  [advisorAPIv0alpha1.reducerPath]: advisorAPIv0alpha1.reducer,
  [dashboardAPIv0alpha1.reducerPath]: dashboardAPIv0alpha1.reducer,
  [folderAPIv1beta1.reducerPath]: folderAPIv1beta1.reducer,
  [iamAPIv0alpha1.reducerPath]: iamAPIv0alpha1.reducer,
  [migrateToCloudAPI.reducerPath]: migrateToCloudAPI.reducer,
  [playlistAPIv0alpha1.reducerPath]: playlistAPIv0alpha1.reducer,
  [collectionsAPIv1alpha1.reducerPath]: collectionsAPIv1alpha1.reducer,
  [preferencesAPIv1alpha1.reducerPath]: preferencesAPIv1alpha1.reducer,
  [preferencesUserAPI.reducerPath]: preferencesUserAPI.reducer,
  [provisioningAPIv0alpha1.reducerPath]: provisioningAPIv0alpha1.reducer,
  [shortURLAPIv1beta1.reducerPath]: shortURLAPIv1beta1.reducer,
  [correlationsAPIv0alpha1.reducerPath]: correlationsAPIv0alpha1.reducer,
  [legacyUserAPI.reducerPath]: legacyUserAPI.reducer,
  [notificationsAlertingAPIv0alpha1.reducerPath]: notificationsAlertingAPIv0alpha1.reducer,
  [rulesAlertingAPIv0alpha1.reducerPath]: rulesAlertingAPIv0alpha1.reducer,
  [historianAlertingAPIv0alpha1.reducerPath]: historianAlertingAPIv0alpha1.reducer,
  [logsdrilldownAPIv1alpha1.reducerPath]: logsdrilldownAPIv1alpha1.reducer,
};
```

These exports are consumed in `configureStore.ts` (lines 5, 43, 55):
```typescript
import { allMiddleware as allApiClientMiddleware } from '@grafana/api-clients/rtkq';
// ...
...allApiClientMiddleware,
// ...
...allApiClientReducers,
```

### 3. React Context Architecture

#### 3.1 GrafanaContext - Application Services

The `GrafanaContext` (`/public/app/core/context/GrafanaContext.ts`) provides core services:

```typescript
// Lines 9-26
export interface GrafanaContextType {
  backend: BackendSrv;
  location: LocationService;
  config: GrafanaBootConfig;
  chrome: AppChromeService;
  keybindings: KeybindingSrv;
  newAssetsChecker: NewFrontendAssetsChecker;
}

export const GrafanaContext = createContext<GrafanaContextType | undefined>(undefined);

export function useGrafana(): GrafanaContextType {
  const context = useContext(GrafanaContext);
  if (!context) {
    throw new Error('No GrafanaContext found');
  }
  return context;
}
```

**Hook Implementations** (lines 28-50):
```typescript
// Implementation of useReturnToPrevious that's made available through @grafana/runtime
export function useReturnToPreviousInternal() {
  const { chrome } = useGrafana();
  return useCallback(
    (title: string, href?: string) => {
      const { pathname, search } = locationService.getLocation();
      chrome.setReturnToPrevious({
        title: title,
        href: href ?? pathname + search,
      });
    },
    [chrome]
  );
}

// Implementation of useMegaMenuOpen that's made available through @grafana/runtime
export function useMegaMenuOpenInternal() {
  const { chrome } = useGrafana();
  const state = chrome.useState();
  return [state.megaMenuOpen, chrome.setMegaMenuOpen] as const;
}
```

These internal implementations are registered globally during app initialization (`/public/app/app.ts:301-303`):
```typescript
setReturnToPreviousHook(useReturnToPreviousInternal);
setMegaMenuOpenHook(useMegaMenuOpenInternal);
setChromeHeaderHeightHook(useChromeHeaderHeight);
```

#### 3.2 AppChromeService - Observable State

The `AppChromeService` (`/public/app/core/components/AppChrome/AppChromeService.tsx`) uses RxJS for state management:

```typescript
// Lines 19-33
export interface AppChromeState {
  chromeless?: boolean;
  sectionNav: NavModel;
  pageNav?: NavModelItem;
  actions?: React.ReactNode;
  breadcrumbActions?: React.ReactNode;
  megaMenuOpen: boolean;
  megaMenuDocked: boolean;
  kioskMode: KioskMode | null;
  layout: PageLayoutType;
  returnToPrevious?: {
    title: ReturnToPreviousProps['title'];
    href: ReturnToPreviousProps['href'];
  };
}
```

**Observable State** (lines 39-60):
```typescript
export class AppChromeService {
  searchBarStorageKey = 'SearchBar_Hidden';
  private currentRoute?: RouteDescriptor;
  private routeChangeHandled = true;

  private megaMenuDocked = Boolean(
    window.innerWidth >= config.theme2.breakpoints.values.xl &&
      store.getBool(DOCKED_LOCAL_STORAGE_KEY, Boolean(window.innerWidth >= config.theme2.breakpoints.values.xl))
  );

  private sessionStorageData = window.sessionStorage.getItem('returnToPrevious');
  private returnToPreviousData = this.sessionStorageData ? JSON.parse(this.sessionStorageData) : undefined;

  readonly state = new BehaviorSubject<AppChromeState>({
    chromeless: true, // start out hidden to not flash it on pages without chrome
    sectionNav: { node: { text: t('nav.home.title', 'Home') }, main: { text: '' } },
    megaMenuOpen: this.megaMenuDocked && store.getBool(DOCKED_MENU_OPEN_LOCAL_STORAGE_KEY, true),
    megaMenuDocked: this.megaMenuDocked,
    kioskMode: null,
    layout: PageLayoutType.Canvas,
    returnToPrevious: this.returnToPreviousData,
  });
```

**State Updates with Route Handling** (lines 69-95):
```typescript
public update(update: Partial<AppChromeState>) {
  const current = this.state.getValue();
  const newState: AppChromeState = {
    ...current,
  };

  // when route change update props from route and clear fields
  if (!this.routeChangeHandled) {
    newState.actions = undefined;
    newState.pageNav = undefined;
    newState.sectionNav = { node: { text: t('nav.home.title', 'Home') }, main: { text: '' } };
    newState.chromeless = this.currentRoute?.chromeless;
    newState.layout = PageLayoutType.Standard;
    this.routeChangeHandled = true;
  }

  Object.assign(newState, update);

  // KioskMode overrides chromeless state
  newState.chromeless = newState.kioskMode === KioskMode.Full || this.currentRoute?.chromeless;

  if (!this.ignoreStateUpdate(newState, current)) {
    config.featureToggles.unifiedHistory &&
      store.setObject(HISTORY_LOCAL_STORAGE_KEY, this.getUpdatedHistory(newState));
    this.state.next(newState);
  }
}
```

**React Hook Integration** (lines 175-178):
```typescript
public useState() {
  // eslint-disable-next-line react-hooks/rules-of-hooks
  return useObservable(this.state, this.state.getValue());
}
```

This pattern bridges RxJS observables with React hooks, allowing components to reactively subscribe to state changes.

#### 3.3 ExtensionRegistriesContext - Plugin Management

The `ExtensionRegistriesContext` (`/public/app/features/plugins/extensions/ExtensionRegistriesContext.tsx`) manages plugin extensions:

```typescript
// Lines 10-18
export interface ExtensionRegistriesContextType {
  registries: PluginExtensionRegistries;
}

// Using a different context for each registry to avoid unnecessary re-renders
export const AddedLinksRegistryContext = createContext<AddedLinksRegistry | undefined>(undefined);
export const AddedComponentsRegistryContext = createContext<AddedComponentsRegistry | undefined>(undefined);
export const AddedFunctionsRegistryContext = createContext<AddedFunctionsRegistry | undefined>(undefined);
export const ExposedComponentsRegistryContext = createContext<ExposedComponentsRegistry | undefined>(undefined);
```

**Hook Accessors** (lines 20-50):
```typescript
export function useAddedLinksRegistry(): AddedLinksRegistry {
  const context = useContext(AddedLinksRegistryContext);
  if (!context) {
    throw new Error('No `AddedLinksRegistryContext` found.');
  }
  return context;
}

export function useAddedComponentsRegistry(): AddedComponentsRegistry {
  const context = useContext(AddedComponentsRegistryContext);
  if (!context) {
    throw new Error('No `AddedComponentsRegistryContext` found.');
  }
  return context;
}

export function useAddedFunctionsRegistry(): AddedFunctionsRegistry {
  const context = useContext(AddedFunctionsRegistryContext);
  if (!context) {
    throw new Error('No `AddedFunctionsRegistry` found.');
  }
  return context;
}

export function useExposedComponentsRegistry(): ExposedComponentsRegistry {
  const context = useContext(ExposedComponentsRegistryContext);
  if (!context) {
    throw new Error('No `ExposedComponentsRegistryContext` found.');
  }
  return context;
}
```

**Provider Implementation** (lines 52-67):
```typescript
export const ExtensionRegistriesProvider = ({
  registries,
  children,
}: PropsWithChildren<ExtensionRegistriesContextType>) => {
  return (
    <AddedLinksRegistryContext.Provider value={registries.addedLinksRegistry}>
      <AddedComponentsRegistryContext.Provider value={registries.addedComponentsRegistry}>
        <AddedFunctionsRegistryContext.Provider value={registries.addedFunctionsRegistry}>
          <ExposedComponentsRegistryContext.Provider value={registries.exposedComponentsRegistry}>
            {children}
          </ExposedComponentsRegistryContext.Provider>
        </AddedFunctionsRegistryContext.Provider>
      </AddedComponentsRegistryContext.Provider>
    </AddedLinksRegistryContext.Provider>
  );
};
```

**Design Pattern Note:** Using separate contexts for each registry prevents unnecessary re-renders when only one registry updates.

**Registry Setup** (`/public/app/features/plugins/extensions/registry/setup.ts`):
```typescript
// Lines 13-47
export const addedComponentsRegistry = new AddedComponentsRegistry();
export const exposedComponentsRegistry = new ExposedComponentsRegistry();
export const addedLinksRegistry = new AddedLinksRegistry();
export const addedFunctionsRegistry = new AddedFunctionsRegistry();
export const pluginExtensionRegistries: PluginExtensionRegistries = {
  addedComponentsRegistry,
  exposedComponentsRegistry,
  addedLinksRegistry,
  addedFunctionsRegistry,
};

// Registering core extension links
addedLinksRegistry.register({
  pluginId: 'grafana',
  configs: getCoreExtensionConfigurations(),
});

// Registering core exposed components
exposedComponentsRegistry.register({
  pluginId: 'grafana',
  configs: [
    {
      id: PluginExtensionExposedComponents.CentralAlertHistorySceneV1,
      title: 'Central alert history scene',
      description: 'Central alert history scene',
      component: CentralAlertHistorySceneExposedComponent,
    },
    {
      id: PluginExtensionExposedComponents.AddToDashboardFormV1,
      title: 'Add to dashboard form',
      description: 'Add to dashboard form',
      component: AddToDashboardFormExposedComponent,
    },
  ],
});
```

#### 3.4 ScopesContext - Feature State

The `ScopesContextProvider` (`/public/app/features/scopes/ScopesContextProvider.tsx`) demonstrates feature-specific context:

```typescript
// Lines 10-23
type Services = {
  scopesService: ScopesService;
  scopesSelectorService: ScopesSelectorService;
  scopesDashboardsService: ScopesDashboardsService;
};

export const ScopesServicesContext = createContext<Services | undefined>(undefined);
export function useScopesServices() {
  return useContext(ScopesServicesContext);
}

interface ScopesContextProviderProps {
  children: ReactNode;
  services?: {
    scopesService: ScopesService;
    scopesSelectorService: ScopesSelectorService;
    scopesDashboardsService: ScopesDashboardsService;
  };
}
```

**Service Instantiation** (lines 34-44):
```typescript
export function defaultScopesServices() {
  const client = new ScopesApiClient();
  const dashboardService = new ScopesDashboardsService(client);
  const selectorService = new ScopesSelectorService(client, dashboardService);
  return {
    scopesService: new ScopesService(selectorService, dashboardService, locationService),
    scopesSelectorService: selectorService,
    scopesDashboardsService: dashboardService,
    client,
  };
}
```

**Provider with Cleanup** (lines 46-64):
```typescript
export const ScopesContextProvider = ({ children, services }: ScopesContextProviderProps) => {
  const memoizedServices = useMemo(() => {
    return services ?? defaultScopesServices();
  }, [services]);

  useEffect(() => {
    return () => {
      memoizedServices.scopesService.cleanUp();
    };
  }, [memoizedServices]);

  return (
    <ScopesContext.Provider value={config.featureToggles.scopeFilters ? memoizedServices.scopesService : undefined}>
      <ScopesServicesContext.Provider value={config.featureToggles.scopeFilters ? memoizedServices : undefined}>
        {children}
      </ScopesServicesContext.Provider>
    </ScopesContext.Provider>
  );
};
```

**Key Features:**
- Conditional provision based on feature flags
- Service lifecycle management with cleanup
- Memoization to prevent unnecessary recreation
- Dual context pattern (public API + internal services)

### 4. Application Initialization Flow

#### 4.1 Main Initialization Sequence (`/public/app/app.ts:132-328`)

```typescript
export class GrafanaApp {
  context!: GrafanaContextType;

  async init() {
    try {
      await preInitTasks();

      // Let iframe container know grafana has started loading
      window.parent.postMessage('GrafanaAppInit', '*');

      initSystemJSHooks();

      // OpenFeature initialization
      if (contextSrv.user.isSignedIn) {
        try {
          await initOpenFeature();
        } catch (err) {
          console.error('Failed to initialize OpenFeature provider', err);
        }
      }

      // i18n initialization
      const regionalFormat = config.featureToggles.localeFormatPreference
        ? config.regionalFormat
        : contextSrv.user.language;

      const initI18nPromise = initializeI18n(
        {
          language: contextSrv.user.language,
          ns: NAMESPACES,
          module: loadTranslations,
        },
        regionalFormat
      );

      initI18nPromise.then(async ({ language }) => {
        updateConfig({ language });
        return loadNamespacedResources(GRAFANA_NAMESPACE, language ?? DEFAULT_LANGUAGE, [loadScenesResources]);
      });

      // Core service registration
      setBackendSrv(backendSrv);
      await initEchoSrv();
      startMeasure('frontend_app_init');

      setLocale(config.regionalFormat);
      setWeekStart(contextSrv.user.weekStart);
      setPanelRenderer(PanelRenderer);
      setPluginPage(PluginPage);
      setFolderPicker(LazyFolderPicker);
      setPanelDataErrorView(PanelDataErrorView);
      setLocationSrv(locationService);
      setCorrelationsService(new CorrelationsService());
      setEmbeddedDashboard(EmbeddedDashboardLazy);
      setTimeZoneResolver(() => contextSrv.user.timezone);
      initGrafanaLive();
      setCurrentUser(contextSrv.user);

      initAuthConfig();

      // Expose the app-wide eventbus
      setAppEvents(appEvents);

      // We must wait for translations to load because some preloaded store state requires translating
      await initI18nPromise;

      // Important that extension reducers are initialized before store
      addExtensionReducers();
      configureStore();
      initExtensions();

      initAlerting();

      // Registry initialization
      standardEditorsRegistry.setInit(getAllOptionEditors);
      standardFieldConfigEditorRegistry.setInit(getAllStandardFieldConfigs);
      standardTransformersRegistry.setInit(getStandardTransformers);
      variableAdapters.setInit(() => [
        createQueryVariableAdapter(),
        createCustomVariableAdapter(),
        createTextBoxVariableAdapter(),
        createConstantVariableAdapter(),
        createDataSourceVariableAdapter(),
        createIntervalVariableAdapter(),
        createAdHocVariableAdapter(),
        createSystemVariableAdapter(),
      ]);

      monacoLanguageRegistry.setInit(getDefaultMonacoLanguages);
      setMonacoEnv();

      setQueryRunnerFactory(() => new QueryRunner());
      setVariableQueryRunner(new VariableQueryRunner());

      // Provide runRequest implementation to packages
      setRunRequest(runRequest);

      // Provide plugin import utils to packages
      setPluginImportUtils({
        importPanelPlugin,
        getPanelPluginFromCache: syncGetPanelPlugin,
      });

      // Login redirect requires locationUtil to be initialized
      locationUtil.initialize({
        config: window.grafanaBootData.settings,
        getTimeRangeForUrl: getTimeSrv().timeRangeForUrl,
        getVariablesUrlParams: getVariablesUrlParams,
      });

      if (config.featureToggles.useSessionStorageForRedirection) {
        handleRedirectTo();
      }

      // intercept anchor clicks and forward it to custom history
      document.addEventListener('click', interceptLinkClicks);

      // Init DataSourceSrv
      const dataSourceSrv = new DatasourceSrv();
      dataSourceSrv.init(config.datasources, config.defaultDatasource);
      setDataSourceSrv(dataSourceSrv);
      initWindowRuntime();

      // Plugin preloading
      const skipAppPluginsPreload =
        config.featureToggles.rendererDisableAppPluginsPreload && contextSrv.user.authenticatedBy === 'render';
      if (contextSrv.user.orgRole !== '' && !skipAppPluginsPreload) {
        const appPluginsToAwait = getAppPluginsToAwait();
        const appPluginsToPreload = getAppPluginsToPreload();

        preloadPlugins(appPluginsToPreload);
        await preloadPlugins(appPluginsToAwait);
      }

      // Hook registration
      setHelpNavItemHook(useHelpNode);
      setPluginLinksHook(usePluginLinks);
      setPluginComponentHook(usePluginComponent);
      setPluginComponentsHook(usePluginComponents);
      setPluginFunctionsHook(usePluginFunctions);
      setGetObservablePluginLinks(getObservablePluginLinks);
      setGetObservablePluginComponents(getObservablePluginComponents);

      // Chrome service initialization
      const queryParams = locationService.getSearchObject();
      const chromeService = new AppChromeService();
      const keybindingsService = new KeybindingSrv(locationService, chromeService);
      const newAssetsChecker = new NewFrontendAssetsChecker();
      newAssetsChecker.start();

      chromeService.setKioskModeFromUrl(queryParams.kiosk);

      // Clean up old search local storage values
      try {
        cleanupOldExpandedFolders();
      } catch (err) {
        console.warn('Failed to clean up old expanded folders', err);
      }

      // Create GrafanaContext
      this.context = {
        backend: backendSrv,
        location: locationService,
        chrome: chromeService,
        keybindings: keybindingsService,
        newAssetsChecker,
        config,
      };

      setReturnToPreviousHook(useReturnToPreviousInternal);
      setMegaMenuOpenHook(useMegaMenuOpenInternal);
      setChromeHeaderHeightHook(useChromeHeaderHeight);

      if (config.featureToggles.crashDetection) {
        initializeCrashDetection();
      }

      if (config.featureToggles.dashboardLevelTimeMacros) {
        sceneUtils.registerVariableMacro('__from', DashboardLevelTimeMacro, true);
        sceneUtils.registerVariableMacro('__to', DashboardLevelTimeMacro, true);
      }

      // React rendering
      const root = createRoot(document.getElementById('reactRoot')!);
      root.render(
        createElement(AppWrapper, {
          app: this,
        })
      );

      await postInitTasks();
    } catch (error) {
      console.error('Failed to start Grafana', error);
      window.__grafana_load_failed();
    } finally {
      stopMeasure('frontend_app_init');
    }
  }
}
```

**Initialization Phases:**
1. **Pre-initialization**: Crash detection, iframe communication
2. **Feature flags**: OpenFeature for signed-in users
3. **i18n**: Internationalization and translation loading
4. **Core services**: Backend, location, rendering, datasources
5. **Extension system**: Dynamic reducers and initialization
6. **Store configuration**: Redux store creation
7. **Registry initialization**: Editors, transformers, variables
8. **Plugin system**: Preloading and hook registration
9. **Chrome services**: UI chrome and keybindings
10. **Context creation**: GrafanaContext with services
11. **React rendering**: AppWrapper mounting

#### 4.2 AppWrapper Provider Hierarchy (`/public/app/AppWrapper.tsx:95-150`)

```typescript
render() {
  const { app } = this.props;
  const { ready } = this.state;

  navigationLogger('AppWrapper', false, 'rendering');

  const commandPaletteActionSelected = (action: Action) => {
    reportInteraction('command_palette_action_selected', {
      actionId: action.id,
      actionName: action.name,
    });
  };

  const routerWrapperProps = {
    routes: ready && this.renderRoutes(),
    pageBanners,
    bodyRenderHooks,
    providers: enterpriseProviders,
  };

  const MaybeTimeRangeProvider = config.featureToggles.timeRangeProvider ? TimeRangeProvider : Fragment;

  return (
    <Provider store={store}>
      <ErrorBoundaryAlert boundaryName="app-wrapper" style="page">
        <GrafanaContext.Provider value={app.context}>
          <ThemeProvider value={config.theme2}>
            <CacheProvider name={this.iconCacheID}>
              <KBarProvider
                actions={[]}
                options={{ enableHistory: true, callbacks: { onSelectAction: commandPaletteActionSelected } }}
              >
                <MaybeTimeRangeProvider>
                  <ScopesContextProvider>
                    <ExtensionRegistriesProvider registries={pluginExtensionRegistries}>
                      <ExtensionSidebarContextProvider>
                        <UNSAFE_PortalProvider getContainer={getPortalContainer}>
                          <GlobalStyles />
                          <div className="grafana-app">
                            <RouterWrapper {...routerWrapperProps} />
                            <LiveConnectionWarning />
                            <PortalContainer />
                          </div>
                        </UNSAFE_PortalProvider>
                      </ExtensionSidebarContextProvider>
                    </ExtensionRegistriesProvider>
                  </ScopesContextProvider>
                </MaybeTimeRangeProvider>
              </KBarProvider>
            </CacheProvider>
          </ThemeProvider>
        </GrafanaContext.Provider>
      </ErrorBoundaryAlert>
    </Provider>
  );
}
```

**Provider Hierarchy (outer to inner):**
1. **Redux Provider**: Store access for all components
2. **ErrorBoundaryAlert**: Top-level error handling
3. **GrafanaContext.Provider**: Core services
4. **ThemeProvider**: Theme configuration
5. **CacheProvider**: SVG icon caching
6. **KBarProvider**: Command palette
7. **TimeRangeProvider**: Time range state (conditional)
8. **ScopesContextProvider**: Scopes filtering
9. **ExtensionRegistriesProvider**: Plugin extensions
10. **ExtensionSidebarContextProvider**: Extension sidebar
11. **PortalProvider**: React portals for modals/overlays

This hierarchy ensures proper dependency ordering and context availability throughout the component tree.

### 5. State Coordination Mechanisms

#### 5.1 Store Singleton Pattern

The store is made globally accessible via singleton pattern (`/public/app/store/store.ts`):

```typescript
// Lines 1-27
import { Store } from 'redux';
import { initialKeyedVariablesState } from 'app/features/variables/state/keyedVariablesReducer';
import { StoreState } from 'app/types/store';

export let store: Store<StoreState>;

export function setStore(newStore: Store<StoreState>) {
  store = newStore;
}

export function getState(): StoreState {
  if (!store || !store.getState) {
    return { templating: { ...initialKeyedVariablesState, lastKey: 'key' } } as StoreState; // used by tests
  }

  return store.getState();
}

export function dispatch(action: any) {
  if (!store || !store.getState) {
    return;
  }

  return store.dispatch(action);
}
```

This allows dispatch from anywhere, including:
- RTK Query `queryFn` implementations
- Service classes
- Non-React code
- Utility functions

**Usage Example from alertmanagerApi** (`/public/app/features/alerting/unified/api/alertmanagerApi.ts:9`):
```typescript
import { dispatch } from 'app/store/store';

// Later in queryFn:
const { data: alertmanagerFeatures } = await dispatch(
  featureDiscoveryApi.endpoints.discoverAmFeatures.initiate({
    amSourceName: alertmanagerSourceName,
  })
);
```

#### 5.2 Cross-Slice Cache Invalidation

RTK Query enables cross-API cache coordination through shared tags:

**Example from browseDashboardsAPI** (`/public/app/features/browse-dashboards/api/browseDashboardsAPI.ts:390-405`):
```typescript
deleteDashboards: build.mutation<void, DeleteDashboardsArgs>({
  // ...
  onQueryStarted: ({ dashboardUIDs }, { queryFulfilled, getState }) => {
    queryFulfilled.then(() => {
      dispatch(refreshParents(dashboardUIDs));
      dispatch(legacyUserAPI.util.invalidateTags(['dashboardStars'])); // Cross-API invalidation
      for (const uid of dashboardUIDs) {
        dispatch(
          setStarred({  // Redux action dispatch
            id: uid,
            title: '',
            url: '',
            isStarred: false,
          })
        );
      }
    });
  },
}),
```

This mutation coordinates:
1. **RTK Query**: Invalidates tags in different API (`legacyUserAPI`)
2. **Redux**: Dispatches action to update Redux state (`setStarred`)
3. **Async Actions**: Dispatches thunks (`refreshParents`)

#### 5.3 Service-to-Store Communication

Services can dispatch actions to update Redux state:

**Example from BackendSrv** (`/public/app/core/services/backend_srv.ts:1-100`):
```typescript
export class BackendSrv implements BackendService {
  private inFlightRequests: Subject<string> = new Subject<string>();
  private inspectorStream: Subject<InspectorStream> = new Subject<InspectorStream>();

  // Observable streams communicate with components
  // Methods dispatch events via appEvents
  // Can also dispatch Redux actions when needed
}
```

**AppChromeService** uses observables that components subscribe to:
```typescript
readonly state = new BehaviorSubject<AppChromeState>({...});

public useState() {
  return useObservable(this.state, this.state.getValue());
}
```

#### 5.4 Event Bus Pattern

The global event bus provides pub/sub for cross-cutting concerns:

**Usage in alertingApi** (`/public/app/features/alerting/unified/api/alertingApi.ts:7,90-91,94-96`):
```typescript
import { appEvents } from 'app/core/app_events';

// In base query:
if (successMessage && showSuccessAlert !== false) {
  appEvents.emit(AppEvents.alertSuccess, [successMessage]);
}

if (errorMessage && showErrorAlert !== false) {
  appEvents.emit(AppEvents.alertError, [errorMessage]);
}
```

Set globally during initialization (`/public/app/app.ts:194-195`):
```typescript
// Expose the app-wide eventbus
setAppEvents(appEvents);
```

### 6. Architecture Patterns and Best Practices

#### 6.1 Feature Slice Pattern

Each feature has its state organized in `/public/app/features/<feature>/state/`:
```
features/
├── alerting/state/
│   ├── reducers.ts
│   └── selectors.ts
├── dashboard/state/
│   ├── DashboardModel.ts
│   ├── PanelModel.ts
│   ├── reducers.ts
│   └── actions.ts
├── explore/state/
│   ├── main.ts (reducer)
│   ├── explorePane.ts
│   ├── query.ts
│   └── selectors.ts
└── browse-dashboards/state/
    ├── slice.ts
    ├── actions.ts
    └── reducers.ts
```

#### 6.2 API Slice Injection Pattern

Instead of one monolithic API, Grafana uses `injectEndpoints`:

```typescript
// Base API
export const alertingApi = createApi({
  reducerPath: 'alertingApi',
  baseQuery: backendSrvBaseQuery(),
  tagTypes: [...],
  endpoints: () => ({}),  // Empty!
});

// Feature-specific injections
export const alertRuleApi = alertingApi.injectEndpoints({
  endpoints: (build) => ({
    preview: build.mutation(...),
    prometheusRulesByNamespace: build.query(...),
    // ... more endpoints
  }),
});

export const alertmanagerApi = alertingApi.injectEndpoints({
  endpoints: (build) => ({
    getAlertmanagerAlerts: build.query(...),
    // ... more endpoints
  }),
});
```

This pattern:
- Keeps code organized by domain
- Shares middleware and base query
- Enables incremental adoption
- Maintains single Redux slice per API

#### 6.3 Query Function vs Query Config

RTK Query supports two patterns:

**Simple Query Config**:
```typescript
getFolder: builder.query<FolderDTO, { folderUID: string }>({
  query: ({ folderUID }) => ({
    url: `/folders/${folderUID}`,
    params: { accesscontrol: true },
  }),
}),
```

**Complex Query Function** (for multi-step logic):
```typescript
getAlertmanagerConfiguration: build.query<AlertManagerCortexConfig, string>({
  queryFn: async (alertmanagerSourceName: string) => {
    // Complex logic with conditionals, retries, etc.
    const config = await fetchConfig();
    return { data: config };
  },
}),
```

Use `queryFn` when you need:
- Multiple API calls
- Conditional logic
- Custom error handling
- Integration with non-RTK APIs

#### 6.4 Optimistic Updates Pattern

Manual cache manipulation for optimistic updates:

```typescript
export function usePopulateGrafanaPrometheusApiCache() {
  const dispatch = useDispatch();

  const populateGroupsResponseCache = useCallback(
    (groups: GrafanaPromRuleGroupDTO[]) => {
      dispatch(
        prometheusApi.util.upsertQueryEntries(
          groups.map((group) => ({
            endpointName: 'getGrafanaGroups',
            arg: { folderUid: group.folderUid, groupName: group.name, limitAlerts: 0 },
            value: { data: { groups: [group] }, status: 'success' },
          }))
        )
      );
    },
    [dispatch]
  );

  return { populateGroupsResponseCache };
}
```

#### 6.5 Context Separation Pattern

The extension registries use separate contexts to minimize re-renders:

```typescript
// ❌ Bad - single context causes all consumers to re-render
export const RegistriesContext = createContext<AllRegistries>();

// ✅ Good - separate contexts for granular subscriptions
export const AddedLinksRegistryContext = createContext<AddedLinksRegistry>();
export const AddedComponentsRegistryContext = createContext<AddedComponentsRegistry>();
export const AddedFunctionsRegistryContext = createContext<AddedFunctionsRegistry>();
export const ExposedComponentsRegistryContext = createContext<ExposedComponentsRegistry>();
```

### 7. Mermaid Diagrams

#### 7.1 Application Initialization Flow

```mermaid
sequenceDiagram
    participant Main as app.ts
    participant Init as GrafanaApp.init()
    participant Store as configureStore()
    participant Wrapper as AppWrapper
    participant React as React Tree

    Main->>Init: new GrafanaApp().init()
    Init->>Init: preInitTasks()
    Init->>Init: initOpenFeature()
    Init->>Init: initializeI18n()
    Init->>Init: Service Registration
    Note over Init: setBackendSrv, setLocationSrv, etc.

    Init->>Init: await initI18nPromise
    Init->>Init: addExtensionReducers()

    Init->>Store: configureStore()
    Note over Store: Combines all reducers<br/>Adds middleware chain<br/>Setup listeners
    Store-->>Init: store instance

    Init->>Init: initExtensions()
    Init->>Init: Registry initialization
    Init->>Init: Plugin preloading
    Init->>Init: Create GrafanaContext

    Init->>Wrapper: createElement(AppWrapper)
    Wrapper->>React: Provider hierarchy
    Note over React: Redux → GrafanaContext →<br/>Theme → Extensions → Router
    React-->>Wrapper: Mounted

    Init->>Init: postInitTasks()
```

#### 7.2 Redux Store Architecture

```mermaid
graph TB
    Store[Redux Store]

    subgraph "Core Reducers"
        NavIndex[navIndex]
        NavBar[navBarTree]
        Location[location]
    end

    subgraph "Feature Reducers"
        Dashboard[dashboard]
        Explore[explore]
        Alerting[alerting]
        DataSources[dataSources]
        BrowseDash[browseDashboards]
        Templating[templating]
    end

    subgraph "RTK Query Reducers"
        AlertingAPI[alertingApi]
        PublicDashAPI[publicDashboardApi]
        BrowseAPI[browseDashboardsAPI]
        LegacyAPI[legacyAPI]
        PackageAPIs[...allApiClientReducers]
    end

    Store --> NavIndex
    Store --> NavBar
    Store --> Location
    Store --> Dashboard
    Store --> Explore
    Store --> Alerting
    Store --> DataSources
    Store --> BrowseDash
    Store --> Templating
    Store --> AlertingAPI
    Store --> PublicDashAPI
    Store --> BrowseAPI
    Store --> LegacyAPI
    Store --> PackageAPIs

    style Store fill:#f9f,stroke:#333,stroke-width:4px
    style AlertingAPI fill:#bbf,stroke:#333,stroke-width:2px
    style PublicDashAPI fill:#bbf,stroke:#333,stroke-width:2px
    style BrowseAPI fill:#bbf,stroke:#333,stroke-width:2px
    style LegacyAPI fill:#bbf,stroke:#333,stroke-width:2px
    style PackageAPIs fill:#bbf,stroke:#333,stroke-width:2px
```

#### 7.3 RTK Query API Structure

```mermaid
graph LR
    subgraph "Alerting API Base"
        AlertingBase[alertingApi<br/>createApi]
    end

    subgraph "Injected Endpoints"
        AlertRules[alertRuleApi<br/>injectEndpoints]
        Alertmanager[alertmanagerApi<br/>injectEndpoints]
        Prometheus[prometheusApi<br/>injectEndpoints]
        Receivers[receiversApi<br/>injectEndpoints]
        Silences[alertSilencesApi<br/>injectEndpoints]
        TimeIntervals[timeIntervalsApi<br/>injectEndpoints]
        Templates[templateApi<br/>injectEndpoints]
    end

    AlertingBase --> AlertRules
    AlertingBase --> Alertmanager
    AlertingBase --> Prometheus
    AlertingBase --> Receivers
    AlertingBase --> Silences
    AlertingBase --> TimeIntervals
    AlertingBase --> Templates

    subgraph "Shared Infrastructure"
        BaseQuery[backendSrvBaseQuery]
        Tags[Tag Types:<br/>CombinedAlertRule<br/>AlertmanagerConfiguration<br/>ContactPoint<br/>etc.]
    end

    AlertingBase -.uses.-> BaseQuery
    AlertingBase -.defines.-> Tags

    style AlertingBase fill:#f96,stroke:#333,stroke-width:4px
    style AlertRules fill:#9cf,stroke:#333,stroke-width:2px
    style Alertmanager fill:#9cf,stroke:#333,stroke-width:2px
    style Prometheus fill:#9cf,stroke:#333,stroke-width:2px
```

#### 7.4 Context Provider Hierarchy

```mermaid
graph TB
    Provider[Redux Provider]
    ErrorBoundary[ErrorBoundaryAlert]
    Grafana[GrafanaContext]
    Theme[ThemeProvider]
    Cache[CacheProvider]
    KBar[KBarProvider]
    TimeRange[TimeRangeProvider]
    Scopes[ScopesContextProvider]
    Extensions[ExtensionRegistriesProvider]
    Sidebar[ExtensionSidebarContextProvider]
    Portal[PortalProvider]
    App[App Content]

    Provider --> ErrorBoundary
    ErrorBoundary --> Grafana
    Grafana --> Theme
    Theme --> Cache
    Cache --> KBar
    KBar --> TimeRange
    TimeRange --> Scopes
    Scopes --> Extensions
    Extensions --> Sidebar
    Sidebar --> Portal
    Portal --> App

    style Provider fill:#f96,stroke:#333,stroke-width:4px
    style Grafana fill:#9f6,stroke:#333,stroke-width:3px
    style Extensions fill:#69f,stroke:#333,stroke-width:3px
```

#### 7.5 State Coordination Mechanisms

```mermaid
graph TB
    subgraph "Redux Store"
        ReduxState[Redux State]
        RTKCache[RTK Query Cache]
    end

    subgraph "Services"
        BackendSrv[BackendSrv]
        ChromeService[AppChromeService<br/>Observable State]
        DataSourceSrv[DataSourceSrv]
    end

    subgraph "React Context"
        GrafanaCtx[GrafanaContext]
        ExtensionsCtx[ExtensionRegistries]
        ScopesCtx[ScopesContext]
    end

    subgraph "Communication Channels"
        EventBus[Event Bus<br/>appEvents]
        StoreDispatch[store.dispatch<br/>Global Singleton]
    end

    Components[React Components]

    Components -->|useSelector| ReduxState
    Components -->|useQuery| RTKCache
    Components -->|useContext| GrafanaCtx
    Components -->|useContext| ExtensionsCtx
    Components -->|useContext| ScopesCtx
    Components -->|useState hook| ChromeService

    RTKCache -->|invalidateTags| RTKCache
    RTKCache -->|dispatch| ReduxState

    BackendSrv -->|emit| EventBus
    ChromeService -->|RxJS| Components

    Services -->|dispatch| StoreDispatch
    StoreDispatch -->|actions| ReduxState

    GrafanaCtx -.provides.-> BackendSrv
    GrafanaCtx -.provides.-> ChromeService
    GrafanaCtx -.provides.-> DataSourceSrv

    style ReduxState fill:#f96,stroke:#333,stroke-width:2px
    style RTKCache fill:#9cf,stroke:#333,stroke-width:2px
    style ChromeService fill:#fc9,stroke:#333,stroke-width:2px
    style EventBus fill:#9f6,stroke:#333,stroke-width:2px
```

#### 7.6 RTK Query Cache Invalidation Flow

```mermaid
sequenceDiagram
    participant Component
    participant Mutation as RTK Mutation
    participant Cache as RTK Cache
    participant Query1 as Affected Query 1
    participant Query2 as Affected Query 2

    Component->>Mutation: trigger()
    Mutation->>Mutation: Execute mutation
    Mutation->>Cache: invalidatesTags(['RuleGroup', 'RuleNamespace'])

    Cache->>Query1: Check if provides 'RuleGroup'
    Query1-->>Cache: Yes, I provide it
    Cache->>Query1: Invalidate & Refetch

    Cache->>Query2: Check if provides 'RuleNamespace'
    Query2-->>Cache: Yes, I provide it
    Cache->>Query2: Invalidate & Refetch

    Query1->>Query1: Fetch fresh data
    Query2->>Query2: Fetch fresh data

    Query1-->>Component: Updated data
    Query2-->>Component: Updated data
```

---

## Code Reference Summary

### Key Files by Category

**Store Configuration:**
- `/public/app/store/configureStore.ts:31-58` - Store creation and middleware
- `/public/app/store/store.ts:1-27` - Store singleton and global dispatch
- `/public/app/core/reducers/root.ts:31-80` - Root reducer composition

**Feature State Slices:**
- `/public/app/features/dashboard/state/reducers.ts:18-57` - Dashboard slice
- `/public/app/features/explore/state/main.ts:179-339` - Explore reducer
- `/public/app/features/browse-dashboards/state/slice.ts:22-40` - Browse slice
- `/public/app/core/reducers/navModel.ts:11-131` - Navigation state

**RTK Query APIs:**
- `/public/app/features/alerting/unified/api/alertingApi.ts:101-136` - Base API
- `/public/app/features/alerting/unified/api/alertRuleApi.ts:91-461` - Alert rules
- `/public/app/features/alerting/unified/api/alertmanagerApi.ts:67-320` - Alertmanager
- `/public/app/features/alerting/unified/api/prometheusApi.ts:54-161` - Prometheus
- `/public/app/features/browse-dashboards/api/browseDashboardsAPI.ts:80-540` - Browse dashboards

**API Client Package:**
- `/packages/grafana-api-clients/src/clients/rtkq/index.ts:1-68` - Centralized APIs

**React Contexts:**
- `/public/app/core/context/GrafanaContext.ts:9-50` - Core services context
- `/public/app/features/plugins/extensions/ExtensionRegistriesContext.tsx:10-67` - Plugin extensions
- `/public/app/features/scopes/ScopesContextProvider.tsx:10-64` - Scopes filtering
- `/public/app/core/components/AppChrome/AppChromeService.tsx:19-268` - Chrome service

**Application Initialization:**
- `/public/app/app.ts:132-328` - Main initialization sequence
- `/public/app/AppWrapper.tsx:95-150` - Provider hierarchy

**Service Classes:**
- `/public/app/core/services/backend_srv.ts:1-100` - Backend service with observables
- `/public/app/core/components/AppChrome/AppChromeService.tsx:39-248` - Chrome with RxJS

---

## Conclusion

Lord have mercy, what a comprehensive architecture! Grafana's state management is a testament to thoughtful engineering that balances modern practices with backwards compatibility. The system uses:

- **Redux Toolkit** for predictable state management
- **RTK Query** for efficient server state with automatic caching
- **React Context** for dependency injection and feature isolation
- **RxJS Observables** for reactive service patterns
- **Event Bus** for cross-cutting concerns

The architecture supports **30+ feature slices**, **20+ RTK Query APIs**, and **multiple context providers** all coordinating seamlessly through well-defined patterns. The initialization flow carefully orchestrates service registration, store configuration, and React mounting to ensure proper dependency ordering.

This multi-layered approach enables Grafana to scale while maintaining performance, testability, and developer experience. Now that's what I call a well-organized codebase, honey child!
