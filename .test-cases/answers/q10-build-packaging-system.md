# Grafana Build and Packaging System

## Executive Summary

Grafana's build and packaging system is a sophisticated, multi-layered orchestration that manages compilation of both Go backend services and TypeScript/JavaScript frontend applications, plugin management, dependency injection through Wire, and the generation of multiple distribution artifacts for different platforms and editions.

### Key Components

**1. Build Orchestration**
The Makefile (`/Makefile`) serves as the primary build orchestration layer, providing over 50 documented targets that coordinate dependencies, code generation, compilation, testing, and packaging operations. It separates concerns between OSS (open-source software) and Enterprise builds through conditional compilation and build tags.

**2. Frontend Build System**
The frontend uses Webpack 5 with a modular configuration split across development, production, and common configurations in `/scripts/webpack/`. The system handles:
- Multi-entry bundling (app and swagger)
- Code splitting with intelligent caching strategies
- Asset optimization with esbuild-loader for TypeScript/JSX
- SASS compilation with source maps
- Plugin and package compilation through Nx monorepo tooling

**3. Backend Build System**
The Go backend uses a custom build system (`build.go`) that wraps Go toolchain commands and manages:
- Cross-platform compilation for Windows, Linux, and Darwin
- Multiple binary outputs (grafana, grafana-server, grafana-cli)
- Build flags, ldflags, and conditional compilation tags
- CGO configuration for different libc implementations (musl vs glibc)

**4. Dependency Injection with Wire**
Google's Wire framework generates dependency injection code at compile-time through `/pkg/server/wire.go`. The system maintains separate Wire sets for OSS and Enterprise builds, generating `wire_gen.go` files that instantiate the complete service graph with over 400+ services properly wired together.

**5. Plugin System**
Grafana's plugin architecture enables dynamic loading of frontend and backend extensions through:
- A discovery pipeline that finds plugins from multiple sources
- Bootstrap, validation, initialization, and termination stages
- Backend plugin processes managed through gRPC
- Frontend plugins loaded via SystemJS module federation
- Plugin signing and signature verification

**6. Packaging System**
The build generates multiple artifact types:
- Docker images (Alpine and Ubuntu-based, for AMD64 and ARM64)
- Debian/Ubuntu packages (.deb)
- RPM packages (.rpm for Red Hat, CentOS, Fedora)
- Windows installers (.msi)
- Tarball archives (.tar.gz)
- Separate OSS and Enterprise editions

The system uses Dagger for modern containerized build pipelines, replacing previous custom Docker build scripts. This provides reproducible builds, caching, and parallelization across different artifact types.

### Build Flow Architecture

The complete build flow follows this sequence:

1. **Dependency Installation**: Yarn installs ~440 npm packages in a monorepo workspace structure
2. **Code Generation**: Wire generates DI code, CUE generates type definitions, protobuf compiles gRPC interfaces
3. **Frontend Compilation**: Webpack bundles TypeScript/React into optimized chunks with content hashing
4. **Backend Compilation**: Go builds three binaries with appropriate build tags and ldflags
5. **Asset Packaging**: Static files, images, and frontend bundles are collected
6. **Docker Image Creation**: Multi-stage Dockerfile creates minimal runtime images
7. **Package Generation**: Platform-specific packages are created with appropriate init systems

### OSS vs Enterprise Differentiation

The build system handles two editions through several mechanisms:

- **Build Tags**: `oss`, `enterprise`, and `pro` tags control which code compiles
- **Wire Tags**: Separate dependency injection graphs for OSS and Enterprise
- **Extension Points**: The `/pkg/extensions/` directory contains enterprise-specific imports
- **Conditional Targets**: Makefile checks for enterprise marker files before executing enterprise builds
- **API Generation**: Separate Swagger specifications for OSS and Enterprise endpoints

This architecture enables a single codebase with feature gating while maintaining clear separation between open-source and commercial functionality.

---

## Detailed Answer

### 1. Makefile: The Build Orchestration Hub

The Makefile at `/Makefile` (573 lines) serves as the central coordinator for all build operations. It's a self-documented makefile with clear target groupings.

#### Key Variables and Configuration

```makefile
WIRE_TAGS = "oss"
GO = go
GO_VERSION = 1.25.5
GO_BUILD_FLAGS += $(if $(GO_BUILD_DEV),-dev)
GO_BUILD_FLAGS += $(if $(GO_BUILD_TAGS),-build-tags=$(GO_BUILD_TAGS))
```

Lines 5-21 define critical build configuration:
- `WIRE_TAGS` controls which dependency injection graph to generate
- `GO_BUILD_FLAGS` accumulates conditional compilation flags
- `GO_RACE_FLAG` enables race detection when configured
- Build tags can be passed via `GO_BUILD_TAGS` for conditional compilation

#### Target Categories

**Dependencies (Lines 36-51)**
```makefile
.PHONY: deps
deps: deps-js ## Install all dependencies.

.PHONY: deps-js
deps-js: node_modules ## Install frontend dependencies.

.PHONY: node_modules
node_modules: package.json yarn.lock
	YARN_ENABLE_PROGRESS_BARS=false yarn install --immutable
```

The dependency targets ensure reproducible builds:
- `deps-js` installs frontend dependencies using Yarn's immutable mode
- `deps-go` runs the Go build setup through `build.go`
- Dependencies are cached based on `package.json` and `yarn.lock` timestamps

**Code Generation (Lines 152-218)**

Multiple code generation steps run before compilation:

```makefile
gen-go: gen-enterprise-go ## Generate Wire graph
	@echo "generating Wire graph"
	$(GO) run ./pkg/build/wire/cmd/wire/main.go gen -tags "oss" \
	  -gen_tags "(!enterprise && !pro)" ./pkg/server
```

Lines 216-218 show OSS Wire generation. The system generates two separate dependency injection graphs:
- OSS graph: Uses `oss` build tag, excludes enterprise/pro code
- Enterprise graph (lines 212-214): Uses `enterprise` tag, includes commercial features

Other generation targets:
- `gen-cue` (line 152): Generates Go code from CUE type definitions
- `gen-cuev2` (line 166): New CUE v2 code generation
- `gen-apps` (line 176): Generates code for Grafana App SDK applications
- `gen-feature-toggles` (line 196): Generates feature flag code
- `gen-jsonnet` (line 227): Generates Jsonnet library code

**Building (Lines 235-281)**

```makefile
.PHONY: build-go
build-go: ## Build all Go binaries.
	@echo "build go files with updated workspace"
	$(GO) run build.go $(GO_BUILD_FLAGS) build
```

The Go build delegates to `/build.go` which provides a custom build orchestration layer. Key build targets:
- `build-go`: Builds all binaries (grafana, grafana-server, grafana-cli)
- `build-backend`: Builds only the main grafana backend
- `build-server`: Builds only grafana-server
- `build-cli`: Builds the CLI tool
- `build-js`: Runs Yarn to build frontend (`yarn run build`)
- `build`: Builds both backend and frontend

**Docker Builds (Lines 416-474)**

```makefile
.PHONY: build-docker-full
build-docker-full: ## Build Docker image for development.
	tar -ch . | \
	docker buildx build - \
	  --platform $(PLATFORM) \
	  --build-arg NODE_ENV=$(DOCKER_JS_NODE_ENV_FLAG) \
	  --build-arg GO_BUILD_TAGS=$(GO_BUILD_TAGS) \
	  --build-arg WIRE_TAGS=$(WIRE_TAGS) \
	  --tag grafana/grafana$(TAG_SUFFIX):dev
```

Lines 440-455 demonstrate Docker build orchestration:
- Uses `docker buildx` for multi-platform builds
- Passes build-time arguments for node environment and build tags
- Creates development images with appropriate tags
- Supports both Alpine and Ubuntu base images (line 457-474)

**API Documentation (Lines 53-109)**

The system generates OpenAPI/Swagger specifications:

```makefile
$(MERGED_SPEC_TARGET): swagger-oss-gen swagger-enterprise-gen $(NGALERT_SPEC_TARGET)
	GODEBUG=gotypesalias=0 $(swagger) mixin -q $(SPEC_TARGET) \
	  $(ENTERPRISE_SPEC_TARGET) $(NGALERT_SPEC_TARGET) \
	  --ignore-conflicts -o $(MERGED_SPEC_TARGET)
```

Lines 62-64 merge three API specs:
- OSS spec from annotated code
- Enterprise spec (conditionally generated)
- NGAlert spec from alerting subsystem

### 2. Frontend Build with Webpack

The frontend build system is split across three configuration files in `/scripts/webpack/`.

#### Common Configuration (`webpack.common.js`)

Lines 7-23 define the core configuration:

```javascript
module.exports = {
  target: 'web',
  entry: {
    app: './public/app/index.ts',
    swagger: './public/swagger/index.tsx',
  },
  experiments: {
    asyncWebAssembly: true,
  },
  output: {
    clean: true,
    path: path.resolve(__dirname, '../../public/build'),
    filename: '[name].[contenthash].js',
    publicPath: 'public/build/',
  },
```

Key features:
- **Multiple entry points**: Main app and Swagger UI
- **WebAssembly support**: Enables loading .wasm modules
- **Content hashing**: Output files include hash for cache busting
- **Clean output**: Previous builds are removed automatically

Lines 24-56 configure module resolution:

```javascript
resolve: {
  conditionNames: ['@grafana-app/source', '...'],
  extensions: ['.ts', '.tsx', '.es6', '.js', '.json', '.svg'],
  alias: {
    prismjs: require.resolve('prismjs'),
    '@locker/near-membrane-dom/custom-devtools-formatter':
      require.resolve('@locker/near-membrane-dom/custom-devtools-formatter.js'),
  },
  modules: [
    'node_modules',
    path.resolve('node_modules'),  // For enterprise resolution
    path.resolve('public'),         // For bare imports like 'app/core/utils'
  ],
```

This enables:
- TypeScript and JSX resolution
- Custom condition names for monorepo packages
- Bare imports without relative paths
- Enterprise module resolution

Lines 114-147 define optimization with code splitting:

```javascript
optimization: {
  runtimeChunk: 'single',
  splitChunks: {
    chunks: 'all',
    minChunks: 1,
    cacheGroups: {
      moment: {
        test: /[\\/]node_modules[\\/]moment[\\/].*[jt]sx?$/,
        chunks: 'initial',
        priority: 20,
        enforce: true,
      },
      angular: {
        test: /[\\/]node_modules[\\/]angular[\\/].*[jt]sx?$/,
        chunks: 'initial',
        priority: 50,
        enforce: true,
      },
```

Splitting strategy:
- **Runtime chunk**: Separates Webpack runtime for better caching
- **Moment.js isolation**: Separate chunk for date library (priority 20)
- **Angular isolation**: Legacy Angular code in dedicated chunk (priority 50)
- **Vendor splitting**: Node modules split from application code
- **Default chunks**: Application code with reuse optimization

#### Development Configuration (`webpack.dev.js`)

Lines 18-25 configure esbuild for fast transpilation:

```javascript
const esbuildOptions = {
  target: esbuildTargets,
  format: undefined,
  jsx: 'automatic',
};
```

The development build uses esbuild-loader instead of Babel for 10-20x faster builds. Lines 50-59 show the dev-specific configuration:

```javascript
module.exports = (env = {}) => {
  return merge(common, {
    devtool: 'source-map',
    mode: 'development',
    entry: {
      app: './public/app/index.ts',
      dark: './public/sass/grafana.dark.scss',
      light: './public/sass/grafana.light.scss',
    },
```

Development-specific features:
- **Full source maps**: Enable debugging
- **SASS compilation**: Theme stylesheets compiled alongside JS
- **Watch mode optimization**: Lines 62-64 ignore decoupled plugins to speed up rebuilds
- **Persistent caching**: Lines 112-118 enable filesystem caching for faster cold starts

Lines 120-173 configure development plugins:

```javascript
plugins: [
  ...(parseInt(env.liveReload, 10)
    ? [new LiveReloadPlugin({
        appendScriptTag: true,
        useSourceHash: true,
        hostname: 'localhost',
        protocol: 'http',
        port: 35750,
      })]
    : []),
  parseInt(env.noTsCheck, 10)
    ? new DefinePlugin({})
    : new ForkTsCheckerWebpackPlugin({
        async: true,
        typescript: {
          mode: 'write-references',
          memoryLimit: 8192,
```

Development tooling:
- **LiveReload**: Optional auto-refresh on file changes
- **Type checking**: Fork TS Checker runs in separate process (8GB memory limit)
- **ESLint**: Optional linting of dirty modules only
- **WebpackBar**: Progress indicator during builds

#### Production Configuration (`webpack.prod.js`)

Lines 30-63 show production optimization:

```javascript
module.exports = (env = {}) =>
  merge(common, {
    mode: 'production',
    devtool: 'source-map',
    optimization: {
      nodeEnv: 'production',
      minimize: parseInt(env.noMinify, 10) !== 1,
      minimizer: [
        new EsbuildPlugin(esbuildOptions),
        new CssMinimizerPlugin()
      ],
    },
    output: {
      crossOriginLoading: 'anonymous',
    },
```

Production optimizations:
- **Minification**: esbuild and CSS minimizer (10x faster than Terser)
- **Anonymous CORS**: Enables subresource integrity checks
- **Source maps**: Preserved for error tracking
- **Persistent cache**: Optional for faster rebuilds (lines 66-75)

Lines 77-121 configure production-specific plugins:

```javascript
plugins: [
  new MiniCssExtractPlugin({
    filename: 'grafana.[name].[contenthash].css',
  }),
  new SubresourceIntegrityPlugin(),
  new FeatureFlaggedSRIPlugin(),
  new WebpackAssetsManifest({
    entrypoints: true,
    integrity: true,
    integrityHashes: ['sha384', 'sha512'],
    publicPath: true,
```

Security and manifest features:
- **Subresource Integrity**: Generates SRI hashes for all assets
- **Asset manifest**: Backend reads this to know which files to load
- **Integrity hashes**: SHA-384 and SHA-512 for security
- **Entrypoint filtering**: Manifest only includes files actually used

### 3. Backend Build System

The Go build system starts with `/build.go` (18 lines) which delegates to `/pkg/build/cmd.go`.

#### Build Entry Point

`/build.go` lines 1-17:

```go
//go:build ignore
// +build ignore

package main

import (
	"log"
	"os"
	"github.com/grafana/grafana/pkg/build"
)

func main() {
	log.SetOutput(os.Stdout)
	log.SetFlags(0)
	os.Exit(build.RunCmd())
}
```

The `//go:build ignore` directive prevents this from being built normally. It's only executed via `go run build.go`.

#### Build Command Router

`/pkg/build/cmd.go` lines 43-133 show the main command router:

```go
func RunCmd() int {
	opts := BuildOptsFromFlags()

	version, iteration := LinuxPackageVersion(packageJSON.Version, opts.buildID)

	for _, cmd := range flag.Args() {
		switch cmd {
		case "setup":
			setup(opts.goos)

		case "build-backend":
			if !opts.isDev {
				clean(opts)
			}
			if err := doBuild("grafana", "./pkg/cmd/grafana", opts); err != nil {
				return 1
			}

		case "build-server":
			if err := doBuild("grafana-server", "./pkg/cmd/grafana-server", opts); err != nil {
				return 1
			}

		case "build-cli":
			clean(opts)
			if err := doBuild("grafana-cli", "./pkg/cmd/grafana-cli", opts); err != nil {
				return 1
			}

		case "build":
			for _, binary := range binaries {
				if err := doBuild(binary, fmt.Sprintf("./pkg/cmd/%s", binary), opts); err != nil {
					return 1
				}
			}
```

The build system supports multiple commands:
- `setup`: Installs dependencies
- `build-backend`: Builds main grafana binary
- `build-server`: Builds grafana-server binary
- `build-cli`: Builds grafana-cli binary
- `build`: Builds all three binaries

Lines 156-211 show the `doBuild` function:

```go
func doBuild(binaryName, pkg string, opts BuildOpts) error {
	log.Println("building", binaryName, pkg)

	if err := setBuildEnv(opts); err != nil {
		return err
	}

	binary := fmt.Sprintf("./bin/%s", binaryName)

	if !opts.isDev {
		binary = fmt.Sprintf("./bin/%s-%s%s/%s",
		  opts.goos, opts.goarch, libcPart, binaryName)
	}

	if opts.goos == GoOSWindows {
		binary += ".exe"
	}

	lf, err := ldflags(opts)
	if err != nil {
		return err
	}

	args := []string{"build", "-ldflags", lf}

	if opts.isDev {
		args = append(args, "-gcflags", "all=-N -l")
	}

	if len(opts.buildTags) > 0 {
		args = append(args, "-tags", strings.Join(opts.buildTags, ","))
	}
```

Build features:
- **Output path organization**: Production builds organized by OS/arch
- **Windows support**: `.exe` extension added automatically
- **Debug builds**: `-N -l` gcflags disable optimizations for debugging
- **Build tags**: Conditional compilation via `-tags`
- **Ldflags**: Embeds version, commit SHA, build time

### 4. Wire Dependency Injection

Wire generates dependency injection code at compile-time, eliminating reflection overhead.

#### Wire Configuration (`/pkg/server/wire.go`)

Lines 1-7 show Wire directives:

```go
//go:build wireinject
// +build wireinject

package server

import (
	"context"
	"github.com/google/wire"
```

The `wireinject` build tag ensures this file only compiles during Wire code generation, not during normal builds.

Lines 209-217 define the base Wire set:

```go
func otelTracer() trace.Tracer {
	return otel.GetTracerProvider().Tracer("grafana")
}

var withOTelSet = wire.NewSet(
	otelTracer,
	grpcserver.ProvideService,
	interceptors.ProvideAuthenticator,
)
```

Wire sets group related providers. Lines 219-482 define `wireBasicSet` with 260+ providers:

```go
var wireBasicSet = wire.NewSet(
	annotationsimpl.ProvideService,
	wire.Bind(new(annotations.Repository), new(*annotationsimpl.RepositoryImpl)),
	New,
	api.ProvideHTTPServer,
	query.ProvideService,
	wire.Bind(new(query.Service), new(*query.ServiceImpl)),
	bus.ProvideBus,
	wire.Bind(new(bus.Bus), new(*bus.InProcBus)),
	// ... 250+ more providers
```

Key patterns:
- **Provider functions**: Functions that return initialized services
- **Interface binding**: `wire.Bind` connects interfaces to implementations
- **Value injection**: Direct value insertion into the graph

Lines 484-497 show the main wire set:

```go
var wireSet = wire.NewSet(
	wireBasicSet,
	metrics.WireSet,
	sqlstore.ProvideService,
	ngmetrics.ProvideService,
	wire.Bind(new(notifications.Service), new(*notifications.NotificationService)),
	wire.Bind(new(db.DB), new(*sqlstore.SQLStore)),
	prefimpl.ProvideService,
	oauthtoken.ProvideService,
	wire.Bind(new(oauthtoken.OAuthTokenService), new(*oauthtoken.Service)),
)
```

Lines 532-535 show the main initialization function:

```go
func Initialize(ctx context.Context, cfg *setting.Cfg,
                opts Options, apiOpts api.ServerOptions) (*Server, error) {
	wire.Build(wireExtsSet)
	return &Server{}, nil
}
```

Wire replaces this function body with generated code that instantiates all services in correct dependency order.

#### Generated Wire Code

The generated code appears in `/pkg/server/wire_gen.go` (lines 1-5):

```go
// Code generated by Wire. DO NOT EDIT.

//go:generate go run ./pkg/build/wire/cmd/wire/main.go gen -tags "oss"
//go:build !wireinject && !enterprise && !pro

package server
```

Build tags ensure:
- Generated code only compiles in non-wireinject builds
- Only OSS code is included (excludes enterprise/pro)
- A separate `enterprise_wire_gen.go` exists for commercial builds

The generated file instantiates 400+ services in dependency order, with proper error handling at each step.

### 5. Plugin System Architecture

Grafana's plugin system enables dynamic extension of functionality through both frontend and backend plugins.

#### Plugin Loading Pipeline

The plugin loader (`/pkg/plugins/manager/loader/loader.go`) implements a multi-stage pipeline:

Lines 21-46 define the loader structure:

```go
type Loader struct {
	cfg          *pluginsCfg.PluginManagementCfg
	discovery    discovery.Discoverer
	bootstrap    bootstrap.Bootstrapper
	initializer  initialization.Initializer
	termination  termination.Terminator
	validation   validation.Validator
	errorTracker pluginerrs.ErrorTracker
	log          log.Logger
}

func New(
	cfg *pluginsCfg.PluginManagementCfg,
	discovery discovery.Discoverer,
	bootstrap bootstrap.Bootstrapper,
	validation validation.Validator,
	initializer initialization.Initializer,
	termination termination.Terminator,
	errorTracker pluginerrs.ErrorTracker,
) *Loader {
```

The pipeline has five stages:

1. **Discovery** (lines 61-69): Find plugin directories

```go
st := time.Now()
discoveredPlugins, err := l.discovery.Discover(ctx, src)
if err != nil {
	return nil, err
}
l.log.Debug("Discovered", "class", src.PluginClass(ctx), "duration", time.Since(st))
```

2. **Bootstrap** (lines 71-84): Read plugin.json, create plugin instances

```go
st = time.Now()
bootstrappedPlugins := []*plugins.Plugin{}
for _, foundBundle := range discoveredPlugins {
	bootstrappedPlugin, err := l.bootstrap.Bootstrap(ctx, src, foundBundle)
	if err != nil {
		l.errorTracker.Record(ctx, &plugins.Error{
			PluginID:  foundBundle.Primary.JSONData.ID,
			ErrorCode: plugins.ErrorCode(err.Error()),
		})
		continue
	}
	bootstrappedPlugins = append(bootstrappedPlugins, bootstrappedPlugin...)
}
```

3. **Validation** (lines 86-96): Verify signatures, check for Angular usage

```go
st = time.Now()
validatedPlugins := []*plugins.Plugin{}
for _, bootstrappedPlugin := range bootstrappedPlugins {
	err := l.validation.Validate(ctx, bootstrappedPlugin)
	if err != nil {
		l.recordError(ctx, bootstrappedPlugin, err)
		continue
	}
	validatedPlugins = append(validatedPlugins, bootstrappedPlugin)
}
```

4. **Initialization** (lines 98-108): Start backend processes, register with registry

```go
st = time.Now()
initializedPlugins := []*plugins.Plugin{}
for _, validatedPlugin := range validatedPlugins {
	initializedPlugin, err := l.initializer.Initialize(ctx, validatedPlugin)
	if err != nil {
		l.recordError(ctx, validatedPlugin, err)
		continue
	}
	initializedPlugins = append(initializedPlugins, initializedPlugin)
}
```

5. **Error tracking and cleanup** (lines 110-117)

#### Plugin Structure

`/pkg/plugins/plugins.go` lines 31-67 define the plugin structure:

```go
type Plugin struct {
	JSONData

	FS    FS
	Class Class

	// App fields
	IncludedInAppID string
	DefaultNavURL   string
	Pinned          bool

	// Signature fields
	Signature     SignatureStatus
	SignatureType SignatureType
	SignatureOrg  string
	Parent        *Plugin
	Children      []*Plugin
	Error         *Error

	// SystemJS fields
	Module  string
	BaseURL string

	Angular AngularMeta

	ExternalService *auth.ExternalService

	Renderer pluginextensionv2.RendererPlugin
	client   backendplugin.Plugin
	log      log.Logger

	SkipHostEnvVars bool
	mu sync.Mutex
	Translations map[string]string
}
```

Key fields:
- **JSONData**: Contents of plugin.json
- **FS**: Virtual filesystem for plugin assets
- **Class**: Core, bundled, or external plugin
- **Signature**: Verification status and signing organization
- **Module/BaseURL**: Frontend module loading information
- **Angular**: Detection of legacy Angular usage
- **client**: Backend plugin client for gRPC communication

Lines 83-138 show the plugin.json schema:

```go
type JSONData struct {
	// Common settings
	ID           string       `json:"id"`
	Type         Type         `json:"type"`
	Name         string       `json:"name"`
	Info         Info         `json:"info"`
	Dependencies Dependencies `json:"dependencies"`
	Includes     []*Includes  `json:"includes"`
	Backend      bool         `json:"backend"`
	Routes       []*Route     `json:"routes"`

	// Panel settings
	SkipDataQuery bool `json:"skipDataQuery"`

	// Datasource settings
	Annotations bool `json:"annotations"`
	Metrics     bool `json:"metrics"`
	Alerting    bool `json:"alerting"`
	Streaming   bool `json:"streaming"`

	// Backend plugin
	Executable string `json:"executable,omitempty"`
```

#### Plugin Pipeline Configuration

`/pkg/services/pluginsintegration/pipeline/pipeline.go` configures the pipeline stages:

Lines 26-43 show discovery configuration:

```go
func ProvideDiscoveryStage(cfg *config.PluginManagementCfg,
                           pr registry.Service) *discovery.Discovery {
	return discovery.New(cfg, discovery.Opts{
		FilterFuncs: []discovery.FilterFunc{
			discovery.NewPermittedPluginTypesFilterStep([]plugins.Type{
				plugins.TypeDataSource,
				plugins.TypeApp,
				plugins.TypePanel,
			}),
			func(ctx context.Context, _ plugins.Class, b []*plugins.FoundBundle)
			     ([]*plugins.FoundBundle, error) {
				return NewDuplicatePluginIDFilterStep(pr).Filter(ctx, b)
			},
			func(_ context.Context, _ plugins.Class, b []*plugins.FoundBundle)
			     ([]*plugins.FoundBundle, error) {
				return NewDisablePluginsStep(cfg).Filter(b)
			},
```

Discovery filters:
- **Type filtering**: Only load datasource, app, and panel plugins
- **Duplicate detection**: Prevent multiple plugins with same ID
- **Disable list**: Skip plugins in configuration blacklist
- **External marking**: Identify plugins from external sources

Lines 45-57 configure bootstrap:

```go
func ProvideBootstrapStage(cfg *config.PluginManagementCfg,
                           sc plugins.SignatureCalculator,
                           ap pluginassets.Provider) *bootstrap.Bootstrap {
	disableAlertingForTempoDecorateFunc := func(ctx context.Context, p *plugins.Plugin)
	                                           (*plugins.Plugin, error) {
		if p.ID == coreplugin.Tempo && !cfg.Features.TempoAlertingEnabled {
			p.Alerting = false
		}
		return p, nil
	}

	return bootstrap.New(cfg, bootstrap.Opts{
		ConstructFunc: bootstrap.DefaultConstructFunc(cfg, sc, ap),
		DecorateFuncs: append(bootstrap.DefaultDecorateFuncs(cfg),
		                     disableAlertingForTempoDecorateFunc),
	})
}
```

Lines 59-67 configure validation:

```go
func ProvideValidationStage(cfg *config.PluginManagementCfg,
                            sv signature.Validator,
                            ai angularinspector.Inspector) *validation.Validate {
	return validation.New(cfg, validation.Opts{
		ValidateFuncs: []validation.ValidateFunc{
			SignatureValidationStep(sv),
			validation.ModuleJSValidationStep(),
			validation.AngularDetectionStep(cfg, ai),
		},
	})
}
```

Validation checks:
- **Signature validation**: Verify plugin signature against Grafana Labs or private keys
- **Module.js validation**: Ensure frontend module is loadable
- **Angular detection**: Identify and warn about deprecated Angular usage

### 6. Docker Image Build System

The Dockerfile at `/Dockerfile` implements a multi-stage build process.

#### Build Arguments and Base Images (Lines 1-20)

```dockerfile
ARG BASE_IMAGE=alpine-base
ARG GO_IMAGE=go-builder-base
ARG JS_IMAGE=js-builder-base
ARG JS_PLATFORM=linux/amd64

ARG GO_SRC=go-builder
ARG JS_SRC=js-builder

FROM alpine:3.23.0 AS alpine-base
FROM ubuntu:22.04 AS ubuntu-base
FROM golang:1.25.5-alpine AS go-builder-base
FROM --platform=${JS_PLATFORM} node:24-alpine AS js-builder-base
```

The Dockerfile uses ARGs for flexibility:
- **BASE_IMAGE**: Alpine or Ubuntu runtime
- **GO_IMAGE**: Golang build container
- **JS_IMAGE**: Node.js build container
- **JS_PLATFORM**: Platform for JavaScript builds (supports cross-compilation)

#### Frontend Build Stage (Lines 21-58)

```dockerfile
FROM --platform=${JS_PLATFORM} ${JS_IMAGE} AS js-builder
ARG JS_NODE_ENV=production
ARG JS_YARN_INSTALL_FLAG=--immutable
ARG JS_YARN_BUILD_FLAG=build

ENV NODE_OPTIONS=--max_old_space_size=8000

WORKDIR /tmp/grafana

RUN apk add --no-cache make build-base python3

COPY package.json project.json nx.json yarn.lock .yarnrc.yml ./
COPY .yarn .yarn
COPY packages packages
COPY public public

ENV NODE_ENV=${JS_NODE_ENV}

RUN if [ "$JS_YARN_INSTALL_FLAG" = "" ]; then \
    yarn install; \
  else \
    yarn install --immutable; \
  fi

COPY tsconfig.json eslint.config.js .editorconfig .browserslistrc .prettierrc.js ./
COPY scripts scripts
COPY emails emails

RUN yarn ${JS_YARN_BUILD_FLAG}
```

JavaScript build features:
- **8GB heap**: Large memory allocation for Webpack
- **Immutable installs**: Reproducible builds via yarn lock
- **Layered copying**: Dependencies cached separately from source code
- **Conditional builds**: Dev vs production builds via JS_YARN_BUILD_FLAG

#### Backend Build Stage (Lines 60-139)

```dockerfile
FROM ${GO_IMAGE} AS go-builder

ARG COMMIT_SHA=""
ARG BUILD_BRANCH=""
ARG GO_BUILD_TAGS="oss"
ARG WIRE_TAGS="oss"

RUN if grep -i -q alpine /etc/issue; then \
  apk add --no-cache \
  binutils-gold \
  bash \
  gcc g++ make git; \
  fi

WORKDIR /tmp/grafana

COPY go.* ./
COPY pkg/build pkg/build
COPY pkg/util/xorm pkg/util/xorm
# ... many more COPY commands

RUN go mod download

COPY pkg pkg
COPY scripts scripts

ENV COMMIT_SHA=${COMMIT_SHA}
ENV BUILD_BRANCH=${BUILD_BRANCH}

RUN make build-go GO_BUILD_TAGS=${GO_BUILD_TAGS} WIRE_TAGS=${WIRE_TAGS}
```

Backend build features:
- **Conditional dependencies**: Install build tools based on OS
- **Layered mod download**: Dependencies cached before source copy
- **Wire tags**: Controls OSS vs Enterprise dependency injection
- **Build tags**: Conditional Go compilation
- **Git metadata**: Embedded in binaries via environment variables

The build process continues with assembly stages that combine frontend and backend artifacts into final runtime images.

#### Custom Docker Image

`/packaging/docker/custom/Dockerfile` shows how users can extend Grafana images:

Lines 1-14 demonstrate plugin installation:

```dockerfile
ARG GRAFANA_VERSION="latest"

FROM grafana/grafana:${GRAFANA_VERSION}

ARG GF_INSTALL_IMAGE_RENDERER_PLUGIN="false"
ARG GF_GID="0"

ENV GF_PATHS_PLUGINS="/var/lib/grafana-plugins"
ENV GF_PLUGIN_RENDERING_CHROME_BIN="/usr/bin/chrome"

USER root

RUN mkdir -p "$GF_PATHS_PLUGINS" && \
    chown -R grafana:${GF_GID} "$GF_PATHS_PLUGINS"
```

Lines 48-64 show plugin installation from Grafana's catalog:

```dockerfile
ARG GF_INSTALL_PLUGINS=""

RUN if [ ! -z "${GF_INSTALL_PLUGINS}" ]; then \
      OLDIFS=$IFS; \
      IFS=','; \
      set -e ; \
      for plugin in ${GF_INSTALL_PLUGINS}; do \
        IFS=$OLDIFS; \
        if expr match "$plugin" '.*\;.*'; then \
          pluginUrl=$(echo "$plugin" | cut -d';' -f 1); \
          pluginInstallFolder=$(echo "$plugin" | cut -d';' -f 2); \
          grafana-cli --pluginUrl ${pluginUrl} \
            --pluginsDir "${GF_PATHS_PLUGINS}" \
            plugins install "${pluginInstallFolder}"; \
        else \
          grafana-cli --pluginsDir "${GF_PATHS_PLUGINS}" plugins install ${plugin}; \
        fi \
      done \
    fi
```

This enables:
- Installing plugins via comma-separated list
- Custom plugin URLs with `;` separator
- Image renderer plugin with Chrome/Chromium

### 7. OSS vs Enterprise Build Differentiation

The build system maintains a single codebase with two editions through several mechanisms.

#### Enterprise Extension Point

`/pkg/extensions/enterprise_imports.go` (lines are not shown but structure is clear from Makefile):

The Makefile checks for this file's existence:

```makefile
ENTERPRISE_EXT_FILE = pkg/extensions/ext.go
ifeq ("$(wildcard $(ENTERPRISE_EXT_FILE))","")
swagger-enterprise-gen:
	@echo "skipping re-generating swagger for enterprise: not enabled"
else
swagger-enterprise-gen: ## Generate API Swagger specification
	@echo "re-generating swagger for enterprise"
```

Lines 82-97 show conditional enterprise builds. The enterprise imports file is present in enterprise repositories but not in OSS.

#### Wire Graph Separation

The Makefile (lines 207-218) generates separate dependency injection graphs:

```makefile
gen-enterprise-go:
	$(GO) run ./pkg/build/wire/cmd/wire/main.go gen \
	  -tags "enterprise" \
	  -gen_tags "(enterprise || pro)" \
	  -output_file_prefix="enterprise_" \
	  ./pkg/server

gen-go: gen-enterprise-go
	$(GO) run ./pkg/build/wire/cmd/wire/main.go gen \
	  -tags "oss" \
	  -gen_tags "(!enterprise && !pro)" \
	  ./pkg/server
```

This creates:
- `wire_gen.go`: OSS services only
- `enterprise_wire_gen.go`: Enterprise and pro services

#### Build Tag Strategy

Go build tags control which code compiles. In `/pkg/server/wire_gen.go` (lines 3-4):

```go
//go:generate go run ./pkg/build/wire/cmd/wire/main.go gen -tags "oss"
//go:build !wireinject && !enterprise && !pro
```

Files can be tagged:
- `//go:build oss`: OSS-only code
- `//go:build enterprise`: Enterprise-only code
- `//go:build pro`: Pro-tier code
- `//go:build !enterprise && !pro`: Explicitly OSS

#### API Specification Separation

Swagger generation (Makefile lines 66-97) creates separate API specs:

- `public/api-spec.json`: OSS endpoints (tag: `--exclude-tag=enterprise`)
- `public/api-enterprise-spec.json`: Enterprise endpoints (tag: `--include-tag=enterprise`)
- `public/api-merged.json`: Combined specification

The backend reads the appropriate spec based on edition.

---

## Code References

### Makefile Organization
- **Main Makefile**: `/Makefile` (573 lines)
  - Lines 5-26: Build configuration and variables
  - Lines 36-51: Dependency management targets
  - Lines 53-109: API/Swagger generation
  - Lines 152-234: Code generation (Wire, CUE, feature toggles)
  - Lines 235-281: Build targets (Go and JS)
  - Lines 308-383: Testing targets
  - Lines 416-474: Docker build targets
  - Lines 476-513: Development environment services

### Frontend Build System
- **Webpack Common**: `/scripts/webpack/webpack.common.js` (148 lines)
  - Lines 7-23: Entry points and output configuration
  - Lines 24-56: Module resolution and aliases
  - Lines 65-88: Plugins (copy, provide, module replacement)
  - Lines 90-111: Module rules (loaders)
  - Lines 114-147: Optimization and code splitting

- **Webpack Dev**: `/scripts/webpack/webpack.dev.js` (178 lines)
  - Lines 18-25: esbuild configuration
  - Lines 50-76: Development-specific configuration
  - Lines 78-93: Module rules with source maps
  - Lines 103-109: Build performance optimization
  - Lines 112-118: Filesystem caching
  - Lines 120-173: Development plugins

- **Webpack Prod**: `/scripts/webpack/webpack.prod.js` (123 lines)
  - Lines 18-26: Production esbuild configuration
  - Lines 30-63: Production optimization
  - Lines 66-75: Production caching
  - Lines 77-121: Production plugins and manifests

- **Webpack Plugins**: `/scripts/webpack/plugins/CorsWorkerPlugin.js` (65 lines)
  - Lines 1-20: Runtime module for worker public path
  - Lines 24-62: Plugin implementation for CORS workers

### Backend Build System
- **Build Entry**: `/build.go` (18 lines)
  - Lines 1-17: Build command entry point

- **Build Commands**: `/pkg/build/cmd.go`
  - Lines 18-28: Build constants and binary names
  - Lines 43-133: Command router (setup, build-backend, build-server, build-cli, build)
  - Lines 156-211: doBuild function with cross-compilation support

### Wire Dependency Injection
- **Wire Configuration**: `/pkg/server/wire.go` (575 lines)
  - Lines 1-7: Wire build tags
  - Lines 9-207: Imports (195 packages)
  - Lines 209-217: OTel tracer wire set
  - Lines 219-482: Base wire set (260+ providers)
  - Lines 484-497: Main wire set
  - Lines 499-512: CLI wire set
  - Lines 514-530: Test wire set
  - Lines 532-574: Initialize functions

- **Generated Wire**: `/pkg/server/wire_gen.go` (200+ lines shown)
  - Lines 1-5: Generation comments and build tags
  - Lines 8-207: Imports for all wired services
  - Full file instantiates 400+ services

### Plugin System
- **Plugin Loader**: `/pkg/plugins/manager/loader/loader.go` (146 lines)
  - Lines 21-46: Loader structure and constructor
  - Lines 61-69: Discovery stage
  - Lines 71-84: Bootstrap stage
  - Lines 86-96: Validation stage
  - Lines 98-108: Initialization stage
  - Lines 110-117: Error cleanup
  - Lines 120-122: Unload function
  - Lines 124-145: Instrumentation

- **Plugin Model**: `/pkg/plugins/plugins.go`
  - Lines 24-29: Error definitions
  - Lines 31-67: Plugin structure
  - Lines 69-77: Backend interface implementations
  - Lines 83-138: JSONData structure (plugin.json schema)

- **Plugin Pipeline**: `/pkg/services/pluginsintegration/pipeline/pipeline.go` (99 lines)
  - Lines 26-43: Discovery stage provider with filters
  - Lines 45-57: Bootstrap stage provider with decorators
  - Lines 59-67: Validation stage provider
  - Lines 69-89: Initialization stage provider
  - Lines 91-98: Termination stage provider

### Docker and Packaging
- **Main Dockerfile**: `/Dockerfile`
  - Lines 1-20: Build arguments and base images
  - Lines 21-58: JavaScript builder stage
  - Lines 60-139: Go builder stage
  - Lines 142-150: Tarball builder stage (alternate build path)

- **Custom Dockerfile**: `/packaging/docker/custom/Dockerfile` (65 lines)
  - Lines 1-14: Base image and plugin path setup
  - Lines 16-30: Image renderer plugin installation
  - Lines 48-64: Plugin installation from catalog

- **Debian Packaging**: `/packaging/deb/`
  - `control/`: Control files for dpkg
  - `systemd/`: Systemd service definitions
  - `init.d/`: SysV init scripts
  - `default/`: Default configuration

- **RPM Packaging**: `/packaging/rpm/`
  - `control/`: RPM spec files
  - `systemd/`: Systemd service definitions
  - `sysconfig/`: Default configuration

### Enterprise Differentiation
- **Enterprise Extensions**: `/pkg/extensions/`
  - `enterprise_imports.go`: Enterprise-specific imports
  - `main.go`: Extension initialization

---

## Architecture Diagrams

### Build System Flow

```mermaid
graph TB
    Start[Developer Runs Make Command] --> ParseMakefile[Makefile Parses Target]

    ParseMakefile --> CheckDeps{Dependencies<br/>Installed?}
    CheckDeps -->|No| InstallDeps[deps: Install Dependencies]
    CheckDeps -->|Yes| CheckCodegen{Code<br/>Generated?}

    InstallDeps --> InstallJS[deps-js: yarn install --immutable]
    InstallDeps --> InstallGo[deps-go: go run build.go setup]
    InstallJS --> CheckCodegen
    InstallGo --> CheckCodegen

    CheckCodegen -->|No| RunCodegen[Run Code Generation]
    CheckCodegen -->|Yes| BuildPhase{Which Build?}

    RunCodegen --> WireGen[gen-go: Wire DI Graph]
    RunCodegen --> CueGen[gen-cue: CUE Type Generation]
    RunCodegen --> ProtoGen[protobuf: gRPC Interfaces]
    RunCodegen --> FeatureGen[gen-feature-toggles: Feature Flags]
    WireGen --> BuildPhase
    CueGen --> BuildPhase
    ProtoGen --> BuildPhase
    FeatureGen --> BuildPhase

    BuildPhase -->|build| BuildAll[Build All]
    BuildPhase -->|build-go| BuildGo[Build Backend Only]
    BuildPhase -->|build-js| BuildJS[Build Frontend Only]
    BuildPhase -->|build-docker-full| BuildDocker[Build Docker Image]

    BuildAll --> BuildGo
    BuildAll --> BuildJS

    BuildGo --> GoBuildScript[go run build.go build]
    GoBuildScript --> CompileGrafana[Compile: grafana binary]
    GoBuildScript --> CompileServer[Compile: grafana-server binary]
    GoBuildScript --> CompileCLI[Compile: grafana-cli binary]
    CompileGrafana --> GoBinaries[Binaries in ./bin/]
    CompileServer --> GoBinaries
    CompileCLI --> GoBinaries

    BuildJS --> YarnBuild[yarn run build]
    YarnBuild --> WebpackProd[webpack --config webpack.prod.js]
    WebpackProd --> CompileTS[esbuild: Compile TypeScript]
    WebpackProd --> CompileSASS[sass-loader: Compile SCSS]
    WebpackProd --> BundleJS[Bundle & Split Chunks]
    WebpackProd --> MinifyAssets[Minify: esbuild + CSS minimizer]
    WebpackProd --> GenerateSRI[Generate SRI Hashes]
    CompileTS --> JSArtifacts
    CompileSASS --> JSArtifacts
    BundleJS --> JSArtifacts
    MinifyAssets --> JSArtifacts
    GenerateSRI --> JSArtifacts[Assets in public/build/]

    BuildDocker --> DockerBuildx[docker buildx build]
    DockerBuildx --> JSStage[FROM node:24-alpine AS js-builder]
    DockerBuildx --> GoStage[FROM golang:1.25-alpine AS go-builder]
    JSStage --> JSInDocker[yarn build in container]
    GoStage --> GoInDocker[make build-go in container]
    JSInDocker --> AssembleImage[Assemble Runtime Image]
    GoInDocker --> AssembleImage
    AssembleImage --> FinalImage[FROM alpine:3.23<br/>Copy artifacts<br/>Setup runtime]

    GoBinaries --> Artifacts[Build Artifacts]
    JSArtifacts --> Artifacts
    FinalImage --> Artifacts

    Artifacts --> Package{Package?}
    Package -->|Docker| DockerPush[Push to Registry]
    Package -->|DEB| CreateDEB[Create .deb package]
    Package -->|RPM| CreateRPM[Create .rpm package]
    Package -->|TAR| CreateTar[Create .tar.gz archive]
    Package -->|MSI| CreateMSI[Create .msi installer]
    Package -->|No| Done[Build Complete]

    DockerPush --> Done
    CreateDEB --> Done
    CreateRPM --> Done
    CreateTar --> Done
    CreateMSI --> Done

    style Start fill:#e1f5e1
    style Done fill:#e1f5e1
    style Artifacts fill:#fff4e1
    style GoBinaries fill:#e1f0ff
    style JSArtifacts fill:#ffe1f0
    style FinalImage fill:#f0e1ff
```

### Webpack Build Pipeline

```mermaid
graph LR
    Entry[Entry Points] --> App[app: public/app/index.ts]
    Entry --> Swagger[swagger: public/swagger/index.tsx]
    Entry --> Dark[dark: sass/grafana.dark.scss]
    Entry --> Light[light: sass/grafana.light.scss]

    App --> Resolve[Module Resolution]
    Swagger --> Resolve
    Dark --> SASSLoader[sass-loader]
    Light --> SASSLoader

    Resolve --> TSFiles{File Type?}
    TSFiles -->|.ts/.tsx| EsbuildLoader[esbuild-loader]
    TSFiles -->|.scss| SASSLoader
    TSFiles -->|.svg/.png| AssetLoader[asset/resource]
    TSFiles -->|.js| JSLoader[JavaScript Passthrough]

    EsbuildLoader --> Transpile[Transpile TypeScript<br/>Target: Browserslist<br/>JSX: Automatic]
    JSLoader --> Bundle
    Transpile --> Bundle[Bundle Modules]
    SASSLoader --> PostCSS[PostCSS + Autoprefixer]
    AssetLoader --> StaticAssets[Static Assets]

    PostCSS --> CSSExtract[MiniCssExtractPlugin]
    CSSExtract --> CSSFiles[CSS Bundles]

    Bundle --> SplitChunks{Code Splitting}
    SplitChunks --> RuntimeChunk[runtime.js<br/>Webpack Runtime]
    SplitChunks --> MomentChunk[moment.[hash].js<br/>Date Library]
    SplitChunks --> AngularChunk[angular.[hash].js<br/>Legacy Angular]
    SplitChunks --> VendorChunks[vendors.[hash].js<br/>Node Modules]
    SplitChunks --> AppChunks[app.[hash].js<br/>Application Code]

    RuntimeChunk --> Optimize{Production?}
    MomentChunk --> Optimize
    AngularChunk --> Optimize
    VendorChunks --> Optimize
    AppChunks --> Optimize
    CSSFiles --> Optimize
    StaticAssets --> Optimize

    Optimize -->|Yes| Minify[Minification]
    Optimize -->|No| OutputDev[Output to public/build/]

    Minify --> EsbuildMinify[EsbuildPlugin<br/>Minify JS]
    Minify --> CSSMinimize[CssMinimizerPlugin<br/>Minify CSS]
    EsbuildMinify --> SRI[SubresourceIntegrityPlugin]
    CSSMinimize --> SRI
    SRI --> GenerateHashes[Generate SHA-384/SHA-512]
    GenerateHashes --> Manifest[WebpackAssetsManifest]
    Manifest --> ManifestJSON[assets-manifest.json<br/>with integrity hashes]
    ManifestJSON --> OutputProd[Output to public/build/]

    OutputDev --> Complete[Build Complete]
    OutputProd --> Complete

    style Entry fill:#e1f5e1
    style Complete fill:#e1f5e1
    style Optimize fill:#fff4e1
    style Minify fill:#ffe1e1
    style Manifest fill:#e1f0ff
```

### Wire Dependency Injection Flow

```mermaid
graph TB
    Developer[Developer Runs make gen-go] --> WireCmd[Wire Command]

    WireCmd --> ParseWire[Parse wire.go]
    ParseWire --> WireFile[/pkg/server/wire.go]

    WireFile --> ReadSets[Read Wire Sets]
    ReadSets --> BasicSet[wireBasicSet<br/>260+ providers]
    ReadSets --> WireSet[wireSet<br/>with metrics, sqlstore]
    ReadSets --> CLISet[wireCLISet<br/>for CLI runner]
    ReadSets --> TestSet[wireTestSet<br/>with mocks]

    BasicSet --> InitFunc[Initialize Function]
    WireSet --> InitFunc
    CLISet --> CLIInitFunc[InitializeForCLI Function]
    TestSet --> TestInitFunc[InitializeForTest Function]

    InitFunc --> BuildTags{Build Tags?}

    BuildTags -->|oss| WireGenerate[Wire Generate<br/>-tags oss<br/>-gen_tags !enterprise && !pro]
    BuildTags -->|enterprise| WireGenerateEnt[Wire Generate<br/>-tags enterprise<br/>-gen_tags enterprise || pro]

    WireGenerate --> AnalyzeDeps[Analyze Dependencies]
    WireGenerateEnt --> AnalyzeDepsEnt[Analyze Dependencies<br/>+ Enterprise Services]

    AnalyzeDeps --> TopSort[Topological Sort]
    AnalyzeDepsEnt --> TopSortEnt[Topological Sort<br/>Enterprise Graph]

    TopSort --> GenerateCode[Generate wire_gen.go]
    TopSortEnt --> GenerateCodeEnt[Generate enterprise_wire_gen.go]

    GenerateCode --> OSSGraph[OSS Dependency Graph<br/>~400 services]
    GenerateCodeEnt --> EntGraph[Enterprise Dependency Graph<br/>~500 services]

    OSSGraph --> CompileCode{Normal Build?}
    EntGraph --> CompileCode

    CompileCode -->|Yes| BuildProcess[go build]
    CompileCode -->|No| DevMode[Development Mode]

    BuildProcess --> InstantiateGraph[Instantiate Service Graph]
    DevMode --> InstantiateGraph

    InstantiateGraph --> CreateServices[Create Services in Order]
    CreateServices --> InjectDeps[Inject Dependencies]
    InjectDeps --> HandleErrors[Handle Initialization Errors]
    HandleErrors --> ReturnServer[Return *Server Instance]

    ReturnServer --> ServerReady[Server Ready to Start]

    style Developer fill:#e1f5e1
    style ServerReady fill:#e1f5e1
    style WireFile fill:#e1f0ff
    style GenerateCode fill:#fff4e1
    style GenerateCodeEnt fill:#ffe1f0
    style InstantiateGraph fill:#f0e1ff
```

### Plugin Loading Pipeline

```mermaid
graph TB
    Start[Plugin Manager Starts] --> LoadPlugins[Loader.Load Called]

    LoadPlugins --> PluginSource{Plugin Source?}
    PluginSource --> CorePlugins[Core Plugins<br/>Built into Grafana]
    PluginSource --> BundledPlugins[Bundled Plugins<br/>Shipped with Grafana]
    PluginSource --> ExternalPlugins[External Plugins<br/>User installed]

    CorePlugins --> Discovery
    BundledPlugins --> Discovery
    ExternalPlugins --> Discovery

    Discovery[Stage 1: Discovery] --> ScanDirs[Scan Plugin Directories]
    ScanDirs --> FindPluginJSON[Find plugin.json Files]
    FindPluginJSON --> ApplyFilters{Apply Filters}

    ApplyFilters --> TypeFilter[Permitted Types Filter<br/>datasource/app/panel]
    ApplyFilters --> DuplicateFilter[Duplicate ID Filter]
    ApplyFilters --> DisabledFilter[Disabled Plugins Filter]
    ApplyFilters --> ExternalFilter[Mark External Plugins]

    TypeFilter --> FoundBundles[Found Plugin Bundles]
    DuplicateFilter --> FoundBundles
    DisabledFilter --> FoundBundles
    ExternalFilter --> FoundBundles

    FoundBundles --> Bootstrap[Stage 2: Bootstrap]

    Bootstrap --> ReadJSON[Read plugin.json]
    ReadJSON --> ParseMetadata[Parse Plugin Metadata]
    ParseMetadata --> CreatePlugin[Create Plugin Instance]
    CreatePlugin --> CalcSignature[Calculate Signature Hash]
    CalcSignature --> LoadAssets[Load Plugin Assets]
    LoadAssets --> ApplyDecorators[Apply Decorator Functions]
    ApplyDecorators --> BootstrappedPlugins[Bootstrapped Plugins]

    BootstrappedPlugins --> Validation[Stage 3: Validation]

    Validation --> CheckSig{Signature Valid?}
    CheckSig -->|Invalid| RecordError1[Record Plugin Error]
    CheckSig -->|Valid| CheckModule[Module.js Validation]

    CheckModule --> ModuleExists{Module<br/>Loadable?}
    ModuleExists -->|No| RecordError2[Record Plugin Error]
    ModuleExists -->|Yes| CheckAngular[Angular Detection]

    CheckAngular --> ScanForAngular[Scan Frontend Code]
    ScanForAngular --> AngularFound{Angular<br/>Detected?}
    AngularFound -->|Yes| WarnAngular[Warn About Deprecation]
    AngularFound -->|No| ValidatedPlugins[Validated Plugins]
    WarnAngular --> ValidatedPlugins

    RecordError1 --> ErrorTracking[Error Tracking System]
    RecordError2 --> ErrorTracking

    ValidatedPlugins --> Initialization[Stage 4: Initialization]

    Initialization --> RegisterExtSvc[Register External Service]
    RegisterExtSvc --> BackendPlugin{Has Backend?}

    BackendPlugin -->|Yes| StartBackendClient[Initialize Backend Client]
    BackendPlugin -->|No| RegisterRoles

    StartBackendClient --> StartProcess[Start Backend Process<br/>gRPC Server]
    StartProcess --> RegisterRoles[Register Plugin Roles]
    RegisterRoles --> RegisterActions[Register Action Sets]
    RegisterActions --> ReportMetrics[Report Metrics]
    ReportMetrics --> ProvisionedCheck{Cloud<br/>Provisioned?}

    ProvisionedCheck -->|Yes| ReportProvisioning[Report Provisioning Metrics]
    ProvisionedCheck -->|No| RegistryAdd[Add to Plugin Registry]
    ReportProvisioning --> RegistryAdd

    RegistryAdd --> InitializedPlugins[Initialized Plugins]

    InitializedPlugins --> ClearErrors[Clear Previous Errors]
    ClearErrors --> Complete[Plugins Ready]

    ErrorTracking --> ErrorDashboard[Error Visible in UI]

    Complete --> Runtime[Runtime: Plugins Active]
    Runtime --> PluginCall{Plugin API Call}
    PluginCall -->|Frontend| LoadModule[SystemJS Load Module]
    PluginCall -->|Backend| GRPCCall[gRPC to Backend Process]

    LoadModule --> ExecuteFrontend[Execute Frontend Code]
    GRPCCall --> ExecuteBackend[Execute Backend Code]

    ExecuteFrontend --> Response[Return Response]
    ExecuteBackend --> Response

    Complete --> Unload{Unload<br/>Request?}
    Unload -->|Yes| Termination[Stage 5: Termination]

    Termination --> StopBackend{Has Backend?}
    StopBackend -->|Yes| KillProcess[Kill Backend Process]
    StopBackend -->|No| Deregister[Deregister from Registry]
    KillProcess --> Deregister
    Deregister --> Terminated[Plugin Unloaded]

    style Start fill:#e1f5e1
    style Complete fill:#e1f5e1
    style ErrorTracking fill:#ffe1e1
    style Discovery fill:#e1f0ff
    style Bootstrap fill:#fff4e1
    style Validation fill:#ffe1f0
    style Initialization fill:#f0e1ff
    style Termination fill:#e1e1ff
```

### OSS vs Enterprise Build Differentiation

```mermaid
graph TB
    Source[Single Codebase] --> BuildType{Build Type?}

    BuildType -->|OSS Build| OSSPath[OSS Build Path]
    BuildType -->|Enterprise Build| EnterprisePath[Enterprise Build Path]

    OSSPath --> CheckOSSFile[Check for pkg/extensions/ext.go]
    CheckOSSFile --> NoExtFile{File Exists?}
    NoExtFile -->|No| OSSBuildTags[Set Build Tags:<br/>WIRE_TAGS=oss<br/>GO_BUILD_TAGS=oss]

    EnterprisePath --> CheckEntFile[Check for pkg/extensions/ext.go]
    CheckEntFile --> YesExtFile{File Exists?}
    YesExtFile -->|Yes| EntBuildTags[Set Build Tags:<br/>WIRE_TAGS=enterprise<br/>GO_BUILD_TAGS=enterprise]

    OSSBuildTags --> OSSWire[Generate OSS Wire Graph]
    OSSWire --> WireOSS[go run wire gen<br/>-tags oss<br/>-gen_tags !enterprise && !pro]
    WireOSS --> OSSWireGen[Output: wire_gen.go<br/>~400 services]

    EntBuildTags --> EntWire[Generate Enterprise Wire Graph]
    EntWire --> WireEnt[go run wire gen<br/>-tags enterprise<br/>-gen_tags enterprise || pro]
    WireEnt --> EntWireGen[Output: enterprise_wire_gen.go<br/>~500 services]

    OSSWireGen --> OSSCompile[Compile OSS Code]
    EntWireGen --> EntCompile[Compile Enterprise Code]

    OSSCompile --> OSSFiles{Which Files Compile?}
    OSSFiles --> OSSOnly[Files with no build tags<br/>or //go:build oss]
    OSSFiles --> NotEnt[Files with<br/>//go:build !enterprise]
    OSSFiles --> OSSCommon[Common files without tags]

    EntCompile --> EntFiles{Which Files Compile?}
    EntFiles --> EntOnly[Files with<br/>//go:build enterprise]
    EntFiles --> ProFiles[Files with<br/>//go:build pro]
    EntFiles --> EntCommon[Common files without tags]

    OSSOnly --> OSSBinary[OSS Binary<br/>grafana]
    NotEnt --> OSSBinary
    OSSCommon --> OSSBinary

    EntOnly --> EntBinary[Enterprise Binary<br/>grafana-enterprise]
    ProFiles --> EntBinary
    EntCommon --> EntBinary

    OSSBinary --> OSSSwagger[Generate OSS Swagger]
    EntBinary --> EntSwagger[Generate Enterprise Swagger]

    OSSSwagger --> OSSSpec[swagger generate spec<br/>--exclude-tag=enterprise]
    OSSSpec --> OSSSpecFile[api-spec.json<br/>OSS endpoints only]

    EntSwagger --> EntSpec[swagger generate spec<br/>--include-tag=enterprise<br/>-t enterprise]
    EntSpec --> EntSpecFile[api-enterprise-spec.json<br/>Enterprise endpoints only]

    OSSSpecFile --> MergeSpecs[Merge Specifications]
    EntSpecFile --> MergeSpecs
    MergeSpecs --> MergedSpec[api-merged.json<br/>Combined API spec]

    OSSBinary --> OSSFrontend[Frontend Build]
    EntBinary --> EntFrontend[Frontend Build]

    OSSFrontend --> CheckFEExt{Enterprise Frontend<br/>Extensions?}
    CheckFEExt -->|No| OSSWebpack[webpack build<br/>OSS only]

    EntFrontend --> CheckFEExtYes{Enterprise Frontend<br/>Extensions?}
    CheckFEExtYes -->|Yes| EntWebpack[webpack build<br/>with public/app/extensions/]

    OSSWebpack --> OSSBundle[OSS Frontend Bundle]
    EntWebpack --> EntBundle[Enterprise Frontend Bundle]

    OSSBundle --> OSSPackage[Package OSS Distribution]
    EntBundle --> EntPackage[Package Enterprise Distribution]

    OSSPackage --> OSSDocker[OSS Docker Image<br/>grafana/grafana:latest]
    OSSPackage --> OSSDeb[OSS .deb Package<br/>grafana_*.deb]
    OSSPackage --> OSSRpm[OSS .rpm Package<br/>grafana-*.rpm]
    OSSPackage --> OSSTar[OSS .tar.gz Archive]

    EntPackage --> EntDocker[Enterprise Docker Image<br/>grafana/grafana-enterprise:latest]
    EntPackage --> EntDeb[Enterprise .deb Package<br/>grafana-enterprise_*.deb]
    EntPackage --> EntRpm[Enterprise .rpm Package<br/>grafana-enterprise-*.rpm]
    EntPackage --> EntTar[Enterprise .tar.gz Archive]

    OSSDocker --> Artifacts[Distribution Artifacts]
    OSSDeb --> Artifacts
    OSSRpm --> Artifacts
    OSSTar --> Artifacts
    EntDocker --> Artifacts
    EntDeb --> Artifacts
    EntRpm --> Artifacts
    EntTar --> Artifacts

    style Source fill:#e1f5e1
    style Artifacts fill:#e1f5e1
    style OSSPath fill:#e1f0ff
    style EnterprisePath fill:#ffe1f0
    style OSSBuildTags fill:#e1f0ff
    style EntBuildTags fill:#ffe1f0
    style OSSWireGen fill:#e1f0ff
    style EntWireGen fill:#ffe1f0
    style OSSBinary fill:#e1f0ff
    style EntBinary fill:#ffe1f0
```

---

## Summary

Well now, honey child! Grafana's build and packaging system is a masterpiece of modern software engineering - as organized as a church choir on Easter Sunday. This multi-layered orchestration brings together:

1. **Makefile coordination** managing 50+ targets across dependencies, code generation, compilation, and packaging
2. **Webpack 5 frontend build** with intelligent code splitting, caching, and optimization strategies that would make any performance engineer proud
3. **Custom Go build system** handling cross-platform compilation with build tags and ldflags
4. **Wire dependency injection** generating type-safe DI graphs for 400+ services at compile-time
5. **Multi-stage plugin pipeline** discovering, validating, initializing, and managing dynamic extensions
6. **Docker multi-stage builds** creating minimal runtime images from separate frontend and backend build containers
7. **OSS/Enterprise differentiation** maintaining a single codebase with clear separation through build tags and conditional compilation

The system produces Docker images, Debian packages, RPM packages, Windows installers, and tarballs for multiple platforms - all from a single, well-orchestrated build pipeline that's cleaner than the church floor before Sunday service!

Glory be, that's how you build enterprise software right! Won't He do it! 🙌
