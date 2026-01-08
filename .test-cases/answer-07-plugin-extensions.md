# Grafana Plugin Extension System Analysis

## Executive Summary

Grafana's plugin extension system is a sophisticated architecture that enables plugins to register and expose components, links, and functions to extend Grafana's functionality in a safe, controlled manner. The system is built around four specialized registries, uses RxJS observables for reactive state management, and provides comprehensive security through a sandbox isolation mechanism.

### Core Architecture

The extension system consists of four primary registries that manage different types of extensions:

1. **AddedComponentsRegistry** - Manages React components that plugins contribute to extension points
2. **AddedLinksRegistry** - Handles navigation links with configurable behavior and context
3. **AddedFunctionsRegistry** - Stores callable functions exposed by plugins
4. **ExposedComponentsRegistry** - Manages components that plugins expose for use by other plugins

All registries extend a common `Registry<T>` base class that uses RxJS `ReplaySubject` for reactive state management, enabling components to subscribe to registry changes and re-render when extensions are added or removed.

### Extension Lifecycle

The extension lifecycle follows a well-defined flow:

1. **Plugin Loading**: When an app plugin loads via `pluginImporter.importApp()`, the system imports the plugin module using either SystemJS (standard) or the sandbox loader (for sandboxed plugins)
2. **Registration**: After import, extension configurations are extracted from the plugin and registered with the appropriate registries
3. **Validation**: Extension point validation occurs when hooks consume extensions, checking IDs, meta information, and dependencies
4. **Consumption**: React hooks (`usePluginComponents`, `usePluginLinks`, `usePluginFunctions`, `usePluginComponent`) provide access to registered extensions with automatic re-rendering on changes

### Security Model

The sandbox isolation mechanism uses the `@locker/near-membrane-dom` library to create isolated JavaScript environments for plugins. Key security features include:

- **Distortion callbacks** that intercept and modify DOM API calls
- **Forbidden element restrictions** preventing creation of dangerous elements like iframes and scripts
- **Console prefixing** for attribution of plugin logs
- **Component wrapping** with `data-plugin-sandbox` attributes for DOM isolation
- **Read-only proxies** preventing mutation of shared context objects

### Observable-Based State Management

The registry system uses RxJS observables to provide:

- **Reactive updates**: Components automatically re-render when registries change
- **Slice subscriptions**: Hooks can subscribe to specific extension points rather than entire registries
- **Deep freezing**: Registry state is deep-frozen before exposure to prevent accidental mutations
- **Distinct emissions**: Only emits when actual changes occur via `distinctUntilChanged`

### Integration Points

The system integrates with Grafana's plugin infrastructure through:

- **SystemJS hooks** for module loading, resolution, and caching
- **Plugin context providers** that wrap extension components with necessary runtime context
- **Error boundaries** that catch and report extension failures gracefully
- **App plugin configuration** from `config.apps` for dependency resolution and preloading

---

## Detailed Analysis

### 1. Registry Architecture

#### Base Registry Class (`Registry.ts`)

The `Registry<T>` abstract class serves as the foundation for all extension registries. It implements a reactive pattern using RxJS subjects:

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/registry/Registry.ts
Lines: 16-85
```

Key components:

- **`resultSubject`** (lines 22): A `Subject` that receives new plugin extension configurations
- **`registrySubject`** (lines 24-26): A `ReplaySubject<1>` that buffers the latest registry state
- **`mapToRegistry()`** (lines 55-58): Abstract method implemented by subclasses to transform configurations into registry items
- **`register()`** (lines 60-68): Adds new configurations to the registry via the result subject
- **`asObservable()`** (lines 70-72): Returns a frozen observable of the registry state
- **`asObservableSlice()`** (lines 74-80): Returns an observable for a specific extension point with distinct change detection

The registry uses `scan()` to accumulate configurations into the registry state, similar to Redux reducers:

```typescript
this.resultSubject
  .pipe(
    scan(this.mapToRegistry.bind(this), options.initialState ?? {}),
    startWith(options.initialState ?? {})
  )
  .subscribe(this.registrySubject);
```

#### AddedComponentsRegistry (`AddedComponentsRegistry.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/registry/AddedComponentsRegistry.ts
Lines: 1-93
```

This registry manages React components that plugins add to extension points:

**Registry Item Structure** (lines 13-18):
```typescript
export type AddedComponentRegistryItem<Props = {}> = {
  pluginId: string;
  title: string;
  description?: string;
  component: React.ComponentType<Props>;
};
```

**Registration Logic** (lines 33-84):
- Validates that configurations have required `title`
- Validates meta information in development mode
- Wraps components with plugin context via `wrapWithPluginContext()`
- Supports multiple target extension points per component
- Creates new array references to trigger reactive updates

#### AddedLinksRegistry (`AddedLinksRegistry.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/registry/AddedLinksRegistry.ts
Lines: 1-97
```

This registry manages navigation links with rich configuration options:

**Registry Item Structure** (lines 14-25):
```typescript
export type AddedLinkRegistryItem<Context extends object = object> = {
  pluginId: string;
  extensionPointId: string;
  title: string;
  description?: string;
  path?: string;
  onClick?: (event: React.MouseEvent | undefined, helpers: PluginExtensionEventHelpers<Context>) => void;
  configure?: PluginAddedLinksConfigureFunc<Context>;
  icon?: IconName;
  category?: string;
  openInNewTab?: boolean;
};
```

**Validation** (lines 54-71):
- Requires `title`
- Validates `configure` is a function if provided
- Requires either `path` or `onClick`
- Validates meta information against `plugin.json` in development

#### AddedFunctionsRegistry (`AddedFunctionsRegistry.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/registry/AddedFunctionsRegistry.ts
Lines: 1-85
```

Manages callable functions exposed by plugins:

**Registry Item Structure** (lines 14-19):
```typescript
export type AddedFunctionsRegistryItem<Signature = unknown> = {
  pluginId: string;
  title: string;
  fn: Signature;
  description?: string;
};
```

**Validation** (lines 42-54):
- Requires `title`
- Validates `fn` is an actual function using lodash `isFunction`
- Validates meta information in development mode

#### ExposedComponentsRegistry (`ExposedComponentsRegistry.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/registry/ExposedComponentsRegistry.ts
Lines: 1-87
```

Manages components that plugins expose for consumption by other plugins:

**Key Differences from AddedComponentsRegistry**:
- Uses component `id` instead of extension point targets
- Component ID must start with the plugin ID (line 50-53)
- Only one component per ID (no duplicates, lines 55-58)
- Components are keyed by their unique ID rather than extension point

### 2. Extension Hooks

#### usePluginComponents (`usePluginComponents.tsx`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/usePluginComponents.tsx
Lines: 1-81
```

This hook retrieves component extensions for a given extension point:

**Flow**:
1. Gets registry slice via `useAddedComponentsRegistrySlice()` (line 22)
2. Gets plugin context via `usePluginContext()` (line 23)
3. Loads dependent app plugins via `useLoadAppPlugins()` (line 24)
4. Validates extension point (line 27)
5. Filters by `limitPerPlugin` if specified (lines 43-45)
6. Wraps components with metadata (lines 64-81)

**Component Metadata Attachment** (lines 64-81):
```typescript
export function createComponentWithMeta<Props>(
  registryItem: AddedComponentRegistryItem<Props>,
  extensionPointId: string
): ComponentTypeWithExtensionMeta<Props> {
  const { component: Component, ...config } = registryItem;

  const ComponentWithMeta = Object.assign(Component, {
    meta: {
      pluginId: config.pluginId,
      title: config.title ?? '',
      description: config.description ?? '',
      id: generateExtensionId(config.pluginId, extensionPointId, config.title),
      type: PluginExtensionTypes.component,
    },
  });

  return ComponentWithMeta;
}
```

#### usePluginLinks (`usePluginLinks.tsx`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/usePluginLinks.tsx
Lines: 1-100
```

This hook provides link extensions with dynamic configuration:

**Context Handling** (line 43):
```typescript
const frozenContext = context ? getReadOnlyProxy(context) : {};
```

**Override Processing** (lines 68-73):
- Calls `getLinkExtensionOverrides()` with frozen context
- If `configure()` returns `undefined`, hides the extension
- Applies overrides to title, description, path, icon, category

**Click Handler Setup** (line 80):
- Calls `getLinkExtensionOnClick()` to create tracked click handlers
- Includes modal/sidebar helpers for interactive extensions

#### usePluginFunctions (`usePluginFunctions.tsx`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/usePluginFunctions.tsx
Lines: 1-62
```

Returns function extensions for programmatic use:

**Return Structure** (lines 46-55):
```typescript
results.push({
  id: generateExtensionId(pluginId, extensionPointId, registryItem.title),
  type: PluginExtensionTypes.function,
  title: registryItem.title,
  description: registryItem.description ?? '',
  pluginId: pluginId,
  fn: registryItem.fn,
});
```

#### usePluginComponent (`usePluginComponent.tsx`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/usePluginComponent.tsx
Lines: 1-62
```

Retrieves a single exposed component by ID:

**Dependency Validation** (lines 44-50):
```typescript
if (enableRestrictions && isExposedComponentDependencyMissing(id, pluginContext)) {
  componentLog.error(errors.EXPOSED_COMPONENT_DEPENDENCY_MISSING);
  return {
    isLoading: false,
    component: null,
  };
}
```

**Context Wrapping** (lines 52-60):
Returns the component wrapped with plugin context for proper isolation.

### 3. Extension Point Validation

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/validateExtensionPoint.ts
Lines: 1-57
```

The `validateExtensionPoint()` function performs comprehensive validation:

**Validation Steps**:

1. **Extension Point ID Validation** (lines 34-39):
   - Checks if ID format is valid based on whether called from inside a plugin
   - Plugin extension points must be prefixed with plugin ID
   - Core extension points must start with "grafana/"

2. **Meta Information Validation** (lines 41-50):
   - In development mode, checks if extension point is declared in `plugin.json`
   - Skips for core Grafana plugins

3. **Loading State Check** (lines 52-54):
   - Returns loading state if dependent plugins are still loading

### 4. Validators (`validators.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/validators.ts
Lines: 1-275
```

Comprehensive validation functions for all extension types:

**`isExtensionPointIdValid()`** (lines 57-95):
- Validates ID format based on context (plugin vs core)
- Checks against `PluginExtensionPoints` enum for core points
- Validates pattern matching for dynamic extension points

**Meta Info Validators** (lines 148-275):
- `isAddedLinkMetaInfoMissing()`: Validates against `plugin.json` addedLinks
- `isAddedFunctionMetaInfoMissing()`: Validates against addedFunctions
- `isAddedComponentMetaInfoMissing()`: Validates against addedComponents
- `isExposedComponentMetaInfoMissing()`: Validates exposed components

### 5. Plugin Context

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/packages/grafana-data/src/context/plugins/PluginContext.tsx
Lines: 1-15
```

The `PluginContext` provides runtime context to plugin components:

```typescript
export interface PluginContextType<T extends KeyValue = KeyValue> {
  meta: PluginMeta<T>;
}

export const PluginContext = createContext<PluginContextType | undefined>(undefined);
```

**PluginContextProvider** (`PluginContextProvider.tsx`, lines 1-14):
```typescript
export function PluginContextProvider(props: PropsWithChildren<PluginContextProviderProps>) {
  const { children, ...rest } = props;
  return <PluginContext.Provider value={rest}>{children}</PluginContext.Provider>;
}
```

**usePluginContext** (`usePluginContext.tsx`, lines 1-18):
Returns `null` when not inside a plugin context (used by hooks to detect core vs plugin context).

### 6. Plugin Sandbox Isolation

#### Sandbox Plugin Loader (`sandboxPluginLoader.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/sandbox/sandboxPluginLoader.ts
Lines: 1-270
```

The sandbox loader creates isolated environments using `@locker/near-membrane-dom`:

**Virtual Environment Creation** (lines 85-183):
```typescript
sandboxEnvironment = createVirtualEnvironment(window, {
  distortionCallback,
  defaultPolicy: defaultTrustedTypesPolicy,
  liveTargetCallback: isLiveTarget,
  endowments: Object.getOwnPropertyDescriptors({
    locationSandbox: window.location,
    setImmediate: function (fn: Function, ...args: unknown[]) {
      return setTimeout(fn, 0, ...args);
    },
    // ... monaco, Prism, jQuery, grafanaBootData
    async define(idOrDependencies, maybeDependencies, maybeFactory) {
      // AMD module loading implementation
    },
  }),
});
```

**Distortion Callback** (lines 60-82):
- Intercepts DOM element access
- Applies static distortions from distortion map
- Applies live API distortions for dynamic APIs

**Dependency Resolution** (lines 223-263):
- Resolves AMD dependencies using `sandboxPluginDependencies`
- Supports RequireJS magic modules (`module`, `exports`)

#### Document Sandbox (`documentSandbox.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/sandbox/documentSandbox.ts
Lines: 1-250
```

**Safe DOM Element Access** (lines 13-55):
```typescript
export function getSafeSandboxDomElement(element: Element, pluginId: string): Element {
  // Allow body, head, documentElement
  // Check forbidden elements
  // Allow elements inside sandbox
  // Return mock for other elements
}
```

**Live Target Marking** (lines 75-80, 116-146):
Uses `SANDBOX_LIVE_VALUE` symbol to mark objects that can be directly modified within the sandbox.

**Web API Patching** (lines 185-249):
- `patchWorkerPostMessage()`: Unboxes proxies before sending
- `patchHistoryReplaceState()`: Deep clones args to avoid proxy issues

#### Sandbox Components (`sandboxComponents.tsx`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/sandbox/sandboxComponents.tsx
Lines: 1-131
```

**Component Wrapping** (lines 34-112):
Wraps all plugin components with sandbox wrappers:
- Panel components
- Datasource components
- App root components
- Extension components (added and exposed)
- Config pages

**Wrapper Implementation** (lines 114-130):
```typescript
const withSandboxWrapper = <P extends object>(
  WrappedComponent: ComponentType<P>,
  pluginMeta: SandboxPluginMeta
): React.MemoExoticComponent<FC<P>> => {
  const WithWrapper = React.memo((props: P) => {
    return (
      <div
        data-plugin-sandbox={pluginMeta.id}
        style={{ height: pluginMeta.type === PluginType.app || pluginMeta.type === PluginType.panel ? '100%' : 'auto' }}
      >
        <WrappedComponent {...props} />
      </div>
    );
  });
  return WithWrapper;
};
```

#### Distortions (`distortions.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/sandbox/distortions.ts
Lines: 1-543
```

**Distortion Map Categories**:

1. **iframe Protection** (lines 103-133): Blocks access to contentDocument, contentWindow, src, etc.

2. **Console Distortion** (lines 136-160): Prefixes all console methods with plugin ID

3. **Alert Distortion** (lines 163-183): Redirects alerts to console

4. **innerHTML Distortion** (lines 185-239): Sanitizes HTML, blocks forbidden elements and dangerous attributes

5. **createElement Distortion** (lines 241-263): Prevents creation of forbidden elements

6. **Append/Insert Distortions** (lines 265-403): Filters forbidden elements from DOM mutations

7. **Worker Distortion** (lines 406-426): Deep clones messages to handle proxy serialization

8. **Document Distortion** (lines 429-449): Handles defaultView and blocks document.write

9. **Monaco Editor Distortion** (lines 451-482): Unboxes regex proxies for syntax highlighting

10. **Lodash cloneDeep Distortion** (lines 519-542): Patches cloned objects as live targets

#### Sandbox Registry (`sandboxPluginLoaderRegistry.ts`)

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/sandbox/sandboxPluginLoaderRegistry.ts
Lines: 1-80
```

**Eligibility Checks** (lines 37-56):
```typescript
export async function isPluginFrontendSandboxEligible({ pluginId }): Promise<boolean> {
  // Check for nosandbox query param in dev mode
  // Skip in test mode
  // Require signed in user
  // Check plugin signature eligibility
}
```

**Signature Check** (lines 58-72):
- Excludes Grafana-signed plugins
- Excludes internal plugins

### 7. SystemJS Integration

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/loader/systemjsHooks.ts
Lines: 1-158
```

**Hook Initialization** (lines 15-59):
```typescript
export function initSystemJSHooks() {
  const imports = buildImportMap(sharedDependenciesMap);
  SystemJS.addImportMap({ imports });

  // shouldFetch hook - determines fetch vs script loading
  systemJSPrototype.shouldFetch = function (url) {
    const pluginInfo = getPluginInfoFromCache(url);
    return Boolean(pluginInfo?.loadingStrategy !== PluginLoadingStrategy.script);
  };

  // import hook - handles default exports
  systemJSPrototype.import = function (...args) {
    return originalImport.apply(this, args).then((module) => {
      if (module && module.__useDefault) {
        return module.default;
      }
      return module;
    });
  };

  // fetch hook - transforms CDN sources
  systemJSPrototype.fetch = decorateSystemJSFetch;

  // resolve hook - adds cache busting
  systemJSPrototype.resolve = decorateSystemJSResolve;

  // onload hook - handles CSS modules
  systemJSPrototype.onload = decorateSystemJsOnload;
}
```

### 8. Registry Setup and Initialization

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/extensions/registry/setup.ts
Lines: 1-47
```

**Registry Instantiation** (lines 13-22):
```typescript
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
```

**Core Extensions Registration** (lines 24-47):
- Registers core link extensions via `getCoreExtensionConfigurations()`
- Registers core exposed components (CentralAlertHistoryScene, AddToDashboardForm)

### 9. Plugin Importer Integration

```
File: /Users/csai/workspace/experiments/test-codebases/grafana-test/public/app/features/plugins/importer/pluginImporter.ts
Lines: 93-108
```

**App Plugin Post-Import** (lines 93-108):
```typescript
const appPluginPostImport: PostImportStrategy<AppPlugin, AppPluginMeta> = async (meta, module) => {
  const pluginExports = await module;

  const { plugin = new AppPlugin() } = pluginExports;
  plugin.init(meta);
  plugin.meta = meta;
  plugin.setComponentsFromLegacyExports(pluginExports);

  // Register all extension types
  exposedComponentsRegistry.register({ pluginId: meta.id, configs: plugin.exposedComponentConfigs || [] });
  addedComponentsRegistry.register({ pluginId: meta.id, configs: plugin.addedComponentConfigs || [] });
  addedLinksRegistry.register({ pluginId: meta.id, configs: plugin.addedLinkConfigs || [] });
  addedFunctionsRegistry.register({ pluginId: meta.id, configs: plugin.addedFunctionConfigs || [] });

  pluginsCache.set(meta.id, plugin);
  return plugin;
};
```

---

## Architecture Diagrams

### Plugin Extension Registration Flow

```mermaid
sequenceDiagram
    participant PL as Plugin Loader
    participant IM as importPluginModule
    participant SB as Sandbox Loader
    participant PI as Plugin Importer
    participant REG as Extension Registries

    PL->>IM: importPluginModule(pluginInfo)
    IM->>IM: Check sandbox eligibility

    alt Sandbox Enabled
        IM->>SB: importPluginModuleInSandbox()
        SB->>SB: Create virtual environment
        SB->>SB: Apply distortions
        SB->>SB: Evaluate plugin code
        SB->>SB: Wrap components
        SB-->>IM: Sandboxed module
    else Standard Loading
        IM->>IM: SystemJS.import()
        IM-->>IM: Module
    end

    IM-->>PI: Plugin module
    PI->>PI: Extract extension configs
    PI->>REG: register(exposedComponentConfigs)
    PI->>REG: register(addedComponentConfigs)
    PI->>REG: register(addedLinkConfigs)
    PI->>REG: register(addedFunctionConfigs)
    REG->>REG: Emit to ReplaySubject
```

### Extension Hook Data Flow

```mermaid
flowchart TD
    subgraph Hooks["Extension Hooks"]
        UPC[usePluginComponents]
        UPL[usePluginLinks]
        UPF[usePluginFunctions]
        UPCo[usePluginComponent]
    end

    subgraph Registries["Extension Registries"]
        ACR[AddedComponentsRegistry]
        ALR[AddedLinksRegistry]
        AFR[AddedFunctionsRegistry]
        ECR[ExposedComponentsRegistry]
    end

    subgraph Context["Context Providers"]
        ERC[ExtensionRegistriesContext]
        PC[PluginContext]
    end

    subgraph Validation["Validation Layer"]
        VEP[validateExtensionPoint]
        VAL[validators.ts]
    end

    UPC --> ACR
    UPL --> ALR
    UPF --> AFR
    UPCo --> ECR

    ACR --> ERC
    ALR --> ERC
    AFR --> ERC
    ECR --> ERC

    UPC --> VEP
    UPL --> VEP
    UPF --> VEP
    UPCo --> VAL

    VEP --> PC
    VAL --> PC
```

### Registry Observable Pattern

```mermaid
flowchart LR
    subgraph Registration["Registration"]
        R1[Plugin 1 Configs]
        R2[Plugin 2 Configs]
        R3[Plugin N Configs]
    end

    subgraph Subject["RxJS Pipeline"]
        RS[resultSubject<br/>Subject]
        SC[scan<br/>mapToRegistry]
        SW[startWith<br/>initialState]
        RGS[registrySubject<br/>ReplaySubject 1]
    end

    subgraph Output["Observable Output"]
        AO[asObservable<br/>deepFreeze]
        AOS[asObservableSlice<br/>selector + distinctUntilChanged]
    end

    R1 --> RS
    R2 --> RS
    R3 --> RS
    RS --> SC
    SC --> SW
    SW --> RGS
    RGS --> AO
    RGS --> AOS
```

### Sandbox Isolation Architecture

```mermaid
flowchart TB
    subgraph BlueRealm["Blue Realm (Host)"]
        W[Window]
        D[Document]
        API[Native APIs]
        GR[Grafana Runtime]
    end

    subgraph Membrane["Near Membrane Layer"]
        DC[Distortion Callback]
        DM[Distortion Map]
        LT[Live Target Check]
    end

    subgraph RedRealm["Red Realm (Sandbox)"]
        VE[Virtual Environment]
        PC[Plugin Code]
        PW[Proxy Window]
    end

    subgraph Distortions["Security Distortions"]
        D1[iframe Protection]
        D2[Console Prefixing]
        D3[innerHTML Sanitization]
        D4[Element Creation Filter]
        D5[DOM Mutation Filter]
    end

    PC -->|Access| PW
    PW -->|Intercepted| DC
    DC -->|Check| DM
    DC -->|Check| LT
    DM --> D1
    DM --> D2
    DM --> D3
    DM --> D4
    DM --> D5
    DC -->|Safe Access| W
    DC -->|Safe Access| D
    DC -->|Safe Access| API
```

### Extension Point Validation Flow

```mermaid
flowchart TD
    Start[Hook Called with extensionPointId]

    Start --> DevCheck{Dev Mode?}

    DevCheck -->|No| LoadCheck
    DevCheck -->|Yes| IDValid{ID Valid?}

    IDValid -->|No| ReturnEmpty[Return Empty + isLoading: false]
    IDValid -->|Yes| MetaCheck{Meta Info Present?}

    MetaCheck -->|No| ReturnEmpty
    MetaCheck -->|Yes| LoadCheck

    LoadCheck{Plugins Loading?}

    LoadCheck -->|Yes| ReturnLoading[Return Empty + isLoading: true]
    LoadCheck -->|No| ProcessExtensions[Process & Return Extensions]

    ProcessExtensions --> LimitCheck{Limit Per Plugin?}

    LimitCheck -->|Yes| ApplyLimit[Filter by Limit]
    LimitCheck -->|No| ReturnAll[Return All Extensions]

    ApplyLimit --> ReturnFiltered[Return Filtered Extensions]
```

---

## Code References Summary

| Component | File Path | Key Lines |
|-----------|-----------|-----------|
| Base Registry | `/public/app/features/plugins/extensions/registry/Registry.ts` | 16-85 |
| AddedComponentsRegistry | `/public/app/features/plugins/extensions/registry/AddedComponentsRegistry.ts` | 1-93 |
| AddedLinksRegistry | `/public/app/features/plugins/extensions/registry/AddedLinksRegistry.ts` | 1-97 |
| AddedFunctionsRegistry | `/public/app/features/plugins/extensions/registry/AddedFunctionsRegistry.ts` | 1-85 |
| ExposedComponentsRegistry | `/public/app/features/plugins/extensions/registry/ExposedComponentsRegistry.ts` | 1-87 |
| usePluginComponents | `/public/app/features/plugins/extensions/usePluginComponents.tsx` | 1-81 |
| usePluginLinks | `/public/app/features/plugins/extensions/usePluginLinks.tsx` | 1-100 |
| usePluginFunctions | `/public/app/features/plugins/extensions/usePluginFunctions.tsx` | 1-62 |
| usePluginComponent | `/public/app/features/plugins/extensions/usePluginComponent.tsx` | 1-62 |
| validateExtensionPoint | `/public/app/features/plugins/extensions/validateExtensionPoint.ts` | 1-57 |
| validators | `/public/app/features/plugins/extensions/validators.ts` | 1-275 |
| PluginContext | `/packages/grafana-data/src/context/plugins/PluginContext.tsx` | 1-15 |
| PluginContextProvider | `/packages/grafana-data/src/context/plugins/PluginContextProvider.tsx` | 1-14 |
| usePluginContext | `/packages/grafana-data/src/context/plugins/usePluginContext.tsx` | 1-18 |
| sandboxPluginLoader | `/public/app/features/plugins/sandbox/sandboxPluginLoader.ts` | 1-270 |
| documentSandbox | `/public/app/features/plugins/sandbox/documentSandbox.ts` | 1-250 |
| sandboxComponents | `/public/app/features/plugins/sandbox/sandboxComponents.tsx` | 1-131 |
| distortions | `/public/app/features/plugins/sandbox/distortions.ts` | 1-543 |
| sandboxPluginLoaderRegistry | `/public/app/features/plugins/sandbox/sandboxPluginLoaderRegistry.ts` | 1-80 |
| systemjsHooks | `/public/app/features/plugins/loader/systemjsHooks.ts` | 1-158 |
| systemjs | `/public/app/features/plugins/loader/systemjs.ts` | 1-7 |
| registry setup | `/public/app/features/plugins/extensions/registry/setup.ts` | 1-47 |
| pluginImporter | `/public/app/features/plugins/importer/pluginImporter.ts` | 1-185 |
| importPluginModule | `/public/app/features/plugins/importer/importPluginModule.ts` | 1-85 |
| ExtensionRegistriesContext | `/public/app/features/plugins/extensions/ExtensionRegistriesContext.tsx` | 1-67 |
| useRegistrySlice | `/public/app/features/plugins/extensions/registry/useRegistrySlice.tsx` | 1-53 |
| useLoadAppPlugins | `/public/app/features/plugins/extensions/useLoadAppPlugins.tsx` | 1-19 |
| pluginPreloader | `/public/app/features/plugins/pluginPreloader.ts` | 1-51 |
| utils | `/public/app/features/plugins/extensions/utils.tsx` | 1-733 |
| errors | `/public/app/features/plugins/extensions/errors.ts` | 1-53 |
| ExtensionErrorBoundary | `/public/app/features/plugins/extensions/ExtensionErrorBoundary.tsx` | 1-41 |
