---
title: Developer tools
description: Create a package, build and test it, understand build.ara and the sandbox, and use the language server and debugger.
sidebar:
  label: Developer tools
---

<ChapterHeader part="Part VI · Tooling" minutes={25} status="tooling.build" needs="Standard library tour" needsHref="/docs/guide/standard-library" />

Ara ships one command-line driver, `araba`, and two companion programs: `araba-lsp`, a
language server for editors, and `araba-dap`, a debugger adapter. This chapter walks the
everyday loop: make a package, build it, test it, format it, and debug it. The complete
list of commands and flags is in the [CLI reference](/docs/guide/cli-reference).

<Objectives>
  <li>create a package with `araba.aon` and build it</li>
  <li>pin dependencies with `araba.lock` and build without changing it</li>
  <li>write and run `test` blocks and compile-fail fixtures</li>
  <li>describe what the `build.ara` sandbox does on each host</li>
  <li>know what the language server and debugger support today</li>
</Objectives>

Tool status is tracked in the capability registry: <Status id="tooling.build" />,
<Status id="tooling.formatter" />, <Status id="tooling.lsp" />, <Status id="tooling.dap" />.

## Your first package

A package is a directory with a manifest named `araba.aon`. The manifest is literal data:
the tools read it without running any code. `araba pkg init` writes one for you.

```sh
araba pkg init my-app --bin
araba pkg check
araba pkg tree
```

A private executable starts from this manifest:

```aon
.{
    .manifest_version = 1,
    .package = .{
        .name = "my-app",
        .private = true,
        .version = "0.1.0",
        .edition = "2026",
        .ara_version = ">=0.1.0",
    },
}
```

With a `src/main.ara`, no build script is needed. The driver finds the conventional files
and synthesizes the build:

```text
src/lib.ara               default module, exported as `lib`
src/main.ara / main.ara   executable named after the package
tests/*.ara               one test artifact per file (dotfiles skipped)
examples/<name>/main.ara  one executable per example
benches/*.ara             one benchmark executable per file
```

A generic `test` step runs every declared suite, and a `bench` step builds and runs every
benchmark. `test:<name>` and `bench:<name>` address one. If two products share a name,
configuration fails rather than silently picking one. `araba pkg init` checks the name
against the registry-name grammar and writes nothing for a bad name.

Build and run it:

```sh
araba check        # typecheck the package; links nothing
araba build        # build the default artifact into out/bin
araba build run    # build and run it
araba run          # build and run with your terminal's real stdin and stdout
```

`araba.aon` is the only manifest. There is no other manifest or workspace file, no
migration command, and no second format to fall back to.

## Dependencies and `araba.lock`

Only `araba pkg resolve` and `araba pkg update` may change `araba.lock`. A build never
edits it.

```sh
araba pkg resolve
araba pkg update
araba build --locked    # lock must be present and current; never rewritten
araba build --frozen    # --locked, plus no network and no lock or cache changes (CI)
araba build --offline   # only immutable sources already on disk; reports what is missing
```

A build that would need to change resolution fails instead of editing the lock. A
dependency alias is an ordinary import: `const codec = @import("codec");`. There is no
selective-import declaration and no package-map side file. A named non-default export is
wired by `build.ara`.

To verify without changing anything:

```sh
araba check
araba fmt --check araba.aon src/main.ara
araba build --frozen test
```

## Tests

Tests are `test "name" { }` blocks next to the code. A file with tests needs no `main`.

```ara
const testing = @import("std.testing");

fn add(a: i32, b: i32) i32 {
    return a + b;
}

test "add works" {
    const result = add(40, 2);
    testing.expectEqual(i32, 42, result);
}
```

```sh
araba test tests/araba_test/blocks.ara            # run one file
araba test --filter struct tests/araba_test/blocks.ara   # substring filter
araba test --list tests/araba_test/blocks.ara     # list without compiling
araba test --quiet tests/araba_test/blocks.ara    # hide passing output
araba test --format=json tests/araba_test/blocks.ara     # one JSON report on stderr
araba test                                        # discover src/ and tests/ in a package
araba build test                                  # the same, as a build step
```

The runner compiles one bundle, then starts a fresh process for each selected test. An
assertion exit or a panic cannot stop later tests. The summary counts passed, failed,
panicked, and not-run tests separately. Locations in compiler, assertion, and panic
messages are mapped back to your file. Exit status is `0` for success or a listing, `1` for
a compile error, assertion, panic, or not-run test, and `2` for a usage error or a filter
that matches nothing.

`std.testing` has `expect`, `expectEqual(T, ...)`, `expectEqualSlices(T, ...)`, and
`expectErr(E, T, ...)`. The error set and payload type must be explicit, because error
unions do not coerce across sets. A `FailingAllocator` always returns `error.OutOfMemory`,
so you can exercise failure paths. A `TrackingAllocator` counts outstanding allocations:
wrap the allocator under test and call `expectNoLeak` before the test returns. Leak
checking is opt-in. It is not a default of `araba test`.

An imported module's `test` bodies are not analyzed when you build an ordinary executable.
Imports used only by those tests stay out of the production load closure. Select the file
with `araba test`, or declare it as a test artifact, and its tests check and run normally.

### Compile-fail fixtures

To assert that code is rejected with a specific diagnostic, tag the file:

```ara
// araba-test: compile-fail
// araba-test: expect-code=A3003
// araba-test: expect-line=2
// araba-test: expect-column=12

fn main() u8 {
    return 256;
}
```

```sh
araba test tests/araba_test/compile_fail_range.ara
```

The runner compares the machine-readable diagnostic's `code`, an optional `message`
substring, and an optional line and column. See
[Verification Is Part of the Language](/blog/testing-and-verification).

## Format, document, and lint

```sh
araba fmt src/main.ara          # rewrite in place
araba fmt --check araba.aon     # CI check
araba build fmt                 # every .ara and .aon file in the package
araba doc --output=docs/api src # API pages from typed HIR
araba lint src/main.ara
```

`araba fmt` is opinionated and deterministic, like `zig fmt`, with no configuration file
and four-space indentation. It preserves meaning-bearing commas: the single-element tuple
`(value,)` and `(T,)` keep their comma, and a redundant trailing comma is dropped.
`araba.aon` goes through a literal-data formatter that keeps field order and comments, and
`araba check araba.aon` also applies the manifest schema. A `version.aon` is checked as
plain literal data.

`araba doc` renders from typed HIR: resolved field, parameter, and return types, generic
binders and constraints, trait and `impl` relations, effects, and `@(resource)`,
`@(stable_address)`, and `@(may_reallocate)` attributes. A directory is walked recursively
into a module tree. If a file's imports cannot be resolved by the single-file frontend, its
page falls back to a declaration-only view. Output is deterministic either way.

Parse and type errors name the file and show the offending line, in both human and
`--diagnostic-format=json` output.

## Targets and backends

`--target=<triple>` cross-compiles. Object code comes from libLLVM for that target, and
the link step is driven by `zig cc -target <triple>`, which bundles lld and libc for the
glibc, musl, mingw, and wasm targets. `zig` must be on `PATH`. Support is tiered, not a
yes-or-no switch:

| Target | Today |
| --- | --- |
| `x86_64-linux-gnu` | stable hosted, Tier 1. Native runtime, C interop, platform packages, debug info, debugger |
| `aarch64-macos` | stable hosted, Tier 1. LLVM backend, C interop, platform packages |
| `x86_64-macos` | preview, Tier 2. Locally validated, no pinned CI runner |
| `x86_64-windows-gnu` | experimental, Tier 3 cross target. PE/COFF and C compile/link smoke only. No hosted-runtime validation. Windows debugging is unsupported |
| `aarch64-linux-gnu` | preview. Runs under qemu-user. Platform packages, TLS, net, fs, process, and the debugger are off |
| `wasm32-wasi` | preview. Freestanding path with no hosted `App`, no C-module boundary, and no full WASI I/O, threads, or browser glue |

The capability registry is authoritative if this table and a later compiler differ. See
[Targets](/docs/guide/targets). In source, branch on target facts with `std.platform`, not
a hand-written target string:

<Program
  file="main.ara"
  code={`const platform = @import("std.platform");

fn main() u8 {
    if (platform.pointerBitWidth() != 64) {
        return 1;
    }
    comptime if (platform.isLinux()) {
        // Linux-only declarations may be selected here.
    } else comptime if (platform.isMacos()) {
        // macOS-only declarations may be selected here.
    } else comptime if (platform.isWindows()) {
        // Windows-only declarations may be selected here.
    }
    return 0;
}`}
  exit={0}
  note="On a 64-bit host the width check passes and main returns 0."
/>

A `build.ara` may read `builtin.os` and `builtin.target` to pin an artifact's target. An
explicit `--target` on the command line overrides a pin.

`--backend=baseline|llvm` picks a code-generation tier. LLVM is the only production tier
and the default. The baseline backend is an experimental x86-64 Mach-O subset used for
differential testing, not a faster debug mode. A construct outside its subset fails with
`A5010`, an unsupported target with `A5009`, and there is no silent fallback to LLVM. Do
not make an application build depend on the baseline tier while it is experimental.

`--freestanding` (on the direct `araba <file.ara> <out>` form only, not yet in `araba build`)
skips the requirement for `fn main() u8` and the hosted `main` trampoline. Your program
supplies its own C-ABI entry point, typically `export(.c, name = "main")`. It still links
the host libc. Full bare-metal freestanding is not implemented.

## `build.ara`

Add a `build.ara` when the conventional layout is not enough: custom module names,
several artifacts, C modules, generated files, or command steps. An explicit graph
replaces conventional synthesis. It is not merged with an implicit one.

`araba build` compiles `build.ara` together with a trusted runner and runs it as an
ordinary host program. `Build` is a typed in-memory graph. Declarations return errors, and
the runner finalizes the graph and writes a versioned, checksummed handoff to
`.araba-cache/build_graph.handoff`. Configuration code never writes cache files itself.
`araba build --dump=build_graph` writes a JSON debug dump derived from that graph. It is
never a build input.

Bind the build API under a name other than `build`, because the trusted runner owns that
name.

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{
        .name = "$root",
        .root = b.path("src/main.ara"),
    });
    _ = try b.addExecutable(.{
        .name = "app",
        .root_module = root,
    });
}
```

Build code reads a read-only resolved context through `b.package()`, `b.workspace()`,
`b.host()`, `b.target()`, `b.profile()`, `b.features()`, `b.dependency(alias)`, and
`b.buildDependency(alias)`. It cannot change package identity, dependencies, versions,
features, or publication files.

### Options, targets, and tests

Options are typed functions, not string lookups. The value comes from `-Dname=value` or the
declared default and is validated against its bounds:

```ara
const tracing = try b.optionBool(.{ .name = "tracing", .description = "Enable local trace events", .default = false });
const mode    = try b.optionInt(.{ .name = "mode", .description = "Mode selector", .default = 1, .min = 0, .max = 3 });
const tag     = try b.optionString(.{ .name = "tag", .description = "Release tag", .default = "none" });
```

`optionList`, `optionPath`, `optionTarget`, and `optionProfile` cover the rest. An
undeclared `-D` name, or a value outside its bounds, is a configuration error.
`araba build --list` prints artifacts, tests, steps, and options with their declaration
sites, and `araba build --graph` prints the DAG with `[build.ara:6:22]` sites. Sites are
diagnostic metadata and never part of the cache identity, so adding a comment above a
declaration invalidates nothing.

Other graph calls:

- `b.addCModule(.{...})` and `b.addCModuleImport(.{ .module = root, .c_module = addon })` declare native C inputs. An explicit `.name = "config.h"` binds a header key for `@import("config.h")`. C configuration lives only in `build.ara`. The old `araba.aon` `c_modules` table is not accepted.
- `b.addModuleDep(.{ .module = root, .name = "helpers", .dep = helpers })` makes `@import("helpers")` resolve to a sibling module.
- `araba build [name]` selects an executable (default: the first).
- `b.addTest(.{ .name = "unit", .root = b.path("src/units.ara") })` declares a test suite. `araba build unit` builds and runs it, and `araba build test` runs every suite in order.
- An executable may pin `.target = "x86_64-linux-gnu"`, so one `build.ara` can build a host tool beside a cross-compiled artifact. The `--target` flag wins over a pin.

### Typed paths, tools, and steps

Every graph path carries an authorization category: `b.path(...)` is a package source path,
and `b.workspacePath`, `b.dependencyPath`, `b.declaredInput`, `b.outputPath`,
`b.cachePath`, and `b.systemPath` are the others. Only a system path may be absolute or
contain `..`. At make time a path is resolved through symlinks and must stay inside its
root. A generated output has exactly one producer, and using it as another step's input
adds the edge. Two outputs with overlapping trees are rejected.

A command step runs in one of four working-directory categories. `.package` runs in the
package root. `.temp` and `.output` run in a scratch directory under
`.araba-cache/steps/<name>/`, and declared outputs are validated and then promoted into the
package with an atomic rename, so a reader never sees a partial file. A tool is a declared
handle, never an implicit `PATH` lookup: `b.addSystemTool` authorizes a system executable,
and `b.buildDependency(alias).exportArtifactTool(b, "artifact", "tool")` runs a build
dependency's exported artifact.

```ara
const build_api = @import("std.meta.build");

const Build = build_api.Build;
const Path = build_api.Path;
const StepContext = build_api.StepContext;

const fs = @import("std.fs");

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    _ = try b.addExecutable(.{ .name = "app", .root_module = root });

    const shell = try b.addSystemTool(.{ .name = "shell", .path = b.systemPath("/bin/sh") });
    const generated: Path = .{ .category = .generated_file, .root_relative = "generated/table.ara" };
    _ = try b.addSystemCommand(.{
        .name = "generate",
        .tool = shell,
        .args = ["-c", "printf 'pub fn table() u8 { return 42; }\\n' > generated/table.ara"],
        .outputs = [generated],
        .env = [.{ .name = "LC_ALL", .value = "C" }],
        .timeout_ms = 30_000,
    });

    _ = try b.addCustomStep(.{
        .name = "assemble",
        .handler = assembleStep,
        .inputs = [generated],
        .outputs = [.{ .category = .generated_file, .root_relative = "generated/table.txt" }],
        .workdir = .output,
        .cacheable = false,
    });

    try b.addGlob(.{ .root = b.path("assets"), .include = ["*.txt"], .extensions = ["txt"] });
}

fn assembleStep(ctx: *StepContext) bool {
    fs.writeFile(ctx.outputs[0], "assembled\n") catch {
        ctx.fail("could not write the assembled output");
        return false;
    };
    return true;
}
```

Run a step by name: `araba build generate`, `araba build assemble`. The runner fails, naming
the step and its declaration site, if a declared output is missing. A `cacheable` custom
step is cached under a key covering its declaration, input digests, host, target, profile,
and the compiled runner that contains the handler, so editing the handler body misses the
cache even when the declaration is unchanged.

### The build sandbox

A step may declare sandbox permissions: `read_any`, `write_any`, `network`, and `spawn`.
They are denied by default. A step that declares one is refused, with its declaration site,
unless the invocation passes `--allow-sandbox`. When a step runs with `network = false`,
the host enforces it like this:

| Host OS | Sandbox enforcement | With `--allow-unsafe-build` |
| --- | --- | --- |
| Linux (Landlock ABI 4 or newer) | Landlock filesystem and TCP bind/connect rules, `close_range` on inherited file descriptors (`3..`), and seccomp denying `connect`, `sendto`/`sendmsg`/`sendmmsg`, `io_uring`, and non-`AF_UNIX`/`DGRAM` sockets | not needed |
| Linux (older kernel, pre-ABI 4) | fails closed with `error.SandboxUnsupported`. Network denial is never silently dropped | runs unrestricted with an explicit warning. Step outputs are never cached |
| macOS | a `sandbox-exec` seatbelt profile (`(deny network*)`, declared subpath grants) | runs unrestricted if unavailable. Uncacheable |
| Windows and other hosts | fails closed with `error.SandboxUnsupported` | runs unrestricted with a warning. Uncacheable |

### Dependency exports and the configure phase

Every package may have its own `build.ara`. Before the root program runs, the configure
phase compiles and runs each reachable dependency's `build.ara` once, dependencies first.
Ordinary dependencies configure for the selected target, and host-side build dependencies
for the host. A package publishes named products with `b.exportModule`, `b.exportArtifact`,
and `b.exportResource`. A library needs no artifact:

```ara
pub fn build(b: *Build) anyerror!void {
    const codec = try b.addModule(.{ .name = "codec", .root = b.path("src/codec.ara") });
    try b.exportModule("codec", codec);
}
```

A dependent consumes an export through the resolved dependency handle:

```ara
const provider = try b.dependency("libprovider");
const codec = try provider.exportModule(b, "codec");
const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
try b.addModuleDep(.{ .module = root, .name = "codec", .dep = codec });
_ = try b.addExecutable(.{ .name = "app", .root_module = root });
```

`b.dependency(alias).exportResource(name)` returns a resource path. The conventional
`src/lib.ara` default module needs no export wiring and is imported by alias directly.
Configuration cycles and unreachable build references are graph errors.

### Workspaces and where a dependency may point

A workspace member can inherit a dependency by declaring the alias with
`.workspace = true`. The requirement then comes from the root manifest's
`.workspace.dependencies`:

```aon
// root araba.aon
.workspace = .{ .dependencies = .{ .logging = "^2.0" } }

// packages/app/araba.aon (a workspace member)
.dependencies = .{ .logging = .{ .workspace = true } }
```

A `.workspace = true` alias with no matching root entry, or outside a workspace, is a
resolution error that names the alias. The shorthand `.codec = "^2.1"` still means a
registry package named `codec`.

Resolution finds the workspace from inside a member too: running
`araba pkg resolve` or `araba build` in `packages/app/` discovers the
claiming ancestor workspace, inherits its `.workspace.dependencies` for the
member, and resolves the member's other relative paths against the
workspace root. A package that declares its own `.workspace` is a workspace
root and is never re-parented.

A registry package name is one lowercase segment matching `[a-z0-9][a-z0-9_.-]{0,63}`. A
name with `/` or `\`, a leading `.`, `..`, an absolute prefix, uppercase, or whitespace is
`A5028 invalid_registry_name`. A locked `pin` that is not strict
`MAJOR.MINOR.PATCH[-pre]` is `A5019 lock_schema`. After symlink resolution the resolver
asserts that the registry path stays inside the registry root. `araba pkg publish` applies
the same name and version checks to your own package, and registry write destinations are
checked against symlink escapes.

Where a `.path` dependency may point depends on who wrote it (OLA-1729):

- Your own tree (the workspace root, a declared member, the compiler-provided `std` and `runtime` packages, and anything reached from them by a path edge) may name any local path.
- A git- or registry-fetched package, and anything it reaches, may use only paths inside its own checkout, checked after `realpath`. Anything else is `A5027 dependency_escape`.

So a published package declares dependencies as versions, never local paths. Every package
that can influence the build is content-recorded in `araba.lock`. The only exclusions are
the root, a declared member, and the compiler-provided toolchain packages. A path package
outside the root records a requirer-relative locator, so a committed lock is identical
across checkouts.

Git dependencies are fetched under a bounded, hermetic, default-deny policy (OLA-1731).
Fetched packages may use only `https://`, `ssh://`, and `git@host:path`. `file://`, local
paths, and `git://` are allowed only for a dependency that your own package or a workspace
member declares, and are otherwise `A5029 unsafe_git_source`. Git never reads your global
or system config, so `url.<base>.insteadOf` cannot redirect a locked URL. Terminal
credential prompts are off, every invocation has a wall-clock timeout, and a mirror that
predates the pinned commit is fetched again.

For a publishable package (not `.private`, with a name), the build graph may reference only
source, native, and declared inputs that `.package.publish` includes. An unpublished
reference fails the build.

## The artifact cache

The package build keeps a content-addressed store under `.araba-cache/`. It is a
correctness boundary, not a promise of speed. A key that is too weak ships a wrong binary,
which is worse than a rebuild. `--explain-rebuild` names the component that changed.

The object layer mixes in: the toolchain and schema versions, the profile pipeline and
target, the root package identity, each module's full source, the public-interface
fingerprint of an imported module, and the bytes of every input declared under `.inputs`.
It deliberately leaves out checkout paths, file mtimes, and `build.ara` declaration
locations, so moving a checkout invalidates nothing. Declared `.inputs` are sorted by name,
so reordering them is free and changing a byte is not. A store entry with a different
toolchain or schema version, or a failed checksum, is quarantined and read as a miss.

This store is not a build-graph cache: `araba build` still resolves the workspace, runs
`build.ara`, translates C modules, and links on every call. Compile-time evaluation results
are content-addressed too: a change to the function, arguments, target, profile, limits, or
declared `@embedFile` inputs misses rather than reuses a stale value.

Two opt-in views help when you investigate:

- `--explain-loading` prints the resolution query path: query counts, cache hits, and which declaration requested each fact. It runs in shadow mode and never changes the artifact.
- `--cache-hir` reuses persisted per-declaration HIR digests. It changes no emitted artifact and is not a speedup. It implies `--cache-stats`, and any miss, corrupt entry, or version mismatch recomputes. Declarations whose import closure reaches a C or synthesized module are counted as skipped. On `examples/file_index`, 252 declarations were reused and 1420 skipped, and the wall-clock difference was inside run-to-run noise.

## Language server and debugger

Build the language server, `araba-lsp`, with `zig build lsp`. It produces
`zig-out/bin/araba-lsp`. Editor setup is in [Editor setup](/docs/guide/editor-setup).
The server is <Status id="tooling.lsp" />, not stable: navigation and completion still
fall back to name matching in places, and watched-file invalidation and build-on-save are
not complete.

Open buffers are analyzed together, including unsaved imported files. Changing an imported
buffer refreshes its open dependents without a save. The editor never writes source or
dependency state to disk. Cancellation checks inside scanning, parsing, and recovery stop
obsolete work, and reach module and semantic boundaries. Finer checks in generic and
comptime work, C translation, and feature walks remain in progress.

| Feature | Status |
| --- | --- |
| Diagnostics with help, related information, and tags | landed |
| Hover, completion, signature help | landed |
| Go to definition, declaration, type, implementation | landed, with `araba://c/` virtual documents |
| Find references, rename, prepareRename (HIR-aware) | landed |
| Document and workspace symbols | landed |
| Formatting, range and on-type formatting, organize imports | landed |
| Code actions: `trust` wrap, resource reminders, drop skeleton, trait stubs, `switch` arm fill, C pointer wrapper | landed |
| Ownership semantic tokens and inlay hints | landed |
| CodeLens, `araba/ownershipFlow`, and `araba://` virtual documents (`layout`, `drop`, `hir`, `mir`) | landed |
| Call and type hierarchy, folding, selection, highlights, links | landed |
| `araba.aon` manifest support and configuration reload | landed |

`zig build test-lsp` runs committed JSON-RPC transcripts under
`tests/lsp_protocol/cases/*.snap` plus a per-feature suite. See
[Editor support](/docs/editor-support) for an honest inventory.

### Debugger (`araba-dap`)

`araba dap` runs the Debug Adapter Protocol server over stdio. The debugger is
<Status id="tooling.dap" />. It uses GDB/MI on Linux and LLDB's `lldb-dap` on macOS. The
adapter picks the right one for the host and reports it in its `initialize` response. Set
`ARABA_DEBUGGER=gdb|lldb-dap|auto`, or pass `"debugger"` in a launch request, to override
it. A missing engine fails `launch` with an install hint instead of hanging.
<Status id="tooling.dap.windows" /> Windows debugging is unsupported: there is no native
Windows `test-dap` job and no `cppvsdbg` or WinDbg backend, and a Windows host without a
usable LLDB-DAP fails `launch` with an actionable diagnostic.

Debug info covers the final-syntax aggregates. A `const Name = struct` shows its fields, an
`enum` its cases, and a `union(enum)` its discriminant and payload cases. A monomorphized
instance gets a readable name such as `identity(i32)`, and its unique symbol is kept.
Aggregate metadata is emitted only when the profile asks for debug info. The adapter also
supports conditional and function breakpoints, evaluate, disassemble, readMemory, and
`--trace-alloc`.

Compile with `--runtime-metadata` to embed `__araba_runtime_meta` (`v2`). For the selected
frame, the adapter then adds an **Ownership / Resources** scope that lists the function's
resource locals with their declaration sites, plus its move and drop sites. Every entry is
labelled `(static metadata)`. It is the artifact's recorded facts, not a live ownership
graph, and nothing is invented when the table is absent.

## Details

### Compiler limits

Two budgets bound how deeply one input can make the compiler recurse. Both report a
diagnostic that names the limit and the depth reached, instead of crashing. They are policy,
not grammar, and an embedder can raise them.

- **Nesting depth, 128.** Syntactic nesting of expressions, types, blocks, patterns, and each link of an `else if` chain. The lexer charges the same limit on bracket depth. A rejection is `A2001`:

  ```text
  error[A2001]: nesting depth 129 exceeds the front-end nesting limit of 128; split the expression or raise the budget
   --> src/main.ara:12:99
  ```

  A long `else if` chain recurses without opening a bracket, so it is the shape to remember.

- **Tree-walk depth, 512.** The depth of the syntax tree walked by the SIR builder. A flat chain such as `"a" + "b" + "c" + ...` parses in a loop but builds a deep tree. Exhaustion is also `A2001`:

  ```text
  error[A2001]: syntax tree depth 513 exceeds the front-end tree-walk limit of 512; split the expression or raise the budget
  ```

### Check versus build

Package `araba check` and `araba build check` verify declared artifacts and tests through
HIR. They translate required C headers, but do not compile link-only C sources, emit
backend objects, dumps, or executables, or run the linker. Existing output is preserved.
Configuration programs and declared generators still run when needed to resolve source or
headers.

<Recap>
- A package is a directory with `araba.aon`. The conventional layout needs no `build.ara`.
- Only `araba pkg resolve` and `araba pkg update` change `araba.lock`. Use `--locked` or `--frozen` to build without changing it.
- `araba test` runs each test in a fresh process. Leak checking is opt-in through `TrackingAllocator`.
- `build.ara` is a typed graph. Steps that ask for network, spawn, or broad file access need `--allow-sandbox`, and Linux enforces the network limit with Landlock and seccomp when the kernel supports ABI 4.
- `araba-lsp` is preview and `araba-dap` is experimental. Debugging on Windows is unsupported.
</Recap>

<QuickCheck
  question="A CI job must build from a committed lock and must not touch the network. Which flag?"
  options={[
    "--locked",
    "*--frozen",
    "--offline",
  ]}
  explain="--frozen is --locked plus no network and no lock or cache changes. --locked alone may still fetch, and --offline only limits sources to those already on disk."
  hint="One of the three is described as the CI setting."
/>

<NextUp prev="Standard library tour" prevHref="/docs/guide/standard-library" next="Editor setup" nextHref="/docs/guide/editor-setup" />
