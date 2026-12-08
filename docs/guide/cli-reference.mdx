---
title: CLI reference
description: Every araba command and global flag, checked against the driver's own usage text, with exit codes.
sidebar:
  label: CLI reference
---

<ChapterHeader part="Part VI · Tooling" minutes={10} status="tooling.pkg-cli" needs="Native plugins" needsHref="/docs/guide/native-plugins" />

`araba` is one program. Give it a source file and an output name and it compiles a native
binary. Give it a command name and it builds, tests, formats, or inspects a package. This
page lists every command and flag. It follows the usage text in the driver
(`compiler/driver/main.zig`), and `araba --help` and `araba <command> --help` print the
same text. For the workflow around these commands, see
[Developer tools](/docs/guide/developer-tools).

<Objectives>
  <li>choose the command for a job</li>
  <li>read a command's flags</li>
  <li>pick the right global flags for profiles, targets, caches, and diagnostics</li>
  <li>interpret the exit status</li>
</Objectives>

This page assumes `araba` is on your `PATH`. A source build puts it at `zig-out/bin/araba`.
See [Build from source](https://github.com/SOG-web/araba#build-from-source). The package
commands are <Status id="tooling.pkg-cli" />.

## Two ways to call it

```text
araba [--flags] <source.ara> <output>     # compile one file to a native binary
araba <command> [flags]                   # run a subcommand
```

`--help` or `-h` prints the global usage, and `araba <command> --help` prints that command's
flags. An unknown global flag, an unknown flag on a known command, or a known flag with a
bad value (for example `--backend=cranelift` or `--profile=bogus`) exits with status 2 and
an actionable message. It is a usage error, never an internal compiler error.

A first run, from a directory that holds `hello.ara`:

```sh
araba hello.ara hello
./hello
```

## Commands

| Command | Purpose |
| --- | --- |
| `araba <file.ara> <out>` | Compile one source file to a native binary. |
| `araba build [step]` | Configure and run a package graph (`build.ara`, or the synthesized default). |
| `araba run [artifact\|file.ara]` | Build an executable and run it with the terminal's real stdio. `--watch` rebuilds and restarts on changes. |
| `araba check [file.ara\|file.aon]` | Typecheck only. A `.aon` file is checked as literal data. |
| `araba fmt [--check] <file...>` | Format `.ara` source or `.aon` literal data. |
| `araba test [flags] [file.ara\|dir]...` | Run `test "name" { }` blocks or compile-fail fixtures. With no path, discover package tests under `src/` and `tests/`. |
| `araba bench <file.ara>` | Run declared microbenchmarks. |
| `araba fuzz <file.ara>` | Mutational harness over `fuzz_*` byte-slice entry points. |
| `araba doc [flags] <file.ara\|dir>` | Generate API documentation from typed HIR. |
| `araba lint <file.ara>` | Static analysis for safety and unused mutable variables. |
| `araba emit-h [--output=header.h] <file.ara>` | Emit a C header for `export(.c)` symbols. |
| `araba translate-c [flags] <header.h>` | Print deterministic Ara bindings for a C header. |
| `araba cache <clean\|verify> [-C dir]` | Remove or inspect the package `.araba-cache`. |
| `araba pkg <subcommand>` | Package manifest utilities. |
| `araba dap` | Run the Debug Adapter Protocol server over stdio. |

`araba-lsp` is a **separate binary**, not an `araba lsp` subcommand. See
[Editor setup](/docs/guide/editor-setup).

### Command flags

```text
araba build [-C dir] [--diagnostic-format=json] [--dump=build_graph] [--list]
            [--graph[=json]] [--why <node>] [--explain-rebuild] [--cache-hir]
            [--target=triple] [--prefix=dir] [--locked|--frozen|--offline]
            [--allow-sandbox] [--allow-unsafe-build] [-Dname=value]...
            [step [artifact]] [-- passthrough...]
  steps: <exe-name> | test | run | check | install | fmt | docs | bench

araba run     [-C dir] [--watch] [--target=triple] [--diagnostic-format=json]
              [--explain-rebuild] [--cache-stats] [--profile=<name>] [-v]
              [artifact|file.ara] [-- passthrough...]
araba check   [-C dir] [--diagnostic-format=json] [file.ara|file.aon]
araba fmt     [--check] <file.ara|file.aon>...
araba test    [--list] [--quiet] [--filter <substring>] [--format=human|json]
              [--compile-fail] [--no-ara-cache] [--no-dsym] [file.ara|dir]...
araba bench   <file.ara>
araba fuzz    <file.ara>
araba lint    <file.ara>
araba cache   <clean|verify> [-C dir]
araba dap

araba doc         [--output=dir] [--format=portable|blume]
                  [--route-prefix=/docs/api/generated] <file.ara|dir>
araba emit-h      [--output=header.h] <file.ara>
araba translate-c [--target=triple] [--include=dir]... [--define=NAME[=VALUE]]... <header.h>
```

### `araba build`

A step is the name of an executable (the default is the first one declared), or one of
these:

| Step | What it does |
| --- | --- |
| `run [artifact] [-- args...]` | Builds a named executable and runs it, forwarding the exit code. Output is captured for build-graph reporting. |
| `test` | Runs every declared test suite in order. A fresh package with no tests succeeds. |
| `check [artifact]` | Builds every declared artifact without linking anything. |
| `install [--prefix=dir]` | Copies the default executable into `<prefix>/bin`. |
| `fmt` | Formats every `.ara` and `.aon` file under the package. |
| `docs` | Writes API documentation. |
| `bench` | Builds and runs benchmarks. |

| Flag | Effect |
| --- | --- |
| `-C dir` | Run as if started in `dir`. |
| `--list` | Print configured artifacts, steps, exports, and options. Nothing is built. |
| `--graph[=json]` | Print the configured build DAG. Nothing is built. |
| `--why <node>` | Print a reachability chain from a default step to a node. |
| `--dump=build_graph` | Write the JSON debug dump derived from the typed graph. It is never a build input. |
| `--locked` | Require a current `araba.lock` and never rewrite it. |
| `--frozen` | `--locked`, plus no network and no lock or cache changes. Use it in CI. |
| `--offline` | Use only immutable sources already available, and report what is missing. |
| `--allow-sandbox` | Grant a step the privileges it declares (`network`, `spawn`, `read_any`, `write_any`). |
| `--allow-unsafe-build` | Run without an OS sandbox when the host cannot enforce the policy. The result is uncacheable. |
| `-Dname=value` | Set a typed build option declared in `build.ara`. |
| `-- args...` | Pass the rest to the program that runs. |

### `araba run`

`araba run` builds the selected executable and runs it with **inherited stdio**: the program
reads your terminal directly, and its exit code becomes the shell's. A positional ending in
`.ara` is compiled in file mode, and the binary lands under the package's `out/bin/run/`.
Any other positional names an artifact, and the default is the first declared executable.
Everything after `--` goes to the program. Unlike the `araba build run` step, which captures
output, `araba run` is interactive.

`--watch` keeps the session alive. It polls content digests of `src/**.ara` and the
root-level manifests and entry modules (`araba.aon`, `araba.lock`, `araba.cflag`,
`build.ara`, `version.aon`, `main.ara`, `lib.ara`, `mod.ara`), and rebuilds when one
changes. A successful rebuild stops the running program (`TERM`, then `KILL` after one
second) and starts the new one. A failed rebuild prints diagnostics and the old binary keeps
running. Digests come from bytes, never mtimes, and `out/`, `.araba-cache/`, and `zig-out/`
are never watched. C headers and files outside `src/` are not watched. Ctrl-C or `SIGTERM`
quits with status `130`.

### `araba test`

With paths, `araba test` runs `test "name" { }` blocks in those files or, for directories,
recursively. With no path, it finds the nearest `araba.aon` and discovers test-bearing
files under `src/` and `tests/`. Outside a package that is a usage error.

| Flag | Effect |
| --- | --- |
| `--filter <substring>` | Select tests whose name contains the substring. |
| `--list` | Print matching names and locations without compiling or running. |
| `--quiet` | Hide passing-test output. Failures always show. |
| `--format=human\|json` | Choose the reporter. `--format json` is also accepted. |
| `--compile-fail` | Treat files as compile-fail fixtures. |
| `--no-ara-cache` | Bypass Ara HIR/MIR/object caches for bundle builds while keeping C-translation caches. |
| `--no-dsym` | Skip Darwin `dsymutil` bundle generation when compiling test binaries. |

The runner compiles one bundle, then starts a fresh process per test, so an assertion exit
or a panic cannot stop the later tests. The human summary counts passed, failed, panicked,
and not-run tests separately.

`--format=json` writes one JSON object to stderr, with `schema_version`, `command`, `tests`,
`diagnostics`, and `summary`, and leaves stdout empty. Each test event has `name`, `file`,
`line`, `column`, `status`, and captured `output`. A status is `passed`, `failed`,
`panicked`, `not_run`, or `listed`. A source that cannot be read, parsed, or compiled gives
`not_run` events, not `failed` ones, and the compiler diagnostics go in the separate
`diagnostics` array. A bundle compile failure marks every test in that bundle `not_run`,
while valid files in the same package keep their own results.

### `araba pkg`

```text
araba pkg init [name] [--lib|--bin|--workspace] [--force]
araba pkg check [--locked|--frozen|--offline] [--json]
araba pkg tree [--json]
araba pkg resolve
araba pkg update
araba pkg emit-interface
araba pkg publish [--registry DIR]
araba pkg workspace list
```

`pkg init` scaffolds an executable (the default), a library, or a workspace, and refuses to
overwrite existing project files without `--force`. Only `pkg resolve` and `pkg update` may
change `araba.lock`. `pkg tree`, `pkg check`, and `pkg publish` never rewrite resolution
state.

## Global flags

These apply to the plain `araba <file.ara> <output>` form, and most are accepted by
`araba build` too.

### Output and diagnostics

| Flag | Effect |
| --- | --- |
| `--diagnostic-format=json` | Machine-readable diagnostics. Branch on `code` and navigate with `primary_span`. |
| `--dump=tokens\|ast\|hir\|mir\|llvm_ir` | Write that compiler stage to the output path. |
| `--emit-facts[=json]` | Emit the resolution and ownership fact record. |
| `--timings=json` | Structured phase and build timings. |
| `--backend-timings` | Report per-backend timing. |
| `--perf-report=json` | Optimization report as JSON. |

### Compilation and code generation

| Flag | Effect |
| --- | --- |
| `--target=triple` | Cross-compile. Cross-linking runs `zig cc`, so `zig` must be on `PATH`. |
| `--profile=debug\|release-safe\|release-fast\|release-small` | Optimization profile. |
| `--opt=<level>` | Optimization level (`-O<level>`). |
| `--backend=baseline\|llvm` | Backend. LLVM is the production tier. |
| `--lto=off\|thin\|full` | Link-time optimization. |
| `--sanitize=address\|undefined\|thread` | Instrument with a sanitizer. Comma-separated. `asan`, `ubsan`, and `tsan` also work. |
| `--fast` | Wrapping overflow (implies relaxed checks). |
| `--checked` / `--no-checked` | Toggle checked arithmetic. |
| `--bounds-checks` / `--no-bounds-checks` | Toggle bounds checks. |
| `--assertions` / `--no-assertions` | Toggle assertions. |
| `--facts` / `--no-facts` | Toggle the persisted fact store. |
| `--strip` / `--no-strip` | Strip symbols from the artifact. |
| `--frame-pointers` / `--no-frame-pointers` | Toggle frame pointers. |
| `--panic=trap\|abort` | Panic strategy. |
| `--emit-debug-info` | Emit DWARF debug info. |
| `--no-dsym` | Skip Darwin `dsymutil` `.dSYM` bundle generation while keeping normal compilation. |
| `--runtime-metadata` | Embed `__araba_runtime_meta` (`v2`) for the debugger. |
| `--freestanding` | Skip the hosted-process assumptions. It still links the host libc. |

### Caching and rebuilds

| Flag | Effect |
| --- | --- |
| `--cache-stats` | Report C-object cache hits and misses, and the artifact size. |
| `--no-cache` | Turn the cache off for this run. |
| `--no-ara-cache` | Bypass Ara HIR/MIR/object caches while keeping the C-translation cache enabled. |
| `--cache-hir` | Reuse persisted per-declaration HIR digests. Opt-in, implies `--cache-stats`. A miss or unverifiable input recomputes. It changes no emitted artifact and is not a speedup. |
| `--explain-rebuild` | Say why the artifact was rebuilt. |
| `--explain-loading` | Print the resolution query path. It is observational, runs in shadow mode, and never changes the artifact. |
| `--explain-invalidation` | Say which cached inputs were invalidated. |

### Observability

| Flag | Effect |
| --- | --- |
| `--explain-escape[=json]` | Explain why a value escaped to the heap. |
| `--explain-devirtualization[=json]` | Explain devirtualization decisions. |
| `--explain-bounds[=json]` | Name each bounds-check decision and its reason. |
| `--verbose` | Verbose diagnostics. |
| `--trace-alloc` | Trace runtime allocations. |

### Identity

| Flag | Effect |
| --- | --- |
| `--show-dependency-warnings` | Also print warnings from dependency packages, the standard library included. By default only the package being built reports warnings. `ARABA_SHOW_DEPENDENCY_WARNINGS=1` does the same. |
| `--version` | Print the compiler version. A Debug-built compiler adds a note that it compiles slower than a release build. |
| `--build-info` | Print the machine-readable release identity as JSON, derived from `version.aon`. It includes `compiler_optimize` (`debug`, `release-safe`, `release-fast`, or `release-small`), the optimize mode of the compiler itself. |

## Exit status

| Status | Meaning |
| --- | --- |
| `0` | Success, including a package test run with no matching tests. |
| `1` | A compile, test, or runtime failure, including a panicked test. |
| `2` | A CLI usage error: unknown command or flag, a bad flag value, or `araba test` with no path outside a package. |
| `3` | A gate or tooling integrity failure, such as a stale or unreadable case table. |

Never confuse a `1` (your program failed) with a `3` (a defect in the repository's tooling).

## Details

Package `araba check` and `araba build check` stop after semantic analysis and HIR
verification. Required C header translation still runs. Link-only C object work, backend
emission, and final linking are skipped. Checks keep existing artifacts and make no
executables or dumps. Build configuration and declared generators still run when needed, so
those programs may need their own compilers and linkers even though the checked artifact
does not.

<Recap>
- `araba <file.ara> <out>` compiles one file. Every other job is a command.
- `araba run` is interactive. The `araba build run` step captures output.
- Use `--locked` or `--frozen` for reproducible builds. Only `pkg resolve` and `pkg update` change the lock.
- Exit `1` is your program's failure and exit `2` is a usage error.
- `araba-lsp` is a separate binary.
</Recap>

<QuickCheck
  question="`araba hello.ara hello --profile=bogus` exits with which status?"
  options={[
    "1, the build failed",
    "*2, an invalid flag value is a usage error",
    "3, a tooling failure",
  ]}
  explain="A bad flag value is a user error and exits 2 with an actionable message. It is never an internal compiler error."
  hint="The table of exit statuses lists usage errors."
/>

<NextUp prev="Native plugins" prevHref="/docs/guide/native-plugins" next="Upgrade and migration" nextHref="/docs/guide/migration" />
