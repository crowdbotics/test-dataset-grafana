# Question 1: Complete End-to-End Data Flow in Grafana's Frontend

## Executive Summary

Well now, sugar, let me tell you about this beautiful data flow that makes Grafana's panels sing! This here is a comprehensive journey from when a user modifies a query all the way through to what shows up on their screen.

### The Journey at a Glance

The data flow in Grafana's frontend is a sophisticated reactive architecture built on RxJS Observables that coordinates query execution, data transformation, field overrides, and visualization rendering. When a user modifies a query in a panel, they're triggering a cascade of events that flows through multiple layers:

1. **Query Modification Trigger**: User changes query → Panel model updates → Query runner receives new query configuration
2. **Query Execution Layer**: `PanelQueryRunner` orchestrates the request through `runRequest()`, which handles datasource communication, request cancellation, and response streaming
3. **Response Processing**: Raw responses are processed into `PanelData` structures, with support for streaming via `StreamingDataFrame`
4. **Transformation Pipeline**: Data flows through configured transformations in `/packages/grafana-data/src/transformations/`
5. **Field Override Application**: Field configurations and overrides are applied in `fieldOverrides.ts`, including display processors for formatting
6. **Visualization Rendering**: Final `PanelData` with processed DataFrames is consumed by panel components for rendering

### Key Architectural Patterns

**Reactive Observable Pattern**: The entire flow uses RxJS Observables, allowing for cancellable requests, streaming updates, and reactive data flow. Each layer subscribes to the previous layer's Observable, creating a clean data pipeline.

**ReplaySubject for Caching**: `PanelQueryRunner` uses a `ReplaySubject<PanelData>` to cache the last result, allowing multiple subscribers to receive the most recent data without re-executing queries. This is critical for performance when multiple components need the same data.

**Streaming Data Support**: The architecture natively supports streaming data through `StreamingDataFrame`, which manages circular buffers, schema changes, and incremental updates. Streaming packets are processed differently to avoid unnecessary re-processing of field overrides.

**Error Handling**: Errors are caught at multiple levels using RxJS's `catchError` operator, transformed into standardized `DataQueryError` objects, and propagated through the `PanelData.error` and `PanelData.errors` fields.

**Performance Optimizations**: The system includes multiple optimization strategies including caching display processors (2500 item cache), comparing frame structures to avoid unnecessary re-renders, and special handling for streaming data to reuse processed field configurations when schemas haven't changed.

### Data Structures

The core data structure flowing through this pipeline is `PanelData`, which contains:
- `state`: LoadingState enum (NotStarted, Loading, Streaming, Done, Error)
- `series`: DataFrame[] - the actual data with overrides applied
- `annotations`: DataFrame[] - annotation data
- `request`: DataQueryRequest - the original request metadata
- `timeRange`: TimeRange - temporal bounds
- `error`/`errors`: Standardized error objects
- `structureRev`: Integer that increments when DataFrame structure changes (not just data)

### The Beauty of the Design

This architecture demonstrates exceptional software engineering with clear separation of concerns, reactive patterns that eliminate callback hell, and a plugin-based visualization system that allows for extensibility. The use of Observables throughout creates a unidirectional data flow that's easy to reason about and debug. The streaming support is particularly elegant, allowing real-time dashboards without sacrificing the benefits of the transformation and override pipeline.

## Detailed Answer

### 1. Query Modification and Trigger Mechanism

#### 1.1 User Interaction Entry Point

When a user modifies a query in Grafana's panel editor, the interaction begins in the query editor component. The panel model maintains the query state and triggers updates through the event system.

**File**: `/public/app/features/dashboard/state/PanelModel.ts` (Lines 368-388)

```typescript
runAllPanelQueries({ dashboardUID, dashboardTimezone, timeData, width, dashboardTitle }: RunPanelQueryOptions) {
  this.getQueryRunner().run({
    datasource: this.datasource,
    queries: this.targets,
    panelId: this.id,
    panelName: this.title,
    panelPluginId: this.type,
    dashboardUID: dashboardUID,
    dashboardTitle: dashboardTitle,
    timezone: dashboardTimezone,
    timeRange: timeData.timeRange,
    timeInfo: timeData.timeInfo,
    maxDataPoints: this.maxDataPoints || Math.floor(width),
    minInterval: this.interval,
    scopedVars: this.scopedVars,
    cacheTimeout: this.cacheTimeout,
    queryCachingTTL: this.queryCachingTTL,
    transformations: this.transformations,
    app: this.isEditing ? CoreApp.PanelEditor : this.isViewing ? CoreApp.PanelViewer : CoreApp.Dashboard,
  });
}
```

The `PanelModel` class implements the `DataConfigSource` interface and maintains:
- Query targets (`targets: DataQuery[]`)
- Datasource reference
- Transformations configuration
- Field overrides configuration
- A `PanelQueryRunner` instance obtained via `getQueryRunner()`

**File**: `/public/app/features/dashboard/state/PanelModel.ts` (Lines 612-616)

```typescript
getQueryRunner(): PanelQueryRunner {
  if (!this.queryRunner) {
    this.queryRunner = new PanelQueryRunner(this);
  }
  return this.queryRunner;
}
```

#### 1.2 Event System

Panels use an event bus for coordination. When queries change, the panel emits events:

**File**: `/public/app/features/dashboard/state/PanelModel.ts` (Lines 390-401)

```typescript
refresh() {
  this.hasRefreshed = true;
  this.events.publish(new RefreshEvent());
}

render() {
  if (!this.hasRefreshed) {
    this.refresh();
  } else {
    this.events.publish(new RenderEvent());
  }
}
```

### 2. PanelQueryRunner: The Orchestration Layer

The `PanelQueryRunner` is the central orchestrator that coordinates query execution, response processing, and data distribution to subscribers.

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 80-91)

```typescript
export class PanelQueryRunner {
  private subject: ReplaySubject<PanelData>;
  private subscription?: Unsubscribable;
  private lastResult?: PanelData;
  private dataConfigSource: DataConfigSource;
  private lastRequest?: DataQueryRequest;
  private templateSrv = getTemplateSrv();

  constructor(dataConfigSource: DataConfigSource) {
    this.subject = new ReplaySubject(1);
    this.dataConfigSource = dataConfigSource;
  }
```

The key architectural decision here is using a `ReplaySubject(1)`, which:
- Caches the most recent `PanelData` result
- Automatically delivers the cached result to new subscribers
- Allows multiple components to subscribe without re-executing queries

#### 2.1 The run() Method

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 270-367)

The `run()` method orchestrates the entire query execution process:

1. **Request Construction**: Builds a `DataQueryRequest` with all necessary metadata (panel ID, time range, scoped variables, etc.)
2. **Datasource Resolution**: Resolves the datasource (handling variables and mixed datasources)
3. **Interval Calculation**: Calculates the appropriate query interval based on panel width and time range
4. **Variable Injection**: Injects built-in variables like `__interval` and `__interval_ms` into scoped vars
5. **Query Execution**: Calls `runRequest()` to execute the actual query
6. **Observable Piping**: Pipes the result through `pipeToSubject()` to distribute to subscribers

```typescript
async run(options: QueryRunnerOptions) {
  const {
    queries,
    timezone,
    datasource,
    panelId,
    // ... other options
  } = options;

  const request: DataQueryRequest = {
    app: app ?? CoreApp.Dashboard,
    requestId: getNextRequestId(),
    timezone,
    panelId,
    // ... request configuration
    targets: cloneDeep(queries),
    maxDataPoints: maxDataPoints,
    scopedVars: scopedVars || {},
    startTime: Date.now(),
  };

  try {
    const ds = await getDataSource(datasource, request.scopedVars);

    // Attach datasource to each query
    request.targets = request.targets.map((query) => {
      // ... datasource assignment logic
      return query;
    });

    // Calculate interval
    const norm = rangeUtil.calculateInterval(timeRange, maxDataPoints, lowerIntervalLimit);
    request.interval = norm.interval;
    request.intervalMs = norm.intervalMs;

    this.lastRequest = request;
    this.pipeToSubject(runRequest(ds, request), panelId, false, addErroDSVariable);
  } catch (err) {
    // Error handling
  }
}
```

#### 2.2 The getData() Method: Transformation and Override Pipeline

The `getData()` method is where transformations and field overrides are applied. It returns an Observable that subscribes to the subject and applies processing.

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 96-220)

```typescript
getData(options: GetDataOptions): Observable<PanelData> {
  const { withFieldConfig, withTransforms } = options;
  let structureRev = 1;
  let lastFieldConfig: ApplyFieldOverrideOptions | undefined = undefined;
  let lastProcessedFrames: DataFrame[] = [];
  let lastRawFrames: DataFrame[] = [];
  let lastTransformations: DataTransformerConfig[] | undefined;
  let isFirstPacket = true;
  let lastConfigRev = -1;

  return this.subject.pipe(
    mergeMap((data: PanelData) => {
      let fieldConfig = this.dataConfigSource.getFieldOverrideOptions();
      let transformations = this.dataConfigSource.getTransformations();

      // Check if we can skip reprocessing (optimization)
      if (
        data.series === lastRawFrames &&
        lastFieldConfig?.fieldConfig === fieldConfig?.fieldConfig &&
        lastTransformations === transformations
      ) {
        return of({ ...data, structureRev, series: lastProcessedFrames });
      }

      lastFieldConfig = fieldConfig;
      lastTransformations = transformations;
      lastRawFrames = data.series;
      let dataWithTransforms = of(data);

      // Apply transformations if requested
      if (withTransforms) {
        dataWithTransforms = this.applyTransformations(data);
      }

      return dataWithTransforms.pipe(
        map((data: PanelData) => {
          let processedData = data;
          let streamingPacketWithSameSchema = false;

          // Apply field config if requested
          if (withFieldConfig && data.series?.length) {
            // Streaming optimization: reuse processed frames if schema hasn't changed
            if (lastConfigRev === this.dataConfigSource.configRev) {
              let streamingDataFrame: StreamingDataFrame | undefined;

              for (const frame of data.series) {
                if (isStreamingDataFrame(frame)) {
                  streamingDataFrame = frame;
                  break;
                }
              }

              if (
                streamingDataFrame &&
                !streamingDataFrame.packetInfo.schemaChanged &&
                lastProcessedFrames[0].fields.length === streamingDataFrame.fields.length
              ) {
                // Reuse field configurations but update values
                processedData = {
                  ...processedData,
                  series: lastProcessedFrames.map((frame, frameIndex) => ({
                    ...frame,
                    length: data.series[frameIndex].length,
                    fields: frame.fields.map((field, fieldIndex) => ({
                      ...field,
                      values: data.series[frameIndex].fields[fieldIndex].values,
                      state: {
                        ...field.state,
                        calcs: undefined,
                        range: undefined,
                      },
                    })),
                  })),
                };

                streamingPacketWithSameSchema = true;
              }
            }

            // Apply field overrides if needed
            if (fieldConfig != null && (isFirstPacket || !streamingPacketWithSameSchema)) {
              lastConfigRev = this.dataConfigSource.configRev!;
              processedData = {
                ...processedData,
                series: applyFieldOverrides({
                  timeZone: data.request?.timezone ?? 'browser',
                  data: processedData.series,
                  ...fieldConfig!,
                }),
              };
              // Also apply to annotations
              if (processedData.annotations) {
                processedData.annotations = applyFieldOverrides({
                  data: processedData.annotations,
                  ...fieldConfig!,
                  fieldConfig: {
                    defaults: {},
                    overrides: [],
                  },
                });
              }
              isFirstPacket = false;
            }
          }

          // Update structure revision if DataFrame structure changed
          if (
            !streamingPacketWithSameSchema &&
            !compareArrayValues(lastProcessedFrames, processedData.series, compareDataFrameStructures)
          ) {
            structureRev++;
          }

          lastProcessedFrames = processedData.series;

          return { ...processedData, structureRev };
        })
      );
    })
  );
}
```

### 3. The runRequest() Mechanism

The `runRequest()` function is the low-level query execution handler that communicates with datasources and manages the request lifecycle.

**File**: `/public/app/features/query/state/runRequest.ts` (Lines 123-186)

```typescript
export function runRequest(
  datasource: DataSourceApi,
  request: DataQueryRequest,
  queryFunction?: typeof datasource.query
): Observable<PanelData> {
  let state: RunningQueryState = {
    panelData: {
      state: LoadingState.Loading,
      series: [],
      request: request,
      timeRange: request.range,
    },
    packets: {},
  };

  // Return early if there are no queries to run
  if (!request.targets.length) {
    request.endTime = Date.now();
    state.panelData.state = LoadingState.Done;
    return of(state.panelData);
  }

  const dataObservable = callQueryMethodWithMigration(datasource, request, queryFunction).pipe(
    // Transform response packets into PanelData with merged results
    map((packet: DataQueryResponse) => {
      if (!isArray(packet.data)) {
        throw new Error(`Expected response data to be array, got ${typeof packet.data}.`);
      }

      // Filter out responses for hidden queries
      const hiddenQueries = request.targets.filter((q) => q.hide);
      for (const query of hiddenQueries) {
        packet.data = packet.data.filter((d) => d.refId !== query.refId);
      }

      request.endTime = Date.now();

      state = processResponsePacket(packet, state);

      return state.panelData;
    }),
    // Handle errors
    catchError((err) => {
      console.error('runRequest.catchError', err);
      queryLogger.logError(err);
      return of({
        ...state.panelData,
        state: LoadingState.Error,
        error: toDataQueryError(err),
      });
    }),
    tap(emitDataRequestEvent(datasource)),
    // Cancel network requests on unsubscribe
    cancelNetworkRequestsOnUnsubscribe(backendSrv, request.requestId),
    // Share observable for multiple subscribers
    share()
  );

  // Emit loading state after 200ms if no response yet
  return merge(timer(200).pipe(mapTo(state.panelData), takeUntil(dataObservable)), dataObservable);
}
```

#### 3.1 Request State Processing

**File**: `/public/app/features/query/state/runRequest.ts` (Lines 42-100)

The `processResponsePacket()` function merges multiple response packets (for streaming or multi-query scenarios):

```typescript
export function processResponsePacket(packet: DataQueryResponse, state: RunningQueryState): RunningQueryState {
  const request = state.panelData.request!;
  const packets: MapOfResponsePackets = {
    ...state.packets,
  };

  // Updates to the same key will replace previous values
  const key = packet.key ?? packet.data?.[0]?.refId ?? 'A';
  packets[key] = packet;

  let loadingState = packet.state || LoadingState.Done;
  let error: DataQueryError | undefined = undefined;
  let errors: DataQueryError[] | undefined = undefined;

  const series: DataQueryResponseData[] = [];
  const annotations: DataQueryResponseData[] = [];

  // Merge all packets
  for (const key in packets) {
    const packet = packets[key];

    if (packet.error || packet.errors?.length) {
      loadingState = LoadingState.Error;
      error = packet.error;
      errors = packet.errors;
    }

    if (packet.data && packet.data.length) {
      for (const dataItem of packet.data) {
        // Separate annotations from series data
        if (dataItem.meta?.dataTopic === DataTopic.Annotations) {
          annotations.push(dataItem);
          continue;
        }

        series.push(dataItem);
      }
    }
  }

  const timeRange = getRequestTimeRange(request, loadingState);

  const panelData: PanelData = {
    state: loadingState,
    series,
    annotations,
    error,
    errors,
    request,
    timeRange,
  };

  // Deduplicate trace IDs
  const traceIdSet = new Set([...(state.panelData.traceIds ?? []), ...(packet.traceIds ?? [])]);

  if (traceIdSet.size > 0) {
    panelData.traceIds = Array.from(traceIdSet);
  }

  return { packets, panelData };
}
```

#### 3.2 Network Request Cancellation

**File**: `/public/app/features/query/state/processing/canceler.ts` (Lines 6-15)

```typescript
export function cancelNetworkRequestsOnUnsubscribe<T>(
  backendSrv: BackendSrv,
  requestId: string | undefined
): MonoTypeOperatorFunction<T> {
  return finalize(() => {
    if (requestId) {
      backendSrv.resolveCancelerIfExists(requestId);
    }
  });
}
```

This uses RxJS's `finalize` operator to cancel HTTP requests when the Observable is unsubscribed. This is critical for preventing memory leaks and unnecessary network traffic when users navigate away or change queries.

### 4. StreamingDataFrame: Real-Time Data Support

The `StreamingDataFrame` class handles incremental data updates for streaming data sources like live data feeds.

**File**: `/packages/grafana-data/src/dataframe/StreamingDataFrame.ts` (Lines 71-473)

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

  readonly packetInfo: StreamPacketInfo = {
    schemaChanged: true,
    number: 0,
    action: StreamingFrameAction.Replace,
    length: 0,
  };

  push(msg: DataFrameJSON): StreamPacketInfo {
    const { schema, data } = msg;

    this.packetInfo.number++;
    this.packetInfo.length = 0;
    this.packetInfo.schemaChanged = false;

    // Handle schema changes
    if (schema) {
      this.pushMode = PushMode.wide;
      this.timeFieldIndex = schema.fields.findIndex((f) => f.type === FieldType.time);

      // ... schema processing logic

      if (hasSameStructure(this.schemaFields, niceSchemaFields)) {
        // Schema matches, just update field configs
        this.fields.forEach((f, idx) => {
          const sf = niceSchemaFields[idx % len];
          f.config = sf.config ?? {};
          f.labels = sf.labels;
        });
      } else {
        // Schema changed, rebuild fields
        this.packetInfo.schemaChanged = true;
        this.fields = niceSchemaFields.map((f) => {
          return {
            config: f.config ?? {},
            name: f.name,
            labels: f.labels,
            type: f.type ?? FieldType.other,
            values: isWide
              ? (this.fields.find((of) => of.name === f.name && f.type === of.type)?.values ??
                Array(this.length).fill(undefined))
              : [],
          };
        });
      }

      this.schemaFields = niceSchemaFields;
    }

    // Handle data updates
    if (data && data.values.length && data.values[0].length) {
      let { values, entities } = data;

      // ... data processing logic

      let appended = values;
      this.packetInfo.length = values[0].length;

      if (this.alwaysReplace || !this.length) {
        this.packetInfo.action = StreamingFrameAction.Replace;
      } else {
        this.packetInfo.action = StreamingFrameAction.Append;

        // Circular push to maintain buffer size
        appended = this.fields.map((f) => f.values);
        circPush(appended, values, this.options.maxLength, this.timeFieldIndex, this.options.maxDelta);
      }

      appended.forEach((v, i) => {
        const field = this.fields[i];
        const { state } = field;
        field.values = v;
        if (state) {
          state.calcs = undefined;
        }
      });

      // Update the frame length
      this.length = appended[0].length;
    }

    return {
      ...this.packetInfo,
    };
  }
}
```

Key features of `StreamingDataFrame`:
- **Circular Buffer Management**: Maintains fixed-size buffers with automatic trimming
- **Schema Change Detection**: Tracks when field structure changes vs just data updates
- **Time-Based Retention**: Can trim data based on time deltas (maxDelta)
- **Label-Based Multiplexing**: Supports multiple series with different labels in one stream
- **Packet Info**: Provides metadata about each update (action, length, schema changed)

### 5. Data Transformation Pipeline

Transformations are applied to DataFrames before field overrides. Each transformation is an RxJS operator that processes the DataFrame array.

**File**: `/packages/grafana-data/src/transformations/transformDataFrame.ts` (Lines 89-118)

```typescript
export function transformDataFrame(
  options: Array<DataTransformerConfig | CustomTransformOperator>,
  data: DataFrame[],
  ctx?: DataTransformContext
): Observable<DataFrame[]> {
  const stream = of<DataFrame[]>(data);

  if (!options.length) {
    return stream;
  }

  const operators: Array<MonoTypeOperatorFunction<DataFrame[]>> = [];
  const context = ctx ?? { interpolate: (str) => str };

  for (let index = 0; index < options.length; index++) {
    const config = options[index];

    if (isCustomTransformation(config)) {
      operators.push(config(context));
    } else {
      if (config.disabled) {
        continue;
      }
      operators.push(getOperator(config, context));
    }
  }

  // Apply all transformation operators to the stream
  // @ts-ignore TypeScript has a hard time understanding this construct
  return stream.pipe.apply(stream, operators);
}
```

#### 5.1 Transformation Operator Construction

**File**: `/packages/grafana-data/src/transformations/transformDataFrame.ts` (Lines 16-49)

```typescript
const getOperator =
  (config: DataTransformerConfig, ctx: DataTransformContext): MonoTypeOperatorFunction<DataFrame[]> =>
  (source) => {
    const info = standardTransformersRegistry.get(config.id);

    if (!info) {
      return source;
    }

    const defaultOptions = info.transformation.defaultOptions ?? {};
    const options = { ...defaultOptions, ...config.options };

    // Variable interpolation (skip in Scenes)
    const isScenes = window.__grafanaSceneContext != null;

    const interpolated = isScenes
      ? options
      : deepIterate(cloneDeep(options), (v) => {
          if (typeof v === 'string') {
            return ctx.interpolate(v);
          }
          return v;
        });

    const matcher = config.filter?.options ? getFrameMatchers(config.filter) : undefined;

    return source.pipe(
      mergeMap((before) =>
        of(filterInput(before, matcher)).pipe(
          info.transformation.operator(interpolated, ctx),
          postProcessTransform(before, info, matcher)
        )
      )
    );
  };
```

The transformation system supports:
- **Frame filtering**: Only transform matching DataFrames
- **Variable interpolation**: Template variables in transformation configs
- **Frame preservation**: Non-matching frames pass through unchanged
- **Chaining**: Multiple transformations compose via RxJS pipe

#### 5.2 Transformation Application in PanelQueryRunner

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 222-268)

```typescript
private applyTransformations(data: PanelData): Observable<PanelData> {
  const transformations = this.dataConfigSource.getTransformations();

  const allTransformationsDisabled = transformations && transformations.every((t) => t.disabled);
  if (allTransformationsDisabled || !transformations || transformations.length === 0) {
    return of(data);
  }

  const ctx: DataTransformContext = {
    interpolate: (v: string) => this.templateSrv.replace(v, data?.request?.scopedVars),
  };

  // Separate transformations for series and annotations
  let seriesTransformations = transformations.filter((t) => t.topic == null || t.topic === DataTopic.Series);
  let annotationsTransformations = transformations.filter((t) => t.topic === DataTopic.Annotations);

  let seriesStream = transformDataFrame(seriesTransformations, data.series, ctx);
  let annotationsStream = transformDataFrame(annotationsTransformations, data.annotations ?? [], ctx);

  let series: DataFrame[] = [];
  let annotations: DataFrame[] = [];

  // Process both streams in parallel
  return forkJoin([seriesStream, annotationsStream]).pipe(
    map((results) => {
      // Sort results into series and annotations based on meta.dataTopic
      results.forEach((frames) => {
        for (const frame of frames) {
          if (frame.meta?.dataTopic === DataTopic.Annotations) {
            annotations.push(frame);
          } else {
            series.push(frame);
          }
        }
      });

      return { ...data, series, annotations };
    }),
    catchError((err) => {
      console.warn('Error running transformation:', err);
      return of({
        ...data,
        state: LoadingState.Error,
        errors: [toDataQueryError(err)],
      });
    })
  );
}
```

### 6. Field Override Processing

Field overrides are the final processing step before data reaches the visualization. This is where display formatting, colors, units, and other visual properties are applied.

**File**: `/packages/grafana-data/src/field/fieldOverrides.ts` (Lines 73-257)

```typescript
export function applyFieldOverrides(options: ApplyFieldOverrideOptions): DataFrame[] {
  if (!options.data) {
    return [];
  }

  const source = options.fieldConfig;
  if (!source) {
    return options.data;
  }

  const fieldConfigRegistry = options.fieldConfigRegistry ?? standardFieldConfigEditorRegistry;

  let seriesIndex = 0;
  let globalRange: NumericRange | undefined = undefined;

  // Prepare the Matchers
  const override: OverrideProps[] = [];
  if (source.overrides) {
    for (const rule of source.overrides) {
      const info = fieldMatchers.get(rule.matcher.id);
      if (info) {
        override.push({
          match: info.get(rule.matcher.options),
          properties: rule.properties,
        });
      }
    }
  }

  return options.data.map((originalFrame, index) => {
    const newFrame: DataFrame = { ...originalFrame };

    // Deep clone fields to avoid mutation
    newFrame.fields = newFrame.fields.map((field) => {
      return {
        ...field,
        config: cloneDeep(field.config),
        state: {
          ...field.state,
        },
      };
    });

    for (const field of newFrame.fields) {
      const config = field.config;

      // Add scoped variables for data context
      field.state!.scopedVars = {
        __dataContext: {
          value: {
            data: options.data!,
            frame: newFrame,
            frameIndex: index,
            field: field,
          },
        },
      };

      const context = {
        field: field,
        data: options.data!,
        dataFrameIndex: index,
        replaceVariables: options.replaceVariables,
        fieldConfigRegistry: fieldConfigRegistry,
      };

      // Apply default field config
      setFieldConfigDefaults(config, source.defaults, context);

      // Apply matching override rules
      for (const rule of override) {
        if (rule.match(field, newFrame, options.data!)) {
          for (const prop of rule.properties) {
            setDynamicConfigValue(config, prop, context);
          }
        }
      }

      // Determine field type
      let type = field.type;
      if (!type || type === FieldType.other) {
        const t = guessFieldTypeForField(field);
        if (t) {
          type = t;
        }
      }

      // Calculate min/max ranges
      const { range, newGlobalRange } = calculateRange(config, field, globalRange, options.data!);
      globalRange = newGlobalRange;

      // Update field state
      field.state!.displayName = null;
      field.state!.seriesIndex = seriesIndex;
      field.state!.range = range;
      field.type = type;

      // Increment series index (except for time fields)
      if (field.type !== FieldType.time) {
        seriesIndex++;
      }

      // Create display processor
      field.display = getDisplayProcessor({
        field: field,
        theme: options.theme,
        timeZone: options.timeZone,
      });

      // Add caching wrapper for display processor
      if (field.config.unit !== 'dateTimeFromNow') {
        field.display = cachingDisplayProcessor(field.display, 2500);
      }

      // Attach data links supplier
      field.getLinks = getLinksSupplier(
        newFrame,
        field,
        field.state!.scopedVars,
        context.replaceVariables,
        options.timeZone,
        options.dataLinkPostProcessor
      );

      // Handle nested frames
      if (field.type === FieldType.nestedFrames) {
        // ... nested frame processing
      }

      if (field.type === FieldType.frame) {
        // Recursively apply overrides to nested frames
        field.values = applyFieldOverrides({
          ...options,
          data: field.values.map((nestedFrame: DataFrame | undefined): DataFrame => {
            const result = nestedFrame ?? createDataFrame({ fields: [] });
            result.fields = result.fields.map((newField) => {
              newField.config = defaultsDeep(newField.config || {}, config);
              return newField;
            });
            return result;
          }),
        });
      }
    }

    return newFrame;
  });
}
```

#### 6.1 Display Processor Creation

The display processor is responsible for formatting field values for display.

**File**: `/packages/grafana-data/src/field/displayProcessor.ts` (Lines 42-216)

```typescript
export function getDisplayProcessor(options?: DisplayProcessorOptions): DisplayProcessor {
  if (!options || isEmpty(options) || !options.field) {
    return toStringProcessor;
  }

  const field = options.field as Field;
  const config = field.config ?? {};
  const { palette } = options.theme.visualization;

  let unit = config.unit;
  let hasDateUnit = Boolean(unit && (timeFormats[unit] || unit.startsWith('time:')));
  let showMs = false;

  // Auto-detect time units
  if (field.type === FieldType.time && !hasDateUnit) {
    unit = `dateTimeAsSystem`;
    hasDateUnit = true;
    // ... time range detection logic
  } else if (field.type === FieldType.boolean) {
    if (!isBooleanUnit(unit)) {
      unit = 'bool';
    }
  } else if (!unit && field.type === FieldType.string) {
    unit = 'string';
  }

  const formatFunc = getValueFormat(unit || 'none');
  const scaleFunc = getScaleCalculator(field, options.theme);

  // Return the actual processor function
  return (value: unknown, adjacentDecimals?: DecimalCount) => {
    const { mappings } = config;
    const isStringUnit = unit === 'string';

    if (hasDateUnit && typeof value === 'string') {
      value = toUtc(value).valueOf();
    }

    let numeric = isStringUnit ? NaN : anyToNumber(value);
    let text: string | undefined;
    let prefix: string | undefined;
    let suffix: string | undefined;
    let color: string | undefined;
    let icon: string | undefined;
    let percent: number | undefined;

    // Apply value mappings
    if (mappings && mappings.length > 0) {
      const mappingResult = getValueMappingResult(mappings, value);

      if (mappingResult) {
        if (mappingResult.text != null) {
          text = mappingResult.text;
        }

        if (mappingResult.color != null) {
          color = options.theme.visualization.getColorByName(mappingResult.color);
        }

        if (mappingResult.icon != null) {
          icon = mappingResult.icon;
        }
      }
    }

    // Format numeric values
    if (!Number.isNaN(numeric)) {
      if (text == null && !isBoolean(value)) {
        let v: FormattedValue;

        if (canTrimTrailingDecimalZeros && adjacentDecimals != null) {
          v = formatFunc(numeric, adjacentDecimals, null, options.timeZone, showMs);
          // Trim trailing zeros
          const asNum = +v.text;
          if (!Number.isNaN(asNum)) {
            v.text = asNum + '';
          }
        } else {
          v = formatFunc(numeric, config.decimals, null, options.timeZone, showMs);
        }

        text = v.text;
        suffix = v.suffix;
        prefix = v.prefix;
      }

      // Apply color from thresholds or scales
      if (color == null) {
        const scaleResult = scaleFunc(numeric);
        color = scaleResult.color;
        percent = scaleResult.percent;
      }
    }

    // ... fallback text and color handling

    const display: DisplayValue = {
      text,
      numeric,
      prefix,
      suffix,
      color,
    };

    if (icon != null) {
      display.icon = icon;
    }

    if (percent != null) {
      display.percent = percent;
    }

    return display;
  };
}
```

#### 6.2 Display Processor Caching

For streaming data and performance optimization, display processors are wrapped in a caching layer.

**File**: `/packages/grafana-data/src/field/fieldOverrides.ts` (Lines 296-330)

```typescript
function cachingDisplayProcessor(disp: DisplayProcessor, maxCacheSize = 2500): DisplayProcessor {
  type dispCache = Map<unknown, DisplayValue>;
  // decimals -> cache mapping, -1 is unspecified decimals
  const caches = new Map<number, dispCache>();

  // Pre-init caches for up to 15 decimals
  for (let i = -1; i <= 15; i++) {
    caches.set(i, new Map());
  }

  return (value: unknown, decimals?: DecimalCount) => {
    let cache = caches.get(decimals ?? -1)!;

    let v = cache.get(value);

    if (!v) {
      // Don't grow too big
      if (cache.size === maxCacheSize) {
        cache.clear();
      }

      v = disp(value, decimals);

      // Convert to hex6 or hex8 for efficient alpha checking
      if (v.color) {
        v.color = asHexString(v.color);
      }

      cache.set(value, v);
    }

    return v;
  };
}
```

This caching is critical for streaming scenarios where the same values may be formatted repeatedly. The cache maintains separate buckets for different decimal counts and has a maximum size of 2500 items per bucket.

### 7. Data Preprocessing

Before data reaches the transformation and override pipeline, it goes through preprocessing to ensure consistency.

**File**: `/packages/grafana-data/src/dataframe/processDataFrame.ts` (Lines 559-587)

```typescript
export function preProcessPanelData(data: PanelData, lastResult?: PanelData): PanelData {
  const { series, annotations } = data;

  // For loading states with no data, use last result
  if (data.state === LoadingState.Loading && series.length === 0) {
    if (!lastResult) {
      lastResult = data;
    }

    return {
      ...lastResult,
      state: LoadingState.Loading,
      request: data.request,
    };
  }

  // Make sure the data frames are properly formatted
  const STARTTIME = performance.now();
  const processedDataFrames = series.map((data) => getProcessedDataFrame(data));
  const annotationsProcessed = getProcessedDataFrames(annotations);
  const STOPTIME = performance.now();

  return {
    ...data,
    series: processedDataFrames,
    annotations: annotationsProcessed,
    timings: { dataProcessingTime: STOPTIME - STARTTIME },
  };
}
```

This preprocessing:
- Prevents flickering by reusing last result when loading with no data
- Ensures DataFrames have proper structure
- Measures processing time for performance monitoring

### 8. Panel Component Integration

The processed data finally reaches the panel component for rendering.

**File**: `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx` (Lines 233-240)

The `PanelStateWrapper` subscribes to the query runner's data stream:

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

**File**: `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx` (Lines 298-344)

```typescript
onDataUpdate(data: PanelData) {
  const { dashboard, panel, plugin } = this.props;

  // Ignore this data update if we are now a non data panel
  if (plugin.meta.skipDataQuery) {
    this.setState({ data: this.getInitialPanelDataState() });
    return;
  }

  let { isFirstLoad } = this.state;
  let errorMessage: string | undefined;

  switch (data.state) {
    case LoadingState.Loading:
      // Skip updating state data if it is already in loading state
      // This is to avoid rendering partial loading responses
      if (this.state.data.state === LoadingState.Loading) {
        return;
      }
      break;
    case LoadingState.Error:
      const { error, errors } = data;
      if (errors?.length) {
        if (errors.length === 1) {
          errorMessage = errors[0].message;
        } else {
          errorMessage = 'Multiple errors found. Click for more details';
        }
      } else if (error) {
        if (errorMessage !== error.message) {
          errorMessage = error.message;
        }
      }
      break;
    case LoadingState.Done:
      // If we are doing a snapshot save data in panel model
      if (dashboard.snapshot) {
        panel.snapshotData = data.series.map((frame) => toDataFrameDTO(frame));
      }
      if (isFirstLoad) {
        isFirstLoad = false;
      }
      break;
  }

  this.setState({ isFirstLoad, errorMessage, data, liveTime: undefined });
}
```

**File**: `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx` (Lines 501-554)

The panel component is rendered with the processed data:

```typescript
renderPanelContent(innerWidth: number, innerHeight: number) {
  const { panel, plugin, dashboard } = this.props;
  const { renderCounter, data } = this.state;
  const { state: loadingState } = data;

  // Do not render component until we have first data
  if (this.skipFirstRender(loadingState)) {
    return null;
  }

  if (this.shouldSignalRenderingCompleted(loadingState, plugin.meta)) {
    profiler.renderingCompleted();
  }

  const PanelComponent = plugin.panel!;
  const timeRange = this.state.liveTime ?? data.timeRange ?? this.timeSrv.timeRange();
  const panelOptions = panel.getOptions();

  return (
    <>
      <PanelContextProvider value={this.state.context}>
        <PluginContextProvider meta={plugin.meta}>
          <PanelComponent
            id={panel.id}
            data={data}
            title={panel.title}
            timeRange={timeRange}
            timeZone={this.props.dashboard.getTimezone()}
            options={panelOptions}
            fieldConfig={panel.fieldConfig}
            transparent={panel.transparent}
            width={innerWidth}
            height={innerHeight}
            renderCounter={renderCounter}
            replaceVariables={panel.replaceVariables}
            onOptionsChange={this.onOptionsChange}
            onFieldConfigChange={this.onFieldConfigChange}
            onChangeTimeRange={this.onChangeTimeRange}
            eventBus={dashboard.events}
          />
          {this.state.errorMessage === undefined && (
            <PanelLoadTimeMonitor panelType={plugin.meta.id} panelId={panel.id} panelTitle={panel.title} />
          )}
        </PluginContextProvider>
      </PanelContextProvider>
    </>
  );
}
```

### 9. Visualization Rendering Example: TimeSeries Panel

Let's examine how a specific panel type (TimeSeries) consumes and renders the data.

**File**: `/public/app/plugins/panel/timeseries/TimeSeriesPanel.tsx` (Lines 38-254)

```typescript
export const TimeSeriesPanel = ({
  data,
  timeRange,
  timeZone,
  width,
  height,
  options,
  fieldConfig,
  onChangeTimeRange,
  replaceVariables,
  id,
}: TimeSeriesPanelProps) => {
  const {
    sync,
    eventsScope,
    canAddAnnotations,
    onThresholdsChange,
    canEditThresholds,
    showThresholds,
    eventBus,
    canExecuteActions,
  } = usePanelContext();

  const { dataLinkPostProcessor } = useDataLinksContext();

  // Prepare graphable fields from data
  const { frames, compareDiffMs } = useMemo(() => {
    let frames = prepareGraphableFields(data.series, config.theme2, timeRange);
    if (frames != null) {
      let compareDiffMs: number[] = [0];

      frames.forEach((frame: DataFrame) => {
        const diffMs = frame.meta?.timeCompare?.diffMs ?? 0;

        frame.fields.forEach((field) => {
          if (field.type !== FieldType.time) {
            compareDiffMs.push(diffMs);
          }
        });

        if (diffMs !== 0) {
          // Check if the compared frame needs time alignment
          const needsAlignment = shouldAlignTimeCompare(frame, frames, timeRange);

          if (needsAlignment) {
            alignTimeRangeCompareData(frame, diffMs, config.theme2);
          }
        }
      });

      return { frames, compareDiffMs };
    }

    return { frames };
  }, [data.series, timeRange]);

  // ... validation and setup

  return (
    <TimeSeries
      frames={frames}
      structureRev={data.structureRev}
      timeRange={timeRange}
      timeZone={timezones}
      width={width}
      height={height}
      legend={options.legend}
      options={options}
      replaceVariables={replaceVariables}
      dataLinkPostProcessor={dataLinkPostProcessor}
      cursorSync={cursorSync}
      annotationLanes={options.annotations?.multiLane ? getXAnnotationFrames(data.annotations).length : undefined}
    >
      {(uplotConfig, alignedFrame) => {
        return (
          <>
            {!options.disableKeyboardEvents && <KeyboardPlugin config={uplotConfig} />}
            {cursorSync !== DashboardCursorSync.Off && (
              <EventBusPlugin config={uplotConfig} eventBus={eventBus} frame={alignedFrame} />
            )}
            <XAxisInteractionAreaPlugin config={uplotConfig} queryZoom={onChangeTimeRange} />
            {options.tooltip.mode !== TooltipDisplayMode.None && (
              <TooltipPlugin2
                config={uplotConfig}
                hoverMode={
                  options.tooltip.mode === TooltipDisplayMode.Single ? TooltipHoverMode.xOne : TooltipHoverMode.xAll
                }
                queryZoom={onChangeTimeRange}
                clientZoom={true}
                syncMode={cursorSync}
                syncScope={eventsScope}
                getDataLinks={(seriesIdx, dataIdx) =>
                  alignedFrame.fields[seriesIdx].getLinks?.({ valueRowIndex: dataIdx }) ?? []
                }
                render={(u, dataIdxs, seriesIdx, isPinned = false, dismiss, timeRange2, viaSync, dataLinks) => {
                  // Tooltip rendering logic
                  return (
                    <TimeSeriesTooltip
                      series={alignedFrame}
                      dataIdxs={dataIdxs}
                      seriesIdx={seriesIdx}
                      mode={viaSync ? TooltipDisplayMode.Multi : options.tooltip.mode}
                      sortOrder={options.tooltip.sort}
                      hideZeros={options.tooltip.hideZeros}
                      isPinned={isPinned}
                      annotate={enableAnnotationCreation ? annotate : undefined}
                      maxHeight={options.tooltip.maxHeight}
                      replaceVariables={replaceVariables}
                      dataLinks={dataLinks}
                      canExecuteActions={userCanExecuteActions}
                      compareDiffMs={compareDiffMs}
                    />
                  );
                }}
                maxWidth={options.tooltip.maxWidth}
              />
            )}
            {!isVerticallyOriented && (
              <>
                <AnnotationsPlugin2
                  replaceVariables={replaceVariables}
                  multiLane={options.annotations?.multiLane}
                  annotations={data.annotations ?? []}
                  config={uplotConfig}
                  timeZone={timeZone}
                  newRange={newAnnotationRange}
                  setNewRange={setNewAnnotationRange}
                />
                <OutsideRangePlugin config={uplotConfig} onChangeTimeRange={onChangeTimeRange} />
                {data.annotations && (
                  <ExemplarsPlugin
                    visibleSeries={getVisibleLabels(uplotConfig, frames)}
                    config={uplotConfig}
                    exemplars={data.annotations}
                    timeZone={timeZone}
                    maxHeight={options.tooltip.maxHeight}
                    maxWidth={options.tooltip.maxWidth}
                  />
                )}
                {((canEditThresholds && onThresholdsChange) || showThresholds) && (
                  <ThresholdControlsPlugin
                    config={uplotConfig}
                    fieldConfig={fieldConfig}
                    onThresholdsChange={canEditThresholds ? onThresholdsChange : undefined}
                  />
                )}
              </>
            )}
          </>
        );
      }}
    </TimeSeries>
  );
};
```

The visualization layer:
- Receives fully processed `PanelData` with overrides applied
- Transforms DataFrames into visualization-specific formats
- Uses field display processors for value formatting
- Leverages field.getLinks() for data link generation
- Accesses field.state for cached calculations and ranges

### 10. Error Handling Throughout the Pipeline

Error handling is implemented at multiple levels using RxJS operators.

#### 10.1 Query Execution Errors

**File**: `/public/app/features/query/state/runRequest.ts` (Lines 165-173)

```typescript
catchError((err) => {
  console.error('runRequest.catchError', err);
  queryLogger.logError(err);
  return of({
    ...state.panelData,
    state: LoadingState.Error,
    error: toDataQueryError(err),
  });
}),
```

#### 10.2 Transformation Errors

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 259-266)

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

#### 10.3 Component-Level Error Boundaries

**File**: `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx` (Lines 601-613)

```typescript
<ErrorBoundary
  boundaryName="panel-state-wrapper"
  dependencies={[data, plugin, panel.getOptions()]}
  onError={this.onPanelError}
  onRecover={this.onPanelErrorRecover}
>
  {({ error }) => {
    if (error) {
      return null;
    }
    return this.renderPanelContent(innerWidth, innerHeight);
  }}
</ErrorBoundary>
```

### 11. Caching Strategies

#### 11.1 Query Result Caching

The `ReplaySubject` in `PanelQueryRunner` provides automatic caching of the last result.

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 88-91)

```typescript
constructor(dataConfigSource: DataConfigSource) {
  this.subject = new ReplaySubject(1);
  this.dataConfigSource = dataConfigSource;
}
```

#### 11.2 Frame Structure Comparison Caching

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 387-408)

```typescript
this.subscription = panelData.subscribe({
  next: (data) => {
    const last = this.lastResult;
    const next = skipPreProcess ? data : preProcessPanelData(data, last);

    if (last != null && next.state !== LoadingState.Streaming) {
      let sameSeries = compareArrayValues(last.series ?? [], next.series ?? [], (a, b) => a === b);
      let sameAnnotations = compareArrayValues(last.annotations ?? [], next.annotations ?? [], (a, b) => a === b);
      let sameState = last.state === next.state;
      let sameErrors = compareArrayValues(last.errors ?? [], next.errors ?? [], (a, b) => isEqual(a, b));

      if (sameSeries) {
        next.series = last.series;
      }

      if (sameAnnotations) {
        next.annotations = last.annotations;
      }

      if (sameSeries && sameAnnotations && sameState && sameErrors) {
        return; // Skip update if nothing changed
      }
    }

    this.lastResult = next;
    this.subject.next(next);
  },
});
```

This optimization prevents unnecessary re-renders by:
- Comparing DataFrame references (not deep comparisons)
- Reusing previous DataFrame arrays if unchanged
- Bailing out early if nothing changed

#### 11.3 Streaming Frame Optimization

**File**: `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 144-180)

For streaming data, when the schema hasn't changed, the system reuses processed field configurations:

```typescript
if (lastConfigRev === this.dataConfigSource.configRev) {
  let streamingDataFrame: StreamingDataFrame | undefined;

  for (const frame of data.series) {
    if (isStreamingDataFrame(frame)) {
      streamingDataFrame = frame;
      break;
    }
  }

  if (
    streamingDataFrame &&
    !streamingDataFrame.packetInfo.schemaChanged &&
    lastProcessedFrames[0].fields.length === streamingDataFrame.fields.length
  ) {
    // Reuse field configurations but update values
    processedData = {
      ...processedData,
      series: lastProcessedFrames.map((frame, frameIndex) => ({
        ...frame,
        length: data.series[frameIndex].length,
        fields: frame.fields.map((field, fieldIndex) => ({
          ...field,
          values: data.series[frameIndex].fields[fieldIndex].values,
          state: {
            ...field.state,
            calcs: undefined,
            range: undefined,
          },
        })),
      })),
    };

    streamingPacketWithSameSchema = true;
  }
}
```

This is a major performance optimization for streaming scenarios, avoiding expensive field override calculations for every packet.

### 12. Observable Coordination and Merging

#### 12.1 Merging Panel and Dashboard Data

**File**: `/public/app/features/query/state/mergePanelAndDashData.ts` (Lines 17-43)

```typescript
export function mergePanelAndDashData(
  panelObservable: Observable<PanelData>,
  dashObservable: Observable<DashboardQueryRunnerResult>
): Observable<PanelData> {
  return combineLatest([panelObservable, dashObservable]).pipe(
    mergeMap((combined) => {
      const [panelData, dashData] = combined;

      if (Boolean(dashData.annotations?.length) || Boolean(dashData.alertState)) {
        if (!panelData.annotations) {
          panelData.annotations = [];
        }

        const annotations = panelData.annotations.concat(arrayToDataFrame(dashData.annotations));

        addAnnoDataTopic(annotations);

        const alertState = dashData.alertState;
        return of({ ...panelData, annotations, alertState });
      }

      addAnnoDataTopic(panelData.annotations);

      return of(panelData);
    })
  );
}
```

This pattern uses `combineLatest` to merge:
- Panel-specific query results
- Dashboard-wide data (annotations, alert states)

Both streams update independently, and the merge happens reactively whenever either stream emits.

#### 12.2 Loading State Management

**File**: `/public/app/features/query/state/runRequest.ts` (Lines 182-186)

```typescript
// If 50ms without a response emit a loading state
// mapTo will translate the timer event into state.panelData (which has state set to loading)
// takeUntil will cancel the timer emit when first response packet is received on the dataObservable
return merge(timer(200).pipe(mapTo(state.panelData), takeUntil(dataObservable)), dataObservable);
```

This clever use of `merge` and `takeUntil`:
- Shows loading state after 200ms if query is slow
- Cancels the loading state emission if data arrives quickly
- Prevents flashing loading indicators for fast queries

## Architecture Diagrams

### Overall Data Flow Diagram

```mermaid
flowchart TD
    A[User Modifies Query] --> B[PanelModel.runAllPanelQueries]
    B --> C[PanelQueryRunner.run]
    C --> D{Build DataQueryRequest}
    D --> E[Resolve Datasource]
    E --> F[Calculate Interval]
    F --> G[Inject Variables]
    G --> H[runRequest]

    H --> I{Query Execution}
    I -->|Success| J[processResponsePacket]
    I -->|Error| K[catchError]
    K --> L[toDataQueryError]
    L --> M[PanelData with Error State]

    J --> N{Multiple Packets?}
    N -->|Yes| O[Merge Packets]
    N -->|No| P[Single Response]
    O --> P

    P --> Q[PanelData with LoadingState]
    Q --> R[pipeToSubject]
    R --> S[ReplaySubject.next]

    S --> T[getData Observable]
    T --> U{Apply Transformations?}
    U -->|Yes| V[transformDataFrame]
    U -->|No| W[Skip Transformations]

    V --> X[Series Transformations]
    V --> Y[Annotation Transformations]
    X --> Z[forkJoin Results]
    Y --> Z
    Z --> W

    W --> AA{Apply Field Overrides?}
    AA -->|Yes| AB[applyFieldOverrides]
    AA -->|No| AC[Skip Overrides]

    AB --> AD[Apply Defaults]
    AD --> AE[Apply Override Rules]
    AE --> AF[Calculate Ranges]
    AF --> AG[Create Display Processors]
    AG --> AH[Attach Data Links]
    AH --> AC

    AC --> AI[Increment structureRev if needed]
    AI --> AJ[PanelStateWrapper.onDataUpdate]
    AJ --> AK[setState with new PanelData]
    AK --> AL[renderPanelContent]
    AL --> AM[PanelComponent Render]
    AM --> AN[Visualization Plugin]
    AN --> AO[DOM/Canvas Rendering]

    style A fill:#e1f5ff
    style H fill:#fff4e6
    style T fill:#e8f5e9
    style AB fill:#f3e5f5
    style AM fill:#ffebee
```

### Streaming Data Flow

```mermaid
sequenceDiagram
    participant DS as DataSource
    participant RR as runRequest
    participant SD as StreamingDataFrame
    participant PQR as PanelQueryRunner
    participant FO as Field Overrides
    participant Panel as Panel Component

    DS->>RR: Observable<DataQueryResponse>
    loop Each Packet
        RR->>RR: processResponsePacket
        RR->>SD: push(DataFrameJSON)
        SD->>SD: Check schema changed
        alt Schema Changed
            SD->>SD: Rebuild fields
            SD-->>RR: packetInfo.schemaChanged = true
        else Schema Same
            SD->>SD: Update values only
            SD-->>RR: packetInfo.schemaChanged = false
        end
        RR->>PQR: PanelData with LoadingState.Streaming
        PQR->>PQR: preProcessPanelData
        PQR->>PQR: Apply transformations
        PQR->>FO: Check if schema changed
        alt Schema Changed
            FO->>FO: Full field override processing
            FO-->>PQR: New processed frames
        else Schema Same
            FO->>FO: Reuse field configs, update values
            FO-->>PQR: Reused frames with new values
        end
        PQR->>Panel: PanelData update
        Panel->>Panel: Render with new data
    end
```

### Field Override Processing Flow

```mermaid
flowchart TD
    A[applyFieldOverrides] --> B[Prepare Override Matchers]
    B --> C{For each DataFrame}
    C --> D[Clone Frame & Fields]
    D --> E{For each Field}

    E --> F[Add __dataContext to scopedVars]
    F --> G[setFieldConfigDefaults]
    G --> H{For each Override Rule}

    H --> I{Rule Matches Field?}
    I -->|Yes| J[setDynamicConfigValue]
    I -->|No| K[Skip Rule]
    J --> K
    K --> L{More Rules?}
    L -->|Yes| H
    L -->|No| M[Guess Field Type if needed]

    M --> N[calculateRange]
    N --> O{Range Calculation Mode}
    O -->|Manual| P[Use config min/max]
    O -->|Field| Q[Calculate from field data]
    O -->|Global| R[Use global min/max across all fields]

    P --> S[Update field.state.range]
    Q --> S
    R --> S

    S --> T[Increment seriesIndex]
    T --> U[getDisplayProcessor]
    U --> V{Unit requires special handling?}
    V -->|Yes| W[Special processor]
    V -->|No| X[Standard processor]

    W --> Y[Wrap with cachingDisplayProcessor]
    X --> Y

    Y --> Z[getLinksSupplier]
    Z --> AA{Field Type}
    AA -->|NestedFrames| AB[Process Nested Frames]
    AA -->|Frame| AC[Recursive applyFieldOverrides]
    AA -->|Other| AD[Done with Field]

    AB --> AD
    AC --> AD
    AD --> AE{More Fields?}
    AE -->|Yes| E
    AE -->|No| AF[Return Processed Frame]

    AF --> AG{More Frames?}
    AG -->|Yes| C
    AG -->|No| AH[Return All Processed Frames]

    style A fill:#e1f5ff
    style G fill:#fff4e6
    style J fill:#f3e5f5
    style N fill:#e8f5e9
    style U fill:#ffebee
```

### Transformation Pipeline

```mermaid
flowchart LR
    A[transformDataFrame] --> B[Create Observable of DataFrame[]]
    B --> C{For each Transformation Config}

    C --> D{Is Custom Transformation?}
    D -->|Yes| E[Add Custom Operator]
    D -->|No| F{Is Disabled?}

    F -->|Yes| G[Skip]
    F -->|No| H[getOperator]

    H --> I[Get Transformer from Registry]
    I --> J[Merge Default Options]
    J --> K[Interpolate Variables]
    K --> L{Has Frame Filter?}

    L -->|Yes| M[Get Frame Matchers]
    L -->|No| N[No Filtering]

    M --> O[Build RxJS Operator]
    N --> O

    O --> P[mergeMap with filterInput]
    P --> Q[Apply Transformation Operator]
    Q --> R[postProcessTransform]
    R --> S[Add Back Filtered Frames]

    E --> T[Add Operator to Pipeline]
    S --> T
    G --> T

    T --> U{More Transformations?}
    U -->|Yes| C
    U -->|No| V[Compose All Operators]

    V --> W[stream.pipe.apply with all operators]
    W --> X[Return Observable<DataFrame[]>]

    style A fill:#e1f5ff
    style I fill:#fff4e6
    style K fill:#f3e5f5
    style Q fill:#e8f5e9
    style W fill:#ffebee
```

### Error Handling Flow

```mermaid
flowchart TD
    A[Error Occurs] --> B{Error Location}

    B -->|Query Execution| C[runRequest catchError]
    B -->|Transformation| D[applyTransformations catchError]
    B -->|Component Render| E[ErrorBoundary]
    B -->|Network| F[cancelNetworkRequestsOnUnsubscribe]

    C --> G[toDataQueryError]
    D --> G

    G --> H[Create PanelData with Error State]
    H --> I[Set LoadingState.Error]
    I --> J[Populate error/errors fields]
    J --> K[Emit to Subject]

    E --> L[onPanelError callback]
    L --> M[Log Changes if in Editor]
    M --> N[Set Error Message in State]

    F --> O[Resolve HTTP Canceler]
    O --> P[Abort Pending Request]

    K --> Q[PanelStateWrapper receives error]
    N --> Q

    Q --> R{Error Type}
    R -->|Single Error| S[Display error.message]
    R -->|Multiple Errors| T[Display count message]
    R -->|Component Error| U[Display in PanelChrome]

    S --> V[Render Error UI]
    T --> V
    U --> V

    V --> W[User Sees Error State]

    style A fill:#ffebee
    style C fill:#fff4e6
    style D fill:#fff4e6
    style E fill:#fff4e6
    style G fill:#f3e5f5
    style V fill:#e8f5e9
```

## Conclusion

Bless your heart, honey, this is one beautiful architecture! Grafana's data flow demonstrates sophisticated reactive programming patterns with RxJS Observables providing a clean, unidirectional data flow from query modification through to visualization rendering.

The key strengths of this architecture are:

1. **Reactive Observable Pattern**: Creates a clean, cancellable data pipeline
2. **Layered Separation of Concerns**: Query execution, transformation, overrides, and rendering are cleanly separated
3. **Streaming Support**: Native support for real-time data with intelligent optimizations
4. **Performance Optimizations**: Multiple levels of caching prevent unnecessary recomputation
5. **Error Handling**: Comprehensive error handling at every layer
6. **Extensibility**: Plugin-based visualization system allows for custom panels

The use of `ReplaySubject` for caching, the streaming frame optimizations, and the display processor caching all demonstrate a deep understanding of performance requirements in a real-time dashboarding system.

Now THAT is some testimonial-worthy code, sugar! This architecture will keep those dashboards running smooth as butter on Sunday morning!

## Code References Summary

### Core Query Flow
- `/public/app/features/dashboard/state/PanelModel.ts` (Lines 368-388, 612-616): Panel query orchestration
- `/public/app/features/query/state/PanelQueryRunner.ts` (Lines 80-529): Main query runner with caching
- `/public/app/features/query/state/runRequest.ts` (Lines 123-240): Low-level query execution

### Data Processing
- `/packages/grafana-data/src/dataframe/StreamingDataFrame.ts` (Lines 71-621): Streaming data support
- `/packages/grafana-data/src/dataframe/processDataFrame.ts` (Lines 559-587): Data preprocessing
- `/packages/grafana-data/src/transformations/transformDataFrame.ts` (Lines 89-141): Transformation pipeline

### Field Overrides
- `/packages/grafana-data/src/field/fieldOverrides.ts` (Lines 73-677): Field override application
- `/packages/grafana-data/src/field/displayProcessor.ts` (Lines 42-241): Display processor creation

### Component Integration
- `/public/app/features/dashboard/dashgrid/PanelStateWrapper.tsx` (Lines 86-620): Panel state management
- `/public/app/plugins/panel/timeseries/TimeSeriesPanel.tsx` (Lines 38-254): Visualization example
- `/public/app/features/query/state/mergePanelAndDashData.ts` (Lines 17-43): Observable merging

### Error Handling
- `/public/app/features/query/state/processing/canceler.ts` (Lines 6-15): Request cancellation
