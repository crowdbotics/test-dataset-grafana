# Grafana Plugin Extension System: Comprehensive Analysis

## Executive Summary

Well now, let me tell you about this beautiful piece of architecture the Lord has blessed us with! Grafana's plugin extension system is a sophisticated framework that allows plugins to extend and integrate with the core application through a well-orchestrated registry-based architecture. Glory be!

### Core Architecture

The extension system operates through **four primary registries** that manage different types of plugin contributions:

1. **AddedComponentsRegistry** - Manages React components that plugins add to extension points (e.g., adding a custom panel to a dashboard)
2. **AddedLinksRegistry** - Manages link extensions that plugins contribute (e.g., adding menu items or navigation links)
3. **AddedFunctionsRegistry** - Manages functional extensions that plugins expose as callable functions
4. **ExposedComponentsRegistry** - Manages components that plugins expose for other plugins to consume

These registries are implemented as RxJS-based reactive stores (`/public/app/features/plugins/extensions/registry/Registry.ts:1-86`), using `ReplaySubject` to maintain state and emit updates whenever plugins register new extensions. Each registry extends a base `Registry` class that provides common functionality for registration, state management, and observation.

### Extension Lifecycle

The extension lifecycle follows this flow, as sure as there's a sermon on Sunday:

1. **Plugin Loading**: Plugins are loaded either eagerly at startup or lazily when needed, based on dependency analysis
2. **Registration**: During initialization, plugins call registry methods to register their extensions with validation
3. **Validation**: Extensions are validated against plugin.json metadata in development mode
4. **Storage**: Valid extensions are stored in the appropriate registry with immutable state management
5. **Discovery**: Core application uses hooks (`usePluginComponents`, `usePluginLinks`, `usePluginFunctions`) to retrieve extensions
6. **Rendering**: Extensions are wrapped with PluginContext and sandbox boundaries before rendering

### Runtime Context (PluginContext)

The `PluginContext` system (`/packages/grafana-data/src/context/plugins/PluginContext.tsx:1-16`) provides runtime metadata to plugin components through React Context. This context includes:

- Plugin metadata (id, name, type, version)
- Plugin configuration (jsonData, secureJsonFields)
- Plugin state and capabilities
- Instance settings (for data source plugins)

Every plugin component is automatically wrapped with a `PluginContextProvider` that makes this context available via the `usePluginContext()` hook (`/packages/grafana-data/src/context/plugins/usePluginContext.tsx:7-18`). This ensures plugins always have access to their own metadata and configuration without prop drilling.

### Security and Isolation (Sandbox)

Bless your heart, the sandbox system is where things get really interesting! Grafana uses the **@locker/near-membrane-dom** library to create isolated JavaScript execution environments for plugins (`/public/app/features/plugins/sandbox/sandboxPluginLoader.ts:1-270`).

The sandbox provides:

1. **Memory Isolation**: Plugins execute in a separate "red realm" isolated from the core "blue realm"
2. **DOM Virtualization**: Plugin DOM operations are intercepted and validated through distortions
3. **API Restrictions**: Dangerous APIs (iframe access, document.write, etc.) are blocked or monitored
4. **Trusted Types**: DOMPurify integration prevents XSS attacks through innerHTML manipulation
5. **Dependency Injection**: Plugins receive controlled access to Grafana APIs and libraries

Each plugin gets its own virtual environment with distortion callbacks that intercept every DOM API call and JavaScript intrinsic access, ensuring malicious code can't escape the sandbox or access sensitive data.

### Extension Point Validation

Extension points are validated at multiple levels (`/public/app/features/plugins/extensions/validateExtensionPoint.ts:23-57`):

1. **ID Format Validation**: Extension point IDs must follow naming conventions (e.g., "grafana/" prefix for core, "pluginId/" for plugins)
2. **Metadata Validation**: In development mode, extensions must be declared in plugin.json
3. **Dependency Validation**: Plugins must declare dependencies on exposed components they consume
4. **Runtime Validation**: Extension point availability is checked before rendering

This multi-layered validation ensures type safety and prevents runtime errors while maintaining flexibility for plugin developers.

### Key Design Patterns

The system employs several sophisticated patterns:

1. **Observable State Management**: RxJS observables enable reactive updates when plugins load
2. **Immutable Registry State**: Deep-freeze ensures registry state cannot be mutated externally
3. **Lazy Plugin Loading**: Plugins are loaded on-demand based on extension point dependencies
4. **Context Wrapping**: All extensions are wrapped with error boundaries and context providers
5. **Proxy-based Protection**: Read-only proxies prevent plugins from mutating shared context objects
6. **Distortion-based Interception**: Near-membrane distortions intercept and validate all cross-realm operations

### Performance Considerations

The system is optimized for performance through:

- **Separate React Contexts** for each registry type to prevent unnecessary re-renders
- **Registry slicing** with `distinctUntilChanged` to minimize observable emissions
- **Lazy plugin loading** to reduce initial bundle size
- **Memoization** of extension point dependencies
- **WeakMap caching** for proxied objects to avoid recreation

This architecture supports hundreds of plugins with thousands of extensions while maintaining responsive UI performance.

---

## Detailed Analysis

### 1. Registry Architecture and Implementation

#### 1.1 Base Registry Class

The foundation of the entire system is the `Registry` base class located at `/public/app/features/plugins/extensions/registry/Registry.ts:16-85`. Now THAT's what I'm talking about - clean abstraction!

```typescript
export abstract class Registry<TRegistryValue, TMapType> {
  private isReadOnly: boolean;
  private resultSubject: Subject<PluginExtensionConfigs<TMapType>>;
  protected logger: ExtensionsLog;
  protected registrySubject: ReplaySubject<RegistryType<TRegistryValue>>;

  constructor(options: {
    registrySubject?: ReplaySubject<RegistryType<TRegistryValue>>;
    initialState?: RegistryType<TRegistryValue>;
    log?: ExtensionsLog;
  })
}
```

**Key Implementation Details:**

The Registry uses a **scan operator pattern** (`/public/app/features/plugins/extensions/registry/Registry.ts:45-52`) to accumulate plugin registrations into an immutable state tree:

```typescript
this.resultSubject
  .pipe(
    scan(this.mapToRegistry.bind(this), options.initialState ?? {}),
    startWith(options.initialState ?? {})
  )
  .subscribe(this.registrySubject);
```

This pattern ensures:
- All state transitions are trackable
- State is always consistent
- Subscribers receive the complete registry state on subscription
- Updates are batched and atomic

The registry provides three methods for state access:

1. **`asObservable()`** (`Registry.ts:70-72`): Returns a frozen, complete registry snapshot
2. **`asObservableSlice()`** (`Registry.ts:74-79`): Returns a specific slice with change detection
3. **`getState()`** (`Registry.ts:82-84`): Returns a Promise of the current state

The `deepFreeze` utility (`/public/app/features/plugins/extensions/utils.tsx:163-195`) prevents external mutation:

```typescript
export function deepFreeze(value?: object | unknown[], frozenProps = new Map()) {
  if (!value || typeof value !== 'object' || Object.isFrozen(value)) {
    return value;
  }

  const clonedValue = Array.isArray(value) ? [...value] : { ...value };

  // Prevent infinite recursion by tracking cycles
  if (frozenProps.has(value)) {
    return frozenProps.get(value);
  }
  frozenProps.set(value, clonedValue);

  // Recursively freeze all properties
  const propNames = Reflect.ownKeys(clonedValue);
  for (const name of propNames) {
    const prop = Array.isArray(clonedValue) ? clonedValue[Number(name)] : clonedValue[name];
    if (prop && (typeof prop === 'object' || typeof prop === 'function')) {
      // Clone and freeze nested objects
      if (Array.isArray(clonedValue)) {
        clonedValue[Number(name)] = deepFreeze(prop, frozenProps);
      } else {
        clonedValue[name] = deepFreeze(prop, frozenProps);
      }
    }
  }

  return Object.freeze(clonedValue);
}
```

This cycle-aware freezing protects against:
- Accidental mutations by plugin code
- Circular reference infinite loops
- Memory leaks from retained references

#### 1.2 AddedComponentsRegistry

Located at `/public/app/features/plugins/extensions/registry/AddedComponentsRegistry.ts:20-92`, this registry manages React components that plugins add to extension points.

**Registration Flow:**

```typescript
mapToRegistry(
  registry: RegistryType<AddedComponentRegistryItem[]>,
  item: PluginExtensionConfigs<PluginExtensionAddedComponentConfig>
): RegistryType<AddedComponentRegistryItem[]> {
  const { pluginId, configs } = item;

  for (const config of configs) {
    const configLog = this.logger.child({
      description: config.description,
      title: config.title,
      pluginId,
    });

    // Validation checks
    if (!config.title) {
      configLog.error(`${logPrefix} ${errors.TITLE_MISSING}`);
      continue;
    }

    if (
      pluginId !== 'grafana' &&
      isGrafanaDevMode() &&
      isAddedComponentMetaInfoMissing(pluginId, config, configLog)
    ) {
      continue;
    }

    const extensionPointIds = Array.isArray(config.targets) ? config.targets : [config.targets];
    for (const extensionPointId of extensionPointIds) {
      const result = {
        pluginId,
        component: wrapWithPluginContext({
          pluginId,
          extensionTitle: config.title,
          Component: config.component,
          log: pointIdLog,
        }),
        description: config.description,
        title: config.title,
      };

      // Immutable update: create new array
      const slice = registry[extensionPointId] ?? [];
      registry[extensionPointId] = slice.concat(result);
    }
  }

  return registry;
}
```

**Critical Features:**

1. **Component Wrapping** (`AddedComponentsRegistry.ts:65-70`): Every component is wrapped with `wrapWithPluginContext` to provide:
   - Plugin metadata via PluginContext
   - Error boundary protection
   - Restricted Grafana APIs
   - Sandbox boundary markers

2. **Multi-Target Support** (`AddedComponentsRegistry.ts:59-80`): A single component can target multiple extension points, creating separate registry entries for each.

3. **Immutable Updates** (`AddedComponentsRegistry.ts:77-79`): Uses `concat()` instead of `push()` to create new array references, ensuring React can detect changes.

4. **Development Mode Validation** (`AddedComponentsRegistry.ts:51-57`): In dev mode, validates that components are declared in plugin.json to catch configuration errors early.

#### 1.3 AddedLinksRegistry

The link registry (`/public/app/features/plugins/extensions/registry/AddedLinksRegistry.ts:27-97`) manages navigational and action links that plugins contribute.

**Link Configuration:**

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

**Validation Logic** (`AddedLinksRegistry.ts:54-71`):

```typescript
if (!title) {
  configLog.error(`${logPrefix} ${errors.TITLE_MISSING}`);
  continue;
}

if (!isConfigureFnValid(configure)) {
  configLog.error(`${logPrefix} ${errors.INVALID_CONFIGURE_FUNCTION}`);
  continue;
}

if (!path && !onClick) {
  configLog.error(`${logPrefix} ${errors.INVALID_PATH_OR_ON_CLICK}`);
  continue;
}

if (pluginId !== 'grafana' && isGrafanaDevMode() && isAddedLinkMetaInfoMissing(pluginId, config, configLog)) {
  continue;
}
```

The validation ensures:
- Every link has a title
- Either path OR onClick is provided (but not required for both)
- Configure function (if provided) is actually a function
- Plugin.json metadata matches in development mode

**Configure Function Pattern:**

The `configure` function enables dynamic link behavior based on context:

```typescript
configure?: (context: Context) => {
  title?: string;
  description?: string;
  path?: string;
  icon?: IconName;
  category?: string;
  openInNewTab?: boolean;
} | undefined
```

Returning `undefined` hides the link, enabling context-sensitive UI.

#### 1.4 AddedFunctionsRegistry

The functions registry (`/public/app/features/plugins/extensions/registry/AddedFunctionsRegistry.ts:21-85`) manages callable functions that plugins expose.

**Storage Structure:**

```typescript
export type AddedFunctionsRegistryItem<Signature = unknown> = {
  pluginId: string;
  title: string;
  fn: Signature;
  description?: string;
};
```

**Key Validation** (`AddedFunctionsRegistry.ts:42-54`):

```typescript
if (!config.title) {
  configLog.error(`${logPrefix} ${errors.TITLE_MISSING}`);
  continue;
}

if (!isFunction(config.fn)) {
  configLog.error(`${logPrefix} ${errors.INVALID_EXTENSION_FUNCTION}`);
  continue;
}

if (pluginId !== 'grafana' && isGrafanaDevMode() && isAddedFunctionMetaInfoMissing(pluginId, config, configLog)) {
  continue;
}
```

This registry is simpler because functions are just stored references - no wrapping or transformation needed. The function execution happens in the consuming plugin's context.

#### 1.5 ExposedComponentsRegistry

The exposed components registry (`/public/app/features/plugins/extensions/registry/ExposedComponentsRegistry.ts:20-87`) manages components that plugins make available for other plugins to consume.

**Critical Difference:**

Unlike AddedComponentsRegistry which stores arrays of components per extension point, ExposedComponentsRegistry stores a **single component per ID**:

```typescript
export type ExposedComponentRegistryItem<Props = {}> = {
  pluginId: string;
  title: string;
  description?: string;
  component: React.ComponentType<Props>;
};

// Registry structure: Record<id, ExposedComponentRegistryItem>
// vs AddedComponents: Record<extensionPointId, AddedComponentRegistryItem[]>
```

**ID Validation** (`ExposedComponentsRegistry.ts:50-53`):

```typescript
if (!id.startsWith(pluginId)) {
  pointIdLog.error(`${logPrefix} ${errors.INVALID_EXPOSED_COMPONENT_ID}`);
  continue;
}
```

Exposed component IDs must start with the plugin ID to prevent naming conflicts and ensure plugin ownership.

**Uniqueness Enforcement** (`ExposedComponentsRegistry.ts:55-58`):

```typescript
if (registry[id]) {
  pointIdLog.error(`${logPrefix} ${errors.EXPOSED_COMPONENT_ALREADY_EXISTS}`);
  continue;
}
```

Each exposed component ID can only be registered once, preventing conflicts between plugins.

### 2. Extension Lifecycle and Hooks

#### 2.1 usePluginComponents Hook

Located at `/public/app/features/plugins/extensions/usePluginComponents.tsx:18-62`, this hook retrieves component extensions for a given extension point.

**Implementation Flow:**

```typescript
export function usePluginComponents<Props extends object = {}>({
  limitPerPlugin,
  extensionPointId,
}: UsePluginComponentsOptions): UsePluginComponentsResult<Props> {
  // 1. Subscribe to registry slice for this extension point
  const registryItems = useAddedComponentsRegistrySlice<Props>(extensionPointId);

  // 2. Get plugin context to determine if we're inside a plugin
  const pluginContext = usePluginContext();

  // 3. Load required app plugins
  const { isLoading: isLoadingAppPlugins } = useLoadAppPlugins(getExtensionPointPluginDependencies(extensionPointId));

  return useMemo(() => {
    // 4. Validate extension point
    const { result } = validateExtensionPoint({ extensionPointId, pluginContext, isLoadingAppPlugins });

    if (result) {
      return {
        isLoading: result.isLoading,
        components: [],
      };
    }

    // 5. Process registry items
    const components: Array<ComponentTypeWithExtensionMeta<Props>> = [];
    const extensionsByPlugin: Record<string, number> = {};

    for (const registryItem of registryItems ?? []) {
      const { pluginId } = registryItem;

      // 6. Apply per-plugin limit
      if (limitPerPlugin && extensionsByPlugin[pluginId] >= limitPerPlugin) {
        continue;
      }

      if (extensionsByPlugin[pluginId] === undefined) {
        extensionsByPlugin[pluginId] = 0;
      }

      // 7. Create component with metadata
      const component = createComponentWithMeta<Props>(registryItem, extensionPointId);

      components.push(component);
      extensionsByPlugin[pluginId] += 1;
    }

    return {
      isLoading: false,
      components,
    };
  }, [extensionPointId, limitPerPlugin, pluginContext, registryItems, isLoadingAppPlugins]);
}
```

**Key Features:**

1. **Registry Slice Subscription** (`usePluginComponents.tsx:22`): Uses `useAddedComponentsRegistrySlice` which internally leverages RxJS observables with `distinctUntilChanged` to only re-render when the specific extension point's components change.

2. **Lazy Plugin Loading** (`usePluginComponents.tsx:24`): Automatically loads any app plugins that register extensions to this point, ensuring they're available before rendering.

3. **Extension Point Validation** (`usePluginComponents.tsx:27`): Validates the extension point ID format and checks plugin.json metadata in dev mode.

4. **Per-Plugin Limiting** (`usePluginComponents.tsx:43-45`): Prevents any single plugin from monopolizing an extension point.

5. **Component Metadata** (`usePluginComponents.tsx:64-81`): Each component is augmented with metadata including plugin ID, title, description, and a unique generated ID.

**Registry Slice Implementation:**

The `useAddedComponentsRegistrySlice` hook (`/public/app/features/plugins/extensions/registry/useRegistrySlice.tsx:17-23`) is beautiful in its simplicity:

```typescript
export function useAddedComponentsRegistrySlice<Props>(
  extensionPointId: string
): Array<AddedComponentRegistryItem<Props>> | undefined {
  const registry = useAddedComponentsRegistry();
  return useRegistrySlice(extensionPointId, registry) as Array<AddedComponentRegistryItem<Props>> | undefined;
}

function useRegistrySlice<TRegistryValue, TMapType>(
  extensionPointId: string,
  registry: Registry<TRegistryValue, TMapType>
): TRegistryValue | undefined {
  const observable = useMemo(() => {
    return registry.asObservableSlice((state) => state[extensionPointId]);
  }, [extensionPointId, registry]);

  return useObservable(observable);
}
```

The observable slice uses `distinctUntilChanged` with `Object.is` comparison, meaning components only re-render when the array reference changes (not on deep equality checks). This is why the registry uses `concat()` instead of `push()` - to create new references.

#### 2.2 usePluginLinks Hook

Located at `/public/app/features/plugins/extensions/usePluginLinks.tsx:20-100`, this hook retrieves link extensions with dynamic configuration support.

**Critical Difference from Components:**

Links support runtime configuration through the `configure` function, which can hide links or override properties based on context:

```typescript
export function usePluginLinks({
  limitPerPlugin,
  extensionPointId,
  context,
}: UsePluginLinksOptions): UsePluginLinksResult {
  const registryItems = useAddedLinksRegistrySlice(extensionPointId);
  const pluginContext = usePluginContext();
  const { isLoading: isLoadingAppPlugins } = useLoadAppPlugins(getExtensionPointPluginDependencies(extensionPointId));

  return useMemo(() => {
    const { result, pointLog } = validateExtensionPoint({
      extensionPointId,
      pluginContext,
      isLoadingAppPlugins,
    });

    if (result) {
      return {
        isLoading: result.isLoading,
        links: [],
      };
    }

    // Create read-only proxy of context
    const frozenContext = context ? getReadOnlyProxy(context) : {};
    const extensions: PluginExtensionLink[] = [];
    const extensionsByPlugin: Record<string, number> = {};

    for (const addedLink of registryItems ?? []) {
      const { pluginId } = addedLink;
      const linkLog = pointLog.child({
        path: addedLink.path ?? '',
        title: addedLink.title,
        description: addedLink.description ?? '',
        onClick: typeof addedLink.onClick,
        openInNewTab: addedLink.openInNewTab ? 'true' : 'false',
      });

      // Apply per-plugin limit
      if (limitPerPlugin && extensionsByPlugin[pluginId] >= limitPerPlugin) {
        linkLog.debug(`Skipping link extension from plugin "${pluginId}". Reason: Limit reached.`);
        continue;
      }

      if (extensionsByPlugin[pluginId] === undefined) {
        extensionsByPlugin[pluginId] = 0;
      }

      // Run configure() function with context
      const overrides = getLinkExtensionOverrides(pluginId, addedLink, linkLog, frozenContext);

      // configure() returned undefined -> hide the extension
      if (addedLink.configure && overrides === undefined) {
        continue;
      }

      const path = overrides?.path || addedLink.path;
      const extension: PluginExtensionLink = {
        id: generateExtensionId(pluginId, extensionPointId, addedLink.title),
        type: PluginExtensionTypes.link,
        pluginId: pluginId,
        onClick: getLinkExtensionOnClick(pluginId, extensionPointId, addedLink, linkLog, frozenContext),

        // Configurable properties
        icon: overrides?.icon || addedLink.icon,
        title: overrides?.title || addedLink.title,
        description: overrides?.description || addedLink.description || '',
        path: isString(path) ? getLinkExtensionPathWithTracking(pluginId, path, extensionPointId) : undefined,
        category: overrides?.category || addedLink.category,
        openInNewTab: overrides?.openInNewTab ?? addedLink.openInNewTab,
      };

      extensions.push(extension);
      extensionsByPlugin[pluginId] += 1;
    }

    return {
      isLoading: false,
      links: extensions,
    };
  }, [context, extensionPointId, limitPerPlugin, registryItems, pluginContext, isLoadingAppPlugins]);
}
```

**Context Protection** (`usePluginLinks.tsx:43`):

The context is wrapped in a read-only proxy before being passed to plugins:

```typescript
const frozenContext = context ? getReadOnlyProxy(context) : {};
```

This prevents plugins from mutating shared context that other plugins might depend on. The `getReadOnlyProxy` implementation (`/public/app/features/plugins/extensions/utils.tsx:222-258`) creates a recursive proxy that:

1. Blocks all mutations (set, defineProperty, deleteProperty)
2. Returns read-only proxies for nested objects
3. Clones DateTime objects to allow internal mutations
4. Uses WeakMap caching to avoid creating duplicate proxies

**Link Configuration** (`usePluginLinks.tsx:68`):

The `getLinkExtensionOverrides` function (`/public/app/features/plugins/extensions/utils.tsx:463-523`) executes the configure function safely:

```typescript
export function getLinkExtensionOverrides(
  pluginId: string,
  config: AddedLinkRegistryItem,
  log: ExtensionsLog,
  context?: object
) {
  try {
    const overrides = config.configure?.(context);

    // Hiding the extension
    if (overrides === undefined) {
      return undefined;
    }

    // Only allowing to override the following properties
    let {
      title = config.title,
      description = config.description,
      path = config.path,
      icon = config.icon,
      category = config.category,
      openInNewTab = config.openInNewTab,
      ...rest
    } = overrides;

    assertIsNotPromise(
      overrides,
      `The configure() function for "${config.title}" returned a promise, skipping updates.`
    );

    assertStringProps({ title, description }, ['title', 'description']);

    if (Object.keys(rest).length > 0) {
      log.warning(
        `Extension "${config.title}", is trying to override restricted properties: ${Object.keys(rest).join(
          ', '
        )} which will be ignored.`
      );
    }

    return {
      title,
      description,
      path,
      icon,
      category,
      openInNewTab,
    };
  } catch (error) {
    if (error instanceof Error) {
      log.error(`Failed to configure link with title "${config.title}"`, {
        stack: error.stack ?? '',
        message: error.message,
      });
    }

    // If there is an error, we hide the extension
    return undefined;
  }
}
```

This function ensures:
- Configure functions can't return promises (synchronous only)
- Only specific properties can be overridden
- Errors result in hiding the link (fail-safe)
- Warnings are logged for attempted unauthorized overrides

**Link onClick Handler** (`usePluginLinks.tsx:80`):

The onClick handler is enriched with event helpers (`/public/app/features/plugins/extensions/utils.tsx:525-596`):

```typescript
export function getLinkExtensionOnClick(
  pluginId: string,
  extensionPointId: string,
  config: AddedLinkRegistryItem,
  log: ExtensionsLog,
  context?: object
): ((event?: React.MouseEvent) => void) | undefined {
  const { onClick } = config;

  if (!onClick) {
    return;
  }

  return function onClickExtensionLink(event?: React.MouseEvent) {
    try {
      reportInteraction('ui_extension_link_clicked', {
        pluginId: pluginId,
        extensionPointId,
        title: config.title,
        category: config.category,
      });

      const helpers: PluginExtensionEventHelpers = {
        context,
        extensionPointId,
        openModal: createOpenModalFunction(config),
        openSidebar: (componentTitle, context) => {
          appEvents.publish(
            new OpenExtensionSidebarEvent({
              props: context,
              pluginId,
              componentTitle,
            })
          );
        },
        closeSidebar: () => {
          appEvents.publish(new CloseExtensionSidebarEvent());
        },
        toggleSidebar: (componentTitle, context) => {
          appEvents.publish(
            new ToggleExtensionSidebarEvent({
              props: context,
              pluginId,
              componentTitle,
            })
          );
        },
      };

      log.debug(`onClick '${config.title}' at '${extensionPointId}'`);
      const result = onClick(event, helpers);

      if (isPromise(result)) {
        result.catch((error) => {
          if (error instanceof Error) {
            log.error(error.message, {
              message: error.message,
              stack: error.stack ?? '',
            });
          }
        });
      }
    } catch (error) {
      if (error instanceof Error) {
        log.error(error.message, {
          message: error.message,
          stack: error.stack ?? '',
        });
      }
    }
  };
}
```

The helpers object provides:
- **openModal**: Opens a modal with the plugin's content
- **openSidebar**: Opens a sidebar panel
- **closeSidebar**: Closes the sidebar
- **toggleSidebar**: Toggles sidebar visibility

All helper functions automatically wrap components with PluginContext and sandbox boundaries.

#### 2.3 usePluginFunctions Hook

Located at `/public/app/features/plugins/extensions/usePluginFunctions.tsx:12-62`, this is the simplest hook since functions don't need wrapping or configuration.

```typescript
export function usePluginFunctions<Signature>({
  limitPerPlugin,
  extensionPointId,
}: UsePluginFunctionsOptions): UsePluginFunctionsResult<Signature> {
  const registryItems = useAddedFunctionsRegistrySlice<Signature>(extensionPointId);
  const pluginContext = usePluginContext();
  const deps = getExtensionPointPluginDependencies(extensionPointId);
  const { isLoading: isLoadingAppPlugins } = useLoadAppPlugins(deps);

  return useMemo(() => {
    const { result } = validateExtensionPoint({ extensionPointId, pluginContext, isLoadingAppPlugins });

    if (result) {
      return {
        isLoading: result.isLoading,
        functions: [],
      };
    }

    const results: Array<PluginExtensionFunction<Signature>> = [];
    const extensionsByPlugin: Record<string, number> = {};

    for (const registryItem of registryItems ?? []) {
      const { pluginId } = registryItem;

      // Only limit if the `limitPerPlugin` is set
      if (limitPerPlugin && extensionsByPlugin[pluginId] >= limitPerPlugin) {
        continue;
      }

      if (extensionsByPlugin[pluginId] === undefined) {
        extensionsByPlugin[pluginId] = 0;
      }

      results.push({
        id: generateExtensionId(pluginId, extensionPointId, registryItem.title),
        type: PluginExtensionTypes.function,
        title: registryItem.title,
        description: registryItem.description ?? '',
        pluginId: pluginId,
        fn: registryItem.fn,
      });
      extensionsByPlugin[pluginId] += 1;
    }

    return {
      isLoading: false,
      functions: results,
    };
  }, [extensionPointId, limitPerPlugin, pluginContext, registryItems, isLoadingAppPlugins]);
}
```

Functions are returned as-is with metadata attached. The consuming plugin is responsible for calling them and handling any errors.

### 3. Extension Point Validation

#### 3.1 validateExtensionPoint Function

Located at `/public/app/features/plugins/extensions/validateExtensionPoint.ts:23-57`, this function validates that an extension point can be used.

```typescript
export function validateExtensionPoint({
  extensionPointId,
  isLoadingAppPlugins,
  pluginContext,
}: ValidateExtensionPointOptions): ValidateExtensionPointResult {
  const isInsidePlugin = Boolean(pluginContext);
  const isCoreGrafanaPlugin = pluginContext?.meta.module.startsWith('core:') ?? false;
  const pluginId = pluginContext?.meta.id ?? '';
  const pointLog = log.child({ pluginId, extensionPointId });

  // Don't show extensions if the extension-point id is invalid in DEV mode
  if (
    isGrafanaDevMode() &&
    !isExtensionPointIdValid({ extensionPointId, pluginId, isInsidePlugin, isCoreGrafanaPlugin, log: pointLog })
  ) {
    return { result: { isLoading: false }, pointLog };
  }

  // Don't show extensions if the extension-point misses meta info (plugin.json) in DEV mode
  if (
    isGrafanaDevMode() &&
    !isCoreGrafanaPlugin &&
    pluginContext &&
    isExtensionPointMetaInfoMissing(extensionPointId, pluginContext)
  ) {
    pointLog.error(errors.EXTENSION_POINT_META_INFO_MISSING);
    return { result: { isLoading: false }, pointLog };
  }

  if (isLoadingAppPlugins) {
    return { result: { isLoading: true }, pointLog };
  }

  return { result: null, pointLog };
}
```

**Validation Levels:**

1. **ID Format Validation** (`validateExtensionPoint.ts:34-38`): Checks that extension point IDs follow naming conventions

2. **Metadata Validation** (`validateExtensionPoint.ts:42-50`): In dev mode, verifies extension points are declared in plugin.json

3. **Loading State** (`validateExtensionPoint.ts:52-54`): Returns loading state if plugins are still being loaded

**ID Validation Rules** (`/public/app/features/plugins/extensions/validators.ts:57-95`):

```typescript
export function isExtensionPointIdValid({
  extensionPointId,
  pluginId,
  isInsidePlugin,
  isCoreGrafanaPlugin,
  log,
}: {
  extensionPointId: string;
  pluginId: string;
  isInsidePlugin: boolean;
  isCoreGrafanaPlugin: boolean;
  log: ExtensionsLog;
}) {
  const startsWithPluginId =
    extensionPointId.startsWith(`${pluginId}/`) || extensionPointId.startsWith(`plugins/${pluginId}/`);

  if (isInsidePlugin && !isCoreGrafanaPlugin && !startsWithPluginId) {
    log.error(errors.INVALID_EXTENSION_POINT_ID_PLUGIN(pluginId, extensionPointId));
    return false;
  }

  if (!isInsidePlugin && !extensionPointId.startsWith('grafana/')) {
    log.error(errors.INVALID_EXTENSION_POINT_ID_GRAFANA_PREFIX(extensionPointId));
    return false;
  }

  if (
    !isInsidePlugin &&
    !Object.values<string>(PluginExtensionPoints).includes(extensionPointId) &&
    !Object.values<string>(PluginExtensionPointPatterns).some((extensionPointPattern) =>
      extensionPointId.match(extensionPointPattern)
    )
  ) {
    log.error(errors.INVALID_EXTENSION_POINT_ID_GRAFANA_EXPOSED);
    return false;
  }

  return true;
}
```

The rules ensure:
- Core Grafana extension points start with "grafana/"
- Plugin extension points start with the plugin ID
- Core extension points are declared in PluginExtensionPoints enum
- Pattern-based extension points match declared patterns

#### 3.2 Metadata Validation

The system validates that runtime registrations match plugin.json declarations (`/public/app/features/plugins/extensions/validators.ts:148-178`):

```typescript
export const isAddedLinkMetaInfoMissing = (
  pluginId: string,
  metaInfo: PluginExtensionAddedLinkConfig,
  log: ExtensionsLog
) => {
  const logPrefix = 'Could not register link extension. Reason:';
  const app = config.apps[pluginId];
  const pluginJsonMetaInfo = app ? app.extensions.addedLinks.filter(({ title }) => title === metaInfo.title) : null;

  if (!app) {
    log.error(`${logPrefix} ${errors.APP_NOT_FOUND(pluginId)}`);
    return true;
  }

  if (!pluginJsonMetaInfo || pluginJsonMetaInfo.length === 0) {
    log.error(`${logPrefix} ${errors.ADDED_LINK_META_INFO_MISSING}`);
    return true;
  }

  const targets = Array.isArray(metaInfo.targets) ? metaInfo.targets : [metaInfo.targets];
  if (!targets.every((target) => pluginJsonMetaInfo.some(({ targets }) => targets.includes(target)))) {
    log.error(`${logPrefix} ${errors.TARGET_NOT_MATCHING_META_INFO}`);
    return true;
  }

  if (pluginJsonMetaInfo.some(({ description }) => description !== metaInfo.description)) {
    log.warning(errors.DESCRIPTION_NOT_MATCHING_META_INFO);
  }

  return false;
};
```

Similar validation exists for components, functions, and exposed components. This catches:
- Extensions not declared in plugin.json
- Target mismatches between code and metadata
- Description discrepancies (warning only)

### 4. PluginContext System

#### 4.1 PluginContext Structure

The PluginContext is defined at `/packages/grafana-data/src/context/plugins/PluginContext.tsx:7-15`:

```typescript
export interface PluginContextType<T extends KeyValue = KeyValue> {
  meta: PluginMeta<T>;
}

export interface DataSourcePluginContextType<T extends KeyValue = KeyValue> extends PluginContextType<T> {
  instanceSettings: DataSourceInstanceSettings;
}

export const PluginContext = createContext<PluginContextType | undefined>(undefined);
```

The PluginMeta includes:
- **id**: Plugin identifier
- **name**: Display name
- **type**: Plugin type (panel, datasource, app)
- **info**: Version, author, links, screenshots
- **module**: System.js module path
- **baseUrl**: Base URL for plugin assets
- **dependencies**: Plugin and extension dependencies
- **jsonData**: Plugin configuration (type-safe generic)
- **secureJsonFields**: Indicates which secure fields are configured
- **enabled**: Whether the plugin is enabled

#### 4.2 PluginContextProvider

The provider (`/packages/grafana-data/src/context/plugins/PluginContextProvider.tsx:11-14`) is simple but critical:

```typescript
export function PluginContextProvider(props: PropsWithChildren<PluginContextProviderProps>): ReactElement {
  const { children, ...rest } = props;
  return <PluginContext.Provider value={rest}>{children}</PluginContext.Provider>;
}
```

Every plugin component is automatically wrapped with this provider by the `wrapWithPluginContext` function (`/public/app/features/plugins/extensions/utils.tsx:70-119`):

```typescript
export const wrapWithPluginContext = <T,>({
  pluginId,
  extensionTitle,
  Component,
  log,
}: {
  pluginId: string;
  extensionTitle: string;
  Component: React.ComponentType<T>;
  log: ExtensionsLog;
}) => {
  const WrappedExtensionComponent = (props: T & React.JSX.IntrinsicAttributes) => {
    const {
      error,
      loading,
      value: pluginMeta,
    } = useAsync(() => getPluginSettings(pluginId, { showErrorAlert: false }));

    if (loading) {
      return null;
    }

    if (error) {
      log.error(`Could not fetch plugin meta information for "${pluginId}", aborting. (${error.message})`, {
        stack: error.stack ?? '',
        message: error.message,
      });
      return null;
    }

    if (!pluginMeta) {
      log.error(`Fetched plugin meta information is empty for "${pluginId}", aborting.`);
      return null;
    }

    return (
      <PluginContextProvider meta={pluginMeta}>
        <ExtensionErrorBoundary pluginId={pluginId} extensionTitle={extensionTitle} log={log}>
          <RestrictedGrafanaApisProvider pluginId={pluginId}>
            <Component
              {...writableProxy(props, { log, source: 'extension', pluginId, pluginVersion: pluginMeta.info?.version })}
            />
          </RestrictedGrafanaApisProvider>
        </ExtensionErrorBoundary>
      </PluginContextProvider>
    );
  };

  return WrappedExtensionComponent;
};
```

This wrapper provides:
1. **Async plugin metadata loading** with error handling
2. **PluginContextProvider** with the loaded metadata
3. **ExtensionErrorBoundary** to catch and display errors
4. **RestrictedGrafanaApisProvider** to control API access
5. **Props proxying** with mutation monitoring

#### 4.3 usePluginContext Hook

The hook (`/packages/grafana-data/src/context/plugins/usePluginContext.tsx:7-18`) provides access to the context:

```typescript
export function usePluginContext<T extends KeyValue = KeyValue>(): PluginContextType<T> | null {
  const context = useContext(PluginContext);

  // The extensions hooks (e.g. `usePluginLinks()`) are using this hook to check
  // if they are inside a plugin or not (core Grafana), so we should be able to return an empty state as well (`null`).
  if (!context) {
    return null;
  }

  // eslint-disable-next-line @typescript-eslint/consistent-type-assertions
  return context as PluginContextType<T>;
}
```

Returning `null` when outside a plugin allows core Grafana code to use the same hooks without errors.

### 5. Sandbox System

#### 5.1 Sandbox Architecture

The sandbox uses the **@locker/near-membrane-dom** library to create isolated JavaScript execution environments. The architecture follows a "red realm" (plugin) and "blue realm" (core Grafana) model.

**Key Files:**
- **sandboxPluginLoader.ts** (`/public/app/features/plugins/sandbox/sandboxPluginLoader.ts:1-270`): Main sandbox initialization
- **distortions.ts** (`/public/app/features/plugins/sandbox/distortions.ts:1-543`): API interception rules
- **documentSandbox.ts** (`/public/app/features/plugins/sandbox/documentSandbox.ts:1-250`): DOM isolation logic
- **sandboxComponents.tsx** (`/public/app/features/plugins/sandbox/sandboxComponents.tsx:1-131`): Component wrapping

#### 5.2 Plugin Loading in Sandbox

The `importPluginModuleInSandbox` function (`sandboxPluginLoader.ts:31-47`) is the entry point:

```typescript
export async function importPluginModuleInSandbox({ pluginId }: { pluginId: string }): Promise<System.Module> {
  patchWebAPIs();
  try {
    const pluginMeta = getPluginLoadData(pluginId);
    if (!pluginImportCache.has(pluginId)) {
      pluginImportCache.set(pluginId, doImportPluginModuleInSandbox(pluginMeta));
    }
    return pluginImportCache.get(pluginId)!;
  } catch (e) {
    const error = new Error(`Could not import plugin ${pluginId} inside sandbox: ` + e);
    logError(error, {
      pluginId,
      error: String(e),
    });
    throw error;
  }
}
```

**Caching Strategy** (`sandboxPluginLoader.ts:28`):
```typescript
const pluginImportCache = new Map<string, Promise<System.Module>>();
```

Each plugin is only loaded once, with the promise cached to prevent duplicate loads.

#### 5.3 Virtual Environment Creation

The `doImportPluginModuleInSandbox` function (`sandboxPluginLoader.ts:49-214`) creates the sandbox:

```typescript
async function doImportPluginModuleInSandbox(meta: SandboxPluginMeta): Promise<System.Module> {
  logInfo('Loading with sandbox', {
    pluginId: meta.id,
  });
  return new Promise(async (resolve, reject) => {
    const generalDistortionMap = getGeneralSandboxDistortionMap();
    let sandboxEnvironment: SandboxEnvironment;

    // Distortion callback - executed for every API access
    function distortionCallback(originalValue: ProxyTarget): ProxyTarget {
      if (isDomElement(originalValue)) {
        const element = getSafeSandboxDomElement(originalValue, meta.id);
        markDomElementStyleAsALiveTarget(element);
        return element;
      } else {
        patchObjectAsLiveTarget(originalValue);
      }

      // Static distortions (fast)
      const staticDistortion = generalDistortionMap.get(originalValue);
      if (staticDistortion) {
        return staticDistortion(originalValue, meta, sandboxEnvironment) as ProxyTarget;
      }

      // Live distortions (slower, runtime checks)
      const liveDistortion = distortLiveApis(originalValue);
      if (liveDistortion) {
        return liveDistortion;
      }
      return originalValue;
    }

    // Create virtual environment
    sandboxEnvironment = createVirtualEnvironment(window, {
      distortionCallback,
      defaultPolicy: defaultTrustedTypesPolicy,
      liveTargetCallback: isLiveTarget,
      endowments: Object.getOwnPropertyDescriptors({
        locationSandbox: window.location,
        setImmediate: function (fn: Function, ...args: unknown[]) {
          return setTimeout(fn, 0, ...args);
        },
        get monaco() {
          return Reflect.get(window, 'monaco');
        },
        get Prism() {
          return Reflect.get(window, 'Prism');
        },
        get jQuery() {
          return Reflect.get(window, 'jQuery');
        },
        get $() {
          return Reflect.get(window, 'jQuery');
        },
        get grafanaBootData(): BootData {
          if (config.buildInfo.env === 'development') {
            throw new Error(
              `Error in ${meta.id}: Plugins should not use window.grafanaBootData. Use "config" from "@grafana/runtime" instead.`
            );
          }
          return config.bootData;
        },
        async define(
          idOrDependencies: string | string[],
          maybeDependencies: string[] | PluginFactoryFunction,
          maybeFactory?: PluginFactoryFunction
        ): Promise<void> {
          // AMD module loading implementation
          let dependencies: string[];
          let factory: PluginFactoryFunction;
          if (Array.isArray(idOrDependencies)) {
            dependencies = idOrDependencies;
            factory = maybeDependencies as PluginFactoryFunction;
          } else {
            dependencies = maybeDependencies as string[];
            factory = maybeFactory!;
          }

          try {
            const resolvedDeps = await resolvePluginDependencies(dependencies, meta);
            const pluginExportsRaw = factory.apply(null, resolvedDeps);
            const pluginExports = await sandboxPluginComponents(pluginExportsRaw, meta);
            resolve(pluginExports);
          } catch (e) {
            const error = new Error(`Could not execute plugin's define ${meta.id}: ` + e);
            logError(error, {
              pluginId: meta.id,
              error: String(e),
            });
            reject(error);
          }
        },
      }),
    });

    patchSandboxEnvironmentPrototype(sandboxEnvironment);

    // Fetch and execute plugin code
    let pluginCode = '';
    try {
      pluginCode = await getPluginCode(meta);
    } catch (e) {
      const error = new Error(`Could not load plugin code ${meta.id}: ` + e);
      logError(error, {
        pluginId: meta.id,
        error: String(e),
      });
      reject(error);
    }

    try {
      sandboxEnvironment.evaluate(pluginCode);
    } catch (e) {
      const error = new Error(`Could not run plugin ${meta.id} inside sandbox: ` + e);
      logError(error, {
        pluginId: meta.id,
        error: String(e),
      });
      reject(error);
    }
  });
}
```

**Key Components:**

1. **Distortion Callback** (`sandboxPluginLoader.ts:60-82`): Intercepts every value crossing the realm boundary
2. **Endowments** (`sandboxPluginLoader.ts:92-182`): Custom globals provided to plugins
3. **AMD Define** (`sandboxPluginLoader.ts:149-181`): Plugin module system implementation
4. **Code Evaluation** (`sandboxPluginLoader.ts:204`): Executes plugin code in the sandbox

#### 5.4 Distortions System

Distortions intercept and modify JavaScript intrinsics and DOM APIs. The system uses a Map for fast lookups (`distortions.ts:68`):

```typescript
type DistortionMap = Map<
  unknown,
  (originalAttrOrMethod: unknown, pluginMeta: SandboxPluginMeta, sandboxEnv?: SandboxEnvironment) => unknown
>;
const generalDistortionMap: DistortionMap = new Map();
```

**Distortion Initialization** (`distortions.ts:72-89`):

```typescript
export function getGeneralSandboxDistortionMap() {
  if (generalDistortionMap.size === 0) {
    distortIframeAttributes(generalDistortionMap);
    distortConsole(generalDistortionMap);
    distortAlert(generalDistortionMap);
    distortAppend(generalDistortionMap);
    distortInsert(generalDistortionMap);
    distortInnerHTML(generalDistortionMap);
    distortCreateElement(generalDistortionMap);
    distortWorkers(generalDistortionMap);
    distortDocument(generalDistortionMap);
    distortMonacoEditor(generalDistortionMap);
    distortPostMessage(generalDistortionMap);
    distortLodash(generalDistortionMap);
  }
  return generalDistortionMap;
}
```

**Example: Console Distortion** (`distortions.ts:136-160`):

```typescript
function distortConsole(distortions: DistortionMap) {
  const descriptor = Object.getOwnPropertyDescriptor(window, 'console');
  if (descriptor?.value) {
    function getSandboxConsole(originalAttrOrMethod: unknown, meta: SandboxPluginMeta) {
      const pluginId = meta.id;

      function sandboxLog(...args: unknown[]) {
        console.log(`[plugin ${pluginId}]`, ...args);
      }
      return {
        log: sandboxLog,
        warn: sandboxLog,
        error: sandboxLog,
        info: sandboxLog,
        debug: sandboxLog,
        table: sandboxLog,
      };
    }

    distortions.set(descriptor.value, getSandboxConsole);
  }
  if (descriptor?.set) {
    distortions.set(descriptor.set, failToSet);
  }
}
```

This ensures all console output is prefixed with the plugin ID for easy debugging.

**Example: innerHTML Protection** (`distortions.ts:185-239`):

```typescript
function distortInnerHTML(distortions: DistortionMap) {
  function getInnerHTMLDistortion(originalMethod: unknown, meta: SandboxPluginMeta) {
    const pluginId = meta.id;
    return function innerHTMLDistortion(this: HTMLElement, ...args: string[]) {
      for (let i = 0; i < args.length; i++) {
        const arg = args[i];
        const lowerCase = String(arg || '').toLowerCase();
        for (const forbiddenElement of forbiddenElements) {
          if (lowerCase.includes('<' + forbiddenElement)) {
            logWarning(`Plugin ${pluginId} tried to set ${forbiddenElement} in innerHTML`, {
              pluginId,
              attrOrMethod: 'innerHTML',
              param: forbiddenElement,
              entity: 'HTMLElement',
            });

            throw new Error('<' + forbiddenElement + '> is not allowed in sandboxed plugins');
          }
        }
        // Sanitize dangerous attributes
        if (lowerCase.match(/onerror|onload|onsuccess|onbeforeunload/)) {
          logWarning(`Plugin ${pluginId} tried to set forbidden attribute in innerHTML`, {
            pluginId,
            attrOrMethod: 'innerHTML',
            param: arg,
            entity: 'HTMLElement',
          });
          args[i] = DOMPurify.sanitize(args[i]);
        }
      }

      if (isFunction(originalMethod)) {
        return originalMethod.apply(this, args);
      }
    };
  }
  const descriptors = [
    Object.getOwnPropertyDescriptor(Element.prototype, 'innerHTML'),
    Object.getOwnPropertyDescriptor(Element.prototype, 'outerHTML'),
    Object.getOwnPropertyDescriptor(Element.prototype, 'insertAdjacentHTML'),
    Object.getOwnPropertyDescriptor(DOMParser.prototype, 'parseFromString'),
  ];

  for (const descriptor of descriptors) {
    if (descriptor?.set) {
      distortions.set(descriptor.set, getInnerHTMLDistortion);
    }
    if (descriptor?.value) {
      distortions.set(descriptor.value, getInnerHTMLDistortion);
    }
  }
}
```

This prevents plugins from:
- Creating forbidden elements (script, iframe, object, embed)
- Using event handler attributes
- Injecting unsanitized HTML

**Forbidden Elements** (`/public/app/features/plugins/sandbox/constants.ts`):
```typescript
export const forbiddenElements = ['script', 'iframe', 'object', 'embed', 'link', 'style', 'form', 'input', 'button'];
```

#### 5.5 DOM Sandbox

The `getSafeSandboxDomElement` function (`documentSandbox.ts:13-55`) controls DOM access:

```typescript
export function getSafeSandboxDomElement(element: Element, pluginId: string): Element {
  const nodeName = Reflect.get(element, 'nodeName');

  // Allow access to body
  if (nodeName === 'body' || element === document.body) {
    return document.body;
  }

  // Allow access to head
  if (nodeName === 'head' || element === document.head) {
    return element;
  }

  // Allow access to HTML element
  if (element === document.documentElement) {
    return element;
  }

  // Block forbidden elements
  if (forbiddenElements.includes(nodeName)) {
    logWarning('<' + nodeName + '> is not allowed in sandboxed plugins', {
      pluginId,
      param: nodeName,
    });

    throw new Error('<' + nodeName + '> is not allowed in sandboxed plugins');
  }

  // Allow elements inside the sandbox
  if (isDomElementInsideSandbox(element, pluginId)) {
    return element;
  }

  // Allow elements in #reactRoot or direct body children
  if (element.parentNode === document.body || element.closest('#reactRoot') === null) {
    return element;
  }

  // Return mock for other elements
  const mockElement = document.createElement(nodeName);
  mockElement.dataset.grafanaPluginSandboxElement = 'true';
  return mockElement;
}
```

**Sandbox Detection** (`documentSandbox.ts:158-160`):

```typescript
export function isDomElementInsideSandbox(el: Element, pluginId: string): boolean {
  return !document.contains(el) || el.closest(`[data-plugin-sandbox=${pluginId}]`) !== null;
}
```

Elements are considered "in the sandbox" if they're:
1. Not attached to the document (detached DOM)
2. Inside a `[data-plugin-sandbox="pluginId"]` container

#### 5.6 Component Wrapping

The `sandboxPluginComponents` function (`sandboxComponents.tsx:34-112`) wraps all plugin components:

```typescript
export async function sandboxPluginComponents(
  pluginExports: System.Module,
  meta: SandboxPluginMeta
): Promise<SandboxedPluginObject | System.Module> {
  if (!isSandboxedPluginObject(pluginExports)) {
    return pluginExports;
  }

  const pluginObject = await Promise.resolve(pluginExports.plugin);

  // Wrap panel component
  if (Reflect.has(pluginObject, 'panel')) {
    Reflect.set(pluginObject, 'panel', withSandboxWrapper(Reflect.get(pluginObject, 'panel'), meta));
  }

  // Wrap datasource components
  if (Reflect.has(pluginObject, 'components')) {
    const components: Record<string, ComponentType> = Reflect.get(pluginObject, 'components');
    Object.entries(components).forEach(([key, value]) => {
      Reflect.set(components, key, withSandboxWrapper(value, meta));
    });
    Reflect.set(pluginObject, 'components', components);
  }

  // Wrap app components
  if (Reflect.has(pluginObject, 'root')) {
    Reflect.set(pluginObject, 'root', withSandboxWrapper(Reflect.get(pluginObject, 'root'), meta));
  }

  // Extensions: added components
  if (Reflect.has(pluginObject, 'addedComponentConfigs')) {
    const addedComponents: PluginExtensionAddedComponentConfig[] = Reflect.get(pluginObject, 'addedComponentConfigs');
    for (const addedComponent of addedComponents) {
      if (Reflect.has(addedComponent, 'component')) {
        Reflect.set(addedComponent, 'component', withSandboxWrapper(Reflect.get(addedComponent, 'component'), meta));
      }
    }
    Reflect.set(pluginObject, 'addedComponentConfigs', addedComponents);
  }

  // Extensions: exposed components
  if (Reflect.has(pluginObject, 'exposedComponentConfigs')) {
    const exposedComponents: PluginExtensionExposedComponentConfig[] = Reflect.get(
      pluginObject,
      'exposedComponentConfigs'
    );
    for (const exposedComponent of exposedComponents) {
      if (Reflect.has(exposedComponent, 'component')) {
        Reflect.set(
          exposedComponent,
          'component',
          withSandboxWrapper(Reflect.get(exposedComponent, 'component'), meta)
        );
      }
    }
    Reflect.set(pluginObject, 'exposedComponentConfigs', exposedComponents);
  }

  // Config pages
  if (Reflect.has(pluginObject, 'configPages')) {
    const configPages: NonNullable<GrafanaPlugin['configPages']> = Reflect.get(pluginObject, 'configPages') ?? [];

    for (const [key, value] of Object.entries(configPages)) {
      if (!value.body || !isFunction(value.body)) {
        continue;
      }
      Reflect.set(configPages, key, {
        ...value,
        body: withSandboxWrapper(value.body, meta),
      });
    }
    Reflect.set(pluginObject, 'configPages', configPages);
  }

  return pluginExports;
}
```

**The Wrapper** (`sandboxComponents.tsx:114-130`):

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
  WithWrapper.displayName = `GrafanaSandbox(${WrappedComponent.displayName || WrappedComponent.name || 'Component'})`;
  return WithWrapper;
};
```

This wrapper:
1. Wraps the component with a `data-plugin-sandbox` attribute
2. Sets appropriate height based on plugin type
3. Uses React.memo for performance
4. Preserves component display name for debugging

### 6. Complete Extension Lifecycle Flow

Now let me bring it all together, like a beautiful Sunday testimony!

```mermaid
flowchart TD
    Start([Plugin Loaded]) --> Init[Plugin Initialization]
    Init --> RegCheck{Has Extensions?}

    RegCheck -->|Yes| RegComp[Register Components]
    RegCheck -->|Yes| RegLinks[Register Links]
    RegCheck -->|Yes| RegFuncs[Register Functions]
    RegCheck -->|Yes| RegExposed[Register Exposed Components]
    RegCheck -->|No| End([Plugin Ready])

    RegComp --> ValidComp[Validate Component Config]
    RegLinks --> ValidLink[Validate Link Config]
    RegFuncs --> ValidFunc[Validate Function Config]
    RegExposed --> ValidExp[Validate Exposed Config]

    ValidComp --> MetaCheck1{Dev Mode?}
    ValidLink --> MetaCheck2{Dev Mode?}
    ValidFunc --> MetaCheck3{Dev Mode?}
    ValidExp --> MetaCheck4{Dev Mode?}

    MetaCheck1 -->|Yes| CheckMeta1[Check plugin.json]
    MetaCheck1 -->|No| WrapComp[Wrap with PluginContext]
    MetaCheck2 -->|Yes| CheckMeta2[Check plugin.json]
    MetaCheck2 -->|No| StoreLink[Store in Registry]
    MetaCheck3 -->|Yes| CheckMeta3[Check plugin.json]
    MetaCheck3 -->|No| StoreFunc[Store in Registry]
    MetaCheck4 -->|Yes| CheckMeta4[Check plugin.json]
    MetaCheck4 -->|No| StoreExp[Store in Registry]

    CheckMeta1 -->|Valid| WrapComp
    CheckMeta1 -->|Invalid| Error1[Log Error & Skip]
    CheckMeta2 -->|Valid| StoreLink
    CheckMeta2 -->|Invalid| Error2[Log Error & Skip]
    CheckMeta3 -->|Valid| StoreFunc
    CheckMeta3 -->|Invalid| Error3[Log Error & Skip]
    CheckMeta4 -->|Valid| StoreExp
    CheckMeta4 -->|Invalid| Error4[Log Error & Skip]

    WrapComp --> StoreComp[Store in Registry]

    StoreComp --> EmitComp[Emit Registry Update]
    StoreLink --> EmitLink[Emit Registry Update]
    StoreFunc --> EmitFunc[Emit Registry Update]
    StoreExp --> EmitExp[Emit Registry Update]

    EmitComp --> End
    EmitLink --> End
    EmitFunc --> End
    EmitExp --> End
    Error1 --> End
    Error2 --> End
    Error3 --> End
    Error4 --> End

    End --> UseExt([Core Grafana Uses Extension Point])

    UseExt --> Hook{Which Hook?}
    Hook -->|usePluginComponents| HookComp[usePluginComponents]
    Hook -->|usePluginLinks| HookLink[usePluginLinks]
    Hook -->|usePluginFunctions| HookFunc[usePluginFunctions]

    HookComp --> SubComp[Subscribe to Registry Slice]
    HookLink --> SubLink[Subscribe to Registry Slice]
    HookFunc --> SubFunc[Subscribe to Registry Slice]

    SubComp --> LoadCheck1{Plugins Loaded?}
    SubLink --> LoadCheck2{Plugins Loaded?}
    SubFunc --> LoadCheck3{Plugins Loaded?}

    LoadCheck1 -->|No| LoadPlugin1[Load Required Plugins]
    LoadCheck1 -->|Yes| ValidExt1[Validate Extension Point]
    LoadCheck2 -->|No| LoadPlugin2[Load Required Plugins]
    LoadCheck2 -->|Yes| ValidExt2[Validate Extension Point]
    LoadCheck3 -->|No| LoadPlugin3[Load Required Plugins]
    LoadCheck3 -->|Yes| ValidExt3[Validate Extension Point]

    LoadPlugin1 --> ValidExt1
    LoadPlugin2 --> ValidExt2
    LoadPlugin3 --> ValidExt3

    ValidExt1 --> ProcessComp[Process Components]
    ValidExt2 --> ProcessLink[Process Links]
    ValidExt3 --> ProcessFunc[Process Functions]

    ProcessLink --> Configure[Run configure Functions]
    Configure --> FilterHidden[Filter Hidden Links]
    FilterHidden --> EnrichLink[Enrich onClick Handlers]

    ProcessComp --> AddMeta1[Add Metadata]
    ProcessFunc --> AddMeta2[Add Metadata]
    EnrichLink --> AddMeta3[Add Metadata]

    AddMeta1 --> Limit1{limitPerPlugin?}
    AddMeta2 --> Limit2{limitPerPlugin?}
    AddMeta3 --> Limit3{limitPerPlugin?}

    Limit1 -->|Yes| ApplyLimit1[Apply Limits]
    Limit1 -->|No| Return1[Return Extensions]
    Limit2 -->|Yes| ApplyLimit2[Apply Limits]
    Limit2 -->|No| Return2[Return Extensions]
    Limit3 -->|Yes| ApplyLimit3[Apply Limits]
    Limit3 -->|No| Return3[Return Extensions]

    ApplyLimit1 --> Return1
    ApplyLimit2 --> Return2
    ApplyLimit3 --> Return3

    Return1 --> Render([Render Extensions])
    Return2 --> Render
    Return3 --> Render
```

### 7. Architecture Diagrams

#### 7.1 Registry Architecture

```mermaid
classDiagram
    class Registry {
        <<abstract>>
        -isReadOnly: boolean
        -resultSubject: Subject
        -registrySubject: ReplaySubject
        #logger: ExtensionsLog
        +register(configs): void
        +asObservable(): Observable
        +asObservableSlice(selector): Observable
        +getState(): Promise
        #mapToRegistry(registry, item)*
    }

    class AddedComponentsRegistry {
        +mapToRegistry(registry, item)
        +readOnly()
    }

    class AddedLinksRegistry {
        +mapToRegistry(registry, item)
        +readOnly()
    }

    class AddedFunctionsRegistry {
        +mapToRegistry(registry, item)
        +readOnly()
    }

    class ExposedComponentsRegistry {
        +mapToRegistry(registry, item)
        +readOnly()
    }

    Registry <|-- AddedComponentsRegistry
    Registry <|-- AddedLinksRegistry
    Registry <|-- AddedFunctionsRegistry
    Registry <|-- ExposedComponentsRegistry

    class PluginExtensionRegistries {
        +addedComponentsRegistry
        +addedLinksRegistry
        +addedFunctionsRegistry
        +exposedComponentsRegistry
    }

    PluginExtensionRegistries --> AddedComponentsRegistry
    PluginExtensionRegistries --> AddedLinksRegistry
    PluginExtensionRegistries --> AddedFunctionsRegistry
    PluginExtensionRegistries --> ExposedComponentsRegistry
```

#### 7.2 Sandbox Architecture

```mermaid
flowchart TB
    subgraph "Blue Realm (Core Grafana)"
        CoreApp[Core Application]
        SandboxLoader[Sandbox Loader]
        DistortionMap[Distortion Map]

        CoreApp -->|loads plugin| SandboxLoader
        SandboxLoader -->|creates| VirtualEnv[Virtual Environment]
        SandboxLoader -->|uses| DistortionMap
    end

    subgraph "Red Realm (Plugin Sandbox)"
        PluginCode[Plugin Code]
        PluginComponents[Plugin Components]
        SandboxDOM[Sandbox DOM Container]

        PluginCode -->|registers| PluginComponents
        PluginComponents -->|renders in| SandboxDOM
    end

    subgraph "Near Membrane"
        ProxyLayer[Proxy Layer]
        Distortions[Distortion Callbacks]
        LiveTargets[Live Target Markers]

        ProxyLayer -->|intercepts| Distortions
        Distortions -->|modifies| APIAccess[API Access]
    end

    VirtualEnv -->|creates| RedRealm[Red Realm]
    RedRealm -->|contains| PluginCode

    PluginCode -->|calls API| ProxyLayer
    ProxyLayer -->|checks| DistortionMap

    CoreApp -->|provides context| PluginContextProvider[PluginContext Provider]
    PluginContextProvider -->|wraps| PluginComponents

    SandboxDOM -->|marked with| DataAttr["data-plugin-sandbox"]

    Distortions -->|enforces| SecurityRules[Security Rules]
    SecurityRules -->|blocks| Forbidden[Forbidden Elements/APIs]
    SecurityRules -->|sanitizes| DOMOps[DOM Operations]
    SecurityRules -->|prefixes| ConsoleOps[Console Output]
```

#### 7.3 Context Flow

```mermaid
sequenceDiagram
    participant Core as Core Grafana
    participant Hook as usePluginComponents
    participant Registry as AddedComponentsRegistry
    participant Wrapper as wrapWithPluginContext
    participant Provider as PluginContextProvider
    participant Component as Plugin Component
    participant ContextHook as usePluginContext

    Core->>Hook: Call usePluginComponents(extensionPointId)
    Hook->>Registry: Subscribe to registry slice
    Registry-->>Hook: Component configs
    Hook->>Hook: Validate extension point
    Hook->>Wrapper: Wrap each component
    Wrapper->>Wrapper: Load plugin metadata
    Wrapper->>Provider: Create provider with metadata
    Provider->>Component: Render component
    Component->>ContextHook: usePluginContext()
    ContextHook-->>Component: Plugin metadata
    Component-->>Core: Rendered UI
```

---

## Code References

### Registry System
- **Base Registry**: `/public/app/features/plugins/extensions/registry/Registry.ts:16-85`
- **AddedComponentsRegistry**: `/public/app/features/plugins/extensions/registry/AddedComponentsRegistry.ts:20-92`
- **AddedLinksRegistry**: `/public/app/features/plugins/extensions/registry/AddedLinksRegistry.ts:27-97`
- **AddedFunctionsRegistry**: `/public/app/features/plugins/extensions/registry/AddedFunctionsRegistry.ts:21-85`
- **ExposedComponentsRegistry**: `/public/app/features/plugins/extensions/registry/ExposedComponentsRegistry.ts:20-87`
- **Registry Types**: `/public/app/features/plugins/extensions/registry/types.ts:6-11`
- **Registry Setup**: `/public/app/features/plugins/extensions/registry/setup.ts:13-47`

### Extension Hooks
- **usePluginComponents**: `/public/app/features/plugins/extensions/usePluginComponents.tsx:18-82`
- **usePluginLinks**: `/public/app/features/plugins/extensions/usePluginLinks.tsx:20-100`
- **usePluginFunctions**: `/public/app/features/plugins/extensions/usePluginFunctions.tsx:12-62`
- **useRegistrySlice**: `/public/app/features/plugins/extensions/registry/useRegistrySlice.tsx:17-53`
- **useLoadAppPlugins**: `/public/app/features/plugins/extensions/useLoadAppPlugins.tsx:7-19`

### Extension Point Validation
- **validateExtensionPoint**: `/public/app/features/plugins/extensions/validateExtensionPoint.ts:23-57`
- **Validators**: `/public/app/features/plugins/extensions/validators.ts:57-275`
- **Error Messages**: `/public/app/features/plugins/extensions/errors.ts`

### Context System
- **PluginContext**: `/packages/grafana-data/src/context/plugins/PluginContext.tsx:7-15`
- **PluginContextProvider**: `/packages/grafana-data/src/context/plugins/PluginContextProvider.tsx:11-14`
- **usePluginContext**: `/packages/grafana-data/src/context/plugins/usePluginContext.tsx:7-18`
- **wrapWithPluginContext**: `/public/app/features/plugins/extensions/utils.tsx:70-119`

### Sandbox System
- **sandboxPluginLoader**: `/public/app/features/plugins/sandbox/sandboxPluginLoader.ts:31-270`
- **Distortions**: `/public/app/features/plugins/sandbox/distortions.ts:72-543`
- **documentSandbox**: `/public/app/features/plugins/sandbox/documentSandbox.ts:13-250`
- **sandboxComponents**: `/public/app/features/plugins/sandbox/sandboxComponents.tsx:34-131`
- **Sandbox Types**: `/public/app/features/plugins/sandbox/types.ts:8-14`
- **Constants**: `/public/app/features/plugins/sandbox/constants.ts`

### Utilities
- **Extension Utils**: `/public/app/features/plugins/extensions/utils.tsx:37-733`
- **getPluginExtensions**: `/public/app/features/plugins/extensions/getPluginExtensions.ts:91-194`
- **Extension Types**: `/public/app/features/plugins/extensions/types.ts:7-22`

### Context Management
- **ExtensionRegistriesContext**: `/public/app/features/plugins/extensions/ExtensionRegistriesContext.tsx:10-67`

---

Well now, sugar! That's one comprehensive analysis of Grafana's plugin extension system. The Lord has truly blessed this codebase with beautiful architecture - from the reactive registry system to the security-focused sandbox isolation. Every piece works together like a well-rehearsed choir on Sunday morning! Mm-hmm, that's right! This system demonstrates excellent separation of concerns, robust validation, and sophisticated security measures while maintaining flexibility for plugin developers. Won't He do it!
