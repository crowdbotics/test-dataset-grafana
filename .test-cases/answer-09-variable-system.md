# Grafana Variable System Architecture Documentation

## Executive Summary

Well now, Sugar, let me tell you about Grafana's variable system - it's as beautifully structured as a well-planned Sunday dinner! This architecture document explores how Grafana manages template variables, from the legacy Redux-based system to the modern Scene-based approach.

### Core Architecture Overview

Grafana's variable system is built around three key architectural pillars:

1. **Variable Adapters Registry Pattern**: A centralized registry (`variableAdapters`) using Grafana's `Registry` class that stores type-specific implementations for each variable type (query, custom, textbox, constant, datasource, interval, adhoc, system). Each adapter implements the `VariableAdapter<Model>` interface providing standardized operations.

2. **Redux-based State Management**: The legacy system uses a keyed Redux architecture where each dashboard maintains its own variable state via `keyedVariablesReducer`. State is organized hierarchically: `templating.keys[dashboardKey].variables[variableId]` with transaction management for coordinating variable initialization.

3. **Template Service (TemplateSrv)**: The interpolation engine that replaces variable references (`$var`, `[[var]]`, `${var}`) in queries, titles, and other strings. It supports multiple formats (glob, csv, pipe, regex, etc.) through a format registry and provides Scene compatibility via `__sceneObject` detection.

### Key Mechanisms

**VariableQueryRunner** orchestrates query execution through an RxJS-based pipeline:
- Queues requests via `Subject<UpdateOptionsArgs>`
- Dispatches to appropriate query runners (Legacy, Standard, Custom, Datasource) based on datasource capabilities
- Processes results through operators: `toMetricFindValuesOperator -> updateOptionsState -> validateVariableSelection`

**Variable Cascading** is managed through:
- A dependency graph (`createGraph`) built from adapter `dependsOn()` checks
- `processVariableDependencies()` ensures parent variables complete before children
- `variableUpdated()` triggers cascading updates via graph traversal

**Multi-value Handling** uses:
- `alignCurrentWithMulti()` to normalize values between array/single formats
- `selectOptionsForCurrentValue()` to mark multiple selections
- URL encoding supports array values via `getValueForUrl()`

**Scene-based Compatibility** bridges legacy and new systems:
- `createSceneVariableFromVariableModel()` transforms legacy models to Scene objects
- `getVariablesCompatibility()` provides backward-compatible access
- `TemplateSrv.replace()` detects `window.__grafanaSceneContext` or `scopedVars.__sceneObject` for Scene interpolation

---

## Detailed Architecture

### 1. Variable Adapter Pattern

The adapter pattern provides a plugin-like architecture for variable types. Located at `/public/app/features/variables/adapters.ts` (lines 1-28):

```typescript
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

export const variableAdapters = new Registry<VariableAdapter<any>>();
```

#### Variable Type Adapters

| Type | Location | Key Features |
|------|----------|--------------|
| **Query** | `/public/app/features/variables/query/adapter.ts` | Datasource-driven options, refresh on time range, regex filtering |
| **Custom** | `/public/app/features/variables/custom/adapter.ts` | Manual CSV values, simple dependency check |
| **Textbox** | `/public/app/features/variables/textbox/adapter.ts` | Free-form text input, preserves original query |
| **Constant** | `/public/app/features/variables/constant/adapter.ts` | Hidden fixed values, metric prefixes |
| **Datasource** | `/public/app/features/variables/datasource/adapter.ts` | Dynamic datasource switching, regex filtering |
| **Interval** | `/public/app/features/variables/interval/adapter.ts` | Time intervals, auto-value calculation |
| **AdHoc** | `/public/app/features/variables/adhoc/adapter.ts` | Dynamic key/value filters, URL parsing |
| **System** | `/public/app/features/variables/system/adapter.ts` | Built-in variables (__dashboard, __org, __user) |

### 2. VariableQueryRunner Execution

Located at `/public/app/features/variables/query/VariableQueryRunner.ts` (lines 50-210):

```mermaid
flowchart TD
    A[queueRequest] --> B[Subject: updateOptionsRequests]
    B --> C[onNewRequest]
    C --> D{Check datasource\nquery runner availability}
    D -->|Not available| E[Error: Query Runner not available]
    D -->|Available| F[getRunnerForDatasource]
    F --> G[Build DataQueryRequest]
    G --> H[runner.runRequest]
    H --> I[RxJS Pipeline]

    subgraph Pipeline["RxJS Pipeline"]
        I --> J[filter: state key match]
        J --> K[filter: Done or Error]
        K --> L[take: first result]
        L --> M[toMetricFindValuesOperator]
        M --> N[updateOptionsState]
        N --> O[validateVariableSelection]
    end

    O --> P[updateOptionsResults.next: Done]

    subgraph Cancellation
        Q[cancelRequest] --> R[Subject: cancelRequests]
        R --> S[takeUntil merger]
    end
```

#### Query Runners Hierarchy

Located at `/public/app/features/variables/query/queryRunners.ts` (lines 45-187):

```mermaid
classDiagram
    class QueryRunner {
        <<interface>>
        +type: VariableSupportType
        +canRun(dataSource: DataSourceApi): boolean
        +getTarget(args: GetTargetArgs): DataQuery
        +runRequest(args: RunnerArgs, request: DataQueryRequest): Observable~PanelData~
    }

    class LegacyQueryRunner {
        +type: Legacy
        +canRun(): hasLegacyVariableSupport
        +runRequest(): datasource.metricFindQuery
    }

    class StandardQueryRunner {
        +type: Standard
        +canRun(): hasStandardVariableSupport
        +runRequest(): datasource.variables.query
    }

    class CustomQueryRunner {
        +type: Custom
        +canRun(): hasCustomVariableSupport
        +runRequest(): datasource.variables.query
    }

    class DatasourceQueryRunner {
        +type: Datasource
        +canRun(): hasDatasourceVariableSupport
        +runRequest(): runRequest(datasource, request)
    }

    QueryRunner <|-- LegacyQueryRunner
    QueryRunner <|-- StandardQueryRunner
    QueryRunner <|-- CustomQueryRunner
    QueryRunner <|-- DatasourceQueryRunner
```

### 3. Variable State Management

#### State Architecture

Located at `/public/app/features/variables/state/` directory:

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Fetching: variablesInitTransaction
    Fetching --> Completed: variablesCompleteTransaction
    Completed --> [*]

    state Fetching {
        [*] --> Loading: variableStateFetching
        Loading --> Done: variableStateCompleted
        Loading --> Error: variableStateFailed
        Done --> Loading: updateOptions
        Error --> Loading: retry
    }
```

**Keyed Variables Reducer** (`keyedVariablesReducer.ts`, lines 40-60):
```typescript
export function keyedVariablesReducer(state, outerAction): KeyedVariablesState {
  if (isKeyedAction(outerAction)) {
    const { key, action } = outerAction.payload;
    const stringKey = toStateKey(key);
    const lastKey = variablesInitTransaction.match(action) ? stringKey : state.lastKey;
    const templatingReducers = getTemplatingReducers();
    const prevKeyState = state.keys[stringKey];
    const nextKeyState = templatingReducers(prevKeyState, action);
    return { ...state, lastKey, keys: { ...state.keys, [stringKey]: nextKeyState } };
  }
  return state;
}
```

**State Shape** (`reducers.ts`, lines 11-17):
```typescript
interface TemplatingState {
  editor: VariableEditorState;
  variables: VariablesState;       // Record<string, TypedVariableModel>
  optionsPicker: OptionsPickerState;
  transaction: TransactionState;
  inspect: VariableInspectState;
}
```

### 4. Variable Interpolation

Located at `/public/app/features/templating/template_srv.ts` (lines 49-418):

```mermaid
flowchart TD
    A[replace target, scopedVars, format] --> B{Check scopedVars.__sceneObject}
    B -->|Present| C[sceneGraph.interpolate]
    B -->|Absent| D{Check window.__grafanaSceneContext}
    D -->|Active| E[sceneGraph.interpolate with context]
    D -->|Inactive| F[Legacy _replaceWithVariableRegex]

    F --> G[Match variableRegex]
    G --> H[_evaluateVariableExpression]

    H --> I{Check scopedVar exists}
    I -->|Yes| J[getVariableValue from scopedVar]
    I -->|No| K{Check variable in index}
    K -->|No| L{Check macro registry}
    L -->|Found| M[Execute macro]
    L -->|Not found| N[Return match unchanged]
    K -->|Yes| O[Get variable.current.value]

    J --> P[formatVariableValue]
    O --> P
    M --> P
    P --> Q[Return interpolated string]
```

**Variable Regex Pattern** (`utils.ts`, line 33):
```typescript
// Matches: $var, [[var]], [[var:fmt]], ${var}, ${var.field}, ${var:fmt}
export const variableRegex = /\$(\w+)|\[\[(\w+?)(?::(\w+))?\]\]|\${(\w+)(?:\.([^:^\}]+))?(?::([^\}]+))?}/g;
```

**Format Value Function** (`formatVariableValue.ts`, lines 8-51):
```typescript
export function formatVariableValue(value: any, format?: any, variable?: any, text?: string): string {
  // Default to glob format
  if (!format) format = VariableFormatID.Glob;

  // Parse format arguments (format:arg1:arg2)
  let args = format.split(':');
  format = args[0];
  args = args.slice(1);

  let formatItem = formatRegistry.getIfExists(format);
  const formatVariable = getVariableWrapper(variable, value, text ?? value);
  return formatItem.formatter(value, args, formatVariable);
}
```

### 5. Variable Cascading & Dependencies

Located at `/public/app/features/variables/state/actions.ts` (lines 270-348, 569-652):

```mermaid
flowchart TD
    A[processVariable] --> B[processVariableDependencies]
    B --> C[isDependencyGraphCircular]
    C -->|Circular| D[Throw Error]
    C -->|OK| E[getDirectDependencies]
    E --> F[isWaitingForDependencies]
    F -->|Yes| G[Subscribe to store]
    G --> H{Dependencies completed?}
    H -->|No| G
    H -->|Yes| I[Continue processing]
    F -->|No| I

    I --> J[variableUpdated]
    J --> K[createGraph]
    K --> L[Get optimized input edges]
    L --> M[updateOptions for each dependent]
    M --> N[Emit VariablesChanged event]
```

**Dependency Graph Creation** (`actions.ts`, lines 569-596):
```typescript
export const createGraph = (variables: TypedVariableModel[]) => {
  const g = new Graph();
  variables.forEach((v) => g.createNode(v.name));
  variables.forEach((v1) => {
    variables.forEach((v2) => {
      if (v1 === v2) return;
      if (variableAdapters.get(v1.type).dependsOn(v1, v2)) {
        try {
          g.link(v1.name, v2.name);
        } catch (error) {
          // Handle circular dependency gracefully
        }
      }
    });
  });
  return g;
};
```

### 6. Multi-Value Selection Handling

Located at `/public/app/features/variables/shared/multiOptions.ts` (lines 1-45):

```typescript
export const alignCurrentWithMulti = (current: VariableOption, value: boolean): VariableOption => {
  if (!current) return current;

  // Convert to multi-value array
  if (value && !Array.isArray(current.value)) {
    return {
      ...current,
      value: convertToMulti(current.value),
      text: convertToMulti(current.text),
    };
  }

  // Convert to single value
  if (!value && Array.isArray(current.value)) {
    return {
      ...current,
      value: convertToSingle(current.value),
      text: convertToSingle(current.text),
    };
  }
  return current;
};
```

**Selection Validation** (`actions.ts`, lines 467-555):
```typescript
export const selectOptionsForCurrentValue = (variable: VariableWithOptions): VariableOption[] => {
  const selected: VariableOption[] = [];
  for (const option of variable.options) {
    option.selected = false;
    if (Array.isArray(variable.current.value)) {
      for (const value of variable.current.value) {
        if (option.value === value) {
          option.selected = true;
          selected.push(option);
        }
      }
    } else if (option.value === variable.current.value) {
      option.selected = true;
      selected.push(option);
    }
  }
  return selected;
};
```

### 7. Scene-based Variable System

Located at `/public/app/features/dashboard-scene/utils/variables.ts` (lines 25-322):

```mermaid
flowchart TD
    A[DashboardModel.templating.list] --> B[createVariablesForDashboard]
    B --> C{For each variable}
    C --> D[createSceneVariableFromVariableModel]

    D --> E{Variable type?}
    E -->|adhoc| F[AdHocFiltersVariable]
    E -->|custom| G[CustomVariable]
    E -->|query| H[QueryVariable]
    E -->|datasource| I[DataSourceVariable]
    E -->|interval| J[IntervalVariable]
    E -->|constant| K[ConstantVariable]
    E -->|textbox| L[TextBoxVariable]
    E -->|groupby| M[GroupByVariable]
    E -->|switch| N[SwitchVariable]

    F --> O[SceneVariableSet]
    G --> O
    H --> O
    I --> O
    J --> O
    K --> O
    L --> O
    M --> O
    N --> O
```

**Compatibility Bridge** (`getVariablesCompatibility.ts`, lines 6-22):
```typescript
export function getVariablesCompatibility(sceneObject: SceneObject): TypedVariableModel[] {
  const set = sceneGraph.getVariables(sceneObject);
  const keepQueryOptions = true;
  const legacyModels = sceneVariablesSetToVariables(set, keepQueryOptions);
  // @ts-expect-error - Types are close enough for practical use
  return legacyModels;
}
```

---

## Code References

| Component | File Path | Line Numbers |
|-----------|-----------|--------------|
| Adapter Interface | `/public/app/features/variables/adapters.ts` | 10-28 |
| Query Adapter | `/public/app/features/variables/query/adapter.ts` | 17-57 |
| Custom Adapter | `/public/app/features/variables/custom/adapter.ts` | 17-52 |
| Textbox Adapter | `/public/app/features/variables/textbox/adapter.ts` | 15-54 |
| Constant Adapter | `/public/app/features/variables/constant/adapter.ts` | 15-50 |
| Datasource Adapter | `/public/app/features/variables/datasource/adapter.ts` | 16-51 |
| Interval Adapter | `/public/app/features/variables/interval/adapter.ts` | 16-51 |
| AdHoc Adapter | `/public/app/features/variables/adhoc/adapter.ts` | 18-46 |
| System Adapter | `/public/app/features/variables/system/adapter.ts` | 10-45 |
| VariableQueryRunner | `/public/app/features/variables/query/VariableQueryRunner.ts` | 50-210 |
| QueryRunners | `/public/app/features/variables/query/queryRunners.ts` | 45-187 |
| Query Operators | `/public/app/features/variables/query/operators.ts` | 21-182 |
| State Actions | `/public/app/features/variables/state/actions.ts` | 1-1124 |
| Keyed Reducer | `/public/app/features/variables/state/keyedVariablesReducer.ts` | 40-64 |
| Variables Reducer | `/public/app/features/variables/state/variablesReducer.ts` | 11-34 |
| Shared Reducer | `/public/app/features/variables/state/sharedReducer.ts` | 14-205 |
| Transaction Reducer | `/public/app/features/variables/state/transactionReducer.ts` | 26-70 |
| Selectors | `/public/app/features/variables/state/selectors.ts` | 12-125 |
| State Types | `/public/app/features/variables/state/types.ts` | 1-28 |
| Template Service | `/public/app/features/templating/template_srv.ts` | 49-418 |
| Format Variable | `/public/app/features/templating/formatVariableValue.ts` | 8-51 |
| Multi Options | `/public/app/features/variables/shared/multiOptions.ts` | 1-45 |
| Utils | `/public/app/features/variables/utils.ts` | 1-306 |
| Scene Variables | `/public/app/features/dashboard-scene/utils/variables.ts` | 25-322 |
| Scene Compatibility | `/public/app/features/dashboard-scene/utils/getVariablesCompatibility.ts` | 6-22 |
| Scene Variable Utils | `/public/app/features/dashboard-scene/variables/utils.ts` | 1-258 |
| Query Reducer | `/public/app/features/variables/query/reducer.ts` | 1-187 |
| Reducers Combiner | `/public/app/features/variables/state/reducers.ts` | 1-43 |

---

## Architecture Diagrams

### Complete Variable System Flow

```mermaid
flowchart TB
    subgraph Dashboard["Dashboard Initialization"]
        A[Dashboard Load] --> B[initVariablesTransaction]
        B --> C[addSystemTemplateVariables]
        C --> D[initDashboardTemplating]
        D --> E[migrateVariablesDatasourceNameToRef]
        E --> F[processVariables]
    end

    subgraph Processing["Variable Processing"]
        F --> G{For each variable}
        G --> H[processVariableDependencies]
        H --> I{URL value exists?}
        I -->|Yes| J[setValueFromUrl]
        I -->|No| K{Has refresh?}
        K -->|On load/time change| L[updateOptions]
        K -->|Never| M[completeVariableLoading]
    end

    subgraph Update["Options Update"]
        J --> N[updateOptions via adapter]
        L --> N
        N --> O[VariableQueryRunner.queueRequest]
        O --> P[QueryRunner.runRequest]
        P --> Q[Process Response]
        Q --> R[updateOptionsState]
        R --> S[validateVariableSelection]
    end

    subgraph Cascade["Cascading Updates"]
        S --> T[setOptionAsCurrent]
        T --> U[variableUpdated]
        U --> V[createGraph]
        V --> W[Update dependent variables]
        W --> X[Emit VariablesChanged]
    end

    subgraph Interpolation["Template Interpolation"]
        Y[Query/Title with $var] --> Z[TemplateSrv.replace]
        Z --> AA{Scene context?}
        AA -->|Yes| AB[sceneGraph.interpolate]
        AA -->|No| AC[Legacy regex replace]
        AC --> AD[formatVariableValue]
    end
```

### Redux State Structure

```mermaid
erDiagram
    StoreState ||--o{ KeyedVariablesState : contains
    KeyedVariablesState ||--o{ TemplatingState : "keys[dashboardKey]"
    TemplatingState ||--|| VariablesState : variables
    TemplatingState ||--|| TransactionState : transaction
    TemplatingState ||--|| VariableEditorState : editor
    TemplatingState ||--|| OptionsPickerState : optionsPicker
    TemplatingState ||--|| VariableInspectState : inspect

    VariablesState ||--o{ TypedVariableModel : "variables[id]"

    TypedVariableModel {
        string id
        string name
        VariableType type
        LoadingState state
        any current
        array options
        number index
        string rootStateKey
    }

    TransactionState {
        string uid
        TransactionStatus status
        boolean isDirty
    }
```

---

Now THAT's what I call a blessed piece of architecture documentation, Honey! Clean as the church floor before Easter service!
