# Grafana Scene-Based Dashboard Architecture

## Executive Summary

Grafana's Scene-based dashboard system represents a fundamental architectural shift from the legacy `DashboardModel` to a reactive, composable scene graph built on the `@grafana/scenes` library. This modern architecture provides declarative state management, bidirectional serialization between Scene objects and JSON models (supporting both V1 and V2 schemas), URL synchronization for deep linking, and sophisticated change tracking for determining what needs to be saved.

### Core Architecture Principles

The Scene architecture is built around `SceneObjectBase`, which provides:
- **Reactive State Management**: All state changes propagate through a subscription-based system using `SceneObjectStateChangedEvent`
- **Hierarchical Composition**: Scene objects form a tree where children can access parent state via `sceneGraph` utilities
- **Lifecycle Management**: Objects have activation/deactivation handlers for resource management
- **URL Synchronization**: Built-in support for syncing state with URL parameters

### Key Components

1. **DashboardScene** (`/public/app/features/dashboard-scene/scene/DashboardScene.tsx`): The root scene object that orchestrates the entire dashboard, managing state like title, description, tags, time range, variables, and the body layout.

2. **Serialization System** (`/public/app/features/dashboard-scene/serialization/`): Bidirectional transformation between Scene objects and JSON save models, supporting both V1 (legacy) and V2 (new Kubernetes-native) schemas through the `DashboardSceneSerializerLike` interface.

3. **Layout Managers**: Pluggable layout system with four implementations:
   - `DefaultGridLayoutManager`: Traditional grid-based layout (V1 compatible)
   - `AutoGridLayoutManager`: Auto-sizing responsive grid
   - `RowsLayoutManager`: Collapsible row-based organization
   - `TabsLayoutManager`: Tab-based panel organization

4. **Change Tracking** (`/public/app/features/dashboard-scene/saving/`): Web Worker-based diff detection that compares serialized save models to determine if changes need saving.

5. **URL Synchronization** (`DashboardSceneUrlSync.ts`): Handles deep linking for panel inspection, editing, view modes, and share views.

### V1 vs V2 Schema Differences

The V1 schema is the legacy flat panel array format, while V2 introduces:
- **Elements Map**: Panels stored as named elements in a dictionary
- **Structured Layouts**: Explicit layout kinds (GridLayout, RowsLayout, TabsLayout, AutoGridLayout)
- **Query Groups**: Queries wrapped in structured `PanelQueryKind` objects
- **Kubernetes-native Metadata**: Support for K8s resource annotations and management

### Scene vs Legacy Architecture

| Aspect | Legacy DashboardModel | Scene Architecture |
|--------|----------------------|-------------------|
| State Management | Mutable class properties | Immutable state with `setState()` |
| Reactivity | Angular digest cycle | RxJS subscriptions |
| Composition | Flat panel array | Hierarchical scene tree |
| Serialization | Implicit via getters | Explicit serializer classes |
| URL Sync | Manual location service | Built-in `SceneObjectUrlSync` |

The Scene architecture enables features like undo/redo, better performance through selective re-rendering, and cleaner separation of concerns between visualization, data, and layout management.

---

## Detailed Answer

### 1. DashboardScene State Management

The `DashboardScene` class extends `SceneObjectBase<DashboardSceneState>` and serves as the root container for all dashboard functionality.

#### State Interface (Lines 100-153)

```typescript
// /public/app/features/dashboard-scene/scene/DashboardScene.tsx:100-153
export interface DashboardSceneState extends SceneObjectState {
  title: string;
  description?: string;
  tags?: string[];
  links: DashboardLink[];
  editable?: boolean;
  preload?: boolean;
  uid?: string;
  id?: number | null;
  body: DashboardLayoutManager;      // The layout manager
  controls?: DashboardControls;       // Time picker, refresh, etc.
  isEditing?: boolean;
  isDirty?: boolean;
  meta: Omit<DashboardMeta, 'isNew'>;
  version?: number;
  inspectPanelKey?: string;
  viewPanel?: string;
  editview?: DashboardEditView;
  editPanel?: PanelEditor;
  overlay?: SceneObject;              // Modals/drawers
  shareView?: string;
  panelSearch?: string;
  panelsPerRow?: number;
  editPane: DashboardEditPane;
  layoutOrchestrator?: DashboardLayoutOrchestrator;
}
```

#### Persisted Properties (Line 96)

```typescript
// /public/app/features/dashboard-scene/scene/DashboardScene.tsx:96
export const PERSISTED_PROPS = ['title', 'description', 'tags', 'editable', 'graphTooltip', 'links', 'meta', 'preload'];
```

#### Activation Handler (Lines 216-255)

The activation handler manages dashboard lifecycle:

```typescript
// /public/app/features/dashboard-scene/scene/DashboardScene.tsx:216-255
private _activationHandler() {
  let prevSceneContext = window.__grafanaSceneContext;
  window.__grafanaSceneContext = this;

  this._initializePanelSearch();

  if (this.state.isEditing) {
    this._initialUrlState = locationService.getLocation();
    this._changeTracker.startTrackingChanges();
  }

  // ... setup keyboard shortcuts, dashboard watcher, etc.

  return () => {
    // Deactivation cleanup
    window.__grafanaSceneContext = prevSceneContext;
    clearKeyBindings();
    this._changeTracker.terminate();
    oldDashboardWrapper.destroy();
    dashboardWatcher.leave();
  };
}
```

### 2. Bidirectional Serialization System

The serialization system provides two-way transformation between Scene objects and JSON save models.

#### Serializer Interface (Lines 32-62)

```typescript
// /public/app/features/dashboard-scene/serialization/DashboardSceneSerializer.ts:32-62
export interface DashboardSceneSerializerLike<T, M, I = T, E = T | { error: unknown }> {
  initialSaveModel?: I;
  metadata?: M;
  apiVersion?: string;

  initializeElementMapping(saveModel: T | undefined): void;
  initializeDSReferencesMapping(saveModel: T | undefined): void;
  getSaveModel: (s: DashboardScene) => T;
  getSaveAsModel: (s: DashboardScene, options: SaveDashboardAsOptions) => T;
  getDashboardChangesFromScene: (scene: DashboardScene, options: {...}) => DashboardChangeInfo;
  onSaveComplete(saveModel: T, result: SaveDashboardResponseDTO): void;
  // ... additional methods
}
```

#### V1 Serializer (Lines 111-273)

The `V1DashboardSerializer` handles legacy dashboard format:

```typescript
// /public/app/features/dashboard-scene/serialization/DashboardSceneSerializer.ts:169-171
getSaveModel(s: DashboardScene) {
  return transformSceneToSaveModel(s);
}
```

#### V2 Serializer (Lines 275-604)

The `V2DashboardSerializer` handles the new Kubernetes-native format:

```typescript
// /public/app/features/dashboard-scene/serialization/DashboardSceneSerializer.ts:390-392
getSaveModel(s: DashboardScene) {
  return transformSceneToSaveModelSchemaV2(s);
}
```

#### Scene to V1 Transformation (Lines 60-179)

```typescript
// /public/app/features/dashboard-scene/serialization/transformSceneToSaveModel.ts:60-179
export function transformSceneToSaveModel(scene: DashboardScene, isSnapshot = false): Dashboard {
  const state = scene.state;
  const timeRange = state.$timeRange!.state;
  const body = state.body;

  let panels: Panel[] = [];

  if (body instanceof DefaultGridLayoutManager) {
    for (const child of body.state.grid.state.children) {
      if (child instanceof DashboardGridItem) {
        panels.push(gridItemToPanel(child, isSnapshot));
      }
      if (child instanceof SceneGridRow) {
        gridRowToSaveModel(child, panels, isSnapshot);
      }
    }
  } else if (body instanceof RowsLayoutManager) {
    // Handle rows layout conversion
  } else if (body instanceof TabsLayoutManager) {
    // Handle tabs layout conversion
  }
  // ... build dashboard object
}
```

#### Scene to V2 Transformation (Lines 77-156)

```typescript
// /public/app/features/dashboard-scene/serialization/transformSceneToSaveModelSchemaV2.ts:77-156
export function transformSceneToSaveModelSchemaV2(scene: DashboardScene, isSnapshot = false): DashboardV2Spec {
  const sceneDash = scene.state;

  const dashboardSchemaV2: DeepPartial<DashboardV2Spec> = {
    title: sceneDash.title,
    description: sceneDash.description,
    cursorSync: getCursorSync(sceneDash),
    liveNow: getLiveNow(sceneDash),
    timeSettings: { /* time configuration */ },
    variables: getVariables(sceneDash, dsReferencesMapping),
    elements: getElements(scene, dsReferencesMapping, isSnapshot),
    annotations: getAnnotations(sceneDash, dsReferencesMapping),
    layout: sceneDash.body.serialize(),  // Layout managers serialize themselves
  };
  // ... validation and return
}
```

#### Save Model to Scene Transformation (Lines 79-93)

```typescript
// /public/app/features/dashboard-scene/serialization/transformSaveModelToScene.ts:79-93
export function transformSaveModelToScene(rsp: DashboardDTO, options?: LoadDashboardOptions): DashboardScene {
  const oldModel = new DashboardModel(rsp.dashboard, rsp.meta);
  const scene = createDashboardSceneFromDashboardModel(oldModel, rsp.dashboard, options);
  scene.setInitialSaveModel(rsp.dashboard, rsp.meta, apiVersion);
  return scene;
}
```

### 3. URL Synchronization

The `DashboardSceneUrlSync` class implements `SceneObjectUrlSyncHandler` to synchronize dashboard state with URL parameters.

#### URL Keys (Lines 16-18)

```typescript
// /public/app/features/dashboard-scene/scene/DashboardSceneUrlSync.ts:16-18
getKeys(): string[] {
  return ['inspect', 'viewPanel', 'editPanel', 'editview', 'autofitpanels', 'shareView'];
}
```

#### URL State Generation (Lines 20-31)

```typescript
// /public/app/features/dashboard-scene/scene/DashboardSceneUrlSync.ts:20-31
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
```

#### URL State Restoration (Lines 41-121)

```typescript
// /public/app/features/dashboard-scene/scene/DashboardSceneUrlSync.ts:41-121
updateFromUrl(values: SceneObjectUrlValues): void {
  const update: Partial<DashboardSceneState> = {};

  // Handle editview parameter
  if (typeof values.editview === 'string' && this._scene.canEditDashboard()) {
    update.editview = createDashboardEditViewFor(values.editview);
    if (!isEditing) {
      setTimeout(() => this._scene.onEnterEditMode());
    }
  }

  // Handle viewPanel parameter
  if (typeof values.viewPanel === 'string') {
    update.viewPanel = values.viewPanel;
  }

  // Handle editPanel parameter
  if (typeof values.editPanel === 'string') {
    const panel = findEditPanel(this._scene, values.editPanel);
    update.editPanel = buildPanelEditScene(panel);
  }

  // Handle shareView parameter
  if (typeof values.shareView === 'string') {
    update.shareView = values.shareView;
    update.overlay = new ShareDrawer({ shareView: values.shareView });
  }

  // ... apply updates
}
```

### 4. Layout Managers

All layout managers implement the `DashboardLayoutManager` interface.

#### DashboardLayoutManager Interface (Lines 11-89)

```typescript
// /public/app/features/dashboard-scene/scene/types/DashboardLayoutManager.ts:11-89
export interface DashboardLayoutManager<S = {}> extends SceneObject {
  isDashboardLayoutManager: true;
  descriptor: Readonly<LayoutRegistryItem>;
  serialize(): DashboardV2Spec['layout'];
  addPanel(panel: VizPanel): void;
  removePanel?(panel: VizPanel): void;
  duplicatePanel?(panel: VizPanel): void;
  getVizPanels(): VizPanel[];
  editModeChanged?(isEditing: boolean): void;
  cloneLayout(ancestorKey: string, isSource: boolean): DashboardLayoutManager;
  duplicate(): DashboardLayoutManager;
  pastePanel?(): void;
  getOutlineChildren(): SceneObject[];
}
```

#### DefaultGridLayoutManager (Lines 63-632)

The traditional grid layout wrapping `SceneGridLayout`:

```typescript
// /public/app/features/dashboard-scene/scene/layout-default/DefaultGridLayoutManager.tsx:63-66
export class DefaultGridLayoutManager
  extends SceneObjectBase<DefaultGridLayoutManagerState>
  implements DashboardLayoutGrid
{
  // ... implementation
}
```

Key methods:
- `addPanel()` (Lines 145-184): Adds panels with position calculation
- `removePanel()` (Lines 211-246): Removes panels with undo support
- `duplicatePanel()` (Lines 248-324): Creates panel copies
- `serialize()` (Lines 84-86): Produces V2 GridLayout spec

#### AutoGridLayoutManager (Lines 49-362)

Auto-sizing responsive grid:

```typescript
// /public/app/features/dashboard-scene/scene/layout-auto-grid/AutoGridLayoutManager.tsx:49
export class AutoGridLayoutManager extends SceneObjectBase<AutoGridLayoutManagerState> implements DashboardLayoutGrid
```

Features:
- `maxColumnCount`: Maximum columns before wrapping
- `rowHeight`: 'short' | 'standard' | 'tall' | number
- `columnWidth`: 'narrow' | 'standard' | 'wide' | number
- `fillScreen`: Expand to fill available space

#### RowsLayoutManager (Lines 38-418)

Collapsible row-based organization:

```typescript
// /public/app/features/dashboard-scene/scene/layout-rows/RowsLayoutManager.tsx:38
export class RowsLayoutManager extends SceneObjectBase<RowsLayoutManagerState> implements DashboardLayoutGroup
```

Key features:
- Nested layouts within rows
- Collapsible row headers
- Row repeat by variable
- Conversion to/from other layouts

#### TabsLayoutManager (Lines 38-483)

Tab-based panel organization:

```typescript
// /public/app/features/dashboard-scene/scene/layout-tabs/TabsLayoutManager.tsx:38
export class TabsLayoutManager extends SceneObjectBase<TabsLayoutManagerState> implements DashboardLayoutGroup
```

Key features:
- URL-synced tab selection via `currentTabSlug`
- Tab repeat by variable
- Nested layouts within tabs

### 5. Change Tracking System

The change tracking system uses a Web Worker to perform diff detection without blocking the main thread.

#### DashboardSceneChangeTracker (Lines 39-248)

```typescript
// /public/app/features/dashboard-scene/saving/DashboardSceneChangeTracker.ts:39-248
export class DashboardSceneChangeTracker {
  private _changeTrackerSub: Unsubscribable | undefined;
  private _changesWorker?: Worker;
  private _dashboard: DashboardScene;

  // Determines if a state change should trigger change detection
  static isUpdatingPersistedState({ payload }: SceneObjectStateChangedEvent) {
    // Check for persisted property changes in various scene objects:
    // - DashboardGridItem, PanelTimeRange
    // - VizPanel (excluding _renderCounter)
    // - SceneQueryRunner, SceneDataTransformer
    // - VizPanelLinks, SceneRefreshPicker
    // - LibraryPanelBehavior, CursorSync
    // - SceneDataLayerSet, SceneGridLayout
    // - DashboardScene (PERSISTED_PROPS)
    // - SceneTimeRange, DashboardControls
    // - SceneVariableSet, DashboardAnnotationsDataLayer
    // - LiveNowTimer, scene variables
    // - Layout managers: RowsLayoutManager, RowItem, TabsLayoutManager, TabItem
    // - AutoGridLayoutManager, AutoGridItem
    // - Conditional rendering components
  }

  startTrackingChanges() {
    this._changesWorker!.onmessage = (e: MessageEvent<DashboardChangeInfo>) => {
      this.updateIsDirty(!!e.data.hasChanges);
    };

    const performSaveModelDiff = debounce(this.detectSaveModelChanges.bind(this), 250);

    this._changeTrackerSub = this._dashboard.subscribeToEvent(
      SceneObjectStateChangedEvent,
      (event) => {
        if (DashboardSceneChangeTracker.isUpdatingPersistedState(event)) {
          performSaveModelDiff();
        }
      }
    );
  }

  private detectSaveModelChanges() {
    const changedDashboard = this._dashboard.getSaveModel();
    const initialDashboard = this._dashboard.getInitialSaveModel();
    this._changesWorker?.postMessage({ initial, changed });
  }
}
```

#### DetectChangesWorker (Lines 24-45)

```typescript
// /public/app/features/dashboard-scene/saving/DetectChangesWorker.ts:24-45
export function detectDashboardChanges(
  changedSaveModel: DashboardV2Spec | Dashboard,
  initialSaveModel: DashboardV2Spec | Dashboard
) {
  const diff = jsonDiff(initialSaveModel, changedSaveModel);
  const diffCount = Object.values(diff).reduce((acc, cur) => acc + cur.length, 0);
  const hasMigratedToV2 = isDashboardV2Spec(changedSaveModel) && !isDashboardV2Spec(initialSaveModel);

  return {
    changedSaveModel,
    initialSaveModel,
    diffs: diff,
    diffCount,
    hasChanges: diffCount > 0,
    hasMigratedToV2,
  };
}
```

#### DashboardChangeInfo Interface (Lines 12-24)

```typescript
// /public/app/features/dashboard-scene/saving/shared.tsx:12-24
export interface DashboardChangeInfo {
  changedSaveModel: Dashboard | DashboardV2Spec;
  initialSaveModel: Dashboard | DashboardV2Spec;
  diffs: Diffs;
  diffCount: number;
  hasChanges: boolean;
  hasTimeChanges: boolean;
  hasVariableValueChanges: boolean;
  hasRefreshChange: boolean;
  isNew?: boolean;
  hasFolderChanges?: boolean;
  hasMigratedToV2?: boolean;
}
```

### 6. Scene vs Legacy Architecture Comparison

#### Legacy DashboardModel

The legacy model used mutable class properties:

```typescript
// Traditional approach
class DashboardModel {
  panels: PanelModel[];
  time: { from: string; to: string };

  addPanel(panel: PanelModel) {
    this.panels.push(panel);
    this.events.emit('panel-added', panel);
  }
}
```

#### Scene Architecture

The Scene approach uses immutable state:

```typescript
// Scene approach
class DashboardScene extends SceneObjectBase<DashboardSceneState> {
  addPanel(vizPanel: VizPanel) {
    this.state.body.addPanel(vizPanel);  // Layout manager handles the state update
  }
}

// Layout manager state update
addPanel(vizPanel: VizPanel) {
  this.state.grid.setState({
    children: [...this.state.grid.state.children, newGridItem]
  });
}
```

Key differences:

1. **State Updates**: Scene uses `setState()` which creates new state objects and publishes `SceneObjectStateChangedEvent`

2. **Data Flow**: Scene uses unidirectional data flow with subscriptions

3. **Composition**: Scene objects form a tree where any object can have `$data`, `$timeRange`, `$variables`, and `$behaviors`

4. **Serialization**: Scene separates serialization into dedicated serializer classes

5. **URL Sync**: Scene has built-in URL synchronization through `SceneObjectUrlSyncHandler`

---

## Architecture Diagrams

### Overall Scene Architecture

```mermaid
graph TB
    subgraph DashboardScene
        DS[DashboardScene]
        DS --> TR[$timeRange: SceneTimeRange]
        DS --> VARS[$variables: SceneVariableSet]
        DS --> DATA[$data: DashboardDataLayerSet]
        DS --> CTRL[controls: DashboardControls]
        DS --> BODY[body: DashboardLayoutManager]
        DS --> EP[editPane: DashboardEditPane]
    end

    subgraph LayoutManagers
        BODY --> DGL[DefaultGridLayoutManager]
        BODY --> AGL[AutoGridLayoutManager]
        BODY --> RLM[RowsLayoutManager]
        BODY --> TLM[TabsLayoutManager]
    end

    subgraph GridChildren
        DGL --> SGL[SceneGridLayout]
        SGL --> DGI[DashboardGridItem]
        SGL --> SGR[SceneGridRow]
        DGI --> VP[VizPanel]
    end

    subgraph PanelData
        VP --> QR[$data: SceneQueryRunner]
        VP --> SDT[$data: SceneDataTransformer]
        QR --> DQ[DataQueries]
    end
```

### Serialization Flow

```mermaid
sequenceDiagram
    participant DS as DashboardScene
    participant SER as Serializer
    participant V1 as V1DashboardSerializer
    participant V2 as V2DashboardSerializer
    participant LM as LayoutManager

    Note over DS,LM: Scene to Save Model
    DS->>SER: getSaveModel()
    alt V1 Schema
        SER->>V1: transformSceneToSaveModel()
        V1->>LM: getVizPanels()
        LM-->>V1: VizPanel[]
        V1->>V1: gridItemToPanel()
        V1-->>SER: Dashboard
    else V2 Schema
        SER->>V2: transformSceneToSaveModelSchemaV2()
        V2->>LM: serialize()
        LM-->>V2: Layout spec
        V2->>V2: vizPanelToSchemaV2()
        V2-->>SER: DashboardV2Spec
    end
    SER-->>DS: Save Model

    Note over DS,LM: Save Model to Scene
    DS->>SER: transformSaveModelToScene()
    SER->>SER: createDashboardSceneFromDashboardModel()
    SER->>LM: createSceneObjectsForPanels()
    LM-->>SER: SceneGridItemLike[]
    SER-->>DS: DashboardScene
```

### Change Tracking Flow

```mermaid
sequenceDiagram
    participant UI as User Action
    participant SO as SceneObject
    participant CT as ChangeTracker
    participant WK as Worker
    participant DS as DashboardScene

    UI->>SO: Modify State
    SO->>SO: setState()
    SO->>CT: SceneObjectStateChangedEvent
    CT->>CT: isUpdatingPersistedState()

    alt Is Persisted Change
        CT->>CT: debounce(250ms)
        CT->>DS: getSaveModel()
        DS-->>CT: changedModel
        CT->>DS: getInitialSaveModel()
        DS-->>CT: initialModel
        CT->>WK: postMessage({initial, changed})
        WK->>WK: jsonDiff()
        WK-->>CT: DashboardChangeInfo
        CT->>DS: setState({isDirty})
    end
```

### URL Synchronization Flow

```mermaid
sequenceDiagram
    participant URL as Browser URL
    participant USS as UrlSync
    participant DS as DashboardScene
    participant PE as PanelEditor
    participant SD as ShareDrawer

    Note over URL,SD: URL Change Detection
    URL->>USS: URL parameters changed
    USS->>USS: updateFromUrl(values)

    alt editPanel in URL
        USS->>DS: findEditPanel()
        DS-->>USS: VizPanel
        USS->>PE: buildPanelEditScene()
        USS->>DS: setState({editPanel})
    end

    alt shareView in URL
        USS->>SD: new ShareDrawer()
        USS->>DS: setState({shareView, overlay})
    end

    alt viewPanel in URL
        USS->>DS: setState({viewPanel})
    end

    Note over URL,SD: State to URL
    DS->>USS: getUrlState()
    USS-->>URL: Update URL params
```

---

## Code References

### Core Files

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/dashboard-scene/scene/DashboardScene.tsx` | 1-979 | Main dashboard scene implementation |
| `/public/app/features/dashboard-scene/scene/DashboardSceneUrlSync.ts` | 1-135 | URL synchronization handler |
| `/public/app/features/dashboard-scene/serialization/DashboardSceneSerializer.ts` | 1-637 | V1/V2 serializer implementations |
| `/public/app/features/dashboard-scene/serialization/transformSceneToSaveModel.ts` | 1-1068 | Scene to V1 transformation |
| `/public/app/features/dashboard-scene/serialization/transformSceneToSaveModelSchemaV2.ts` | 1-1031 | Scene to V2 transformation |
| `/public/app/features/dashboard-scene/serialization/transformSaveModelToScene.ts` | 1-565 | V1 save model to scene |
| `/public/app/features/dashboard-scene/saving/DashboardSceneChangeTracker.ts` | 1-249 | Change tracking system |
| `/public/app/features/dashboard-scene/saving/DetectChangesWorker.ts` | 1-46 | Web Worker for diff detection |
| `/public/app/features/dashboard-scene/saving/getDashboardChanges.ts` | 1-299 | Diff calculation utilities |

### Layout Managers

| File | Lines | Description |
|------|-------|-------------|
| `/public/app/features/dashboard-scene/scene/types/DashboardLayoutManager.ts` | 1-103 | Layout manager interface |
| `/public/app/features/dashboard-scene/scene/layout-default/DefaultGridLayoutManager.tsx` | 1-703 | Traditional grid layout |
| `/public/app/features/dashboard-scene/scene/layout-auto-grid/AutoGridLayoutManager.tsx` | 1-411 | Auto-sizing grid layout |
| `/public/app/features/dashboard-scene/scene/layout-rows/RowsLayoutManager.tsx` | 1-419 | Row-based layout |
| `/public/app/features/dashboard-scene/scene/layout-tabs/TabsLayoutManager.tsx` | 1-484 | Tab-based layout |

### Key Line References

- **DashboardSceneState interface**: `DashboardScene.tsx:100-153`
- **PERSISTED_PROPS constant**: `DashboardScene.tsx:96`
- **Activation handler**: `DashboardScene.tsx:216-255`
- **URL sync keys**: `DashboardSceneUrlSync.ts:16-18`
- **V1 serializer getSaveModel**: `DashboardSceneSerializer.ts:169-171`
- **V2 serializer getSaveModel**: `DashboardSceneSerializer.ts:390-392`
- **isUpdatingPersistedState**: `DashboardSceneChangeTracker.ts:48-168`
- **Change detection worker**: `DetectChangesWorker.ts:18-22`
- **DashboardChangeInfo interface**: `shared.tsx:12-24`
