---
title: "std.meta.build"
description: "Generated API reference for std.meta.build."
sidebar:
  label: "std.meta.build"
---

# API Reference: `std.meta.build`

Source: `meta/build.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Typed in-memory build-graph configuration for `build.ara` programs.

`Build` owns typed node collections — modules, C modules, artifacts,
tests, and options — plus the typed edges between them. Handles carry a graph
ownership tag and a graph-local id; names and paths are labels, never
identity. Every allocating or validating operation returns an error, and a
finalized graph is immutable.

The trusted configure runner calls the package's `pub fn build(b: *Build)
!void`, then `finalize()` and `encode()`. `finalize` validates the graph;
`encode` returns the canonical little-endian payload the compiler's make
executor decodes. Neither writes a file: the runner owns persistence, and
there is no public `finish()`.

`build.ara` must bind this module under a name other than `build`, because
the configure wrapper already defines `fn build`.

---

## Structs

### `const SourceLocation = struct`

Compile-time source location captured by `@src()` default arguments, so
every build-graph declaration records the `build.ara` call that made it
Mirrors the shape `@src()` requires: `file`, `line`,
`column`.


**Fields:**

- `file`
- `line`
- `column`

### `const PackageContext = struct`

Read-only view of the package being configured. Populated by the trusted
runner from the frozen `ResolvedWorkspace`; build code can read it but
cannot mutate package identity, dependencies, or publication files.


**Fields:**

- `name`
- `version`
- `edition`
- `is_private`
- `root`
- `source_root`
- `root_source`

### `const WorkspaceContext = struct`

Read-only view of the resolved workspace.


**Fields:**

- `root`
- `members`

### `const DependencyContext = struct`

A resolved dependency edge view. There is exactly one per declared
`araba.aon` alias; build code cannot invent, retarget, or re-feature it.


**Fields:**

- `alias`
- `package_name`
- `version`
- `logical_identity`
- `kind`
- `root`
- `source_root`
- `root_source`
- `exports`

**Methods:**

- `fn kindName(...)`

  The dependency kind as a stable label (`"normal"` or `"build"`).

- `fn exportModule(...)`

  Resolve a named module export to a local module handle rooted at the
  dependency's exported file. Unknown names are configuration errors.

- `fn exportResource(...)`

  Resolve a named resource export to its package-root-relative path.

- `fn exportArtifactTool(...)`

  Resolve a named artifact export to a declared tool handle: the
  dependency's built executable can be invoked by a consumer step.

- `fn exportOrigin(...)`

### `const RawOption = struct`

One raw `-Dname=value` invocation choice. Build code reads these through
the typed option functions below; they never change dependency resolution.


**Fields:**

- `name`
- `value`

### `const Context = struct`

The resolved, immutable configuration context the trusted runner hands a
`build.ara` program before `build()` runs. It is constructed by the runner,
never by build code.


**Fields:**

- `package`
- `workspace`
- `host`
- `target`
- `profile`
- `features`
- `options`
- `dependencies`
- `build_dependencies`

### `const Path = struct`

A category-typed logical path.


**Fields:**

- `category`
- `root_relative`

### `const GlobOptions = struct`

Options for a deterministic glob/directory input.


**Fields:**

- `root`
- `include`
- `exclude`
- `follow_symlinks`
- `include_hidden`
- `max_depth`
- `extensions`

### `const ToolOptions = struct`

**Fields:**

- `name`
- `path`
- `host`

### `const Tool = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `source`
- `owner_alias`
- `export_name`

### `const EnvVar = struct`

**Fields:**

- `name`
- `value`

### `const SandboxPermissions = struct`

**Fields:**

- `read_any`
- `write_any`
- `network`
- `network_hosts`
- `spawn`

### `const StepContext = struct`

The step-scoped capabilities a custom step receives during make.

A custom step is work that cannot be represented as a process invocation. It
runs only during make, never configure, and receives only:

- its declared absolute read inputs (`inputs`),
- the absolute staged destination of each declared output (`outputs`); the
executor promotes a written output into the package tree atomically,
- a private `temp_dir` and `output_dir`,
- `fail`/`log` for reporting, and `cancelled` for cooperative cancellation.

It cannot mutate the finalized build graph: it holds no `*Build`.


**Fields:**

- `name`
- `temp_dir`
- `output_dir`
- `inputs`
- `outputs`
- `failed`
- `message`

**Methods:**

- `fn fail(...)`

  Mark the step failed with an actionable message. The executor prints it
  with the step name and the `build.ara` declaration site.

- `fn cancelled(...)`

  Cooperative cancellation. The executor terminates a step that exceeds its
  declared timeout; this reflects a cancellation request observed between
  checks. Always false until a signal-aware make loop is wired.


### `const SystemCommandOptions = struct`

Options for a declared system-command step. `tool` is a typed
handle; there is no shell command string and no implicit tool.


**Fields:**

- `name`
- `tool`
- `args`
- `inputs`
- `outputs`
- `env`
- `workdir`
- `timeout_ms`
- `capture`
- `cacheable`
- `deterministic`
- `permissions`

### `const CustomStepOptions = struct`

Options for a custom (non-process) step.


**Fields:**

- `name`
- `handler`
- `inputs`
- `outputs`
- `env`
- `workdir`
- `timeout_ms`
- `capture`
- `cacheable`
- `deterministic`
- `permissions`

### `const Step = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `kind`

### `const ToolNode = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `source`
- `host`
- `path`
- `owner_alias`
- `export_name`
- `loc`

### `const StepNode = struct`

**Fields:**

- `owner`
- `id`
- `kind`
- `name`
- `has_tool`
- `tool`
- `args`
- `inputs`
- `outputs`
- `env`
- `workdir`
- `has_timeout`
- `timeout_ms`
- `capture`
- `cacheable`
- `deterministic`
- `permissions`
- `handler`
- `loc`

### `const GlobNode = struct`

**Fields:**

- `owner`
- `id`
- `root`
- `include`
- `exclude`
- `follow_symlinks`
- `include_hidden`
- `has_max_depth`
- `max_depth`
- `extensions`
- `loc`

### `const Define = struct`

A compile-time `-D` definition for a C module. `value` is null for a bare
flag (`-DNAME`).


**Fields:**

- `name`
- `value`

### `const ModuleOptions = struct`

**Fields:**

- `name`
- `root`

### `const Module = struct`

A module handle. `owner` is the graph tag that minted it; `id` addresses the
node. Passing a handle to a different `Build` is rejected.


**Fields:**

- `owner`
- `id`
- `name`
- `root`

### `const CModuleOptions = struct`

CModule/C configuration options. `headers` are the literal
header keys source imports with `@import("name.h")`; nontrivial defines,
sources, include roots, objects, and libraries attach to those keys without
publishing a competing extensionless C alias. Every path is a typed `Path`;
there is no string-path form at the `build.ara` boundary.


**Fields:**

- `name`
- `headers`
- `sources`
- `include_dirs`
- `defines`
- `objects`
- `libraries`
- `library_dirs`

### `const CModule = struct`

**Fields:**

- `owner`
- `id`
- `name`

### `const ExecutableOptions = struct`

**Fields:**

- `name`
- `root_module`
- `target`

### `const SharedLibraryOptions = struct`

Shared-library artifact options.


**Fields:**

- `name`
- `root_module`
- `target`
- `emit_h`

### `const Executable = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `root_module`
- `target`
- `kind`

### `const CModuleImportOptions = struct`

An Ara-to-C-module binding: `module` may import the declared `c_module`
configuration. `name` is the literal import spelling used in source; when
empty it defaults to the C module's name (an extensionless import).
A non-empty `name` that differs from the C module name binds a header
key such as `sqlite3.h`.


**Fields:**

- `module`
- `c_module`
- `name`

### `const ModuleDepOptions = struct`

Ara-to-Ara module dependency.


**Fields:**

- `module`
- `name`
- `dep`

### `const TestOptions = struct`

**Fields:**

- `name`
- `root`

### `const CImport = struct`

**Fields:**

- `name`
- `c_module`
- `loc`

### `const AraDep = struct`

**Fields:**

- `name`
- `module`
- `loc`

### `const ModuleNode = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `root`
- `c_imports`
- `ara_deps`
- `loc`

### `const CModuleNode = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `headers`
- `sources`
- `include_dirs`
- `defines`
- `objects`
- `libraries`
- `library_dirs`
- `loc`

### `const ArtifactNode = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `root_module`
- `target`
- `kind`
- `emit_h`
- `artifact_deps`
- `loc`

### `const TestNode = struct`

**Fields:**

- `owner`
- `id`
- `name`
- `root`
- `loc`

### `const ExportNode = struct`

One declared package export. `origin` is the package-root-relative path of
the product (module root or generated resource) or the artifact name.


**Fields:**

- `owner`
- `id`
- `name`
- `kind`
- `origin`
- `loc`

### `const ExportContext = struct`

A resolved export of a dependency, handed to build code through
`b.dependency(alias)`. `origin` is absolute for module/resource exports, so
build code can mint a local module handle without reading the dependency's
build program.


**Fields:**

- `name`
- `kind`
- `origin`

### `const OptionDecl = struct`

**Fields:**

- `name`
- `description`
- `value`
- `file`
- `line`
- `column`

### `const BoolOption = struct`

Options for `b.optionBool`.


**Fields:**

- `name`
- `description`
- `default`

### `const IntOption = struct`

Options for `b.optionInt`. The value is validated against `[min, max]`.


**Fields:**

- `name`
- `description`
- `default`
- `min`
- `max`

### `const StringOption = struct`

Options for `b.optionString`.


**Fields:**

- `name`
- `description`
- `default`

### `const PathOption = struct`

Options for `b.optionPath`. The default is package-root relative.


**Fields:**

- `name`
- `description`
- `default`

### `const TargetOption = struct`

Options for `b.optionTarget`. The default is `"host"`.


**Fields:**

- `name`
- `description`
- `default`

### `const ProfileOption = struct`

Options for `b.optionProfile`. The default is `"debug"`.


**Fields:**

- `name`
- `description`
- `default`

### `const ListOption = struct`

Options for `b.optionList`: a comma-separated value split into items.


**Fields:**

- `name`
- `description`
- `default`

### `const Build = struct`

**Fields:**

- `allocator`
- `owner_tag`
- `finalized`
- `context`
- `modules`
- `c_modules`
- `artifacts`
- `tests`
- `options`
- `exports`
- `tools`
- `steps`
- `globs`
- `config_error_code`
- `config_error_message`
- `config_error_file`
- `config_error_line`
- `config_error_column`

**Methods:**

- `fn new(...)`
- `fn package(...)`

  Read-only view of the package being configured.

- `fn workspace(...)`

  Read-only view of the resolved workspace.

- `fn host(...)`

  Resolved host target triple.

- `fn target(...)`

  Selected default target triple (host when no `--target` was given).

- `fn profile(...)`

  Selected build profile name.

- `fn features(...)`

  The final unified package feature set selected before configuration.

- `fn rawOptions(...)`

  Every raw `-D` option supplied to this invocation.

- `fn dependency(...)`

  The resolved ordinary (target) dependency declared under `alias`.
  Unknown aliases are configuration errors with a source-spanned
  diagnostic; build code cannot add a dependency that
  `araba.aon` did not declare.

- `fn buildDependency(...)`

  The resolved host-side build dependency declared under `alias`. Its
  identity is distinct from `dependency`; it is never linked into a
  target artifact.

- `fn lookupDependency(...)`
- `fn recordConfigError(...)`
- `fn rawOption(...)`
- `fn recordOption(...)`
- `fn path(...)`

  A package-root-relative path (`PackageSourcePath`).

- `fn workspacePath(...)`

  A root-authorized workspace input path (`WorkspaceSourcePath`).

- `fn dependencyPath(...)`

  A read-only resolved-dependency path (`DependencySourcePath`).

- `fn declaredInput(...)`

  An `araba.aon` declared-input path (`DeclaredInputPath`).

- `fn outputPath(...)`

  An install/final output destination (`OutputPath`).

- `fn cachePath(...)`

  An executor-owned cache path (`CachePath`).

- `fn systemPath(...)`

  An explicitly authorized host/system path (`SystemPath`).

- `fn copyPaths(...)`
- `fn copyStrings(...)`
- `fn copyEnv(...)`
- `fn copyPermissions(...)`
- `fn addSystemTool(...)`

  Declare an explicitly authorized system tool.

- `fn addDependencyTool(...)`

  Declare a tool that is a resolved dependency's exported artifact:
  a consumer step runs the dependency's built executable.

- `fn toolIndex(...)`
- `fn stepNameTaken(...)`
- `fn addSystemCommand(...)`

  Declare a system-command step: a typed tool plus an exact argument
  array, typed inputs/outputs, environment, working directory, timeout,
  capture policy, and sandbox permissions.

- `fn addCustomStep(...)`

  Declare a custom step: work that is not a process command. It runs only
  during make and must declare its determinism/cacheability.

- `fn runCustomStep(...)`

  Run a declared custom step during make. The step body captured
  by `addCustomStep` is invoked with `ctx`; a missing step or a step with
  no handler returns `false`. Unused handlers (steps that are not running)
  are never invoked.

- `fn addGlob(...)`

  Declare a deterministic glob/directory input. The compiler
  expands it against the package root at make time.

- `fn ensureMutable(...)`
- `fn copyDefines(...)`
- `fn checkHandle(...)`
- `fn moduleIndex(...)`
- `fn cModuleIndex(...)`
- `fn addModule(...)`

  Declares a module over a root source file.

- `fn addCModule(...)`

  Declares typed C configuration. Header keys,
  defines, sources, include roots, objects, and libraries are associated
  with this handle and consumed through `addCModuleImport`. Every path
  argument is already a typed `Path`.

- `fn addCModuleImport(...)`

  Binds a declared C configuration into a module: `@import`-ing the
  bound spelling in that module's source resolves against `opts.c_module`.
  Unknown/foreign handles and duplicate bindings are rejected.

- `fn addModuleDep(...)`

  Wires an Ara-to-Ara module dependency.

- `fn addExecutable(...)`

  Declares an executable artifact. Multiple executables are supported;
  `araba build [name]` selects one (default: the first declared).

- `fn add_shared_library(...)`

  Declare a shared-library artifact (plugin / DSO). Built with
  `--shared` semantics: no hosted `main`, linked as `.so`/`.dylib`/`.dll`.

- `fn add_artifact_dependency(...)`

  Declare that `consumer` depends on `dependency` (typically a
  shared library). Fixes build order and yields a graph-derived load path.

- `fn addTest(...)`

  Declares a test artifact over a source file's `test "…" { }` blocks.

- `fn exportModule(...)`

  Publish a named Ara module export. The module must have a
  root; downstream packages consume it through a typed dependency handle.

- `fn exportArtifact(...)`

  Publish an artifact export by name. A dependent may reference it by
  name but never reads this package's build internals.

- `fn exportResource(...)`

  Publish a package-root-relative resource export (for example a
  generated file) by path.

- `fn importExport(...)`

  Mint a local module handle for a dependency's named module export
  `origin` is absolute; the handle name is package-qualified so
  two dependencies cannot collide on an export name.

- `fn recordExport(...)`
- `fn optionBool(...)`

  Declares a boolean build option, reading `-Dname` from the invocation or
  falling back to the declared default. Unknown or malformed values are
  configuration errors. The declaration and its `build.ara` call site are
  recorded for `araba build --list`/`--help`.

- `fn optionInt(...)`

  Declares a bounded integer build option. `-Dname=<i64>` must parse and
  fall inside `[min, max]`.

- `fn optionString(...)`

  Declares a string build option.

- `fn optionPath(...)`

  Declares a package-root-relative path build option.

- `fn optionTarget(...)`

  Declares a target-triple build option. `"host"` selects the resolved
  host target; any other value is a literal triple validated at make time.

- `fn optionProfile(...)`

  Declares a build-profile build option. Only the four canonical
  profile names (or `host`'s default) are accepted.

- `fn optionList(...)`

  Declares a comma-separated list build option.

- `fn finalize(...)`

  Validate the graph: at least one artifact or test, every reference
  resolves, a module dependency target has a root, and the Ara module
  edges are acyclic. Marks the graph immutable.

- `fn checkCycles(...)`
- `fn visitModule(...)`
- `fn encode(...)`

  Serialize the finalized typed graph into the canonical little-endian
  configure payload. Pure: it allocates and returns bytes but never writes
  a file; the trusted runner persists them.

- `fn importCount(...)`
- `fn depCount(...)`

## Functions

### `fn boolText(`value`)`

### `fn intText(`self, value`)`

### `fn joinList(`self, items`)`

### `fn splitList(`self, text`)`

### `fn validProfileName(`name`)`

### `fn exportKindTag(`kind`)`

### `fn artifactKindTag(`kind`)`

### `fn joinName(`allocator, left, right`)`

### `fn putU8(`out, value`)`

### `fn putU32(`out, value`)`

### `fn putStr(`out, text`)`

### `fn putLoc(`out, loc`)`

Serialize a `build.ara` declaration site (file, line, column).


### `fn putPathList(`out, paths`)`

### `fn putPath(`out, path`)`

Serialize a typed path (category tag + logical spelling).


### `fn putU64(`out, value`)`

### `fn putEnvList(`out, env`)`

### `fn putPermissions(`out, permissions`)`

### `fn pathCategoryTag(`category`)`

### `fn toolSourceTag(`source`)`

### `fn stepKindTag(`kind`)`

### `fn workdirTag(`workdir`)`

### `fn captureTag(`capture`)`

### `fn putDefines(`out, defines`)`

### `fn putStringList(`out, items`)`

## Enums

### `const DependencyKind = enum`

- `.normal`
- `.build`

### `const PathCategory = enum`

- `.package_source`
- `.workspace_source`
- `.dependency_source`
- `.declared_input`
- `.generated_file`
- `.generated_directory`
- `.output`
- `.cache`
- `.system`

### `const ToolSource = enum`

- `.system_path`
- `.dependency_artifact`

### `const WorkdirCategory = enum`

- `.package`
- `.temp`
- `.output`
- `.host`

### `const CapturePolicy = enum`

- `.inherit`
- `.capture_on_failure`
- `.discard`

### `const StepKind = enum`

- `.command`
- `.custom`

### `const ArtifactKind = enum`

- `.executable`
- `.shared_library`

### `const ExportKind = enum`

- `.module`
- `.artifact`
- `.resource`

