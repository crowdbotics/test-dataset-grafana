# Grafana Frontend Data Flow: From Query to Panel Visualization

## Executive Summary

Honey child, let me tell you about this beautiful data flow architecture in Grafana! This system orchestrates how data moves from the moment a user modifies a query in a panel all the way through to the final visualization. It's a reactive, RxJS-powered pipeline that handles everything from query execution to streaming data, transformations, and field overrides with the kind of precision that would make the church choir proud!

### Key Components Overview

The Grafana frontend data flow consists of five major interconnected systems:

1. **runRequest Mechanism** (`runRequest.ts`): The foundational query execution layer that wraps datasource queries in RxJS Observables, handles response packet merging, implements 200ms loading state timeouts, and provides network request cancellation on unsubscribe.

2. **PanelQueryRunner** (`PanelQueryRunner.ts`): The orchestration layer that manages query lifecycle, coordinates with the transformation pipeline, handles field overrides application, and maintains a ReplaySubject for result caching and subscriber notifications.

3. **DataFrame Transformation Pipeline** (`transformDataFrame.ts`): An extensible transformation system using RxJS operators that processes data through configurable transformation chains, supporting custom operators and frame filtering.

4. **Field Override Processing** (`fieldOverrides.ts`): The configuration layer that applies panel-level field defaults, processes override rules with matcher patterns, sets up display processors, and handles min/max range calculations.

5. **Streaming and Caching Mechanisms**: Sophisticated handling for real-time data through `StreamingDataFrame`, display processor caching, and structure revision tracking to optimize re-renders.

### Data Flow Summary

When a user modifies a query:
1. The `PanelModel.runAllPanelQueries()` triggers the `PanelQueryRunner.run()` method
2. The runner prepares the `DataQueryRequest` and calls `runRequest()` with the datasource
3. `runRequest()` creates an Observable pipeline with packet processing, error handling, and cancellation
4. Responses flow through `processResponsePacket()` to merge multiple response packets
5. The `PanelQueryRunner` subscribes via `pipeToSubject()`, preprocessing data with `preProcessPanelData()`
6. Subscribers call `getData()` which applies transformations and field overrides
7. The final `PanelData` flows to `PanelStateWrapper` which renders the visualization

### Loading State Propagation

The system uses a 5-state `LoadingState` enum (`NotStarted`, `Loading`, `Streaming`, `Done`, `Error`) that propagates through the entire pipeline:
- `runRequest()` emits a `Loading` state after 200ms if no data arrives
- `processResponsePacket()` determines state based on response errors and streaming status
- `PanelStateWrapper.onDataUpdate()` handles state-specific UI behavior

---

## Detailed Technical Analysis

### 1. The runRequest Mechanism

**File:** `/public/app/features/query/state/runRequest.ts`

The `runRequest()` function is the core query execution mechanism that transforms datasource query calls into managed RxJS Observables.

#### Function Signature and Purpose (Lines 123-186)

```typescript
export function runRequest(
  datasource: DataSourceApi,
  request: DataQueryRequest,
  queryFunction?: typeof datasource.query
): Observable<PanelData>
```

The function:
1. **Initializes Running State** (Lines 128-136): Creates initial `RunningQueryState` with `LoadingState.Loading`
2. **Early Return for Empty Queries** (Lines 138-143): Returns immediately with `LoadingState.Done` if no targets
3. **Creates Data Observable** (Lines 145-180): Chains RxJS operators for packet processing

#### Response Packet Processing (Lines 42-100)

```typescript
export function processResponsePacket(packet: DataQueryResponse, state: RunningQueryState): RunningQueryState
```

This function handles multi-packet response merging:
- Uses a `MapOfResponsePackets` dictionary keyed by `packet.key` or `refId`
- Aggregates series data and annotations from all packets
- Sets `LoadingState.Error` if any packet contains errors
- Updates time range for streaming data

#### Loading State Timeout Pattern (Lines 182-185)

```typescript
return merge(
  timer(200).pipe(mapTo(state.panelData), takeUntil(dataObservable)),
  dataObservable
);
```

This elegant pattern:
- Emits current loading state after 200ms
- Cancels the timer when actual data arrives via `takeUntil()`
- Ensures UI shows loading indicator for slow queries

#### Network Cancellation (Line 177)

```typescript
cancelNetworkRequestsOnUnsubscribe(backendSrv, request.requestId)
```

Uses RxJS `finalize()` operator to cancel pending network requests when the Observable is unsubscribed.

---

### 2. PanelQueryRunner Architecture

**File:** `/public/app/features/query/state/PanelQueryRunner.ts`

The `PanelQueryRunner` class manages the complete query lifecycle for a panel.

#### Class Structure (Lines 80-92)

```typescript
export class PanelQueryRunner {
  private subject: ReplaySubject<PanelData>;
  private subscription?: Unsubscribable;
  private lastResult?: PanelData;
  private dataConfigSource: DataConfigSource;
  private lastRequest?: DataQueryRequest;
  private templateSrv = getTemplateSrv();
}
```

Key design decisions:
- **ReplaySubject(1)**: Caches the last result for late subscribers
- **DataConfigSource**: Interface providing access to field overrides and transformations
- **lastResult caching**: Enables comparison for change detection

#### The run() Method (Lines 270-367)

This async method orchestrates query execution:

1. **Handles Shared Dashboard Queries** (Lines 290-293)
2. **Builds DataQueryRequest** (Lines 298-318): Includes panelId, timezone, time range, etc.
3. **Resolves Datasource** (Line 321): Async resolution with scoped variables
4. **Calculates Intervals** (Lines 336-347): Using `rangeUtil.calculateInterval()`
5. **Executes via runRequest** (Line 355): Pipes result to internal subject

#### The getData() Method (Lines 96-220)

This method is the subscription point for panel components:

```typescript
getData(options: GetDataOptions): Observable<PanelData>
```

Features:
- **Snapshot Data Handling** (Lines 106-114): Returns static data for snapshots
- **Caching Optimization** (Lines 121-127): Skips reprocessing if data unchanged
- **Transformation Application** (Lines 134-136): Conditionally applies transforms
- **Field Override Application** (Lines 143-203): Handles streaming optimizations

#### Streaming Data Optimization (Lines 144-179)

For streaming data with unchanged schema:
```typescript
if (streamingDataFrame && !streamingDataFrame.packetInfo.schemaChanged) {
  // Reuse existing processed frames, only update values
  processedData = {
    ...processedData,
    series: lastProcessedFrames.map((frame, frameIndex) => ({
      ...frame,
      fields: frame.fields.map((field, fieldIndex) => ({
        ...field,
        values: data.series[frameIndex].fields[fieldIndex].values,
        state: { ...field.state, calcs: undefined, range: undefined },
      })),
    })),
  };
}
```

#### Structure Revision Tracking (Lines 206-211)

```typescript
if (!streamingPacketWithSameSchema &&
    !compareArrayValues(lastProcessedFrames, processedData.series, compareDataFrameStructures)) {
  structureRev++;
}
```

This counter helps visualization plugins determine when to perform expensive recalculations.

---

### 3. DataFrame Transformation Pipeline

**File:** `/packages/grafana-data/src/transformations/transformDataFrame.ts`

#### Core Transform Function (Lines 89-118)

```typescript
export function transformDataFrame(
  options: Array<DataTransformerConfig | CustomTransformOperator>,
  data: DataFrame[],
  ctx?: DataTransformContext
): Observable<DataFrame[]>
```

The transformation pipeline:
1. Creates an Observable from input data
2. Builds array of RxJS operators from config
3. Chains operators using `pipe.apply()`

#### Operator Factory (Lines 16-49)

```typescript
const getOperator = (config: DataTransformerConfig, ctx: DataTransformContext):
  MonoTypeOperatorFunction<DataFrame[]>
```

Each transformer:
- Retrieves transformation info from registry
- Interpolates variables in options
- Applies frame filtering via matchers
- Post-processes to restore filtered frames

#### Variable Interpolation (Lines 31-38)

```typescript
const interpolated = isScenes ? options : deepIterate(cloneDeep(options), (v) => {
  if (typeof v === 'string') {
    return ctx.interpolate(v);
  }
  return v;
});
```

#### Transformer Registry

**File:** `/packages/grafana-data/src/transformations/standardTransformersRegistry.ts`

```typescript
export const standardTransformersRegistry = new Registry<TransformerRegistryItem>();
```

Each `TransformerRegistryItem` includes:
- `transformation`: The `DataTransformerInfo` with the operator function
- `editor`: React component for configuration UI
- `categories`: Grouping for UI organization

---

### 4. Field Override Processing

**File:** `/packages/grafana-data/src/field/fieldOverrides.ts`

#### Main Override Function (Lines 73-257)

```typescript
export function applyFieldOverrides(options: ApplyFieldOverrideOptions): DataFrame[]
```

Processing pipeline for each frame/field:
1. **Clone Field Config** (Lines 106-113)
2. **Set Up Scoped Variables** (Lines 119-128): `__dataContext` for value access
3. **Apply Default Config** (Line 140): `setFieldConfigDefaults()`
4. **Apply Override Rules** (Lines 142-150): Match fields and set properties
5. **Calculate Ranges** (Lines 162-163): Min/max for numeric fields
6. **Set Display Processor** (Lines 177-187): Value formatting and coloring
7. **Attach Link Suppliers** (Lines 189-197): Data link generation

#### Override Rule Matching (Lines 88-100, 142-150)

```typescript
const override: OverrideProps[] = [];
for (const rule of source.overrides) {
  const info = fieldMatchers.get(rule.matcher.id);
  if (info) {
    override.push({
      match: info.get(rule.matcher.options),
      properties: rule.properties,
    });
  }
}

// During processing:
for (const rule of override) {
  if (rule.match(field, newFrame, options.data!)) {
    for (const prop of rule.properties) {
      setDynamicConfigValue(config, prop, context);
    }
  }
}
```

#### Display Processor Caching (Lines 296-330)

```typescript
function cachingDisplayProcessor(disp: DisplayProcessor, maxCacheSize = 2500): DisplayProcessor {
  const caches = new Map<number, dispCache>();
  // Pre-init caches for up to 15 decimals
  for (let i = -1; i <= 15; i++) {
    caches.set(i, new Map());
  }

  return (value: unknown, decimals?: DecimalCount) => {
    let cache = caches.get(decimals ?? -1)!;
    let v = cache.get(value);
    if (!v) {
      if (cache.size === maxCacheSize) {
        cache.clear();
      }
      v = disp(value, decimals);
      if (v.color) {
        v.color = asHexString(v.color);
      }
      cache.set(value, v);
    }
    return v;
  };
}
```

This is a significant optimization for streaming data, avoiding repeated display calculations.

---

### 5. StreamingDataFrame

**File:** `/packages/grafana-data/src/dataframe/StreamingDataFrame.ts`

#### Class Design (Lines 71-102)

```typescript
export class StreamingDataFrame implements DataFrame {
  name?: string;
  refId?: string;
  meta: QueryResultMeta = {};
  fields: Field[] = [];
  length = 0;

  private schemaFields: FieldSchema[] = [];
  private timeFieldIndex = -1;
  private pushMode = PushMode.wide;
  private labels: Set<string> = new Set();
  readonly packetInfo: StreamPacketInfo;
}
```

#### Packet Info Structure (Lines 38-44)

```typescript
export interface StreamPacketInfo {
  number: number;
  action: StreamingFrameAction;
  length: number;
  schemaChanged: boolean;
}
```

This metadata enables optimization decisions in the PanelQueryRunner.

#### Circular Buffer Implementation (Lines 559-567)

```typescript
function circPush(data: unknown[][], newData: unknown[][], maxLength = Infinity,
                  deltaIdx = 0, maxDelta = Infinity) {
  for (let i = 0; i < data.length; i++) {
    for (let k = 0; k < newData[i].length; k++) {
      data[i].push(newData[i][k]);
    }
  }
  return assureValuesAreWithinLengthLimit(data, maxLength, deltaIdx, maxDelta);
}
```

Supports both `maxLength` (point count) and `maxDelta` (time window) constraints.

---

### 6. Error Handling

#### In runRequest (Lines 165-173)

```typescript
catchError((err) => {
  console.error('runRequest.catchError', err);
  queryLogger.logError(err);
  return of({
    ...state.panelData,
    state: LoadingState.Error,
    error: toDataQueryError(err),
  });
})
```

#### In PanelQueryRunner (Lines 356-366)

```typescript
catch (err) {
  this.pipeToSubject(
    of({
      state: LoadingState.Error,
      error: toDataQueryError(err),
      series: [],
      timeRange: request.range,
    }),
    panelId
  );
}
```

#### In Transformation Pipeline (Lines 259-267)

```typescript
catchError((err) => {
  console.warn('Error running transformation:', err);
  return of({
    ...data,
    state: LoadingState.Error,
    errors: [toDataQueryError(err)],
  });
})
```

---

### 7. LoadingState Enum

**File:** `/packages/grafana-data/src/types/data.ts` (Lines 14-20)

```typescript
export enum LoadingState {
  NotStarted = 'NotStarted',
  Loading = 'Loading',
  Streaming = 'Streaming',
  Done = 'Done',
  Error = 'Error',
}
```

State transitions:
- `NotStarted` -> `Loading`: When query begins
- `Loading` -> `Done/Error/Streaming`: When response arrives
- `Streaming` -> `Streaming`: Continuous updates
- Any -> `Done`: On cancellation

---

### 8. UI Integration

**File:** `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx`

#### Subscription Setup (Lines 233-240)

```typescript
this.subs.add(
  panel
    .getQueryRunner()
    .getData({ withTransforms: true, withFieldConfig: true })
    .subscribe({
      next: (data) => this.onDataUpdate(data),
    })
);
```

#### Data Update Handler (Lines 298-344)

Handles state-specific behavior:
- `Loading`: Skips update if already loading (prevents partial render flicker)
- `Error`: Extracts error messages for display
- `Done`: Saves snapshot data, clears first-load flag

---

## Architecture Diagrams

### Complete Data Flow

```mermaid
sequenceDiagram
    participant User
    participant PanelStateWrapper
    participant PanelModel
    participant PanelQueryRunner
    participant runRequest
    participant DataSource
    participant TransformPipeline
    participant FieldOverrides

    User->>PanelStateWrapper: Modify Query / Refresh
    PanelStateWrapper->>PanelModel: runAllPanelQueries()
    PanelModel->>PanelQueryRunner: run(options)
    PanelQueryRunner->>PanelQueryRunner: Build DataQueryRequest
    PanelQueryRunner->>runRequest: runRequest(ds, request)

    runRequest->>DataSource: query(request)

    alt After 200ms with no response
        runRequest-->>PanelQueryRunner: PanelData (Loading)
    end

    DataSource-->>runRequest: DataQueryResponse
    runRequest->>runRequest: processResponsePacket()
    runRequest-->>PanelQueryRunner: PanelData (Done/Streaming)

    PanelQueryRunner->>PanelQueryRunner: preProcessPanelData()
    PanelQueryRunner->>PanelQueryRunner: subject.next(data)

    Note over PanelQueryRunner,PanelStateWrapper: getData() subscription

    PanelQueryRunner->>TransformPipeline: transformDataFrame()
    TransformPipeline-->>PanelQueryRunner: Transformed DataFrame[]

    PanelQueryRunner->>FieldOverrides: applyFieldOverrides()
    FieldOverrides-->>PanelQueryRunner: Processed DataFrame[]

    PanelQueryRunner-->>PanelStateWrapper: Final PanelData
    PanelStateWrapper->>PanelStateWrapper: onDataUpdate()
    PanelStateWrapper->>User: Render Visualization
```

### RxJS Observable Pipeline

```mermaid
flowchart TD
    A[DataSource.query] --> B[from - Convert to Observable]
    B --> C[map - Process Response Packets]
    C --> D[catchError - Handle Errors]
    D --> E[tap - Emit Analytics Event]
    E --> F[finalize - Cancel on Unsubscribe]
    F --> G[share - Multicast]

    H[timer 200ms] --> I[mapTo - Loading State]
    I --> J[takeUntil - Cancel on Data]

    G --> K[merge]
    J --> K

    K --> L[PanelQueryRunner.pipeToSubject]
    L --> M[ReplaySubject]

    M --> N[mergeMap - Apply Transforms]
    N --> O[map - Apply Field Overrides]
    O --> P[PanelStateWrapper.subscribe]
```

### Field Override Processing

```mermaid
flowchart TD
    A[Input DataFrame Array] --> B[Clone Frame]
    B --> C[For Each Field]

    C --> D[Set Scoped Variables]
    D --> E[Apply Default Config]
    E --> F[Match Override Rules]

    F --> G{Rule Matches?}
    G -->|Yes| H[Set Dynamic Config Value]
    G -->|No| I[Skip]
    H --> I

    I --> J[Calculate Min/Max Range]
    J --> K[Set Display Processor]
    K --> L[Wrap with Cache]
    L --> M[Attach Link Supplier]

    M --> N[Update Structure Rev]
    N --> O[Output Processed DataFrame]
```

### Streaming Data Flow

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Loading: Query Initiated
    Loading --> Done: Response Complete
    Loading --> Error: Query Failed
    Loading --> Streaming: First Stream Packet
    Streaming --> Streaming: New Packet (Schema Same)
    Streaming --> Done: Stream Ended
    Streaming --> Error: Stream Error
    Done --> Loading: Re-query
    Error --> Loading: Retry

    state Streaming {
        [*] --> CheckSchema
        CheckSchema --> ReuseProcessing: Schema Unchanged
        CheckSchema --> FullReprocess: Schema Changed
        ReuseProcessing --> UpdateValues
        FullReprocess --> ApplyOverrides
        UpdateValues --> [*]
        ApplyOverrides --> [*]
    }
```

---

## Code References Summary

| Component | File Path | Key Lines |
|-----------|-----------|-----------|
| runRequest | `/public/app/features/query/state/runRequest.ts` | 123-186 (main function), 42-100 (packet processing) |
| PanelQueryRunner | `/public/app/features/query/state/PanelQueryRunner.ts` | 80-92 (class), 96-220 (getData), 270-367 (run) |
| transformDataFrame | `/packages/grafana-data/src/transformations/transformDataFrame.ts` | 89-118 (main), 16-49 (operator factory) |
| applyFieldOverrides | `/packages/grafana-data/src/field/fieldOverrides.ts` | 73-257 (main), 296-330 (caching) |
| StreamingDataFrame | `/packages/grafana-data/src/dataframe/StreamingDataFrame.ts` | 71-102 (class), 214-372 (push) |
| preProcessPanelData | `/packages/grafana-data/src/dataframe/processDataFrame.ts` | 559-587 |
| LoadingState | `/packages/grafana-data/src/types/data.ts` | 14-20 |
| PanelData | `/packages/grafana-data/src/types/panel.ts` | 31-75 |
| PanelStateWrapper | `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx` | 233-240 (subscription), 298-344 (data update) |
| canceler | `/public/app/features/query/state/processing/canceler.ts` | 6-15 |
| mergePanelAndDashData | `/public/app/features/query/state/mergePanelAndDashData.ts` | 17-43 |

---

## Key Design Patterns

1. **ReplaySubject Caching**: Ensures late subscribers receive the most recent data
2. **Observable Composition**: Uses RxJS operators for composable, testable pipelines
3. **Structural Revision Tracking**: Optimizes re-render decisions
4. **Display Processor Caching**: Significant performance optimization for streaming
5. **Circular Buffer Management**: Memory-efficient streaming data storage
6. **Graceful Error Propagation**: Errors flow through the pipeline without breaking it
7. **Loading State Timeout**: 200ms delay before showing loading indicator prevents flicker

This architecture demonstrates a sophisticated reactive system that efficiently handles both static and streaming data while providing extensive customization through transformations and field overrides. Praise be to clean architecture!
