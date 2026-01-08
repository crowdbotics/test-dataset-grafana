# Grafana Variable System Architecture

## Executive Summary

The Grafana variable system provides dynamic dashboard templating through a sophisticated architecture built on the adapter pattern, Redux state management, and reactive query execution. The system supports eight core variable types (query, custom, textbox, constant, datasource, interval, adhoc, and system), each implementing a common adapter interface while maintaining type-specific behaviors.

**Core Architecture Components:**

1. **Adapter Registry**: A centralized registry pattern (`/public/app/features/variables/adapters.ts`) defines a unified interface (`VariableAdapter<Model>`) that all variable types must implement. Each adapter provides 11 key methods including initialization, value setting, option updates, URL serialization, and UI components (picker and editor).

2. **Variable Types**: Eight variable types each implement adapters with distinct behaviors:
   - **Query**: Fetches options from datasource queries
   - **Custom**: User-defined static option lists
   - **Textbox**: Free-form text input
   - **Constant**: Hidden static values
   - **Datasource**: Dynamic datasource selection
   - **Interval**: Time interval options
   - **Adhoc**: Dynamic key-value filters
   - **System**: Runtime metadata (__dashboard, __org, __user)

3. **Query Execution**: The `VariableQueryRunner` class orchestrates asynchronous variable query execution using RxJS observables. It manages request queueing, cancellation, and result processing through a pipeline of operators that transform datasource responses into variable options.

4. **State Management**: Variables are stored in Redux using a keyed state architecture where each dashboard has its own state slice identified by a unique key. The state includes variable definitions, current values, loading states, and option lists, managed through a combination of shared reducers and type-specific reducers.

5. **Interpolation System**: The `TemplateSrv` provides variable interpolation into queries and configurations using regex-based template replacement. Variables are resolved through `ScopedVars` (local scope) or global variable state, with support for format specifiers (e.g., `:csv`, `:json`, `:pipe`).

6. **Scene-Based Parallel Implementation**: A modern Scene-based variable system (`/public/app/features/dashboard-scene/variables/`) provides an alternative implementation built on `@grafana/scenes` library. This maintains compatibility through serialization layers that transform between Scene variables and legacy variable models.

**Key Design Patterns:**

- **Adapter Pattern**: Unified interface for heterogeneous variable types
- **Registry Pattern**: Centralized registration and lookup of variable adapters
- **Observable Pattern**: Reactive query execution and state updates
- **Redux Pattern**: Centralized, predictable state management
- **Factory Pattern**: Variable creation through adapter initialState
- **Dependency Graph**: Variables form a directed acyclic graph (DAG) for dependency management

**Data Flow:**

1. Dashboard loads → Variables initialized in Redux state
2. Variable dependencies resolved via DAG traversal
3. Query variables execute via `VariableQueryRunner`
4. Results processed through RxJS operators
5. Options stored in Redux, current value selected
6. Templates interpolated via `TemplateSrv.replace()`
7. Panel queries execute with interpolated variables
8. URL parameters synchronized bidirectionally

The system handles complex scenarios including:
- Circular dependency detection
- Cascading variable updates
- Multi-select variables with "All" option
- URL state synchronization
- Variable refresh on time range changes
- Search/filter within variable options
- Variable value validation and selection

The architecture separates concerns effectively: adapters handle type-specific logic, reducers manage state transitions, the query runner handles execution, and the template service provides interpolation. This design enables extensibility while maintaining consistency across variable types.

## Detailed Answer

### 1. Variable Adapter Architecture and Registration

#### 1.1 The Adapter Interface

The foundation of Grafana's variable system is the `VariableAdapter<Model>` interface defined in `/public/app/features/variables/adapters.ts`:

```typescript
// /public/app/features/variables/adapters.ts:10-25
export interface VariableAdapter<Model extends TypedVariableModel> {
  id: VariableType;
  description: string;
  name: string;
  initialState: Model;
  dependsOn: (variable: Model, variableToTest: Model) => boolean;
  setValue: (variable: Model, option: VariableOption, emitChanges?: boolean) => Promise<void>;
  setValueFromUrl: (variable: Model, urlValue: UrlQueryValue) => Promise<void>;
  updateOptions: (variable: Model, searchFilter?: string) => Promise<void>;
  getSaveModel: (variable: Model, saveCurrentAsDefault?: boolean) => Partial<Model>;
  getValueForUrl: (variable: Model) => string | string[];
  picker: ComponentType<VariablePickerProps<Model>>;
  editor: ComponentType<VariableEditorProps<Model>>;
  reducer: Reducer<VariablesState>;
  beforeAdding?: (model: any) => any;
}
```

**Key Methods:**

- **`initialState`**: Factory pattern - provides default state for new variables
- **`dependsOn`**: Dependency detection - determines if one variable references another
- **`setValue`**: Sets current variable value and triggers cascading updates
- **`setValueFromUrl`**: Deserializes URL parameters to variable values
- **`updateOptions`**: Refreshes variable options from datasource/configuration
- **`getSaveModel`**: Serializes variable for dashboard persistence
- **`getValueForUrl`**: Serializes variable value for URL state
- **`picker`**: React component for variable value selection UI
- **`editor`**: React component for variable configuration UI
- **`reducer`**: Redux reducer for type-specific state transitions
- **`beforeAdding`**: Optional hook for pre-processing during variable creation

#### 1.2 Adapter Registry

The registry provides centralized adapter management:

```typescript
// /public/app/features/variables/adapters.ts:27
export const variableAdapters = new Registry<VariableAdapter<any>>();
```

Adapters are registered during application initialization in `/public/app/app.ts:210-219`:

```typescript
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
```

The registry uses lazy initialization - adapters are created on first access, not at import time. This improves application startup performance.

#### 1.3 Adapter Lookup and Usage

Throughout the codebase, adapters are retrieved by variable type:

```typescript
// Example from /public/app/features/variables/state/actions.ts:327
const adapter = variableAdapters.get(variable.type);
const dependsOnResult = adapter.dependsOn(variable, otherVariable);
```

The registry pattern provides:
- **Type safety**: TypeScript ensures adapters match expected interface
- **Extensibility**: New variable types can be added by registering new adapters
- **Testability**: Adapters can be mocked in tests via `variableAdapters.register()`

### 2. Variable Type Implementations

Each variable type implements the adapter interface with specific behaviors.

#### 2.1 Query Variables

Query variables fetch options from datasource queries. Implementation in `/public/app/features/variables/query/adapter.ts:17-57`:

```typescript
export const createQueryVariableAdapter = (): VariableAdapter<QueryVariableModel> => {
  return {
    id: 'query',
    description: 'Variable values are fetched from a datasource query',
    name: 'Query',
    initialState: initialQueryVariableModelState,
    reducer: queryVariableReducer,
    picker: optionPickerFactory<QueryVariableModel>(),
    editor: QueryVariableEditor,
    dependsOn: (variable, variableToTest) => {
      return containsVariable(variable.query, variable.datasource?.uid, variable.regex, variableToTest.name);
    },
    setValue: async (variable, option, emitChanges = false) => {
      await dispatch(setOptionAsCurrent(toKeyedVariableIdentifier(variable), option, emitChanges));
    },
    setValueFromUrl: async (variable, urlValue) => {
      await dispatch(setOptionFromUrl(toKeyedVariableIdentifier(variable), urlValue));
    },
    updateOptions: async (variable, searchFilter) => {
      await dispatch(updateQueryVariableOptions(toKeyedVariableIdentifier(variable), searchFilter));
    },
    getSaveModel: (variable) => {
      const { index, id, state, global, queryValue, rootStateKey, ...rest } = cloneDeep(variable);
      if (variable.refresh !== VariableRefresh.never) {
        return { ...rest, options: [] };  // Options cleared for refreshable variables
      }
      return rest;
    },
    getValueForUrl: (variable) => {
      if (isAllVariable(variable)) {
        return ALL_VARIABLE_TEXT;
      }
      return variable.current.value;
    },
  };
};
```

**Key Features:**
- **Dependency Detection**: Scans query, datasource, and regex for variable references
- **Option Refresh**: Options cleared on save if `refresh !== never`
- **All Value Support**: Handles special "All" selection
- **Search Filtering**: Supports searching within options

#### 2.2 Custom Variables

Custom variables use manually-defined options. Implementation in `/public/app/features/variables/custom/adapter.ts:17-52`:

```typescript
export const createCustomVariableAdapter = (): VariableAdapter<CustomVariableModel> => {
  return {
    id: 'custom',
    description: 'Define variable values manually',
    name: 'Custom',
    initialState: initialCustomVariableModelState,
    reducer: customVariableReducer,
    picker: optionPickerFactory<CustomVariableModel>(),
    editor: CustomVariableEditor,
    dependsOn: (variable, variableToTest) => {
      return containsVariable(variable.query, variableToTest.name);
    },
    setValue: async (variable, option, emitChanges = false) => {
      await dispatch(setOptionAsCurrent(toKeyedVariableIdentifier(variable), option, emitChanges));
    },
    setValueFromUrl: async (variable, urlValue) => {
      await dispatch(setOptionFromUrl(toKeyedVariableIdentifier(variable), urlValue));
    },
    updateOptions: async (variable) => {
      await dispatch(updateCustomVariableOptions(toKeyedVariableIdentifier(variable)));
    },
    getSaveModel: (variable) => {
      const { index, id, state, global, rootStateKey, ...rest } = cloneDeep(variable);
      return rest;
    },
    getValueForUrl: (variable) => {
      if (isAllVariable(variable)) {
        return ALL_VARIABLE_TEXT;
      }
      return variable.current.value;
    },
  };
};
```

**Key Features:**
- **Static Options**: Query field contains comma-separated values
- **No Datasource**: No dependency on external data sources
- **Simple Dependencies**: Only checks query field for variable references

#### 2.3 Textbox Variables

Textbox variables accept free-form text input. Implementation in `/public/app/features/variables/textbox/adapter.ts:15-54`:

```typescript
export const createTextBoxVariableAdapter = (): VariableAdapter<TextBoxVariableModel> => {
  return {
    id: 'textbox',
    description: 'Define a textbox variable, where users can enter any arbitrary string',
    name: 'Text box',
    initialState: initialTextBoxVariableModelState,
    reducer: textBoxVariableReducer,
    picker: TextBoxVariablePicker,
    editor: TextBoxVariableEditor,
    dependsOn: (variable, variableToTest) => {
      return false;  // Textbox variables never depend on other variables
    },
    setValue: async (variable, option, emitChanges = false) => {
      await dispatch(setOptionAsCurrent(toKeyedVariableIdentifier(variable), option, emitChanges));
    },
    setValueFromUrl: async (variable, urlValue) => {
      await dispatch(setTextBoxVariableOptionsFromUrl(toKeyedVariableIdentifier(variable), urlValue));
    },
    updateOptions: async (variable) => {
      await dispatch(updateTextBoxVariableOptions(toKeyedVariableIdentifier(variable)));
    },
    getSaveModel: (variable, saveCurrentAsDefault) => {
      const { index, id, state, global, originalQuery, rootStateKey, ...rest } = cloneDeep(variable);

      if (variable.query !== originalQuery && !saveCurrentAsDefault) {
        const origQuery = originalQuery ?? '';
        const current = { selected: false, text: origQuery, value: origQuery };
        return { ...rest, query: origQuery, current, options: [current] };
      }

      return rest;
    },
    getValueForUrl: (variable) => {
      return variable.current.value;
    },
    beforeAdding: (model) => {
      return { ...cloneDeep(model), originalQuery: model.query };
    },
  };
};
```

**Key Features:**
- **No Dependencies**: Always returns `false` for `dependsOn`
- **Original Value Tracking**: Uses `beforeAdding` to store original query value
- **Save Behavior**: Can restore original value or save current as default

#### 2.4 Constant Variables

Constant variables provide hidden static values. Implementation in `/public/app/features/variables/constant/adapter.ts:15-50`:

```typescript
export const createConstantVariableAdapter = (): VariableAdapter<ConstantVariableModel> => {
  return {
    id: 'constant',
    description: 'Define a hidden constant variable, useful for metric prefixes in dashboards you want to share.',
    name: 'Constant',
    initialState: initialConstantVariableModelState,
    reducer: constantVariableReducer,
    picker: optionPickerFactory<ConstantVariableModel>(),
    editor: ConstantVariableEditor,
    dependsOn: () => {
      return false;
    },
    setValue: async (variable, option, emitChanges = false) => {
      await dispatch(setOptionAsCurrent(toKeyedVariableIdentifier(variable), option, emitChanges));
    },
    setValueFromUrl: async (variable, urlValue) => {
      await dispatch(setOptionFromUrl(toKeyedVariableIdentifier(variable), urlValue));
    },
    updateOptions: async (variable) => {
      await dispatch(updateConstantVariableOptions(toKeyedVariableIdentifier(variable)));
    },
    getSaveModel: (variable) => {
      const { index, id, state, global, current, options, rootStateKey, ...rest } = cloneDeep(variable);
      return rest;  // Current and options not persisted
    },
    getValueForUrl: (variable) => {
      return variable.current.value;
    },
    beforeAdding: (model) => {
      const { current, options, query, ...rest } = cloneDeep(model);
      const option = { selected: true, text: query, value: query };
      return { ...rest, current: option, options: [option], query };
    },
  };
};
```

**Key Features:**
- **Hidden by Default**: Typically used with `hide: VariableHide.hideVariable`
- **Single Value**: Query value becomes the only option
- **No Persistence**: Current and options reconstructed from query on load

#### 2.5 Datasource Variables

Datasource variables provide dynamic datasource selection. Implementation in `/public/app/features/variables/datasource/adapter.ts:16-51`:

```typescript
export const createDataSourceVariableAdapter = (): VariableAdapter<DataSourceVariableModel> => {
  return {
    id: 'datasource',
    description: 'Enables you to dynamically switch the data source for multiple panels.',
    name: 'Data source',
    initialState: initialDataSourceVariableModelState,
    reducer: dataSourceVariableReducer,
    picker: optionPickerFactory<DataSourceVariableModel>(),
    editor: DataSourceVariableEditor,
    dependsOn: (variable, variableToTest) => {
      if (variable.regex) {
        return containsVariable(variable.regex, variableToTest.name);
      }
      return false;
    },
    setValue: async (variable, option, emitChanges = false) => {
      await dispatch(setOptionAsCurrent(toKeyedVariableIdentifier(variable), option, emitChanges));
    },
    setValueFromUrl: async (variable, urlValue) => {
      await dispatch(setOptionFromUrl(toKeyedVariableIdentifier(variable), urlValue));
    },
    updateOptions: async (variable) => {
      await dispatch(updateDataSourceVariableOptions(toKeyedVariableIdentifier(variable)));
    },
    getSaveModel: (variable) => {
      const { index, id, state, global, rootStateKey, ...rest } = cloneDeep(variable);
      return { ...rest, options: [] };  // Options always cleared
    },
    getValueForUrl: (variable) => {
      if (isAllVariable(variable)) {
        return ALL_VARIABLE_TEXT;
      }
      return variable.current.value;
    },
  };
};
```

**Key Features:**
- **Plugin Type Filter**: Query specifies datasource plugin type
- **Regex Filtering**: Optional regex can filter datasource names
- **Options Cleared**: Datasources fetched fresh on dashboard load

#### 2.6 Interval Variables

Interval variables provide time interval options. Implementation in `/public/app/features/variables/interval/adapter.ts:16-51`:

```typescript
export const createIntervalVariableAdapter = (): VariableAdapter<IntervalVariableModel> => {
  return {
    id: 'interval',
    description: 'Define a timespan interval (for example: 1m, 1h, 1d)',
    name: 'Interval',
    initialState: initialIntervalVariableModelState,
    reducer: intervalVariableReducer,
    picker: optionPickerFactory<IntervalVariableModel>(),
    editor: IntervalVariableEditor,
    dependsOn: () => {
      return false;
    },
    setValue: async (variable, option, emitChanges = false) => {
      await dispatch(updateAutoValue(toKeyedVariableIdentifier(variable)));
      await dispatch(setOptionAsCurrent(toKeyedVariableIdentifier(variable), option, emitChanges));
    },
    setValueFromUrl: async (variable, urlValue) => {
      await dispatch(updateAutoValue(toKeyedVariableIdentifier(variable)));
      await dispatch(setOptionFromUrl(toKeyedVariableIdentifier(variable), urlValue));
    },
    updateOptions: async (variable) => {
      await dispatch(updateIntervalVariableOptions(toKeyedVariableIdentifier(variable)));
    },
    getSaveModel: (variable) => {
      const { index, id, state, global, rootStateKey, ...rest } = cloneDeep(variable);
      return rest;
    },
    getValueForUrl: (variable) => {
      return variable.current.value;
    },
  };
};
```

**Key Features:**
- **Auto Interval**: Can calculate interval based on time range and step count
- **Auto Update**: Calls `updateAutoValue` before setting value
- **Static Options**: Comma-separated interval values (e.g., "1m,5m,1h,1d")

#### 2.7 Adhoc Variables

Adhoc variables enable dynamic key-value filter creation. Implementation in `/public/app/features/variables/adhoc/adapter.ts:18-46`:

```typescript
export const createAdHocVariableAdapter = (): VariableAdapter<AdHocVariableModel> => {
  return {
    id: 'adhoc',
    description: 'Add key/value filters on the fly.',
    name: 'Ad hoc filters',
    initialState: initialAdHocVariableModelState,
    reducer: adHocVariableReducer,
    picker: AdHocPicker,
    editor: AdHocVariableEditor,
    dependsOn: () => false,
    setValue: noop,  // Adhoc variables don't have setValue
    setValueFromUrl: async (variable, urlValue) => {
      const filters = urlParser.toFilters(urlValue);
      await dispatch(setFiltersFromUrl(toKeyedVariableIdentifier(variable), filters));
    },
    updateOptions: noop,  // Adhoc variables don't update options
    getSaveModel: (variable) => {
      const { index, id, state, global, rootStateKey, ...rest } = cloneDeep(variable);
      return rest;
    },
    getValueForUrl: (variable) => {
      const filters = variable?.filters ?? [];
      return urlParser.toUrl(filters);
    },
  };
};
```

**Key Features:**
- **No Standard Value**: Uses `noop` for `setValue` and `updateOptions`
- **Filter Model**: Stores array of `{key, operator, value}` filters
- **URL Serialization**: Custom serialization via `urlParser.toUrl/toFilters`
- **Datasource Integration**: Datasources can provide filter keys and values

#### 2.8 System Variables

System variables provide runtime metadata. Implementation in `/public/app/features/variables/system/adapter.ts:10-45`:

```typescript
export const createSystemVariableAdapter = (): VariableAdapter<SystemVariable<any>> => {
  return {
    id: 'system',
    description: '',
    name: 'system',
    initialState: {
      ...initialVariableModelState,
      type: 'system',
      hide: VariableHide.hideVariable,
      skipUrlSync: true,
      current: { value: { toString: () => '' } },
      state: LoadingState.Done,
    },
    reducer: (state: any) => state,  // No-op reducer
    picker: null as unknown as ComponentType<VariablePickerProps<SystemVariable<any>>>,
    editor: null as unknown as ComponentType<VariableEditorProps<SystemVariable<any>>>,
    dependsOn: () => {
      return false;
    },
    setValue: async (variable, option, emitChanges = false) => {
      return;  // No-op
    },
    setValueFromUrl: async (variable, urlValue) => {
      return;  // No-op
    },
    updateOptions: async (variable) => {
      return;  // No-op
    },
    getSaveModel: (variable) => {
      return {};  // Not persisted
    },
    getValueForUrl: (variable) => {
      return '';  // Not synced to URL
    },
  };
};
```

**Key Features:**
- **Runtime Only**: Not persisted, no UI components
- **Hidden**: Always hidden, never synced to URL
- **No-op Operations**: Most methods are no-ops
- **Special Values**: Includes `__dashboard`, `__org`, `__user`

### 3. Variable Query Execution

#### 3.1 VariableQueryRunner Architecture

The `VariableQueryRunner` class in `/public/app/features/variables/query/VariableQueryRunner.ts:50-200` manages asynchronous query execution using RxJS:

```typescript
export class VariableQueryRunner {
  private readonly updateOptionsRequests: Subject<UpdateOptionsArgs>;
  private readonly updateOptionsResults: Subject<UpdateOptionsResults>;
  private readonly cancelRequests: Subject<{ identifier: KeyedVariableIdentifier }>;
  private readonly subscription: Unsubscribable;

  constructor(
    private dependencies: VariableQueryRunnerArgs = {
      dispatch,
      getState,
      getVariable,
      getTemplatedRegex,
      getTimeSrv,
      queryRunners: new QueryRunners(),
      runRequest,
    }
  ) {
    this.updateOptionsRequests = new Subject<UpdateOptionsArgs>();
    this.updateOptionsResults = new Subject<UpdateOptionsResults>();
    this.cancelRequests = new Subject<{ identifier: KeyedVariableIdentifier }>();
    this.onNewRequest = this.onNewRequest.bind(this);
    this.subscription = this.updateOptionsRequests.subscribe(this.onNewRequest);
  }

  queueRequest(args: UpdateOptionsArgs): void {
    this.updateOptionsRequests.next(args);
  }

  getResponse(identifier: KeyedVariableIdentifier): Observable<UpdateOptionsResults> {
    return this.updateOptionsResults.asObservable().pipe(
      filter((result) => result.identifier === identifier)
    );
  }

  cancelRequest(identifier: KeyedVariableIdentifier): void {
    this.cancelRequests.next({ identifier });
  }
}
```

**Architecture Pattern:**

1. **Request Subject**: Incoming requests queued via `updateOptionsRequests`
2. **Result Subject**: Results published via `updateOptionsResults`
3. **Cancel Subject**: Cancellation signals via `cancelRequests`
4. **Observable Pattern**: Consumers subscribe to filtered result streams

#### 3.2 Query Execution Pipeline

The `onNewRequest` method orchestrates query execution (lines 90-176):

```typescript
private onNewRequest(args: UpdateOptionsArgs): void {
  const { datasource, identifier, searchFilter } = args;
  try {
    const {
      dispatch,
      runRequest,
      getTemplatedRegexFunc,
      getVariable,
      queryRunners,
      getTimeSrv,
      getState,
    } = this.dependencies;

    const beforeKey = getLastKey(getState());

    this.updateOptionsResults.next({ identifier, state: LoadingState.Loading });

    const variable = getVariable(identifier, getState());
    if (variable.type !== 'query') {
      return;
    }

    const timeSrv = getTimeSrv();
    const runnerArgs = { variable, datasource, searchFilter, timeSrv, runRequest };

    if (!queryRunners.isQueryRunnerAvailableForDatasource(datasource)) {
      const error = new Error('Query Runner is not available for datasource.');
      this.updateOptionsResults.next({ identifier, state: LoadingState.Error, error });
      return;
    }

    const runner = queryRunners.getRunnerForDatasource(datasource);
    const target = runner.getTarget({ datasource, variable });
    const request = this.getRequest(variable, args, target);

    runner
      .runRequest(runnerArgs, request)
      .pipe(
        filter(() => {
          const afterKey = getLastKey(getState());
          return beforeKey === afterKey;  // Abort if new batch started
        }),
        filter((data) => data.state === LoadingState.Done || data.state === LoadingState.Error),
        take(1),
        mergeMap((data: PanelData) => {
          if (data.state === LoadingState.Error) {
            return throwError(() => data.error);
          }
          return of(data);
        }),
        toMetricFindValuesOperator(),
        updateOptionsState({ variable, dispatch, getTemplatedRegexFunc }),
        validateVariableSelection({ variable, dispatch, searchFilter }),
        takeUntil(
          merge(this.updateOptionsRequests, this.cancelRequests).pipe(
            filter((args) => {
              let cancelRequest = false;
              if (args.identifier.id === identifier.id) {
                cancelRequest = true;
                this.updateOptionsResults.next({
                  identifier,
                  state: LoadingState.Loading,
                  cancelled: cancelRequest
                });
              }
              return cancelRequest;
            })
          )
        ),
        catchError((error) => {
          if (error.cancelled) {
            return of({});
          }
          this.updateOptionsResults.next({ identifier, state: LoadingState.Error, error });
          return throwError(() => error);
        }),
        finalize(() => {
          this.updateOptionsResults.next({ identifier, state: LoadingState.Done });
        })
      )
      .subscribe();
  } catch (error) {
    this.updateOptionsResults.next({ identifier, state: LoadingState.Error, error });
  }
}
```

**Pipeline Stages:**

1. **Batch Detection**: Captures current batch key, aborts if changed
2. **Query Runner Selection**: Chooses appropriate runner for datasource
3. **Request Construction**: Builds `DataQueryRequest` with scopedVars
4. **Query Execution**: Runs datasource query via runner
5. **Result Filtering**: Waits for Done/Error state
6. **Value Transformation**: Converts to `MetricFindValue[]`
7. **Option Update**: Updates Redux state with new options
8. **Validation**: Validates and sets current selection
9. **Cancellation Handling**: Aborts on new request or explicit cancel
10. **Result Publication**: Publishes final state

#### 3.3 Query Runners

The `QueryRunners` class manages four runner types based on datasource capabilities (`/public/app/features/variables/query/queryRunners.ts:45-186`):

**1. LegacyQueryRunner** (lines 71-104):
```typescript
class LegacyQueryRunner implements QueryRunner {
  type = VariableSupportType.Legacy;

  canRun(dataSource: DataSourceApi) {
    return hasLegacyVariableSupport(dataSource);
  }

  getTarget({ datasource, variable }: GetTargetArgs) {
    if (hasLegacyVariableSupport(datasource)) {
      return variable.query;
    }
    throw new Error("Couldn't create a target with supplied arguments.");
  }

  runRequest({ datasource, variable, searchFilter, timeSrv }: RunnerArgs, request: DataQueryRequest) {
    if (!hasLegacyVariableSupport(datasource)) {
      return getEmptyMetricFindValueObservable();
    }

    const queryOptions: any = getLegacyQueryOptions(variable, searchFilter, timeSrv, request.scopedVars);

    return from(datasource.metricFindQuery(variable.query, queryOptions)).pipe(
      mergeMap((values) => {
        if (!values || !values.length) {
          return getEmptyMetricFindValueObservable();
        }

        const series: any = values;
        return of({ series, state: LoadingState.Done, timeRange: queryOptions.range });
      })
    );
  }
}
```

**2. StandardQueryRunner** (lines 106-132):
```typescript
class StandardQueryRunner implements QueryRunner {
  type = VariableSupportType.Standard;

  canRun(dataSource: DataSourceApi) {
    return hasStandardVariableSupport(dataSource);
  }

  getTarget({ datasource, variable }: GetTargetArgs) {
    if (hasStandardVariableSupport(datasource)) {
      return datasource.variables.toDataQuery(variable.query);
    }
    throw new Error("Couldn't create a target with supplied arguments.");
  }

  runRequest({ datasource, runRequest }: RunnerArgs, request: DataQueryRequest) {
    if (!hasStandardVariableSupport(datasource)) {
      return getEmptyMetricFindValueObservable();
    }

    if (!datasource.variables.query) {
      return runRequest(datasource, request);
    }

    return runRequest(datasource, request, datasource.variables.query.bind(datasource.variables));
  }
}
```

**3. CustomQueryRunner** (lines 134-156):
```typescript
class CustomQueryRunner implements QueryRunner {
  type = VariableSupportType.Custom;

  canRun(dataSource: DataSourceApi) {
    return hasCustomVariableSupport(dataSource);
  }

  getTarget({ datasource, variable }: GetTargetArgs) {
    if (hasCustomVariableSupport(datasource)) {
      return variable.query;
    }
    throw new Error("Couldn't create a target with supplied arguments.");
  }

  runRequest({ datasource, runRequest }: RunnerArgs, request: DataQueryRequest) {
    if (!hasCustomVariableSupport(datasource)) {
      return getEmptyMetricFindValueObservable();
    }

    return runRequest(datasource, request, datasource.variables.query.bind(datasource.variables));
  }
}
```

**4. DatasourceQueryRunner** (lines 160-182):
```typescript
class DatasourceQueryRunner implements QueryRunner {
  type = VariableSupportType.Datasource;

  canRun(dataSource: DataSourceApi) {
    return hasDatasourceVariableSupport(dataSource);
  }

  getTarget({ datasource, variable }: GetTargetArgs) {
    if (hasDatasourceVariableSupport(datasource)) {
      return { ...variable.query, refId: variable.query.refId ?? variableDummyRefId };
    }
    throw new Error("Couldn't create a target with supplied arguments.");
  }

  runRequest({ datasource, runRequest }: RunnerArgs, request: DataQueryRequest) {
    if (!hasDatasourceVariableSupport(datasource)) {
      return getEmptyMetricFindValueObservable();
    }

    return runRequest(datasource, request);
  }
}
```

#### 3.4 Request Construction with ScopedVars

The `getRequest` method builds `DataQueryRequest` with variable context (lines 178-199):

```typescript
private getRequest(variable: QueryVariableModel, args: UpdateOptionsArgs, target: DataQuery) {
  const { searchFilter } = args;
  const variableAsVars = {
    variable: {
      text: variable.current.text,
      value: variable.current.value
    }
  };
  const searchFilterScope = {
    searchFilter: {
      text: searchFilter,
      value: searchFilter
    }
  };
  const searchFilterAsVars = searchFilter ? searchFilterScope : {};
  const scopedVars = { ...searchFilterAsVars, ...variableAsVars } as ScopedVars;
  const range = this.dependencies.getTimeSrv().timeRange();

  const request: DataQueryRequest = {
    app: CoreApp.Dashboard,
    requestId: uuidv4(),
    timezone: '',
    range,
    interval: '',
    intervalMs: 0,
    targets: [target],
    scopedVars,
    startTime: Date.now(),
  };

  return request;
}
```

**ScopedVars Structure:**
- `variable`: Current variable value during query execution
- `searchFilter`: Active search filter (if any)
- Additional panel-level scopedVars in panel queries

#### 3.5 Result Processing Operators

Three RxJS operators transform query results (`/public/app/features/variables/query/operators.ts`):

**1. toMetricFindValuesOperator** (lines 21-101):
```typescript
export function toMetricFindValuesOperator(): OperatorFunction<PanelData, MetricFindValue[]> {
  return (source) => source.pipe(map(toMetricFindValues));
}

export function toMetricFindValues(panelData: PanelData): MetricFindValue[] {
  const frames = panelData.series;
  if (!frames || !frames.length) {
    return [];
  }

  if (areMetricFindValues(frames)) {
    return frames;
  }

  const processedDataFrames = getProcessedDataFrames(frames);
  const metrics: MetricFindValue[] = [];

  let valueIndex = -1;
  let textIndex = -1;
  let stringIndex = -1;
  let expandableIndex = -1;

  // Find relevant field indices
  for (const frame of processedDataFrames) {
    for (let index = 0; index < frame.fields.length; index++) {
      const field = frame.fields[index];
      const fieldName = getFieldDisplayName(field, frame, frames).toLowerCase();

      if (field.type === FieldType.string && stringIndex === -1) {
        stringIndex = index;
      }

      if (fieldName === 'text' && field.type === FieldType.string && textIndex === -1) {
        textIndex = index;
      }

      if (fieldName === 'value' && field.type === FieldType.string && valueIndex === -1) {
        valueIndex = index;
      }

      if (
        fieldName === 'expandable' &&
        (field.type === FieldType.boolean || field.type === FieldType.number) &&
        expandableIndex === -1
      ) {
        expandableIndex = index;
      }
    }
  }

  if (stringIndex === -1) {
    throw new Error("Couldn't find any field of type string in the results.");
  }

  // Extract values
  for (const frame of processedDataFrames) {
    for (let index = 0; index < frame.length; index++) {
      const expandable = expandableIndex !== -1 ? frame.fields[expandableIndex].values[index] : undefined;
      const string = frame.fields[stringIndex].values[index];
      const text = textIndex !== -1 ? frame.fields[textIndex].values[index] : null;
      const value = valueIndex !== -1 ? frame.fields[valueIndex].values[index] : null;

      if (valueIndex === -1 && textIndex === -1) {
        metrics.push({ text: string, value: string, expandable });
        continue;
      }

      if (valueIndex === -1 && textIndex !== -1) {
        metrics.push({ text, value: text, expandable });
        continue;
      }

      if (valueIndex !== -1 && textIndex === -1) {
        metrics.push({ text: value, value, expandable });
        continue;
      }

      metrics.push({ text, value, expandable });
    }
  }

  return metrics;
}
```

**2. updateOptionsState** (lines 103-121):
```typescript
export function updateOptionsState(args: {
  variable: QueryVariableModel;
  dispatch: ThunkDispatch;
  getTemplatedRegexFunc: typeof getTemplatedRegex;
}): OperatorFunction<MetricFindValue[], void> {
  return (source) =>
    source.pipe(
      map((results) => {
        const { variable, dispatch, getTemplatedRegexFunc } = args;
        if (!variable.rootStateKey) {
          console.error('updateOptionsState: variable.rootStateKey is not defined');
          return;
        }
        const templatedRegex = getTemplatedRegexFunc(variable);
        const payload = toVariablePayload(variable, { results, templatedRegex });
        dispatch(toKeyedAction(variable.rootStateKey, updateVariableOptions(payload)));
      })
    );
}
```

**3. validateVariableSelection** (lines 123-144):
```typescript
export function validateVariableSelection(args: {
  variable: QueryVariableModel;
  dispatch: ThunkDispatch;
  searchFilter?: string;
}): OperatorFunction<void, void> {
  return (source) =>
    source.pipe(
      mergeMap(() => {
        const { dispatch, variable, searchFilter } = args;

        // If we are searching options there is no need to validate selection state
        // This condition was added to as validateVariableSelectionState will update the current value of the variable
        // So after search and selection the current value is already update so no setValue, refresh and URL update is performed
        // The if statement below fixes https://github.com/grafana/grafana/issues/25671
        if (!searchFilter) {
          return from(dispatch(validateVariableSelectionState(toKeyedVariableIdentifier(variable))));
        }

        return of<void>();
      })
    );
}
```

### 4. Variable State Management

#### 4.1 Keyed State Architecture

Variables use a keyed state pattern where each dashboard has a separate state slice (`/public/app/features/variables/state/keyedVariablesReducer.ts:9-60`):

```typescript
export interface KeyedVariablesState {
  lastKey?: string;
  keys: Record<string, TemplatingState>;
}

export const initialKeyedVariablesState: KeyedVariablesState = { keys: {} };

export interface KeyedAction {
  key: string;
  action: PayloadAction<any>;
}

export function toKeyedAction(key: string, action: PayloadAction<any>): PayloadAction<KeyedAction> {
  const keyAsString = toStateKey(key);
  return keyedAction({ key: keyAsString, action });
}

export function keyedVariablesReducer(state = initialKeyedVariablesState, outerAction: AnyAction): KeyedVariablesState {
  if (isKeyedAction(outerAction)) {
    const { key, action } = outerAction.payload;
    const stringKey = toStateKey(key);
    const lastKey = variablesInitTransaction.match(action) ? stringKey : state.lastKey;
    const templatingReducers = getTemplatingReducers();
    const prevKeyState = state.keys[stringKey];
    const nextKeyState = templatingReducers(prevKeyState, action);

    return {
      ...state,
      lastKey,
      keys: {
        ...state.keys,
        [stringKey]: nextKeyState,
      },
    };
  }

  return state;
}
```

**Key Concepts:**

- **Dashboard Key**: Each dashboard has unique key (typically dashboard UID)
- **State Isolation**: Variables for different dashboards stored separately
- **Action Wrapping**: Actions wrapped with `toKeyedAction(key, action)`
- **Last Key Tracking**: `lastKey` tracks most recent active dashboard

#### 4.2 Templating State Structure

Each keyed state contains a full templating structure (`/public/app/features/variables/state/reducers.ts:11-43`):

```typescript
export interface TemplatingState {
  editor: VariableEditorState;
  variables: VariablesState;
  optionsPicker: OptionsPickerState;
  transaction: TransactionState;
  inspect: VariableInspectState;
}

export function getTemplatingReducers() {
  if (!templatingReducers) {
    templatingReducers = combineReducers({
      editor: variableEditorReducer,
      variables: variablesReducer,
      optionsPicker: optionsPickerReducer,
      transaction: transactionReducer,
      inspect: variableInspectReducer,
    });
  }

  return templatingReducers;
}

export function getInitialTemplatingState() {
  return {
    editor: initialVariableEditorState,
    variables: initialVariablesState,
    optionsPicker: initialOptionPickerState,
    transaction: initialTransactionState,
    inspect: initialVariableInspectState,
  };
}
```

**State Slices:**

- **`variables`**: Core variable definitions and current values
- **`editor`**: Variable editor UI state
- **`optionsPicker`**: Variable picker UI state
- **`transaction`**: Batch update transaction state
- **`inspect`**: Variable dependency inspection state

#### 4.3 Variable State Structure

Individual variables stored as flat map (`/public/app/features/variables/state/types.ts:5-7`):

```typescript
export type VariablesState = Record<string, TypedVariableModel>;

export const initialVariablesState: VariablesState = {};
```

Each variable model contains:

```typescript
// From /public/app/features/variables/types.ts:24-37
export const initialVariableModelState: BaseVariableModel = {
  id: NEW_VARIABLE_ID,
  rootStateKey: null,
  name: '',
  type: 'query',
  global: false,
  index: -1,
  hide: VariableHide.dontHide,
  skipUrlSync: false,
  state: LoadingState.NotStarted,
  error: null,
  description: null,
};
```

**Common Properties:**
- `id`: Unique identifier (typically variable name)
- `rootStateKey`: Dashboard key this variable belongs to
- `name`: Variable name (used in templates as `$name`)
- `type`: Variable type (query, custom, etc.)
- `global`: Whether variable is global or dashboard-specific
- `index`: Display order in variable list
- `hide`: Visibility setting
- `skipUrlSync`: Whether to exclude from URL parameters
- `state`: Loading state (NotStarted, Loading, Done, Error)
- `error`: Error from last update attempt
- `description`: Optional description text

**Type-Specific Properties:**
- **Query**: `datasource`, `query`, `refresh`, `regex`, `sort`, `multi`, `includeAll`, `options`, `current`
- **Custom**: `query`, `multi`, `includeAll`, `options`, `current`
- **Textbox**: `query`, `originalQuery`, `options`, `current`
- **Constant**: `query`, `options`, `current`
- **Datasource**: `regex`, `query` (plugin type), `multi`, `includeAll`, `options`, `current`
- **Interval**: `query`, `auto`, `auto_min`, `auto_count`, `options`, `current`
- **Adhoc**: `datasource`, `filters`, `baseFilters`, `defaultKeys`

#### 4.4 Shared Reducer Actions

Core variable operations defined in `/public/app/features/variables/state/sharedReducer.ts:14-204`:

```typescript
const sharedReducerSlice = createSlice({
  name: 'templating/shared',
  initialState: initialVariablesState,
  reducers: {
    addVariable: (state: VariablesState, action: PayloadAction<VariablePayload<AddVariable>>) => {
      const id = action.payload.id ?? action.payload.data.model.name;
      const adapter = variableAdapters.get(action.payload.type);
      const initialState = cloneDeep(adapter.initialState);
      const model = adapter.beforeAdding
        ? adapter.beforeAdding(action.payload.data.model)
        : cloneDeep(action.payload.data.model);

      const variable = {
        ...lodashDefaults({}, model, initialState),
        id: id,
        index: action.payload.data.index,
        global: action.payload.data.global,
      };

      state[id] = variable;
    },

    variableStateNotStarted: (state: VariablesState, action: PayloadAction<VariablePayload>) => {
      const instanceState = getInstanceState(state, action.payload.id);
      instanceState.state = LoadingState.NotStarted;
      instanceState.error = null;
    },

    variableStateFetching: (state: VariablesState, action: PayloadAction<VariablePayload>) => {
      const instanceState = getInstanceState(state, action.payload.id);
      instanceState.state = LoadingState.Loading;
      instanceState.error = null;
    },

    variableStateCompleted: (state: VariablesState, action: PayloadAction<VariablePayload>) => {
      const instanceState = getInstanceState(state, action.payload.id);
      if (!instanceState) {
        return;  // Batch might be cancelled
      }
      instanceState.state = LoadingState.Done;
      instanceState.error = null;
    },

    variableStateFailed: (state: VariablesState, action: PayloadAction<VariablePayload<{ error: unknown }>>) => {
      const instanceState = getInstanceState(state, action.payload.id);
      if (!instanceState) {
        return;  // Batch might be cancelled
      }
      instanceState.state = LoadingState.Error;
      instanceState.error = action.payload.data.error;
    },

    removeVariable: (state: VariablesState, action: PayloadAction<VariablePayload<{ reIndex: boolean }>>) => {
      delete state[action.payload.id];
      if (!action.payload.data.reIndex) {
        return;
      }

      const variableStates = Object.values(state).sort((a, b) => a.index - b.index);
      for (let i = 0; i < variableStates.length; i++) {
        variableStates[i].index = i;
      }
    },

    duplicateVariable: (state: VariablesState, action: PayloadAction<VariablePayload<{ newId: string }>>) => {
      const original = cloneDeep<TypedVariableModel>(state[action.payload.id]);
      // ... copy logic with auto-numbering ...
      const name = `copy_of_${original.name}${suffix ? `_${suffix}` : ''}`;
      const newId = action.payload.data?.newId ?? name;
      const index = getNextVariableIndex(Object.values(state));
      state[newId] = {
        ...cloneDeep(variableAdapters.get(action.payload.type).initialState),
        ...original,
        id: newId,
        name,
        index,
      };
    },

    changeVariableOrder: (
      state: VariablesState,
      action: PayloadAction<VariablePayload<{ fromIndex: number; toIndex: number }>>
    ) => {
      const { toIndex, fromIndex } = action.payload.data;
      const variableStates = Object.values(state);
      for (let index = 0; index < variableStates.length; index++) {
        const variable = variableStates[index];
        if (variable.index === fromIndex) {
          variable.index = toIndex;
        } else if (variable.index > fromIndex && variable.index <= toIndex) {
          variable.index--;
        } else if (variable.index < fromIndex && variable.index >= toIndex) {
          variable.index++;
        }
      }
    },

    changeVariableType: (state: VariablesState, action: PayloadAction<VariablePayload<{ newType: VariableType }>>) => {
      const { id } = action.payload;
      const { label, name, index, description, rootStateKey } = state[id];

      state[id] = {
        ...cloneDeep(variableAdapters.get(action.payload.data.newType).initialState),
        id,
        rootStateKey: rootStateKey,
        label,
        name,
        index,
        description,
      };
    },

    setCurrentVariableValue: (
      state: VariablesState,
      action: PayloadAction<VariablePayload<{ option: VariableOption | undefined }>>
    ) => {
      if (!action.payload.data.option) {
        return;
      }

      const instanceState = getInstanceState(state, action.payload.id);
      if (!hasOptions(instanceState)) {
        return;
      }

      const { option } = action.payload.data;
      const current = {
        ...option,
        text: ensureStringValues(option?.text),
        value: ensureStringValues(option?.value)
      };

      instanceState.current = current;
      instanceState.options = instanceState.options.map((option) => {
        option.value = ensureStringValues(option.value);
        option.text = ensureStringValues(option.text);
        let selected = false;
        if (Array.isArray(current.value)) {
          for (let index = 0; index < current.value.length; index++) {
            const value = current.value[index];
            if (option.value === value) {
              selected = true;
              break;
            }
          }
        } else if (option.value === current.value) {
          selected = true;
        }
        option.selected = selected;
        return option;
      });
    },

    changeVariableProp: (
      state: VariablesState,
      action: PayloadAction<VariablePayload<{ propName: string; propValue: any }>>
    ) => {
      const instanceState = getInstanceState(state, action.payload.id);
      (instanceState as Record<string, any>)[action.payload.data.propName] = action.payload.data.propValue;
    },
  },
});
```

#### 4.5 Variable Initialization Flow

Dashboard variable initialization follows this sequence (`/public/app/features/variables/state/actions.ts:115-138`):

```typescript
export const initDashboardTemplating = (key: string, dashboard: DashboardModel): ThunkResult<void> => {
  return (dispatch, getState) => {
    let orderIndex = 0;
    const list = dashboard.templating.list;
    for (let index = 0; index < list.length; index++) {
      const model = fixSelectedInconsistency(list[index]);
      model.rootStateKey = key;
      if (!variableAdapters.getIfExists(model.type)) {
        continue;
      }

      dispatch(
        toKeyedAction(key, addVariable(toVariablePayload(model, { global: false, index: orderIndex++, model })))
      );
    }

    getTemplateSrv().updateTimeRange(getTimeSrv().timeRange());

    const variables = getVariablesByKey(key, getState());
    for (const variable of variables) {
      dispatch(toKeyedAction(key, variableStateNotStarted(toVariablePayload(variable))));
    }
  };
};
```

**Full Initialization Flow** (`/public/app/features/variables/state/actions.ts:936-967`):

```typescript
export const initVariablesTransaction =
  (urlUid: string, dashboard: DashboardModel): ThunkResult<Promise<void>> =>
  async (dispatch, getState) => {
    try {
      const uid = toStateKey(urlUid);
      const state = getState();
      const lastKey = getIfExistsLastKey(state);
      if (lastKey) {
        const transactionState = getVariablesState(lastKey, state).transaction;
        if (transactionState.status === TransactionStatus.Fetching) {
          // previous dashboard is still fetching variables, cancel all requests
          dispatch(cancelVariables(lastKey));
        }
      }

      // Start init transaction
      dispatch(toKeyedAction(uid, variablesInitTransaction({ uid })));
      // Add system variables like __dashboard and __user
      dispatch(addSystemTemplateVariables(uid, dashboard));
      // Load all variables into redux store
      dispatch(initDashboardTemplating(uid, dashboard));
      // Migrate data source name to ref
      dispatch(migrateVariablesDatasourceNameToRef(uid));
      // Process all variable updates
      await dispatch(processVariables(uid));
      // Set transaction as complete
      dispatch(toKeyedAction(uid, variablesCompleteTransaction({ uid })));
    } catch (err) {
      dispatch(notifyApp(createVariableErrorNotification('Templating init failed', err)));
      console.error(err);
    }
  };
```

**Steps:**

1. **Cancel Previous**: Cancel any in-flight variable updates for previous dashboard
2. **Start Transaction**: Mark transaction as started
3. **Add System Variables**: Add `__dashboard`, `__org`, `__user`
4. **Load Variables**: Add dashboard variables to state
5. **Migrate Datasources**: Convert legacy datasource names to refs
6. **Process Variables**: Resolve dependencies and update options
7. **Complete Transaction**: Mark transaction complete

### 5. Variable Interpolation and ScopedVars

#### 5.1 TemplateSrv Architecture

The `TemplateSrv` class provides template interpolation (`/public/app/features/templating/template_srv.ts:49-418`):

```typescript
export class TemplateSrv implements BaseTemplateSrv {
  private _variables: any[];
  private regex = variableRegex;
  private index: any = {};
  private grafanaVariables = new Map<string, any>();
  private _timeRange?: TimeRange | null = null;

  constructor(private dependencies: TemplateSrvDependencies = runtimeDependencies) {
    this._variables = [];
  }

  init(variables: any, timeRange?: TimeRange) {
    this._variables = variables;
    this._timeRange = timeRange;
    this.updateIndex();
  }

  updateIndex() {
    const existsOrEmpty = (value: unknown) => value || value === '';

    this.index = this._variables.reduce((acc, currentValue) => {
      if (currentValue.current && (currentValue.current.isNone || existsOrEmpty(currentValue.current.value))) {
        acc[currentValue.name] = currentValue;
      }
      return acc;
    }, {});

    if (this.timeRange) {
      const from = this.timeRange.from.valueOf().toString();
      const to = this.timeRange.to.valueOf().toString();

      this.index = {
        ...this.index,
        ['__from']: {
          current: { value: from, text: from },
        },
        ['__to']: {
          current: { value: to, text: to },
        },
      };
    }
  }
}
```

**Key Components:**

- **`index`**: Fast variable lookup by name
- **`regex`**: Variable reference pattern matching
- **`_timeRange`**: Current time range for `__from`/`__to`
- **`grafanaVariables`**: Special runtime variables

#### 5.2 Variable Regex Pattern

Variables matched using regex (`/public/app/features/variables/utils.ts:33`):

```typescript
export const variableRegex = /\$(\w+)|\[\[(\w+?)(?::(\w+))?\]\]|\${(\w+)(?:\.([^:^\}]+))?(?::([^\}]+))?}/g;
```

**Patterns Matched:**

1. **`$varname`**: Simple syntax
2. **`[[varname]]`**: Bracket syntax
3. **`[[varname:format]]`**: Bracket with format
4. **`${varname}`**: Brace syntax
5. **`${varname.fieldPath}`**: With field accessor
6. **`${varname:format}`**: Brace with format
7. **`${varname.fieldPath:format}`**: All features combined

**Capture Groups:**
- Group 1: Simple `$var`
- Group 2: Bracket `[[var]]`
- Group 3: Bracket format `:fmt`
- Group 4: Brace `${var}`
- Group 5: Field path `.field.path`
- Group 6: Brace format `:fmt`

#### 5.3 Template Replacement

The `replace` method performs interpolation (lines 263-309):

```typescript
replace(
  target?: string,
  scopedVars?: ScopedVars,
  format?: string | Function | undefined,
  interpolations?: VariableInterpolation[]
): string {
  // Scenes compatibility (primary method) is via SceneObject inside scopedVars
  if (scopedVars && scopedVars.__sceneObject) {
    const sceneObject: SceneObject = scopedVars.__sceneObject.value.valueOf();
    return sceneGraph.interpolate(
      sceneObject,
      target,
      scopedVars,
      format as string | VariableCustomFormatterFn | undefined,
      interpolations
    );
  }

  // Scenes compatibility: (secondary method) using current active scene
  if (window.__grafanaSceneContext && window.__grafanaSceneContext.isActive) {
    return sceneGraph.interpolate(
      window.__grafanaSceneContext,
      target,
      scopedVars,
      format as string | VariableCustomFormatterFn | undefined,
      interpolations
    );
  }

  if (!target) {
    return target ?? '';
  }

  this.regex.lastIndex = 0;

  return this._replaceWithVariableRegex(target, format, (match, variableName, fieldPath, fmt) => {
    const value = this._evaluateVariableExpression(match, variableName, fieldPath, fmt, scopedVars);

    // Record interpolations if requested
    if (interpolations) {
      interpolations.push({ match, variableName, fieldPath, format: fmt, value, found: value !== match });
    }

    return value;
  });
}
```

**Resolution Order:**

1. **Scene-based**: If `scopedVars.__sceneObject` exists
2. **Global Scene**: If `window.__grafanaSceneContext` active
3. **Legacy**: Traditional variable resolution

#### 5.4 Variable Value Resolution

The `_evaluateVariableExpression` method resolves variable values (lines 311-371):

```typescript
private _evaluateVariableExpression(
  match: string,
  variableName: string,
  fieldPath: string,
  format: string | VariableCustomFormatterFn | undefined,
  scopedVars: ScopedVars | undefined
) {
  const variable = this.getVariableAtIndex(variableName);
  const scopedVar = scopedVars?.[variableName];

  // 1. Check scopedVars first (highest priority)
  if (scopedVar) {
    const value = this.getVariableValue(scopedVar, fieldPath);
    const text = this.getVariableText(scopedVar, value);

    if (value !== null && value !== undefined) {
      return formatVariableValue(value, format, variable, text);
    }
  }

  // 2. Check if variable doesn't exist - might be a macro
  if (!variable) {
    const macro = macroRegistry[variableName];
    if (macro) {
      return macro(match, fieldPath, scopedVars, format);
    }

    return match;  // Leave unchanged
  }

  // 3. Special handling for query param format and adhoc
  if (format === VariableFormatID.QueryParam || isAdHoc(variable)) {
    const value = variableAdapters.get(variable.type).getValueForUrl(variable);
    const text = isAdHoc(variable) ? variable.id : variable.current.text;

    return formatVariableValue(value, format, variable, text);
  }

  // 4. Check for system values
  const systemValue = this.grafanaVariables.get(variable.current.value);
  if (systemValue) {
    return formatVariableValue(systemValue, format, variable);
  }

  // 5. Use global variable value
  let value = variable.current.value;
  let text = variable.current.text;

  if (this.isAllValue(value)) {
    value = this.getAllValue(variable);
    text = ALL_VARIABLE_TEXT;
    // skip formatting of custom all values unless format set to text or percentencode
    if (variable.allValue && format !== VariableFormatID.Text && format !== VariableFormatID.PercentEncode) {
      return this.replace(value);
    }
  }

  // 6. Apply field path if present
  if (fieldPath) {
    const fieldValue = this.getVariableValue({ value, text }, fieldPath);
    if (fieldValue !== null && fieldValue !== undefined) {
      return formatVariableValue(fieldValue, format, variable, text);
    }
  }

  return formatVariableValue(value, format, variable, text);
}
```

**Resolution Priority:**

1. **ScopedVars**: Local scope (panel-specific values)
2. **Macros**: Built-in functions (e.g., `$__interval`)
3. **Unknown**: Return unchanged if not found
4. **Query Param**: Special URL serialization format
5. **System Values**: Special runtime values
6. **Global Variable**: Dashboard variable value
7. **All Handling**: Expand "All" to all option values
8. **Field Path**: Access nested object properties

#### 5.5 ScopedVars Structure

`ScopedVars` provide local variable scope:

```typescript
// Type definition from @grafana/data
export interface ScopedVars {
  [key: string]: ScopedVar;
}

export interface ScopedVar<T = any> {
  text: string | string[];
  value: T;
}
```

**Common ScopedVars:**

- **Panel-level**:
  - `__series`: Current series in panel
  - `__field`: Current field in panel
  - `__value`: Current value

- **Query-level**:
  - `variable`: Current variable value during query execution
  - `searchFilter`: Active search filter

- **Scene-level**:
  - `__sceneObject`: Scene object for variable resolution

**Usage Example**:

```typescript
// From VariableQueryRunner.getRequest (lines 178-184)
const variableAsVars = {
  variable: {
    text: variable.current.text,
    value: variable.current.value
  }
};
const searchFilterScope = {
  searchFilter: {
    text: searchFilter,
    value: searchFilter
  }
};
const searchFilterAsVars = searchFilter ? searchFilterScope : {};
const scopedVars = { ...searchFilterAsVars, ...variableAsVars } as ScopedVars;
```

#### 5.6 Format Specifiers

Variables support format specifiers for different output formats:

```typescript
// Common formats from @grafana/schema
export enum VariableFormatID {
  CSV = 'csv',              // Comma-separated
  Distributed = 'distributed',
  DoubleQuote = 'doublequote',
  Glob = 'glob',            // {value1,value2}
  JSON = 'json',            // JSON.stringify
  Lucene = 'lucene',        // Lucene query syntax
  PercentEncode = 'percentencode',
  Pipe = 'pipe',            // Pipe-separated
  QueryParam = 'queryparam',
  Raw = 'raw',              // No formatting
  Regex = 'regex',          // (value1|value2)
  SQLString = 'sqlstring',  // SQL string escaping
  Text = 'text',            // Display text
  UriEncode = 'uriencode',
}
```

**Format Examples:**

- **CSV**: `$var:csv` → `"value1,value2,value3"`
- **JSON**: `$var:json` → `["value1","value2","value3"]`
- **Pipe**: `$var:pipe` → `"value1|value2|value3"`
- **Regex**: `$var:regex` → `"(value1|value2|value3)"`
- **Text**: `$var:text` → `"Text 1,Text 2,Text 3"` (uses option text, not value)

### 6. Variable Dependencies and Cascading Updates

#### 6.1 Dependency Graph

Variables form a directed acyclic graph (DAG) based on dependencies. The `createGraph` function builds this graph (`/public/app/features/variables/state/actions.ts:569-596`):

```typescript
export const createGraph = (variables: TypedVariableModel[]) => {
  const g = new Graph();

  variables.forEach((v) => {
    g.createNode(v.name);
  });

  variables.forEach((v1) => {
    variables.forEach((v2) => {
      if (v1 === v2) {
        return;
      }

      if (variableAdapters.get(v1.type).dependsOn(v1, v2)) {
        try {
          // link might fail if it would create a circular dependency
          g.link(v1.name, v2.name);
        } catch (error) {
          // Catch the exception and return partially linked graph
          const errorMessage = error instanceof Error ? error.message : 'Unknown error';
          logWarning('Error linking variables', { error: errorMessage });
        }
      }
    });
  });

  return g;
};
```

**Graph Properties:**

- **Nodes**: One per variable
- **Edges**: From dependent → dependency
- **DAG Requirement**: Graph must be acyclic
- **Error Handling**: Circular dependencies logged but don't crash

#### 6.2 Dependency Detection

Each adapter implements `dependsOn` to detect dependencies:

**Query Variable** (checks query, datasource, regex):
```typescript
dependsOn: (variable, variableToTest) => {
  return containsVariable(
    variable.query,
    variable.datasource?.uid,
    variable.regex,
    variableToTest.name
  );
}
```

**Custom Variable** (checks query only):
```typescript
dependsOn: (variable, variableToTest) => {
  return containsVariable(variable.query, variableToTest.name);
}
```

**Datasource Variable** (checks regex):
```typescript
dependsOn: (variable, variableToTest) => {
  if (variable.regex) {
    return containsVariable(variable.regex, variableToTest.name);
  }
  return false;
}
```

**Others** (no dependencies):
```typescript
dependsOn: () => {
  return false;
}
```

The `containsVariable` helper function (`/public/app/features/variables/utils.ts:41-55`):

```typescript
export function containsVariable(...args: any[]) {
  const variableName = args[args.length - 1];
  args[0] = typeof args[0] === 'string' ? args[0] : safeStringifyValue(args[0]);
  const variableString = args.slice(0, -1).join(' ');
  const matches = variableString.match(variableRegex);
  const isMatchingVariable =
    matches !== null
      ? matches.find((match) => {
          const varMatch = variableRegexExec(match);
          return varMatch !== null && varMatch.indexOf(variableName) > -1;
        })
      : false;

  return !!isMatchingVariable;
}
```

#### 6.3 Circular Dependency Detection

The `isDependencyGraphCircular` function detects cycles (`/public/app/features/variables/state/actions.ts:299-313`):

```typescript
const isDependencyGraphCircular = (
  variable: TypedVariableModel,
  state: StoreState,
  encounteredDependencyIds: Set<string> = new Set()
): boolean => {
  if (encounteredDependencyIds.has(variable.id)) {
    return true;  // Cycle detected
  }

  encounteredDependencyIds = new Set([...encounteredDependencyIds, variable.id]);

  return getDirectDependencies(variable, state).some((dependency) => {
    return isDependencyGraphCircular(dependency, state, encounteredDependencyIds);
  });
};
```

**Detection Strategy:**

1. Track visited variables in Set
2. If variable already visited → circular
3. Recursively check all dependencies
4. Depth-first search with visited tracking

#### 6.4 Dependency Resolution

Variables wait for dependencies before updating (`/public/app/features/variables/state/actions.ts:270-297`):

```typescript
export const processVariableDependencies = async (variable: TypedVariableModel, state: StoreState) => {
  if (!variable.rootStateKey) {
    throw new Error(`rootStateKey not found for variable with id:${variable.id}`);
  }

  if (isDependencyGraphCircular(variable, state)) {
    throw new Error('Circular dependency in dashboard variables detected. Dashboard may not work as expected.');
  }

  const dependencies = getDirectDependencies(variable, state);

  if (!isWaitingForDependencies(variable.rootStateKey, dependencies, state)) {
    return;
  }

  await new Promise<void>((resolve) => {
    const unsubscribe = store.subscribe(() => {
      if (!variable.rootStateKey) {
        throw new Error(`rootStateKey not found for variable with id:${variable.id}`);
      }

      if (!isWaitingForDependencies(variable.rootStateKey, dependencies, store.getState())) {
        unsubscribe();
        resolve();
      }
    });
  });
};
```

**Resolution Strategy:**

1. Check for circular dependencies (error if found)
2. Get direct dependencies
3. If all dependencies Done → proceed immediately
4. Otherwise subscribe to store updates
5. Wait until all dependencies Done
6. Unsubscribe and proceed

#### 6.5 Cascading Updates

When a variable changes, dependent variables update (`/public/app/features/variables/state/actions.ts:598-651`):

```typescript
export const variableUpdated = (
  identifier: KeyedVariableIdentifier,
  emitChangeEvents: boolean,
  events: typeof appEvents = appEvents
): ThunkResult<Promise<void>> => {
  return async (dispatch, getState) => {
    const state = getState();
    const { rootStateKey } = identifier;
    const variableInState = getVariable(identifier, state);

    // if we're initializing variables ignore cascading update
    if (getVariablesState(rootStateKey, state).transaction.status === TransactionStatus.Fetching) {
      if (getVariableRefresh(variableInState) === VariableRefresh.never) {
        await dispatch(upgradeLegacyQueries(toKeyedVariableIdentifier(variableInState)));
        dispatch(completeVariableLoading(identifier));
      }
      return Promise.resolve();
    }

    const variables = getVariablesByKey(rootStateKey, state);
    const g = createGraph(variables);
    const panels = state.dashboard?.getModel()?.panels ?? [];
    const panelVars = getPanelVars(panels);

    const event: VariablesChangedEvent =
      variableInState.type === 'adhoc'
        ? { refreshAll: true, panelIds: [] }  // Adhoc affects all panels
        : {
            refreshAll: false,
            panelIds: Array.from(getAllAffectedPanelIdsForVariableChange([variableInState.id], g, panelVars)),
            variable: getVariable(identifier, state),
          };

    const node = g.getNode(variableInState.name);
    let promises: Array<Promise<void>> = [];
    if (node) {
      promises = node.getOptimizedInputEdges().map((e) => {
        const variable = variables.find((v) => v.name === e.inputNode?.name);
        if (!variable) {
          return Promise.resolve();
        }

        return dispatch(updateOptions(toKeyedVariableIdentifier(variable)));
      });
    }

    return Promise.all(promises).then(() => {
      if (emitChangeEvents) {
        events.publish(new VariablesChanged(event));
        locationService.partial(getQueryWithVariables(rootStateKey, getState));
      }
    });
  };
};
```

**Cascading Flow:**

1. Skip during initialization (transaction in progress)
2. Build dependency graph
3. Identify affected panels
4. Get dependent variables (via optimized input edges)
5. Update dependent variables in parallel
6. Publish `VariablesChanged` event
7. Update URL parameters

### 7. Scene-Based Variable System

#### 7.1 Scene Variables Overview

The Scene-based system provides a modern alternative built on `@grafana/scenes`. Key differences:

**Legacy System**:
- Redux state management
- Adapter pattern with imperative updates
- Global template service
- Dashboard-specific implementation

**Scene System**:
- Scene graph state management
- Reactive scene objects
- Scene-aware interpolation
- Reusable across applications

#### 7.2 Scene Variable Compatibility

The compatibility layer bridges legacy and Scene systems (`/public/app/features/dashboard-scene/utils/getVariablesCompatibility.ts:6-22`):

```typescript
export function getVariablesCompatibility(sceneObject: SceneObject): TypedVariableModel[] {
  const set = sceneGraph.getVariables(sceneObject);
  const keepQueryOptions = true;

  // `sceneVariablesSetToVariables` is also used when transforming the scene to a save model.
  // In those cases, query options will be stripped out.
  // However, when `getVariablesCompatibility` is called from `templateSrv`, it is used to get all variables in the scene.
  // Therefore, options should be kept.
  const legacyModels = sceneVariablesSetToVariables(set, keepQueryOptions);

  // Sadly templateSrv.getVariables returns TypedVariableModel but sceneVariablesSetToVariables return persisted schema model
  // They look close to identical (differ in what is optional in some places).
  // The way templateSrv.getVariables is used it should not matter. it is mostly used to get names of all variables (for query editors).
  // So type and name are important. Maybe some external data sources also check current value so that is also important.
  // @ts-expect-error
  return legacyModels;
}
```

**Used By:**

- `TemplateSrv.getVariables()`: When Scene context active
- Dashboard export: Converting Scene to persisted format
- Variable editors: Providing variable list

#### 7.3 Scene to Legacy Conversion

The `sceneVariablesSetToVariables` function converts Scene variables to legacy format (`/public/app/features/dashboard-scene/serialization/sceneVariablesSetToVariables.ts:54-280`):

**Query Variable Conversion** (lines 67-103):
```typescript
if (sceneUtils.isQueryVariable(variable)) {
  let options: VariableOption[] = [];
  if (keepQueryOptions) {
    options = variableValueOptionsToVariableOptions(variable.state);
  }
  const datasource = getElementDatasource(set, variable, 'variable');
  const variableObj: VariableModel = {
    ...commonProperties,
    current: {
      // @ts-expect-error
      value: variable.state.value,
      // @ts-expect-error
      text: variable.state.text,
    },
    options,
    query: variable.state.query,
    definition: variable.state.definition,
    sort: variable.state.sort,
    refresh: variable.state.refresh,
    regex: variable.state.regex,
    regexApplyTo: variable.state.regexApplyTo,
    allValue: variable.state.allValue,
    includeAll: variable.state.includeAll,
    multi: variable.state.isMulti,
    ...(variable.state.allowCustomValue !== undefined && { allowCustomValue: variable.state.allowCustomValue }),
    skipUrlSync: variable.state.skipUrlSync,
    staticOptions: variable.state.staticOptions?.map((option) => ({
      text: option.label,
      value: String(option.value),
    })),
    staticOptionsOrder: variable.state.staticOptionsOrder,
  };
  // Only add datasource if it exists and is not empty
  if (datasource && Object.keys(datasource).length > 0 && (datasource.uid || datasource.type)) {
    variableObj.datasource = datasource;
  }
  variables.push(variableObj);
}
```

**Key Mappings:**

| Scene Property | Legacy Property | Notes |
|----------------|----------------|-------|
| `value` | `current.value` | Current selected value |
| `text` | `current.text` | Display text |
| `isMulti` | `multi` | Multi-select flag |
| `state.options` | `options` | Option list (conditionally kept) |

**Common Properties** (lines 58-65):
```typescript
const commonProperties = {
  name: variable.state.name,
  label: variable.state.label,
  description: variable.state.description ?? undefined,
  skipUrlSync: Boolean(variable.state.skipUrlSync),
  hide: variable.state.hide || OldVariableHide.dontHide,
  type: variable.state.type,
};
```

#### 7.4 Scene Variable Dependency Management

Scene variables use `variableDependency` instead of adapter `dependsOn` (`/public/app/features/dashboard-scene/variables/utils.ts:17-33`):

```typescript
export const createDependencyEdges = (variables: Array<SceneVariable<SceneVariableState>>): GraphEdge[] => {
  const edges: GraphEdge[] = [];
  for (const variable of variables) {
    for (const other of variables) {
      if (variable === other) {
        continue;
      }

      const dependsOn = variable.variableDependency?.hasDependencyOn(other.state.name);
      if (dependsOn) {
        edges.push({ from: variable.state.name, to: other.state.name });
      }
    }
  }

  return edges;
};
```

**Scene Advantages:**

- **Automatic Tracking**: Scene framework tracks dependencies automatically
- **Reactive Updates**: Changes propagate through scene graph
- **Type Safety**: TypeScript ensures correct variable types
- **Reusability**: Variables can be shared across scenes

#### 7.5 Template Service Scene Integration

`TemplateSrv` detects Scene context and delegates interpolation (`/public/app/features/templating/template_srv.ts:269-291`):

```typescript
replace(
  target?: string,
  scopedVars?: ScopedVars,
  format?: string | Function | undefined,
  interpolations?: VariableInterpolation[]
): string {
  // Scenes compatibility (primary method) is via SceneObject inside scopedVars
  if (scopedVars && scopedVars.__sceneObject) {
    const sceneObject: SceneObject = scopedVars.__sceneObject.value.valueOf();
    return sceneGraph.interpolate(
      sceneObject,
      target,
      scopedVars,
      format as string | VariableCustomFormatterFn | undefined,
      interpolations
    );
  }

  // Scenes compatibility: (secondary method) using current active scene
  if (window.__grafanaSceneContext && window.__grafanaSceneContext.isActive) {
    return sceneGraph.interpolate(
      window.__grafanaSceneContext,
      target,
      scopedVars,
      format as string | VariableCustomFormatterFn | undefined,
      interpolations
    );
  }

  // ... legacy implementation
}
```

**Context Detection:**

1. **`scopedVars.__sceneObject`**: Panel/element-specific scene (most accurate)
2. **`window.__grafanaSceneContext`**: Global active scene (fallback)
3. **Legacy**: Redux-based variable resolution

### 8. Variable Lifecycle and Event Flow

#### 8.1 Variable Initialization Lifecycle

```mermaid
sequenceDiagram
    participant DL as DashboardLoader
    participant VT as VariableTransaction
    participant VA as VariableAdapters
    participant VQR as VariableQueryRunner
    participant TS as TemplateSrv
    participant Redux as Redux Store

    DL->>VT: initVariablesTransaction(uid, dashboard)
    VT->>Redux: variablesInitTransaction({ uid })
    VT->>Redux: addSystemTemplateVariables(__dashboard, __org, __user)
    VT->>Redux: initDashboardTemplating(uid, dashboard)

    loop For each variable
        Redux->>VA: addVariable(variable)
        VA->>Redux: Store initial state
    end

    VT->>TS: updateTimeRange(timeRange)
    TS->>TS: updateIndex()

    VT->>VT: processVariables(uid)

    loop For each variable
        VT->>VT: processVariable(variable)
        VT->>VT: processVariableDependencies(variable)

        alt Has URL parameter
            VT->>VA: setValueFromUrl(variable, urlValue)
            VA->>VA: updateOptions(variable)
            VA->>VQR: Execute query
            VQR->>Redux: Update options
            VA->>Redux: setCurrentValue(option)
        else Refresh on load
            VT->>VA: updateOptions(variable)
            VA->>VQR: Execute query
            VQR->>Redux: Update options
            VQR->>VA: validateSelection()
            VA->>Redux: setCurrentValue(option)
        else Static variable
            VT->>Redux: completeVariableLoading()
        end
    end

    VT->>Redux: variablesCompleteTransaction({ uid })
```

#### 8.2 Variable Update Lifecycle

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant VA as VariableAdapter
    participant Redux as Redux Store
    participant VG as Variable Graph
    participant VQR as VariableQueryRunner
    participant TS as TemplateSrv
    participant PE as Panel Engine

    UI->>VA: setValue(variable, newOption)
    VA->>Redux: setCurrentVariableValue(newOption)
    VA->>VA: variableUpdated(variable)

    VA->>VG: createGraph(allVariables)
    VG->>VG: Identify dependent variables

    loop For each dependent
        VA->>VA: updateOptions(dependent)
        VA->>VQR: queueRequest(dependent)
        VQR->>VQR: Execute query pipeline
        VQR->>Redux: Update dependent options
        VQR->>VA: validateSelection(dependent)
        VA->>Redux: setCurrentValue(dependent)
    end

    VA->>Redux: getAllAffectedPanelIds()
    VA->>PE: publish VariablesChanged event

    PE->>PE: Identify affected panels

    loop For each affected panel
        PE->>TS: replace(query, scopedVars)
        TS->>TS: Interpolate variables
        PE->>PE: Execute panel query
    end

    VA->>Redux: Update URL parameters
```

#### 8.3 Variable Query Execution Flow

```mermaid
graph TB
    A[updateOptions called] --> B[Dispatch updateOptions thunk]
    B --> C[variableStateFetching]
    C --> D{Query variable?}
    D -->|No| E[Update static options]
    D -->|Yes| F[Get datasource]
    F --> G[VQR.queueRequest]
    G --> H[onNewRequest handler]

    H --> I[Get query runner]
    I --> J[Build DataQueryRequest]
    J --> K[Add scopedVars]
    K --> L[runner.runRequest]

    L --> M[RxJS Pipeline]
    M --> N[Filter: Check batch key]
    N --> O[Filter: Wait for Done/Error]
    O --> P[Take first result]
    P --> Q[mergeMap: Error handling]
    Q --> R[toMetricFindValues]
    R --> S[updateOptionsState]
    S --> T[validateVariableSelection]

    T --> U{Search filter?}
    U -->|Yes| V[Skip validation]
    U -->|No| W[validateVariableSelectionState]

    W --> X{Current valid?}
    X -->|Yes| Y[Keep current]
    X -->|No| Z[Select first option]

    Y --> AA[variableStateCompleted]
    Z --> AA
    V --> AA

    AA --> AB[Publish result]
```

## Architecture Diagrams

### Variable System Component Architecture

```mermaid
graph TB
    subgraph "UI Layer"
        VP[Variable Picker]
        VE[Variable Editor]
    end

    subgraph "Adapter Layer"
        AR[Adapter Registry]
        QA[Query Adapter]
        CA[Custom Adapter]
        TA[Textbox Adapter]
        COA[Constant Adapter]
        DA[Datasource Adapter]
        IA[Interval Adapter]
        AA[Adhoc Adapter]
        SA[System Adapter]
    end

    subgraph "State Management"
        KVR[KeyedVariables Reducer]
        SR[Shared Reducer]
        VR[Variables Reducer]
        TR[Transaction Reducer]
        Redux[(Redux Store)]
    end

    subgraph "Query Execution"
        VQR[VariableQueryRunner]
        QRS[Query Runners]
        LQR[Legacy Runner]
        SQR[Standard Runner]
        CQR[Custom Runner]
        DQR[Datasource Runner]
    end

    subgraph "Interpolation"
        TS[TemplateSrv]
        FR[Format Registry]
        MR[Macro Registry]
    end

    subgraph "Scene System"
        SV[Scene Variables]
        SC[Scene Compatibility]
        SI[Scene Interpolation]
    end

    VP --> AR
    VE --> AR
    AR --> QA
    AR --> CA
    AR --> TA
    AR --> COA
    AR --> DA
    AR --> IA
    AR --> AA
    AR --> SA

    QA --> KVR
    CA --> KVR
    TA --> KVR
    COA --> KVR
    DA --> KVR
    IA --> KVR
    AA --> KVR
    SA --> KVR

    KVR --> SR
    KVR --> VR
    KVR --> TR
    SR --> Redux
    VR --> Redux
    TR --> Redux

    QA --> VQR
    VQR --> QRS
    QRS --> LQR
    QRS --> SQR
    QRS --> CQR
    QRS --> DQR

    Redux --> TS
    TS --> FR
    TS --> MR

    TS --> SC
    SV --> SC
    SC --> SI
    SI --> TS
```

### Variable Dependency and Update Flow

```mermaid
graph LR
    subgraph "Variables"
        V1[Datasource Var<br/>$datasource]
        V2[Query Var 1<br/>$region<br/>datasource: $datasource]
        V3[Query Var 2<br/>$server<br/>query: region=$region]
        V4[Custom Var<br/>$env]
    end

    subgraph "Dependency Graph"
        V2 -.depends on.-> V1
        V3 -.depends on.-> V2
        V3 -.depends on.-> V1
    end

    subgraph "Update Cascade"
        U1[Update $datasource]
        U2[Cascade to $region]
        U3[Cascade to $server]
        U4[Panels refresh]
    end

    U1 --> U2
    U2 --> U3
    U3 --> U4

    V1 -.triggers.-> U1
    V2 -.triggered by.-> U2
    V3 -.triggered by.-> U3
```

## Code Reference Summary

### Core Architecture Files

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/variables/adapters.ts` | 10-28 | Adapter interface and registry |
| `/public/app/app.ts` | 210-225 | Adapter registration and initialization |

### Variable Type Implementations

| Type | Adapter File | Key Lines |
|------|-------------|-----------|
| Query | `/public/app/features/variables/query/adapter.ts` | 17-57 |
| Custom | `/public/app/features/variables/custom/adapter.ts` | 17-52 |
| Textbox | `/public/app/features/variables/textbox/adapter.ts` | 15-54 |
| Constant | `/public/app/features/variables/constant/adapter.ts` | 15-50 |
| Datasource | `/public/app/features/variables/datasource/adapter.ts` | 16-51 |
| Interval | `/public/app/features/variables/interval/adapter.ts` | 16-51 |
| Adhoc | `/public/app/features/variables/adhoc/adapter.ts` | 18-46 |
| System | `/public/app/features/variables/system/adapter.ts` | 10-45 |

### Query Execution

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/variables/query/VariableQueryRunner.ts` | 50-210 | Main query runner class |
| `/public/app/features/variables/query/queryRunners.ts` | 45-186 | Query runner implementations |
| `/public/app/features/variables/query/operators.ts` | 21-183 | RxJS pipeline operators |

### State Management

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/variables/state/keyedVariablesReducer.ts` | 9-65 | Keyed state architecture |
| `/public/app/features/variables/state/reducers.ts` | 11-43 | Templating state structure |
| `/public/app/features/variables/state/sharedReducer.ts` | 14-204 | Shared variable actions |
| `/public/app/features/variables/state/actions.ts` | 115-1124 | Variable action creators |
| `/public/app/features/variables/state/types.ts` | 5-29 | State type definitions |

### Interpolation

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/templating/template_srv.ts` | 49-418 | Template service implementation |
| `/public/app/features/variables/utils.ts` | 33, 41-55 | Variable regex and containsVariable |

### Scene System

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/dashboard-scene/utils/getVariablesCompatibility.ts` | 6-22 | Scene compatibility layer |
| `/public/app/features/dashboard-scene/serialization/sceneVariablesSetToVariables.ts` | 54-597 | Scene to legacy conversion |
| `/public/app/features/dashboard-scene/variables/utils.ts` | 9-33 | Scene dependency utilities |

---

*This documentation provides a complete architectural overview of Grafana's variable system. For specific implementation details, refer to the code references provided with line numbers.*
