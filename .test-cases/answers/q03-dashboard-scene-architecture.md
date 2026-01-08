# Grafana Scene-Based Dashboard Architecture

## Executive Summary

Well now, honey child! Let me tell you about this beautiful architecture that's orchestrating Grafana's dashboard system. The Scene-based dashboard system represents a sophisticated state management framework built on the `@grafana/scenes` library that manages dashboard rendering, serialization, and user interactions.

### Core Architecture Overview

The **DashboardScene** (`/public/app/features/dashboard-scene/scene/DashboardScene.tsx`) serves as the central orchestrator, extending `SceneObjectBase` and implementing the `LayoutParent` interface. This ain't just any component, sugar - it's a full-featured state management container that coordinates:

1. **State Management**: Manages dashboard metadata (title, description, tags, version, UID), editing state, time ranges, variables, and the body layout manager
2. **Layout Coordination**: Delegates panel positioning to pluggable layout managers (DefaultGridLayoutManager, AutoGridLayoutManager, RowsLayoutManager, TabsLayoutManager)
3. **Serialization**: Bidirectional transformation between Scene objects and dashboard JSON (supporting both V1 and V2 schemas)
4. **URL Synchronization**: Maintains browser URL state through `DashboardSceneUrlSync`
5. **Change Tracking**: Monitors modifications via `DashboardSceneChangeTracker` to determine save requirements

### Key Design Patterns

**Behavioral Composition**: The DashboardScene uses the `$behaviors` array to attach cross-cutting concerns like cursor sync, query profiling, live refresh timers, and interaction tracking. Each behavior is a Scene object that can subscribe to events and react to state changes.

**Serializer Strategy Pattern**: Two serializer implementations (`V1DashboardSerializer` and `V2DashboardSerializer`) handle schema-specific transformations. The serializer is selected during DashboardScene construction based on feature flags and dashboard metadata.

**Layout Manager Polymorphism**: Four layout manager implementations provide different panel organization strategies:
- **DefaultGridLayoutManager**: Custom positioning with drag-and-drop (24-column grid)
- **AutoGridLayoutManager**: Automatic flow layout with uniform sizing
- **RowsLayoutManager**: Collapsible row groups with nested layouts
- **TabsLayoutManager**: Horizontal tabs with nested layouts

Each layout manager implements the `DashboardLayoutManager` interface and provides methods for adding/removing panels, serialization, duplication, and edit mode handling.

### Serialization Architecture

The serialization system implements a sophisticated bidirectional transformation:

**Scene → JSON (Save)**: The `transformSceneToSaveModel` function traverses the DashboardScene hierarchy, extracting state from each component and mapping it to the appropriate JSON schema. For V2, `transformSceneToSaveModelSchemaV2` creates a schema-compliant structure with element mappings, query specifications, and layout definitions.

**JSON → Scene (Load)**: The `transformSaveModelToScene` function constructs a DashboardScene from a Dashboard DTO by:
1. Creating a DashboardModel for migrations (legacy compatibility)
2. Building SceneVariableSet from template variables
3. Constructing DashboardAnnotationsDataLayer from annotation queries
4. Creating SceneGridItemLike objects for each panel
5. Wrapping panels in DashboardGridItem containers with grid positioning

**Element Mapping**: The V2 serializer maintains a bidirectional mapping between element IDs (string keys) and panel IDs (numeric). This allows runtime-created panels to be correctly serialized and existing panels to be located during deserialization.

### URL Synchronization

The `DashboardSceneUrlSync` class implements the `SceneObjectUrlSyncHandler` interface to manage query parameters:

**Synchronized Keys**: `viewPanel`, `editPanel`, `editview`, `autofitpanels`, `shareView`, `orgId`

**Bidirectional Sync**:
- `getUrlState()`: Extracts current state as URL parameters
- `updateFromUrl()`: Applies URL parameters to DashboardScene state
- Handles panel editing, view modes, and settings transitions
- Manages library panel loading before entering edit mode

### Change Tracking System

The `DashboardSceneChangeTracker` monitors Scene modifications to determine save requirements:

**Tracking Mechanism**:
1. Subscribes to `SceneObjectStateChangedEvent` across the entire Scene tree
2. Filters events through `isUpdatingPersistedState()` to identify significant changes
3. Debounces change detection (250ms) to reduce computation
4. Uses a Web Worker (`DetectChangesWorker`) for deep object comparison
5. Updates `isDirty` flag based on detected differences

**Tracked Objects**: DashboardGridItem, VizPanel, SceneQueryRunner, SceneDataTransformer, SceneTimeRange, SceneVariableSet, all layout managers (Rows, Tabs, AutoGrid), conditional rendering components, and dashboard-level properties (PERSISTED_PROPS).

**Comparison Strategy**: Serializes both initial and current state to JSON, then performs deep comparison in a worker thread to avoid blocking the UI. The worker uses `jsonDiff` to compute specific changes.

### Layout Manager Coordination

Each layout manager handles panel positioning differently:

**DefaultGridLayoutManager** (lines 63-703 in DefaultGridLayoutManager.tsx):
- Uses `SceneGridLayout` with absolute positioning (x, y, width, height)
- Supports rows via `SceneGridRow` with collapse/expand functionality
- Implements drag-and-drop with position updates
- Handles panel repeaters for variable-based duplication
- Serializes to V1 panels array or V2 GridLayout kind

**AutoGridLayoutManager** (lines 49-411 in AutoGridLayoutManager.tsx):
- Uses CSS Grid with `template-columns` and `auto-rows` properties
- Panels flow automatically based on `maxColumnCount` setting
- Configurable row height (short/standard/tall/custom)
- Optional fill-screen mode for flexible panel heights
- Serializes to V2 AutoGridLayout kind

**RowsLayoutManager** (lines 38-419 in RowsLayoutManager.tsx):
- Contains array of `RowItem` objects with nested layouts
- Each row can contain any layout manager (recursive nesting)
- Supports row-level collapse, repeat by variable, and conditional rendering
- Serializes to V2 RowsLayout kind with relative Y positioning

**TabsLayoutManager** (lines 38-484 in TabsLayoutManager.tsx):
- Contains array of `TabItem` objects with nested layouts
- Implements URL-based tab selection via `currentTabSlug`
- Supports tab-level repeat by variable and conditional rendering
- Serializes to V2 TabsLayout kind

**Conversion Logic**: When converting between V1 and V2, the serialization layer handles coordinate transformations:
- V1 uses absolute Y coordinates for all panels
- V2 uses relative Y coordinates within rows/tabs
- `rowItemToSaveModel` adds `currentY` offset when converting to V1
- Hidden header rows in V2 become flat panels in V1 without row wrappers

### State Lifecycle

**Initialization** (lines 216-255 in DashboardScene.tsx):
1. `_activationHandler` sets global context (`window.__grafanaSceneContext`)
2. Initializes panel search if URL parameters present
3. Enters edit mode for new dashboards
4. Registers with dashboardWatcher for collaboration
5. Sets up keyboard shortcuts (unless public dashboard)
6. Creates DashboardModelCompatibilityWrapper for legacy APIs

**Edit Mode** (lines 270-283):
- Clones current state to `_initialState`
- Captures URL location to `_initialUrlState`
- Sets `isEditing: true` flag
- Propagates edit mode to layout manager via `editModeChanged`
- Starts change tracking

**Save Completion** (lines 284-311):
- Updates version, UID, and metadata from server response
- Clears `isDirty` flag and `overlay` state
- Updates `_initialState` with new saved state
- Restarts change tracking with new baseline

**Exit Edit Mode** (lines 313-404):
- Shows confirmation if unsaved changes detected
- Restores `_initialState` if user confirms discard
- Cleans up URL parameters (editPanel, editview, etc.)
- Stops change tracking
- Calls `editModeChanged(false)` on layout manager

### Integration Points

**Legacy Compatibility**: The `DashboardModelCompatibilityWrapper` provides a DashboardModel-compatible interface for code that hasn't migrated to Scenes. This wrapper delegates to the DashboardScene and translates between the old and new APIs.

**Panel Profiling**: The system integrates with the dashboard profiler through composed behaviors. Query performance, render metrics, and interaction timing are collected via `SceneQueryController` and `SceneInteractionTracker`.

**Annotations & Alerts**: Data layers (`DashboardDataLayerSet`) provide annotation queries and alert states as Scene data providers. Each annotation query becomes a `DashboardAnnotationsDataLayer` that can be enabled/disabled and filtered.

**Variables**: Template variables are represented as a `SceneVariableSet` containing various variable types (Query, Custom, Datasource, Interval, Text, etc.). The `DashboardVariableDependency` listens for variable changes and publishes `VariablesChanged` events for backward compatibility.

This architecture provides a clean separation of concerns, enabling independent testing of serialization, layout management, and change tracking while maintaining backward compatibility with Grafana's existing dashboard infrastructure.

---

## Detailed Answer

### 1. DashboardScene State Management

The `DashboardScene` class serves as the root Scene object for the entire dashboard. As sure as there's a sermon on Sunday, this component manages every aspect of dashboard state and lifecycle.

#### Core State Structure

The `DashboardSceneState` interface (lines 100-153 in DashboardScene.tsx) defines the complete state:

```typescript
export interface DashboardSceneState extends SceneObjectState {
  // Dashboard metadata
  title: string;
  description?: string;
  tags?: string[];
  links: DashboardLink[];
  editable?: boolean;
  uid?: string;
  id?: number | null;
  version?: number;
  preload?: boolean;
  scopeMeta?: ScopeMeta;

  // Layout and body
  body: DashboardLayoutManager;

  // UI state
  actions?: SceneObject[];
  controls?: DashboardControls;
  isEditing?: boolean;
  isDirty?: boolean;

  // Meta and permissions
  meta: Omit<DashboardMeta, 'isNew'>;

  // Panel interactions
  inspectPanelKey?: string;
  viewPanel?: string;
  editPanel?: PanelEditor;
  editview?: DashboardEditView;
  overlay?: SceneObject;
  shareView?: string;

  // Panel search
  panelSearch?: string;
  panelsPerRow?: number;

  // Edit pane and orchestration
  editPane: DashboardEditPane;
  layoutOrchestrator?: DashboardLayoutOrchestrator;
}
```

#### Persisted Properties

The `PERSISTED_PROPS` constant (line 96) defines which properties are serialized to JSON:

```typescript
export const PERSISTED_PROPS = [
  'title', 'description', 'tags', 'editable',
  'graphTooltip', 'links', 'meta', 'preload'
];
```

These properties are monitored by the change tracker to detect modifications that require saving.

#### Scene Hierarchy

The DashboardScene contains several key child Scene objects:

1. **$timeRange**: `SceneTimeRange` managing from/to/timezone/fiscal year settings
2. **$variables**: `SceneVariableSet` containing template variables
3. **$data**: `DashboardDataLayerSet` with annotation layers and alert states
4. **$behaviors**: Array of behaviors for cursor sync, profiling, live updates
5. **controls**: `DashboardControls` with time picker and refresh controls
6. **body**: Layout manager for panel organization

#### Activation Handler

The `_activationHandler` method (lines 216-255) executes when the DashboardScene becomes active:

```typescript
private _activationHandler() {
  let prevSceneContext = window.__grafanaSceneContext;
  const isNew = locationService.getLocation().pathname === '/dashboard/new';

  // Set global context for legacy code access
  window.__grafanaSceneContext = this;

  // Initialize panel search from URL parameters
  this._initializePanelSearch();

  // Enter edit mode for new dashboards
  if (this.state.isEditing) {
    this._initialUrlState = locationService.getLocation();
    this._changeTracker.startTrackingChanges();
  }

  if (isNew) {
    this.onEnterEditMode();
    this.setState({ isDirty: true });
  }

  // Enable dashboard watching for collaboration
  if (!this.state.meta.isEmbedded && this.state.uid) {
    dashboardWatcher.watch(this.state.uid);
  }

  // Setup keyboard shortcuts
  let clearKeyBindings = () => {};
  if (!config.publicDashboardAccessToken) {
    clearKeyBindings = setupKeyboardShortcuts(this);
  }

  // Create compatibility wrapper for legacy code
  const oldDashboardWrapper = new DashboardModelCompatibilityWrapper(this);
  getDashboardSrv().setCurrent(oldDashboardWrapper);

  // Cleanup on deactivation
  return () => {
    window.__grafanaSceneContext = prevSceneContext;
    clearKeyBindings();
    this._changeTracker.terminate();
    oldDashboardWrapper.destroy();
    dashboardWatcher.leave();
  };
}
```

### 2. Bidirectional Serialization System

The serialization system implements a strategy pattern with two implementations for V1 and V2 schemas.

#### Serializer Selection

The serializer is chosen during DashboardScene construction (lines 195-214):

```typescript
public constructor(state: Partial<DashboardSceneState>, serializerVersion: 'v1' | 'v2' = 'v1') {
  super({
    title: t('dashboard-scene.dashboard-scene.title.dashboard', 'Dashboard'),
    meta: {},
    editable: true,
    $timeRange: state.$timeRange ?? new SceneTimeRange({}),
    body: state.body ?? DefaultGridLayoutManager.fromVizPanels([]),
    links: state.links ?? [],
    ...state,
    editPane: new DashboardEditPane(),
    layoutOrchestrator: new DashboardLayoutOrchestrator(),
  });

  // Select serializer based on version
  this.serializer = serializerVersion === 'v2'
    ? getDashboardSceneSerializer('v2')
    : getDashboardSceneSerializer('v1');

  this._changeTracker = new DashboardSceneChangeTracker(this);
  this.addActivationHandler(() => this._activationHandler());
}
```

The version is determined in `transformSaveModelToScene` (line 269 in transformSaveModelToScene.ts):

```typescript
const serializerVersion = shouldForceV2API() && !oldModel.meta.isSnapshot && !isReport
  ? 'v2'
  : 'v1';
```

#### V1 Dashboard Serializer

The `V1DashboardSerializer` class (lines 111-273 in DashboardSceneSerializer.ts) implements serialization for the classic dashboard schema:

**Key Methods**:

1. **Element Mapping** (lines 123-135):
```typescript
initializeElementMapping(saveModel: Dashboard | undefined) {
  this.elementPanelMap.clear();

  if (!saveModel || !saveModel.panels) {
    return;
  }

  saveModel.panels?.forEach((panel) => {
    if (panel.id) {
      const elementKey = getVizPanelKeyForPanelId(panel.id);
      this.elementPanelMap.set(elementKey, panel.id);
    }
  });
}
```

The element mapping allows the serializer to correlate Scene keys with panel IDs for consistent identification across save/load cycles.

2. **Get Save Model** (lines 169-171):
```typescript
getSaveModel(s: DashboardScene) {
  return transformSceneToSaveModel(s);
}
```

Delegates to the main transformation function which traverses the Scene tree.

3. **Save Complete** (lines 215-229):
```typescript
onSaveComplete(saveModel: Dashboard, result: SaveDashboardResponseDTO): void {
  this.initialSaveModel = {
    ...saveModel,
    id: result.id,
    uid: result.uid,
    version: result.version,
  };
  this.metadata = {
    ...this.metadata,
    k8s: {
      ...this.metadata?.k8s,
      generation: result.version,
    },
  };
}
```

Updates the baseline for change detection after successful save.

#### V2 Dashboard Serializer

The `V2DashboardSerializer` class (lines 275-604) handles the newer schema with explicit element management:

**Key Differences from V1**:

1. **Element ID Strategy**: V2 uses string element IDs instead of numeric panel IDs
2. **Schema Structure**: Elements are stored in a dictionary rather than a flat array
3. **Layout Abstraction**: Supports pluggable layout kinds (GridLayout, AutoGridLayout, RowsLayout, TabsLayout)
4. **Datasource References**: Maintains mapping of queries/variables/annotations without explicit datasource UIDs

**Element Mapping** (lines 297-311):
```typescript
initializeElementMapping(saveModel: DashboardV2Spec | undefined) {
  this.elementPanelMap.clear();

  if (!saveModel || !saveModel.elements) {
    return;
  }

  const elementKeys = Object.keys(saveModel.elements);
  elementKeys.forEach((key) => {
    const elementPanel = saveModel.elements[key];
    if (elementPanel.kind === 'Panel') {
      this.elementPanelMap.set(key, elementPanel.spec.id);
    }
  });
}
```

**Datasource References Mapping** (lines 313-365):
```typescript
initializeDSReferencesMapping(saveModel: DashboardV2Spec | undefined) {
  // Initialize the object
  this.defaultDsReferencesMap = {
    panels: new Map(),
    variables: new Map(),
    annotations: new Map()
  };

  // Map panel queries without datasource UIDs
  const elementKeys = Object.keys(saveModel?.elements || {});
  elementKeys.forEach((key) => {
    const elementPanel = saveModel?.elements[key];
    if (elementPanel?.kind === 'Panel') {
      const panelQueries = elementPanel.spec.data.spec.queries;

      for (const query of panelQueries) {
        if (!query.spec.query.datasource?.name) {
          // Datasources without UID
          const elementId = this.getElementIdForPanel(elementPanel.spec.id);
          const panelDsqueries = this.defaultDsReferencesMap.panels.get(elementId) || new Map();
          const datasourceType = query.spec.query.group || undefined;

          panelDsqueries.set(query.spec.refId, datasourceType);
          this.defaultDsReferencesMap.panels.set(elementId, panelDsqueries);
        }
      }
    }
  });

  // Map variables without datasource UIDs
  if (saveModel?.variables) {
    for (const variable of saveModel.variables) {
      if (variable.kind === 'QueryVariable' && !variable.spec.query.datasource?.name) {
        const datasourceType = variable.spec.query.group || undefined;
        this.defaultDsReferencesMap.variables.set(variable.spec.name, datasourceType);
      }
    }
  }

  // Map annotations without datasource UIDs
  if (saveModel?.annotations) {
    for (const annotation of saveModel.annotations) {
      if (!annotation.spec.query?.datasource?.name) {
        const datasourceType = annotation.spec.query.group || undefined;
        this.defaultDsReferencesMap.annotations.set(annotation.spec.name, datasourceType);
      }
    }
  }
}
```

This mapping is critical for handling default datasources that aren't explicitly specified in the dashboard JSON.

#### Scene to JSON Transformation

The `transformSceneToSaveModel` function (lines 60-179 in transformSceneToSaveModel.ts) orchestrates the conversion:

```typescript
export function transformSceneToSaveModel(scene: DashboardScene, isSnapshot = false): Dashboard {
  const state = scene.state;
  const timeRange = state.$timeRange!.state;
  const data = state.$data;
  const variablesSet = state.$variables;
  const body = state.body;

  let panels: Panel[] = [];
  let variables: VariableModel[] = [];

  // Process panels based on layout manager type
  if (body instanceof DefaultGridLayoutManager) {
    for (const child of body.state.grid.state.children) {
      if (child instanceof DashboardGridItem) {
        if (child.state.variableName) {
          panels = panels.concat(panelRepeaterToPanels(child, isSnapshot));
        } else {
          panels.push(gridItemToPanel(child, isSnapshot));
        }
      }

      if (child instanceof SceneGridRow) {
        if (child.state.repeatSourceKey && !isSnapshot) {
          continue; // Skip repeat clones unless snapshot
        }
        gridRowToSaveModel(child, panels, isSnapshot);
      }
    }
  } else if (body instanceof RowsLayoutManager) {
    let currentY = 0;
    for (const row of body.state.rows) {
      currentY = rowItemToSaveModel(row, panels, isSnapshot, currentY);
    }
  } else if (body instanceof TabsLayoutManager) {
    let currentY = 0;
    for (const tab of body.state.tabs) {
      currentY = tabItemToSaveModel(tab, panels, isSnapshot, currentY);
    }
  } else if (body instanceof AutoGridLayoutManager) {
    panels = autoGridLayoutToPanels(body, isSnapshot);
  }

  // Extract annotations
  let annotations: AnnotationQuery[] = [];
  if (data instanceof DashboardDataLayerSet) {
    annotations = dataLayersToAnnotations(data.state.annotationLayers);
  }

  // Extract variables
  if (variablesSet instanceof SceneVariableSet) {
    variables = sceneVariablesSetToVariables(variablesSet);
  }

  // Build time picker configuration
  const controlsState = state.controls?.state;
  const refreshPicker = controlsState?.refreshPicker;

  const timePickerWithoutDefaults = removeDefaults<TimePickerConfig>(
    {
      refresh_intervals: refreshPicker?.state.intervals,
      hidden: controlsState?.hideTimeControls,
      nowDelay: timeRange.UNSAFE_nowDelay,
      quick_ranges: controlsState?.timePicker.state.quickRanges,
    },
    defaultTimePickerConfig
  );

  // Extract cursor sync and live now behaviors
  const graphTooltip = state.$behaviors
    ?.find((b): b is behaviors.CursorSync => b instanceof behaviors.CursorSync)
    ?.state.sync ?? defaultDashboard.graphTooltip;

  const liveNow = state.$behaviors
    ?.find((b): b is behaviors.LiveNowTimer => b instanceof behaviors.LiveNowTimer)
    ?.isEnabled || undefined;

  // Construct final dashboard object
  const dashboard: Dashboard = {
    ...defaultDashboard,
    title: state.title,
    description: state.description || undefined,
    uid: state.uid,
    id: state.id,
    editable: state.editable,
    preload: state.preload,
    time: {
      from: timeRange.from,
      to: timeRange.to,
    },
    timepicker: timePickerWithoutDefaults,
    panels,
    annotations: { list: annotations },
    templating: { list: variables },
    version: state.version,
    fiscalYearStartMonth: timeRange.fiscalYearStartMonth,
    weekStart: timeRange.weekStart ?? '',
    tags: state.tags,
    links: state.links,
    graphTooltip,
    liveNow,
    schemaVersion: DASHBOARD_SCHEMA_VERSION,
    refresh: refreshPicker?.state.refresh,
    scopeMeta: state.scopeMeta,
  };

  if (timeRange.timeZone !== '') {
    dashboard.timezone = timeRange.timeZone;
  }

  return sortedDeepCloneWithoutNulls(dashboard, true);
}
```

**Panel Conversion** (lines 181-207):
```typescript
export function gridItemToPanel(gridItem: DashboardGridItem, isSnapshot = false): Panel {
  let vizPanel: VizPanel | undefined;
  let x = 0, y = 0, w = 0, h = 0;

  if (!(gridItem.state.body instanceof VizPanel)) {
    throw new Error('DashboardGridItem body expected to be VizPanel');
  }

  vizPanel = gridItem.state.body;
  x = gridItem.state.x ?? 0;
  y = gridItem.state.y ?? 0;
  w = gridItem.state.width ?? 0;
  h = (gridItem.state.variableName ? gridItem.state.itemHeight : gridItem.state.height) ?? 0;

  const panel: Panel = vizPanelToPanel(vizPanel, { x, y, h, w }, isSnapshot, gridItem);
  return panel;
}
```

**Row Conversion for V2 Layouts** (lines 500-712):
```typescript
export function rowItemToSaveModel(
  row: RowItem,
  panelsArray: Array<Panel | RowPanel>,
  isSnapshot = false,
  currentY = 0
): number {
  const collapsed = Boolean(row.state.collapse);
  const hideHeader = Boolean(row.state.hideHeader);
  const rowLayout = row.state.layout;

  // Calculate max Y in row content
  let maxRelativeY = getMaxYFromLayout(rowLayout);

  // Handle hidden header rows (no row panel created)
  if (hideHeader) {
    if (rowLayout instanceof DefaultGridLayoutManager) {
      let localMaxY = 0;
      for (const child of rowLayout.state.grid.state.children) {
        if (child instanceof DashboardGridItem) {
          const panel = child.state.variableName
            ? panelRepeaterToPanels(child, isSnapshot)
            : [gridItemToPanel(child, isSnapshot)];
          panelsArray.push(...panel);

          const panelEndY = (child.state.y ?? 0) + (child.state.height ?? 0);
          if (panelEndY > localMaxY) {
            localMaxY = panelEndY;
          }
        }
      }
      return localMaxY;
    }
    // Handle nested layouts...
  }

  // Create row panel with absolute Y position
  const rowPanel: RowPanel = {
    type: 'row',
    id: -1,
    title: row.state.title ?? '',
    gridPos: {
      x: 0,
      y: currentY,
      w: 24,
      h: 1,
    },
    collapsed,
    panels: [],
  };

  if (row.state.repeatByVariable) {
    rowPanel.repeat = row.state.repeatByVariable;
  }

  panelsArray.push(rowPanel);

  // Panel base Y is after the row header
  const panelBaseY = currentY;
  const panelStartY = currentY + 1;

  // Extract panels from row layout
  let panelsInsideRow: Panel[] = [];

  if (rowLayout instanceof DefaultGridLayoutManager) {
    for (const child of rowLayout.state.grid.state.children) {
      if (child instanceof DashboardGridItem) {
        if (child.state.variableName) {
          panelsInsideRow = panelsInsideRow.concat(panelRepeaterToPanels(child, isSnapshot));
        } else {
          panelsInsideRow.push(gridItemToPanel(child, isSnapshot));
        }
      }
    }
  }
  // Handle other layout types...

  // Convert relative Y to absolute Y
  let minY = 0;
  if (rowLayout instanceof DefaultGridLayoutManager) {
    const yValues = panelsInsideRow.map((p) => p.gridPos?.y ?? 0).filter((y) => y >= 0);
    if (yValues.length > 0) {
      minY = Math.min(...yValues);
    }
  }

  for (const panel of panelsInsideRow) {
    if (panel.gridPos) {
      const relativeY = rowLayout instanceof DefaultGridLayoutManager
        ? (panel.gridPos.y ?? 0) - minY
        : (panel.gridPos.y ?? 0);
      panel.gridPos.y = relativeY + panelStartY;
    }
  }

  if (collapsed) {
    rowPanel.panels = panelsInsideRow;
  } else {
    panelsArray.push(...panelsInsideRow);
  }

  return panelStartY + maxRelativeY;
}
```

This function handles the complex coordinate transformation from V2's relative positioning to V1's absolute positioning, accounting for nested layouts and hidden headers.

#### JSON to Scene Transformation

The `transformSaveModelToScene` function (lines 79-93 in transformSaveModelToScene.ts) constructs a DashboardScene:

```typescript
export function transformSaveModelToScene(
  rsp: DashboardDTO,
  options?: LoadDashboardOptions
): DashboardScene {
  // Create DashboardModel for migrations
  const oldModel = new DashboardModel(rsp.dashboard, rsp.meta);

  // Build scene from model
  const scene = createDashboardSceneFromDashboardModel(oldModel, rsp.dashboard, options);

  // Determine API version
  const apiVersion = config.featureToggles.kubernetesDashboards
    ? `${K8S_V1_DASHBOARD_API_CONFIG.group}/${K8S_V1_DASHBOARD_API_CONFIG.version}`
    : undefined;

  // Initialize serializer with save model
  scene.setInitialSaveModel(rsp.dashboard, rsp.meta, apiVersion);

  return scene;
}
```

**Scene Construction** (lines 259-414):
```typescript
export function createDashboardSceneFromDashboardModel(
  oldModel: DashboardModel,
  dto: DashboardDataDTO,
  options?: LoadDashboardOptions
) {
  let variables: SceneVariableSet | undefined;
  let annotationLayers: SceneDataLayerProvider[] = [];
  let alertStatesLayer: AlertStatesDataLayer | undefined;
  const uid = oldModel.uid;
  const isReport = options?.route === DashboardRoutes.Report;
  const serializerVersion = shouldForceV2API() && !oldModel.meta.isSnapshot && !isReport
    ? 'v2'
    : 'v1';

  // Create variables
  if (oldModel.meta.isSnapshot) {
    variables = createVariablesForSnapshot(oldModel);
  } else {
    variables = createVariablesForDashboard(oldModel);
  }

  // Create annotation layers
  if (oldModel.annotations?.list?.length && !oldModel.isSnapshot()) {
    annotationLayers = oldModel.annotations?.list.map((a) => {
      return new DashboardAnnotationsDataLayer({
        key: uniqueId('annotations-'),
        query: a,
        name: a.name,
        isEnabled: Boolean(a.enable),
        isHidden: Boolean(a.hide),
        placement: a.placement,
      });
    });
  }

  // Create alert states layer
  let shouldUseAlertStatesLayer = config.unifiedAlertingEnabled;
  if (!shouldUseAlertStatesLayer) {
    if (oldModel.panels.find((panel) => Boolean(panel.alert))) {
      shouldUseAlertStatesLayer = true;
    }
  }

  if (shouldUseAlertStatesLayer) {
    alertStatesLayer = new AlertStatesLayer({
      key: 'alert-states',
      name: 'Alert States',
    });
  }

  // Create profiler and behaviors
  const dashboardProfiler = getDashboardSceneProfilerWithMetadata(oldModel.uid, oldModel.title);
  const enableProfiling = config.dashboardPerformanceMetrics.findIndex(
    (uid) => uid === '*' || uid === oldModel.uid
  ) !== -1;

  const queryController = new behaviors.SceneQueryController(
    { enableProfiling },
    dashboardProfiler
  );

  const interactionTracker = new behaviors.SceneInteractionTracker(
    {
      enableInteractionTracking: enableProfiling,
      onInteractionComplete: getDashboardComponentInteractionCallback(oldModel.uid, oldModel.title),
    },
    dashboardProfiler
  );

  const behaviorList: SceneObjectState['$behaviors'] = [
    new behaviors.CursorSync({ sync: oldModel.graphTooltip }),
    queryController,
    interactionTracker,
    registerDashboardMacro,
    registerPanelInteractionsReporter,
    new behaviors.LiveNowTimer({ enabled: oldModel.liveNow }),
    addPanelsOnLoadBehavior,
    new DashboardReloadBehavior({
      reloadOnParamsChange: config.featureToggles.reloadDashboardsOnParamsChange
        && oldModel.meta.reloadOnParamsChange,
      uid,
    }),
  ];

  if (enableProfiling) {
    behaviorList.push(dashboardAnalyticsInitializer);
  }

  // Create body layout
  let body: DashboardLayoutManager;

  if (serializerVersion === 'v2' && oldModel.panels.some((p) => p.type === 'row')) {
    body = createRowsFromPanels(oldModel.panels);
  } else {
    body = new DefaultGridLayoutManager({
      grid: new SceneGridLayout({
        isLazy: getIsLazy(dto.preload),
        children: createSceneObjectsForPanels(oldModel.panels),
      }),
    });
  }

  // Construct DashboardScene
  const dashboardScene = new DashboardScene(
    {
      uid,
      description: oldModel.description,
      editable: oldModel.editable,
      preload: dto.preload ?? false,
      id: oldModel.id,
      isDirty: false,
      links: oldModel.links || [],
      meta: oldModel.meta,
      tags: oldModel.tags || [],
      title: oldModel.title,
      version: oldModel.version,
      body,
      $timeRange: new SceneTimeRange({
        from: oldModel.time.from,
        to: oldModel.time.to,
        fiscalYearStartMonth: oldModel.fiscalYearStartMonth,
        timeZone: oldModel.timezone,
        weekStart: isWeekStart(oldModel.weekStart) ? oldModel.weekStart : undefined,
        UNSAFE_nowDelay: oldModel.timepicker?.nowDelay,
      }),
      $variables: variables,
      $behaviors: behaviorList,
      $data: new DashboardDataLayerSet({ annotationLayers, alertStatesLayer }),
      controls: new DashboardControls({
        timePicker: new SceneTimePicker({
          quickRanges: oldModel.timepicker.quick_ranges,
          defaultQuickRanges: config.quickRanges,
        }),
        refreshPicker: new SceneRefreshPicker({
          refresh: oldModel.refresh,
          intervals: oldModel.timepicker.refresh_intervals,
          withText: true,
        }),
        hideTimeControls: oldModel.timepicker.hidden,
      }),
    },
    serializerVersion
  );

  enablePanelProfilingForDashboard(dashboardScene, uid);

  return dashboardScene;
}
```

**Panel Grid Item Construction** (lines 416-514):
```typescript
export function buildGridItemForPanel(panel: PanelModel): DashboardGridItem {
  const repeatOptions: Partial<{ variableName: string; repeatDirection: RepeatDirection }> =
    panel.repeat ? {
      variableName: panel.repeat,
      repeatDirection: panel.repeatDirection === 'v' ? 'v' : 'h',
    } : {};

  const titleItems: SceneObject[] = [];

  titleItems.push(
    new VizPanelLinks({
      rawLinks: panel.links,
      menu: new VizPanelLinksMenu({ $behaviors: [panelLinksBehavior] }),
    })
  );

  titleItems.push(new PanelNotices());

  const timeOverrideShown = (panel.timeFrom || panel.timeShift) && !panel.hideTimeOverride;

  const vizPanelState: VizPanelState = {
    key: getVizPanelKeyForPanelId(panel.id),
    title: panel.title?.substring(0, 5000),
    description: panel.description,
    pluginId: panel.type ?? 'timeseries',
    options: panel.options ?? {},
    fieldConfig: panel.fieldConfig,
    pluginVersion: panel.pluginVersion,
    seriesLimit: config.panelSeriesLimit,
    displayMode: panel.transparent ? 'transparent' : undefined,
    hoverHeader: !panel.title && !timeOverrideShown,
    hoverHeaderOffset: 0,
    $data: createPanelDataProvider(panel),
    titleItems,
    headerActions: new VizPanelHeaderActions({
      hideGroupByAction: !config.featureToggles.panelGroupBy,
    }),
    subHeader: new VizPanelSubHeader({
      hideNonApplicableDrilldowns: !config.featureToggles.perPanelNonApplicableDrilldowns,
    }),
    $behaviors: [],
    extendPanelContext: setDashboardPanelContext,
    _UNSAFE_customMigrationHandler: getAngularPanelMigrationHandler(panel),
  };

  // Add library panel behavior if applicable
  if (panel.libraryPanel) {
    vizPanelState.$behaviors!.push(
      new LibraryPanelBehavior({
        uid: panel.libraryPanel.uid,
        name: panel.libraryPanel.name
      })
    );
    vizPanelState.pluginId = LibraryPanelBehavior.LOADING_VIZ_PANEL_PLUGIN_ID;
    vizPanelState.$data = undefined;
  }

  // Add panel menu
  if (!config.publicDashboardAccessToken) {
    vizPanelState.menu = new VizPanelMenu({
      $behaviors: [panelMenuBehavior],
    });
  }

  // Add time range overrides
  if (panel.timeFrom || panel.timeShift || panel.timeCompare) {
    vizPanelState.$timeRange = new PanelTimeRange({
      timeFrom: panel.timeFrom,
      timeShift: panel.timeShift,
      hideTimeOverride: panel.hideTimeOverride,
      compareWith: panel.timeCompare,
    });
  }

  // Add snapshot variables
  if (panel.scopedVars && panel.targets?.[0]?.queryType === 'snapshot') {
    vizPanelState.$variables = new SceneVariableSet({
      variables: Object.entries(panel.scopedVars).map(
        ([key, variable]) => new LocalValueVariable({
          name: key,
          value: variable?.value,
          text: variable?.text,
          isMulti: true,
          includeAll: true,
        })
      ),
    });
  }

  const body = new VizPanel(vizPanelState);

  return new DashboardGridItem({
    key: `grid-item-${panel.id}`,
    x: panel.gridPos.x,
    y: panel.gridPos.y,
    width: repeatOptions.repeatDirection === 'h' ? 24 : panel.gridPos.w,
    height: panel.gridPos.h,
    itemHeight: panel.gridPos.h,
    body,
    maxPerRow: panel.maxPerRow,
    ...repeatOptions,
  });
}
```

### 3. URL Synchronization via DashboardSceneUrlSync

The `DashboardSceneUrlSync` class manages URL query parameters to enable deep linking and browser navigation.

#### Implementation Structure

```typescript
export class DashboardSceneUrlSync implements SceneObjectUrlSyncHandler {
  constructor(private _scene: DashboardScene) {}

  getKeys(): string[] {
    return ['inspect', 'viewPanel', 'editPanel', 'editview', 'autofitpanels', 'shareView'];
  }

  getUrlState(): SceneObjectUrlValues {
    const state = this._scene.state;

    return {
      autofitpanels: this.getAutoFitPanels(),
      viewPanel: state.viewPanel,
      editview: state.editview?.getUrlKey(),
      editPanel: state.editPanel?.getUrlKey() || undefined,
      shareView: state.shareView,
      orgId: contextSrv.user.orgId.toString(),
    };
  }

  updateFromUrl(values: SceneObjectUrlValues): void {
    const { viewPanel, isEditing, editPanel, shareView } = this._scene.state;
    const update: Partial<DashboardSceneState> = {};

    // Handle editview parameter
    if (typeof values.editview === 'string' && this._scene.canEditDashboard()) {
      update.editview = createDashboardEditViewFor(values.editview);

      if (!isEditing) {
        if (this._scene.state.editable) {
          setTimeout(() => this._scene.onEnterEditMode());
        } else {
          update.editview = undefined;
        }
      }
    } else if (values.hasOwnProperty('editview')) {
      update.editview = undefined;
    }

    // Handle viewPanel parameter
    if (typeof values.viewPanel === 'string') {
      update.viewPanel = values.viewPanel;
    } else if (viewPanel && values.viewPanel === null) {
      update.viewPanel = undefined;
    }

    // Handle editPanel parameter
    if (typeof values.editPanel === 'string') {
      const panel = findEditPanel(this._scene, values.editPanel);

      if (!panel) {
        console.warn(`Panel ${values.editPanel} not found`);
        return;
      }

      // Cannot view and edit simultaneously
      if (this._scene.state.viewPanel) {
        update.viewPanel = undefined;
      }

      if (!isEditing) {
        this._scene.onEnterEditMode();
      }

      // Wait for library panel to load before editing
      const libPanelBehavior = getLibraryPanelBehavior(panel);
      if (libPanelBehavior && !libPanelBehavior?.state.isLoaded) {
        this._waitForLibPanelToLoadBeforeEnteringPanelEdit(panel, libPanelBehavior);
        return;
      }

      update.editPanel = buildPanelEditScene(panel);
    } else if (editPanel && values.editPanel === null) {
      update.editPanel = undefined;
    }

    // Handle shareView parameter
    if (typeof values.shareView === 'string') {
      update.shareView = values.shareView;
      update.overlay = new ShareDrawer({
        shareView: values.shareView,
      });
    } else if (shareView && values.shareView === null) {
      update.overlay = undefined;
      update.shareView = undefined;
    }

    // Handle autofitpanels for DefaultGridLayoutManager
    const layout = this._scene.state.body;
    if (layout instanceof DefaultGridLayoutManager) {
      const UNSAFE_fitPanels = typeof values.autofitpanels === 'string';

      if (!!layout.state.grid.state.UNSAFE_fitPanels !== UNSAFE_fitPanels) {
        layout.state.grid.setState({ UNSAFE_fitPanels });
      }
    }

    if (Object.keys(update).length > 0) {
      this._scene.setState(update);
    }
  }

  private _waitForLibPanelToLoadBeforeEnteringPanelEdit(
    panel: VizPanel,
    libPanel: LibraryPanelBehavior
  ) {
    const sub = libPanel.subscribeToState((state) => {
      if (state.isLoaded) {
        this._scene.setState({ editPanel: buildPanelEditScene(panel) });
        sub.unsubscribe();
      }
    });
  }
}
```

#### URL Synchronization Flow

The Scenes library automatically handles URL synchronization through the following mechanism:

1. **Registration**: The `DashboardSceneUrlSync` instance is created in the DashboardScene constructor (line 161)
2. **Key Registration**: `getKeys()` returns the list of query parameters to monitor
3. **State to URL**: `getUrlState()` is called when Scene state changes to update the URL
4. **URL to State**: `updateFromUrl()` is called when URL parameters change to update Scene state
5. **Debouncing**: The Scenes library debounces URL updates to prevent excessive history entries

**Deep Linking Support**:

- **Panel View**: `?viewPanel=panel-1` opens panel 1 in full-screen view
- **Panel Edit**: `?editPanel=panel-1` opens panel 1 in edit mode
- **Dashboard Settings**: `?editview=settings` opens the settings panel
- **Share Dialog**: `?shareView=share` opens the share dialog
- **Auto-fit Panels**: `?autofitpanels=true` enables panel auto-sizing (DefaultGridLayoutManager only)

### 4. Layout Manager Coordination

The layout manager system provides a pluggable architecture for different panel organization strategies. Each manager implements the `DashboardLayoutManager` interface defined in `/public/app/features/dashboard-scene/scene/types/DashboardLayoutManager.ts`.

#### Layout Manager Interface

```typescript
export interface DashboardLayoutManager extends SceneObject {
  isDashboardLayoutManager: true;

  // Layout descriptor for UI registration
  descriptor: LayoutRegistryItem;

  // Panel operations
  addPanel(vizPanel: VizPanel): void;
  getVizPanels(): VizPanel[];
  removePanel?: (panel: VizPanel) => void;
  duplicatePanel?: (panel: VizPanel) => void;
  pastePanel?: () => void;

  // Layout operations
  duplicate(): DashboardLayoutManager;
  cloneLayout(ancestorKey: string, isSource: boolean): DashboardLayoutManager;

  // Edit mode handling
  editModeChanged?: (isEditing: boolean) => void;

  // Serialization
  serialize(): DashboardV2Spec['layout'];

  // Outline view support
  getOutlineChildren?: () => SceneObject[];
}
```

#### DefaultGridLayoutManager

The default grid layout provides maximum flexibility with manual positioning:

**State Structure** (lines 59-61):
```typescript
interface DefaultGridLayoutManagerState extends SceneObjectState {
  grid: SceneGridLayout;
}
```

**Key Features**:

1. **24-Column Grid System**: Panels are positioned on a 24-column grid with absolute x/y coordinates
2. **Drag and Drop**: Supports dragging panels to new positions (when `isDraggable: true`)
3. **Resize Handles**: Panels can be resized by dragging edges (when `isResizable: true`)
4. **Row Support**: Can contain `SceneGridRow` objects for grouping panels
5. **Panel Repeaters**: Supports repeating panels based on variable values

**Adding Panels** (lines 145-184):
```typescript
public addPanel(vizPanel: VizPanel) {
  const panelId = dashboardSceneGraph.getNextPanelId(this);

  vizPanel.setState({ key: getVizPanelKeyForPanelId(panelId) });
  vizPanel.clearParent();

  if (config.featureToggles.dashboardNewLayouts) {
    const emptySpace = findSpaceForNewPanel(this.state.grid);
    const newGridItem = new DashboardGridItem({
      ...emptySpace,
      body: vizPanel,
      key: getGridItemKeyForPanelId(panelId),
    });

    dashboardEditActions.addElement({
      addedObject: vizPanel,
      source: this,
      perform: () => {
        this.state.grid.setState({
          children: [...this.state.grid.state.children, newGridItem]
        });
      },
      undo: () => {
        this.state.grid.setState({
          children: this.state.grid.state.children.filter((child) => child !== newGridItem)
        });
      },
    });
  } else {
    const newGridItem = new DashboardGridItem({
      height: NEW_PANEL_HEIGHT,
      width: NEW_PANEL_WIDTH,
      x: 0,
      y: 0,
      body: vizPanel,
      key: getGridItemKeyForPanelId(panelId),
    });

    this.state.grid.setState({
      children: [newGridItem, ...this.state.grid.state.children]
    });
  }
}
```

**Finding Empty Space** (lines 1-92 in findSpaceForNewPanel.ts):
```typescript
export function findSpaceForNewPanel(
  grid: SceneGridLayout
): { x: number; y: number; width: number; height: number } {
  const children = grid.state.children;

  // Start with default dimensions
  const width = 12;
  const height = 8;

  // Find bottom-most Y position
  let maxY = 0;
  for (const child of children) {
    const childY = child.state.y ?? 0;
    const childHeight = child.state.height ?? 0;
    const childBottom = childY + childHeight;
    if (childBottom > maxY) {
      maxY = childBottom;
    }
  }

  // Try to place panel at the bottom
  return {
    x: 0,
    y: maxY,
    width,
    height,
  };
}
```

**Removing Panels** (lines 211-246):
```typescript
public removePanel(panel: VizPanel) {
  const gridItem = panel.parent!;

  if (!(gridItem instanceof DashboardGridItem)) {
    throw new Error('Trying to remove panel that is not inside a DashboardGridItem');
  }

  const layout = this.state.grid;

  // Check if panel is inside a row
  let row: SceneGridRow | undefined;
  try {
    row = sceneGraph.getAncestor(gridItem, SceneGridRow);
  } catch {
    row = undefined;
  }

  if (row) {
    row.setState({
      children: row.state.children.filter((child) => child !== gridItem)
    });
    layout.forceRender();
    return;
  }

  if (!config.featureToggles.dashboardNewLayouts) {
    layout.setState({
      children: layout.state.children.filter((child) => child !== gridItem)
    });
    return;
  }

  dashboardEditActions.removeElement({
    removedObject: gridItem.state.body,
    source: this,
    perform: () => layout.setState({
      children: layout.state.children.filter((child) => child !== gridItem)
    }),
    undo: () => layout.setState({
      children: [...layout.state.children, gridItem]
    }),
  });
}
```

**Merging Grids** (lines 96-122):
```typescript
public mergeGrid(other: DashboardLayoutGrid) {
  // Find current max Y position
  let offset = 0;
  for (const child of this.state.grid.state.children) {
    const newOffset = (child.state.y ?? 0) + (child.state.height ?? 0);
    if (newOffset > offset) {
      offset = newOffset;
    }
  }

  // Get source grid children
  const sourceGrid = other instanceof DefaultGridLayoutManager
    ? other.state.grid
    : DefaultGridLayoutManager.createFromLayout(other).state.grid;
  const movedChildren = [...sourceGrid.state.children];

  // Adjust Y positions
  for (const child of movedChildren) {
    const currentY = child.state.y ?? 0;
    child.setState({ y: currentY + offset });
  }

  // Remove from source and append to destination
  sourceGrid.setState({ children: [] });
  for (const child of movedChildren) {
    child.clearParent();
  }
  this.state.grid.setState({
    children: [...this.state.grid.state.children, ...movedChildren]
  });
}
```

This merging logic is used when ungrouping rows or tabs to flatten the layout hierarchy.

#### AutoGridLayoutManager

The auto-grid layout provides automatic panel flow with uniform sizing:

**State Structure** (lines 34-40):
```typescript
interface AutoGridLayoutManagerState extends SceneObjectState {
  layout: AutoGridLayout;
  maxColumnCount: number;
  rowHeight: AutoGridRowHeight;
  columnWidth: AutoGridColumnWidth;
  fillScreen: boolean;
}
```

**CSS Grid Template** (lines 368-370):
```typescript
export function getTemplateColumnsTemplate(
  maxColumnCount: number,
  columnWidth: AutoGridColumnWidth
) {
  return `repeat(auto-fit, minmax(min(max(100% / ${maxColumnCount} - ${GRID_CELL_VMARGIN}px, ${getNamedColumWidthInPixels(columnWidth)}px), 100%), 1fr))`;
}
```

This template creates a responsive grid that:
- Uses CSS Grid's `auto-fit` to automatically wrap panels
- Respects `maxColumnCount` as the maximum number of columns
- Applies minimum column width based on `columnWidth` setting
- Fills available space with `1fr`

**Row Height Template** (lines 406-410):
```typescript
export function getAutoRowsTemplate(
  rowHeight: AutoGridRowHeight,
  fillScreen: boolean
) {
  const rowHeightPixels = getNamedHeightInPixels(rowHeight);
  const maxRowHeightValue = fillScreen ? 'auto' : `${rowHeightPixels}px`;
  return `minmax(${rowHeightPixels}px, ${maxRowHeightValue})`;
}
```

When `fillScreen: true`, panels can grow beyond their minimum height to fill available viewport space.

**Panel Operations** (lines 105-177):
```typescript
public addPanel(vizPanel: VizPanel) {
  const panelId = dashboardSceneGraph.getNextPanelId(this);

  vizPanel.setState({ key: getVizPanelKeyForPanelId(panelId) });
  vizPanel.clearParent();

  const newGridItem = new AutoGridItem({ body: vizPanel });

  dashboardEditActions.addElement({
    addedObject: vizPanel,
    source: this,
    perform: () => {
      this.state.layout.setState({
        children: [...this.state.layout.state.children, newGridItem]
      });
    },
    undo: () => {
      this.state.layout.setState({
        children: this.state.layout.state.children.filter((child) => child !== newGridItem)
      });
    },
  });
}

public removePanel(panel: VizPanel) {
  const gridItem = panel.parent;
  if (!(gridItem instanceof AutoGridItem)) {
    return;
  }

  const gridItemIndex = this.state.layout.state.children.indexOf(gridItem);

  dashboardEditActions.removeElement({
    removedObject: panel,
    source: this,
    perform: () => {
      this.state.layout.setState({
        children: this.state.layout.state.children.filter((child) => child !== gridItem)
      });
    },
    undo: () => {
      this.state.layout.setState({
        children: [
          ...this.state.layout.state.children.slice(0, gridItemIndex),
          gridItem,
          ...this.state.layout.state.children.slice(gridItemIndex),
        ]
      });
    },
  });
}
```

#### RowsLayoutManager

The rows layout provides collapsible groups with nested layouts:

**State Structure** (lines 34-36):
```typescript
interface RowsLayoutManagerState extends SceneObjectState {
  rows: RowItem[];
}
```

**Row Item Structure**:
Each `RowItem` contains:
- `title`: Row heading text
- `collapse`: Whether the row is collapsed
- `layout`: Nested layout manager (can be any type)
- `hideHeader`: Whether to hide the row header
- `repeatByVariable`: Variable name for row repeating
- `conditionalRendering`: Rules for showing/hiding the row

**Panel Delegation** (lines 61-74):
```typescript
public addPanel(vizPanel: VizPanel) {
  this.state.rows[0]?.getLayout().addPanel(vizPanel);
}

public getVizPanels(): VizPanel[] {
  const panels: VizPanel[] = [];

  for (const row of this.state.rows) {
    const innerPanels = row.getLayout().getVizPanels();
    panels.push(...innerPanels);
  }

  return panels;
}
```

Panels are added to the first row's layout, which delegates to the appropriate layout manager.

**Row Operations** (lines 85-107):
```typescript
public duplicateRow(row: RowItem) {
  const newRow = row.duplicate();
  this.addNewRow(newRow);
}

public addNewRow(row?: RowItem): RowItem {
  const newRow = row ?? new RowItem({});
  const existingNames = new Set(
    this.state.rows.map((row) => row.state.title).filter((title) => title !== undefined)
  );

  const newTitle = generateUniqueTitle(newRow.state.title, existingNames);
  if (newTitle !== newRow.state.title) {
    newRow.setState({ title: newTitle });
  }

  dashboardEditActions.addElement({
    addedObject: newRow,
    source: this,
    perform: () => this.setState({ rows: [...this.state.rows, newRow] }),
    undo: () => this.setState({ rows: this.state.rows.filter((r) => r !== newRow) }),
  });

  return newRow;
}
```

**Ungrouping** (lines 201-236):
```typescript
public ungroup(gridLayoutType: GridLayoutType) {
  const hasNonGridLayout = this.state.rows.some(
    (row) => !row.getLayout().descriptor.isGridLayout
  );

  // Convert nested non-grid layouts recursively
  if (hasNonGridLayout) {
    for (const row of this.state.rows) {
      const layout = row.getLayout();
      if (!layout.descriptor.isGridLayout) {
        if (isDashboardLayoutGroup(layout)) {
          layout.ungroup(gridLayoutType);
        } else {
          throw new Error(`Ungrouping not supported for layout type: ${layout.descriptor.name}`);
        }
      }
    }
  }

  // Convert all layouts to the same grid type
  this.convertAllGridLayouts(gridLayoutType);

  // Merge all rows into the first row's layout
  const firstRow = this.state.rows[0];
  const firstRowLayout = firstRow.getLayout();
  const otherRows = this.state.rows.slice(1);

  for (const row of otherRows) {
    const layout = row.getLayout();
    if (isDashboardLayoutGrid(firstRowLayout) && isDashboardLayoutGrid(layout)) {
      firstRowLayout.mergeGrid(layout);
    } else {
      throw new Error(`Layout type ${firstRowLayout.descriptor.name} does not support merging`);
    }
  }

  // Keep only first row, then remove it to expose the inner layout
  this.setState({ rows: [firstRow] });
  this.removeRow(firstRow, true);
  ungroupLayout(this, firstRow.state.layout, true);
}
```

This ungrouping logic flattens nested row structures by merging all row layouts into a single grid.

#### TabsLayoutManager

The tabs layout provides horizontal navigation with nested layouts:

**State Structure** (lines 33-36):
```typescript
interface TabsLayoutManagerState extends SceneObjectState {
  tabs: TabItem[];
  currentTabSlug?: string;
}
```

**Tab Selection** (lines 99-129):
```typescript
public switchToTab(tab: TabItem) {
  this.setState({ currentTabSlug: tab.getSlug() });
}

public getCurrentTab(): TabItem | undefined {
  const tabs = this.getTabsIncludingRepeats();
  const selectedTab = tabs.find((tab) => tab.getSlug() === this.state.currentTabSlug);
  if (selectedTab) {
    return selectedTab;
  }

  // Check if variables are still loading
  for (const tab of tabs) {
    if (tab.state.repeatByVariable) {
      const variable = sceneGraph.lookupVariable(tab.state.repeatByVariable, this);
      if ((variable && variable.state.loading) || !tab.state.repeatedTabs) {
        return; // Still loading
      }
    }
  }

  // Return first tab if no selection and variables finished loading
  return tabs[0];
}

public getTabsIncludingRepeats(): TabItem[] {
  return this.state.tabs.reduce<TabItem[]>((acc, tab) => {
    acc.push(tab, ...(tab.state.repeatedTabs ?? []));
    return acc;
  }, []);
}
```

**URL Synchronization** (lines 62-97):
```typescript
protected _urlSync = new SceneObjectUrlSyncConfig(this, {
  keys: () => [this.getUrlKey()]
});

public getUrlState() {
  const key = this.getUrlKey();
  return { [key]: this.state.currentTabSlug };
}

public updateFromUrl(values: SceneObjectUrlValues) {
  const key = this.getUrlKey();
  const urlValue = values[key];

  if (!urlValue) {
    return;
  }

  if (typeof values[key] === 'string') {
    this.setState({ currentTabSlug: values[key] });
  }
}

public getUrlKey(): string {
  let parent = this.parent;
  let key = 'dtab';

  while (parent) {
    if (parent instanceof TabItem) {
      key = `${parent.getSlug()}-${key}`;
    }

    if (parent instanceof RowItem) {
      key = `${parent.getSlug()}-${key}`;
    }

    parent = parent.parent;
  }

  return key;
}
```

The URL key is constructed hierarchically to support nested tabs within rows or tabs within tabs. For example, a tab inside another tab would use a key like `parent-tab-dtab`.

**Tab Operations** (lines 171-197):
```typescript
public addNewTab(tab?: TabItem) {
  const newTab = tab ?? new TabItem({});
  const existingNames = new Set(
    this.getTabsIncludingRepeats()
      .map((tab) => tab.state.title)
      .filter((title) => title !== undefined)
  );
  const newTitle = generateUniqueTitle(newTab.state.title, existingNames);
  if (newTitle !== newTab.state.title) {
    newTab.setState({ title: newTitle });
  }

  dashboardEditActions.addElement({
    addedObject: newTab,
    source: this,
    perform: () => this.setState({
      tabs: [...this.state.tabs, newTab],
      currentTabSlug: newTab.getSlug()
    }),
    undo: () => {
      this.setState({
        tabs: this.state.tabs.filter((t) => t !== newTab),
        currentTabSlug: this.state.currentTabSlug === newTab.getSlug()
          ? undefined
          : this.state.currentTabSlug,
      });
    },
  });

  return newTab;
}
```

### 5. Change Tracking System

The `DashboardSceneChangeTracker` monitors modifications to determine when the dashboard needs saving.

#### Tracking Mechanism

**Initialization** (lines 39-46):
```typescript
export class DashboardSceneChangeTracker {
  private _changeTrackerSub: Unsubscribable | undefined;
  private _changesWorker?: Worker;
  private _dashboard: DashboardScene;

  constructor(dashboard: DashboardScene) {
    this._dashboard = dashboard;
  }
}
```

**Start Tracking** (lines 203-226):
```typescript
public startTrackingChanges() {
  if (!this._changesWorker) {
    this.init();
  }

  this._changesWorker!.onmessage = (e: MessageEvent<DashboardChangeInfo>) => {
    if (!this._dashboard.state.isEditing) {
      return;
    }

    this.updateIsDirty(!!e.data.hasChanges);
  };

  const performSaveModelDiff = getChangeTrackerDebouncer(
    this.detectSaveModelChanges.bind(this)
  );

  this._changeTrackerSub = this._dashboard.subscribeToEvent(
    SceneObjectStateChangedEvent,
    (event: SceneObjectStateChangedEvent) => {
      if (DashboardSceneChangeTracker.isUpdatingPersistedState(event)) {
        performSaveModelDiff();
      }
    }
  );
}
```

**Filtering Changes** (lines 48-168):
```typescript
static isUpdatingPersistedState({ payload }: SceneObjectStateChangedEvent) {
  const partialUpdateKeys = Object.keys(payload.partialUpdate);

  if (partialUpdateKeys.length === 0) {
    return false;
  }

  // Grid items always trigger changes
  if (payload.changedObject instanceof DashboardGridItem ||
      payload.changedObject instanceof PanelTimeRange) {
    return true;
  }

  // Panels (except _renderCounter updates)
  if (payload.changedObject instanceof VizPanel) {
    if (partialUpdateKeys.length > 1 || partialUpdateKeys[0] !== '_renderCounter') {
      return true;
    }
  }

  // Query runner (except data updates)
  if (payload.changedObject instanceof SceneQueryRunner) {
    if (!Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'data')) {
      return true;
    }
  }

  // Data transformer (except data updates)
  if (payload.changedObject instanceof SceneDataTransformer) {
    if (!Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'data')) {
      return true;
    }
  }

  // Panel links
  if (payload.changedObject instanceof VizPanelLinks) {
    return true;
  }

  // Refresh picker (intervals or refresh)
  if (payload.changedObject instanceof SceneRefreshPicker) {
    if (Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'intervals') ||
        Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'refresh')) {
      return true;
    }
  }

  // Library panel behavior (name changes)
  if (payload.changedObject instanceof LibraryPanelBehavior) {
    if (Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'name')) {
      return true;
    }
  }

  // Cursor sync behavior
  if (payload.changedObject instanceof behaviors.CursorSync) {
    return true;
  }

  // Data layers
  if (payload.changedObject instanceof SceneDataLayerSet) {
    return true;
  }

  // Grid layout
  if (payload.changedObject instanceof SceneGridLayout) {
    return true;
  }

  // Dashboard persisted properties
  if (payload.changedObject instanceof DashboardScene) {
    if (Object.keys(payload.partialUpdate).some((key) => PERSISTED_PROPS.includes(key))) {
      return true;
    }
  }

  // Time range
  if (payload.changedObject instanceof SceneTimeRange) {
    return true;
  }

  // Dashboard controls
  if (payload.changedObject instanceof DashboardControls) {
    if (Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'hideTimeControls')) {
      return true;
    }
  }

  // Variables
  if (payload.changedObject instanceof SceneVariableSet) {
    return true;
  }

  // Annotation layers (except data updates)
  if (payload.changedObject instanceof DashboardAnnotationsDataLayer) {
    if (!Object.prototype.hasOwnProperty.call(payload.partialUpdate, 'data')) {
      return true;
    }
  }

  // Live now timer
  if (payload.changedObject instanceof behaviors.LiveNowTimer) {
    return true;
  }

  // Scene variables
  if (isSceneVariableInstance(payload.changedObject)) {
    return true;
  }

  // Layout managers
  if (payload.changedObject instanceof RowsLayoutManager) {
    return true;
  }
  if (payload.changedObject instanceof RowItem) {
    return true;
  }
  if (payload.changedObject instanceof TabsLayoutManager) {
    return true;
  }
  if (payload.changedObject instanceof TabItem) {
    return true;
  }
  if (payload.changedObject instanceof AutoGridLayoutManager) {
    return true;
  }
  if (payload.changedObject instanceof AutoGridItem) {
    return true;
  }

  // Conditional rendering
  if (payload.changedObject instanceof ConditionalRenderingVariable) {
    return true;
  }
  if (payload.changedObject instanceof ConditionalRenderingTimeRangeSize) {
    return true;
  }
  if (payload.changedObject instanceof ConditionalRenderingGroup) {
    return true;
  }
  if (payload.changedObject instanceof ConditionalRenderingData) {
    return true;
  }

  return false;
}
```

**Change Detection** (lines 170-181):
```typescript
private detectSaveModelChanges() {
  const changedDashboard = this._dashboard.getSaveModel();
  const initialDashboard = this._dashboard.getInitialSaveModel();

  // Stringify to ensure clonability (no functions)
  const changed = typeof changedDashboard === 'object'
    ? JSON.parse(JSON.stringify(changedDashboard))
    : changedDashboard;
  const initial = typeof initialDashboard === 'object'
    ? JSON.parse(JSON.stringify(initialDashboard))
    : initialDashboard;

  this._changesWorker?.postMessage({ initial, changed });
}
```

**Worker Processing**:

The Web Worker (`DetectChangesWorker.ts`) performs deep comparison:

```typescript
self.onmessage = (e: MessageEvent<{ initial: any; changed: any }>) => {
  const { initial, changed } = e.data;

  const diffs = jsonDiff(initial, changed);
  const diffCount = Object.values(diffs).reduce((acc, cur) => acc + cur.length, 0);

  self.postMessage({
    hasChanges: diffCount > 0,
    diffs,
    diffCount,
  });
};
```

The `jsonDiff` function computes differences between the two objects by recursively comparing properties and identifying added/removed/changed values.

**Update Dirty Flag** (lines 187-197):
```typescript
private updateIsDirty(hasChanges: boolean) {
  if (hasChanges || this.hasMetadataChanges()) {
    if (!this._dashboard.state.isDirty) {
      this._dashboard.setState({ isDirty: true });
    }
  } else {
    if (this._dashboard.state.isDirty) {
      this._dashboard.setState({ isDirty: false });
    }
  }
}

private hasMetadataChanges() {
  return this._dashboard.state.meta.folderUid !==
    this._dashboard.getInitialState()?.meta.folderUid;
}
```

### Architecture Diagrams

#### Overall System Architecture

```mermaid
graph TB
    subgraph "DashboardScene (Root)"
        DS[DashboardScene]
        TR[SceneTimeRange]
        VAR[SceneVariableSet]
        DATA[DashboardDataLayerSet]
        CTRL[DashboardControls]
        BEH[Behaviors Array]
        BODY[Layout Manager]
    end

    subgraph "URL Sync"
        URL[DashboardSceneUrlSync]
        LOCATION[LocationService]
    end

    subgraph "Change Tracking"
        CT[DashboardSceneChangeTracker]
        WORKER[DetectChangesWorker]
    end

    subgraph "Serialization"
        SER[Serializer Strategy]
        V1SER[V1DashboardSerializer]
        V2SER[V2DashboardSerializer]
    end

    subgraph "Layout Managers"
        DEFAULT[DefaultGridLayoutManager]
        AUTO[AutoGridLayoutManager]
        ROWS[RowsLayoutManager]
        TABS[TabsLayoutManager]
    end

    DS --> TR
    DS --> VAR
    DS --> DATA
    DS --> CTRL
    DS --> BEH
    DS --> BODY
    DS --> URL
    DS --> CT
    DS --> SER

    URL --> LOCATION
    CT --> WORKER

    SER --> V1SER
    SER --> V2SER

    BODY -.-> DEFAULT
    BODY -.-> AUTO
    BODY -.-> ROWS
    BODY -.-> TABS

    ROWS --> DEFAULT
    ROWS --> AUTO
    ROWS --> ROWS
    ROWS --> TABS

    TABS --> DEFAULT
    TABS --> AUTO
    TABS --> ROWS
    TABS --> TABS
```

#### Serialization Flow (Scene to JSON)

```mermaid
sequenceDiagram
    participant User
    participant DS as DashboardScene
    participant SER as Serializer
    participant TRANS as transformSceneToSaveModel
    participant LM as Layout Manager
    participant JSON as Dashboard JSON

    User->>DS: Save Dashboard
    DS->>SER: getSaveModel()
    SER->>TRANS: transformSceneToSaveModel(scene)
    TRANS->>DS: Extract state properties
    TRANS->>LM: getVizPanels()
    LM-->>TRANS: VizPanel[]
    TRANS->>TRANS: Convert panels to Panel[]
    TRANS->>TRANS: Extract variables
    TRANS->>TRANS: Extract annotations
    TRANS->>TRANS: Build Dashboard object
    TRANS-->>SER: Dashboard
    SER->>SER: sortedDeepCloneWithoutNulls()
    SER-->>DS: Dashboard JSON
    DS->>JSON: POST /api/dashboards/db
    JSON-->>DS: SaveDashboardResponseDTO
    DS->>SER: onSaveComplete(saveModel, result)
    SER->>SER: Update initialSaveModel
```

#### Serialization Flow (JSON to Scene)

```mermaid
sequenceDiagram
    participant API as Dashboard API
    participant TRANS as transformSaveModelToScene
    participant MODEL as DashboardModel
    participant DS as DashboardScene
    participant LM as Layout Manager
    participant SER as Serializer

    API->>TRANS: DashboardDTO
    TRANS->>MODEL: new DashboardModel(dto)
    MODEL->>MODEL: Apply migrations
    MODEL-->>TRANS: Migrated model
    TRANS->>TRANS: createDashboardSceneFromDashboardModel()
    TRANS->>TRANS: Create variables
    TRANS->>TRANS: Create annotation layers
    TRANS->>TRANS: Create behaviors
    TRANS->>TRANS: createSceneObjectsForPanels()
    TRANS->>TRANS: buildGridItemForPanel() for each
    TRANS->>LM: new DefaultGridLayoutManager()
    LM-->>TRANS: Layout instance
    TRANS->>DS: new DashboardScene(state, version)
    DS->>SER: Select serializer (v1/v2)
    SER-->>DS: Serializer instance
    DS->>SER: setInitialSaveModel(dto)
    SER->>SER: initializeElementMapping()
    SER->>SER: initializeDSReferencesMapping()
    DS-->>TRANS: DashboardScene
    TRANS-->>API: DashboardScene
```

#### Change Tracking Flow

```mermaid
sequenceDiagram
    participant USER as User Action
    participant SCENE as Scene Object
    participant DS as DashboardScene
    participant CT as ChangeTracker
    participant FILTER as isUpdatingPersistedState
    participant WORKER as DetectChangesWorker

    USER->>SCENE: Modify state
    SCENE->>DS: Emit SceneObjectStateChangedEvent
    DS->>CT: Event notification
    CT->>FILTER: Check if persisted state

    alt Is persisted state
        FILTER-->>CT: true
        CT->>CT: Debounce (250ms)
        CT->>CT: detectSaveModelChanges()
        CT->>DS: getSaveModel()
        DS-->>CT: Current dashboard JSON
        CT->>DS: getInitialSaveModel()
        DS-->>CT: Initial dashboard JSON
        CT->>CT: JSON.stringify both models
        CT->>WORKER: postMessage({initial, changed})
        WORKER->>WORKER: jsonDiff(initial, changed)
        WORKER-->>CT: {hasChanges, diffs, diffCount}

        alt Has changes
            CT->>DS: setState({isDirty: true})
        else No changes
            CT->>DS: setState({isDirty: false})
        end
    else Not persisted state
        FILTER-->>CT: false
        CT->>CT: Ignore event
    end
```

#### Layout Manager Hierarchy

```mermaid
graph TD
    DP[DashboardScene.body]
    DP --> DLM[DashboardLayoutManager Interface]

    DLM --> DGLM[DefaultGridLayoutManager]
    DLM --> AGLM[AutoGridLayoutManager]
    DLM --> RLM[RowsLayoutManager]
    DLM --> TLM[TabsLayoutManager]

    DGLM --> SGL[SceneGridLayout]
    SGL --> DGI[DashboardGridItem]
    SGL --> SGR[SceneGridRow]
    SGR --> DGI2[DashboardGridItem]

    AGLM --> AGL[AutoGridLayout]
    AGL --> AGI[AutoGridItem]

    RLM --> RI1[RowItem]
    RLM --> RI2[RowItem]
    RLM --> RI3[RowItem]
    RI1 --> NESTED1[Nested Layout]
    RI2 --> NESTED2[Nested Layout]
    RI3 --> NESTED3[Nested Layout]

    TLM --> TI1[TabItem]
    TLM --> TI2[TabItem]
    TLM --> TI3[TabItem]
    TI1 --> NESTED4[Nested Layout]
    TI2 --> NESTED5[Nested Layout]
    TI3 --> NESTED6[Nested Layout]

    DGI --> VP1[VizPanel]
    DGI2 --> VP2[VizPanel]
    AGI --> VP3[VizPanel]

    style DashboardLayoutManager Interface fill:#f9f,stroke:#333,stroke-width:2px
    style VizPanel fill:#9ff,stroke:#333,stroke-width:2px
```

---

## Code References

### DashboardScene Core
- `/public/app/features/dashboard-scene/scene/DashboardScene.tsx`
  - Lines 100-153: `DashboardSceneState` interface definition
  - Lines 155-941: `DashboardScene` class implementation
  - Lines 195-214: Constructor and serializer selection
  - Lines 216-255: `_activationHandler()` lifecycle method
  - Lines 270-283: `onEnterEditMode()` method
  - Lines 284-311: `saveCompleted()` method
  - Lines 313-404: `exitEditMode()` and confirmation logic
  - Lines 854-856: `getSaveModel()` method

### URL Synchronization
- `/public/app/features/dashboard-scene/scene/DashboardSceneUrlSync.ts`
  - Lines 13-134: Complete `DashboardSceneUrlSync` class
  - Lines 16-18: `getKeys()` method
  - Lines 20-31: `getUrlState()` method
  - Lines 41-121: `updateFromUrl()` method with parameter handling
  - Lines 126-133: Library panel loading wait logic

### Serialization System
- `/public/app/features/dashboard-scene/serialization/DashboardSceneSerializer.ts`
  - Lines 32-62: `DashboardSceneSerializerLike` interface
  - Lines 111-273: `V1DashboardSerializer` implementation
  - Lines 123-135: Element mapping initialization (V1)
  - Lines 169-171: `getSaveModel()` delegation
  - Lines 215-229: `onSaveComplete()` update logic
  - Lines 275-604: `V2DashboardSerializer` implementation
  - Lines 297-311: Element mapping initialization (V2)
  - Lines 313-365: Datasource references mapping
  - Lines 390-391: `getSaveModel()` for V2
  - Lines 606-636: `getDashboardSceneSerializer()` factory function

### Scene to JSON Transformation
- `/public/app/features/dashboard-scene/serialization/transformSceneToSaveModel.ts`
  - Lines 60-179: `transformSceneToSaveModel()` main function
  - Lines 70-107: Layout manager type detection and processing
  - Lines 140-178: Dashboard object construction
  - Lines 181-207: `gridItemToPanel()` conversion
  - Lines 209-295: `vizPanelToPanel()` detailed conversion
  - Lines 297-361: `vizPanelDataToPanel()` data extraction
  - Lines 363-414: `panelRepeaterToPanels()` for snapshots
  - Lines 416-487: `gridRowToSaveModel()` row conversion
  - Lines 500-712: `rowItemToSaveModel()` V2 row handling with coordinate transformation
  - Lines 758-831: `tabItemToSaveModel()` tab conversion
  - Lines 871-927: `autoGridLayoutToPanels()` auto-grid calculation

### JSON to Scene Transformation
- `/public/app/features/dashboard-scene/serialization/transformSaveModelToScene.ts`
  - Lines 79-93: `transformSaveModelToScene()` entry point
  - Lines 259-414: `createDashboardSceneFromDashboardModel()` Scene construction
  - Lines 264-275: Variable creation
  - Lines 277-289: Annotation layer creation
  - Lines 291-303: Alert states layer creation
  - Lines 306-352: Profiler and behaviors setup
  - Lines 355-366: Body layout creation with row detection
  - Lines 368-408: DashboardScene instantiation
  - Lines 416-514: `buildGridItemForPanel()` grid item creation
  - Lines 95-144: `createRowsFromPanels()` V2 rows layout creation
  - Lines 146-206: `createSceneObjectsForPanels()` V1 layout creation

### V2 Schema Transformation
- `/public/app/features/dashboard-scene/serialization/transformSceneToSaveModelSchemaV2.ts`
  - Lines 77-156: `transformSceneToSaveModelSchemaV2()` main function
  - Lines 88-142: Dashboard V2 spec construction
  - Lines 158-174: Cursor sync and live now extraction
  - Lines 176-182: Elements extraction
  - Lines 184-240: `vizPanelToSchemaV2()` panel conversion
  - Lines 242-287: `handleFieldConfigDefaultsConversion()` field config handling
  - Lines 289-295: `getPanelLinks()` link extraction
  - Lines 297-300: `getVizPanelQueries()` query extraction (truncated view)

### Change Tracking
- `/public/app/features/dashboard-scene/saving/DashboardSceneChangeTracker.ts`
  - Lines 39-46: Class structure and constructor
  - Lines 48-168: `isUpdatingPersistedState()` static filter method
  - Lines 170-181: `detectSaveModelChanges()` serialization and worker posting
  - Lines 183-197: `updateIsDirty()` flag management
  - Lines 199-201: `init()` worker creation
  - Lines 203-226: `startTrackingChanges()` subscription setup
  - Lines 228-230: `stopTrackingChanges()` unsubscribe
  - Lines 232-236: `terminate()` cleanup
  - Lines 242-248: `getChangeTrackerDebouncer()` debouncing logic

### Change Detection Utilities
- `/public/app/features/dashboard-scene/saving/getDashboardChanges.ts`
  - Lines 43-83: `getRawDashboardV2Changes()` V2 change detection
  - Lines 85-95: `convertToV2SpecIfNeeded()` schema conversion
  - Lines 97-132: `getRawDashboardChanges()` V1 change detection
  - Lines 138-143: `getHasTimeChanged()` time range comparison
  - Lines 145-168: `adHocVariableFiltersEqual()` filter comparison
  - Lines 170-237: `applyVariableChangesV2()` V2 variable handling
  - Lines 239-285: `applyVariableChanges()` V1 variable handling
  - Lines 287-298: `getPanelChanges()` panel-level changes

### Change Info Types
- `/public/app/features/dashboard-scene/saving/shared.tsx`
  - Lines 12-24: `DashboardChangeInfo` interface definition
  - Lines 26-36: Error type checking functions
  - Lines 38-76: `NameAlreadyExistsError` component
  - Lines 78-101: `SaveButton` component

### Layout Managers
- `/public/app/features/dashboard-scene/scene/layout-default/DefaultGridLayoutManager.tsx`
  - Lines 59-61: State interface
  - Lines 63-703: `DefaultGridLayoutManager` class
  - Lines 71-82: Layout descriptor registration
  - Lines 84-86: `serialize()` method
  - Lines 96-122: `mergeGrid()` grid merging
  - Lines 124-143: `_activationHandler()` drag event handling
  - Lines 145-184: `addPanel()` panel addition with undo/redo
  - Lines 186-209: `pastePanel()` clipboard paste
  - Lines 211-246: `removePanel()` panel removal with undo/redo
  - Lines 248-324: `duplicatePanel()` panel duplication
  - Lines 326-360: `duplicate()` layout duplication
  - Lines 362-382: `getVizPanels()` panel extraction
  - Lines 384-411: `addNewRow()` row creation
  - Lines 413-427: `editModeChanged()` edit mode handling
  - Lines 565-610: `fromVizPanels()` static factory method
  - Lines 612-631: `fromGridItems()` static factory method
  - Lines 634-703: `DefaultGridLayoutManagerRenderer` component

- `/public/app/features/dashboard-scene/scene/layout-auto-grid/AutoGridLayoutManager.tsx`
  - Lines 34-40: State interface with grid configuration
  - Lines 49-411: `AutoGridLayoutManager` class
  - Lines 54-65: Layout descriptor
  - Lines 67-69: `serialize()` method
  - Lines 73-93: Constructor with defaults
  - Lines 105-125: `addPanel()` with undo/redo
  - Lines 127-149: `pastePanel()` clipboard paste
  - Lines 151-177: `removePanel()` with undo/redo
  - Lines 179-206: `duplicate()` layout duplication
  - Lines 208-221: `mergeGrid()` grid merging
  - Lines 223-251: `duplicatePanel()` panel duplication
  - Lines 253-263: `getVizPanels()` panel extraction
  - Lines 265-268: `editModeChanged()` edit mode handling
  - Lines 274-276: `getOptions()` layout options
  - Lines 278-283: `onMaxColumnCountChanged()` column count handler
  - Lines 285-294: `onColumnWidthChanged()` column width handler
  - Lines 296-302: `onFillScreenChanged()` fill screen handler
  - Lines 304-312: `onRowHeightChanged()` row height handler
  - Lines 314-334: `createFromLayout()` static factory
  - Lines 368-370: `getTemplateColumnsTemplate()` CSS Grid template
  - Lines 372-387: `getNamedColumWidthInPixels()` width calculation
  - Lines 389-404: `getNamedHeightInPixels()` height calculation
  - Lines 406-410: `getAutoRowsTemplate()` CSS Grid rows template

- `/public/app/features/dashboard-scene/scene/layout-rows/RowsLayoutManager.tsx`
  - Lines 34-36: State interface
  - Lines 38-419: `RowsLayoutManager` class
  - Lines 42-53: Layout descriptor
  - Lines 55-57: `serialize()` method
  - Lines 61-63: `addPanel()` delegation
  - Lines 65-74: `getVizPanels()` panel extraction
  - Lines 76-83: `duplicate()` layout duplication
  - Lines 85-88: `duplicateRow()` row duplication
  - Lines 90-107: `addNewRow()` row creation with undo/redo
  - Lines 109-111: `editModeChanged()` edit mode propagation
  - Lines 113-117: `pasteRow()` clipboard paste
  - Lines 139-154: `convertAllGridLayouts()` grid type conversion
  - Lines 156-179: `ungroupRows()` ungrouping with confirmation
  - Lines 201-236: `ungroup()` layout flattening
  - Lines 238-258: `removeRow()` row removal with undo/redo
  - Lines 260-266: `moveRow()` row reordering
  - Lines 280-374: `createFromLayout()` static factory with V1 grid row conversion
  - Lines 377-391: `duplicateTitles()` duplicate detection
  - Lines 393-417: `collapseAllRows()` and `expandAllRows()` utilities

- `/public/app/features/dashboard-scene/scene/layout-tabs/TabsLayoutManager.tsx`
  - Lines 33-36: State interface with tab selection
  - Lines 38-484: `TabsLayoutManager` class
  - Lines 42-54: Layout descriptor
  - Lines 56-58: `serialize()` method
  - Lines 62: URL sync configuration
  - Lines 64-69: Constructor
  - Lines 81-97: `getUrlState()` and `updateFromUrl()` URL synchronization
  - Lines 99-101: `switchToTab()` tab selection
  - Lines 103-122: `getCurrentTab()` with variable loading detection
  - Lines 124-130: `getTabsIncludingRepeats()` repeat expansion
  - Lines 132-138: `addPanel()` delegation to current tab
  - Lines 140-149: `getVizPanels()` panel extraction
  - Lines 171-197: `addNewTab()` tab creation with undo/redo
  - Lines 199-201: `editModeChanged()` edit mode propagation
  - Lines 203-207: `pasteTab()` clipboard paste
  - Lines 213-228: `convertAllGridLayouts()` grid type conversion
  - Lines 230-253: `ungroupTabs()` ungrouping with confirmation
  - Lines 276-309: `ungroup()` layout flattening
  - Lines 311-343: `removeTab()` tab removal with undo/redo
  - Lines 345-389: `moveTab()` tab reordering with repeat handling
  - Lines 391-402: `forceSelectTab()` programmatic selection
  - Lines 404-446: `createFromLayout()` static factory with rows conversion
  - Lines 448-466: `getUrlKey()` hierarchical URL key generation
  - Lines 468-482: `duplicateTitles()` duplicate detection

This comprehensive documentation provides a complete picture of Grafana's Scene-based dashboard architecture, bless your heart! The system is beautifully designed with clear separation of concerns and extensibility points for future enhancements.
