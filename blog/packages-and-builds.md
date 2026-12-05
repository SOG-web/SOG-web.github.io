---
title: "Packages and Builds: One Package Model, From Identity to Binary"
description: "Ara's package system separates identity (literal-data .aon files and the araba.aon manifest) from logic (an optional per-package build.ara over a typed, category-safe graph whose generated outputs are importable modules), enforces one version per package, writes and verifies a crash-safe lockfile, publishes exactly what the manifest declares, confines every step with the OS's own sandbox, extends programs with typed native plugins, and derives a signed, inventoried release from one version identity."
date: 2026-09-18
type: blog
authors: ["The Ara Team"]
---

Build systems fail in two directions: they are either too declarative to express what a real project needs, or so powerful that they become an undocumented programming language every contributor must learn. Ara splits the difference by separating **identity** from **logic**, and then makes the pieces that matter — the manifest grammar, the typed build graph, resolution, the lockfile, publication, build authority, and extension — individually checkable. This dispatch is the package and build model end to end.

## Identity: `araba.aon` is literal data

Build configuration now skips compiler-provided platform packages alongside
`std` and `runtime`. Their C bindings come from the existing bootstrap registry
when a source import needs them. A minimal package therefore no longer compiles
platform build programs merely because the workspace provides the standard
library. The decision uses the workspace's toolchain marker, so a user dependency
with the same package name still runs its declared build program.

The manifest is literal data — parsed, not evaluated. It declares what the package *is* and what it depends on, and nothing else:

```ara
.{
    .manifest_version = 1,
    .package = .{
        .name = "atlas.cli",
        .version = "0.1.0",
        .edition = "2026",
    },
    .dependencies = .{
        .codec = .{ .version = "^2.1", .features = ["simd"] },
    },
}
```

Because it is data, tooling can read it without running code, and a dependency cannot execute at resolution time. There is exactly one manifest format; there is no brace-format alternative and no second discovery path.

### Every `.aon` file means the same thing

`.aon` is Ara Object Notation: literal data, parsed without evaluation, in one restricted grammar. `araba.aon` is the subset of that grammar that also carries the package schema — it is not an extension that happens to be data only when the file is named exactly `araba.aon`.

That distinction matters because the toolchain reads data files with the same routing as code. The release identity file at the root of the toolchain, `version.aon`, is a plain root struct of strings and integers; when a language server assumed every non-manifest file was Ara source, it fed `version.aon` to the code parser and reported `error[A2001]: unexpected token` on the first line — on a file no human ever evaluates as code.

The routing split is now explicit: any `.aon` file is parsed by the literal-data grammar and gets syntax diagnostics from it; `araba.aon` gets the syntax parse *and* the package-manifest schema validation; the editor's hover and completion documentation apply to `araba.aon` alone, while formatting dispatches on the `.aon` extension for everything. A malformed `.aon` file still reports a real diagnostic — the fix was a correct parser choice, not a silencer:

```sh
$ araba check version.aon
check ok: 'version.aon'

$ printf '.{ .version = 1 + 2 }\n' > broken.aon
$ araba check broken.aon
error[A5013]: expected `,` or `}` after manifest field `.version`
 --> broken.aon:1:17
```

With the routing fixed, `.aon` means the same thing to the compiler, the editor, and the command line: literal data. The release identity is single-sourced from `version.aon`, and every tool — the compiler's `--build-info`, the LSP, the package metadata, the SBOM, the docs — reads it as data.

### Formatting data, not code

One reason Ara chose its own literal-data form — instead of TOML or a second grammar — is that the language already owns a lexer, parser, spans, and formatter. The manifest is data, but it is *Ara* data, and it gets the same tooling as everything else:

```ara
.{
    .manifest_version = 1,
    .package = .{
        .name = "atlas.http",
        .version = "0.3.0",
        .publish = .{
            .include = ["src/**", "native/**", "LICENSE"],
            .exclude = ["native/tests/**"],
        },
    },
    .dependencies = .{
        .codec = .{ .version = "^2.1" },
        .local = .{ .path = "../local" },
    },
}
```

The formatter renders a manifest canonically: four-space indentation, trailing commas in multi-line structs and arrays, field order preserved, short scalar structs and arrays kept inline when they fit. It never evaluates anything — the output is the same literal data with normalized whitespace, and formatting it again produces identical bytes. Comments are preserved: every comment is re-emitted on its own line at the current indent, including trailing comments that were originally on a field's line. That is a deliberate canonicalization, because it makes formatting idempotent — a comment always lands in the same position the next time the file is parsed.

The parser produces a spanned literal-data tree, and the manifest module exposes a small span-based edit API:

```ara
const document = try manifest.parseDocument(allocator, source, 0, &diagnostic);
const edited = try manifest.replaceFieldValue(allocator, document, &.{ "package", "version" }, "\"0.4.0\"");
```

Only the value's span is replaced. Comments, field order, and every unrelated byte survive — which is what a package command like `araba pkg add` needs when it edits a manifest a human wrote. `araba-lsp` returns `textDocument/formatting` edits for an `araba.aon` URI, dispatching by path to the literal-data formatter, so a manifest open in an editor formats the same way the CLI formatter will. The same choice that removed a second grammar from the toolchain also removed the excuse to treat the manifest as a special case.

## Logic: optional `build.ara`

Most packages never need build logic. When they do — a custom step, a generated file, a native input — an optional `build.ara` program describes typed artifacts and dependencies over an already-resolved workspace:

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const codec = try b.dependency("codec");           // resolved, typed
    const codec_module = try codec.exportModule(b, "codec");
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    try b.addModuleDep(.{ .module = root, .name = "codec", .dep = codec_module });
    _ = try b.addExecutable(.{ .name = "atlas", .root_module = root });
}
```

The build program sees *resolved* dependencies, not version strings it must interpret. That removes the "build script reimplements the package manager" failure mode: resolution is the package manager's job, and it is already done.

### One build program per package

A `build.ara` is not a project script and not a top-level build file. It is one package describing the artifacts *that package* owns. A workspace of thirty packages is thirty small build programs, not one large one that reaches into every directory. That shape only works if two things are true: dependencies are configured before their dependents, and a dependent can ask for what a dependency published without reading the dependency's build code.

Manifests describe identity, dependencies, features, and the lock. They are parsed and resolved into one `ResolvedWorkspace` before any `build.ara` runs. A build program therefore never sees an unresolved version: `b.dependency("codec")` is a resolved edge with a real package, a real source root, and a real lock identity, or it is a configuration error. The configure phase walks the reachable package graph in deterministic post-order. For each package with a `build.ara`, the trusted runner compiles it together with a small wrapper, runs it, and finalizes the typed graph it returns. Ordinary dependencies configure for the selected target; host-side build dependencies configure for the host. Packages without a build program — most of them — contribute only their conventional `src/lib.ara` default module, which resolution already knows.

Configuration is content-addressed on the wrapper identity — the compiled `build.ara` runner embeds the resolved workspace, target/profile, features, options, and exports — so a matching configure key in the cache reuses it instead of recompiling. Exports are the boundary, configuration is per package, and the configure phase runs before the make phase.

### Publishing modules to the rest of the graph

A package publishes what other packages may use:

```ara
pub fn build(b: *Build) anyerror!void {
    const codec = try b.addModule(.{ .name = "codec", .root = b.path("src/codec.ara") });
    try b.exportModule("codec", codec);
}
```

No artifact is required: a library package declares a module and exports it. The graph may finalize with exports and no executable. A dependent consumes the export through the resolved dependency handle, never through a path it guessed:

```ara
pub fn build(b: *Build) anyerror!void {
    const provider = try b.dependency("libprovider");
    const codec = try provider.exportModule(b, "codec");
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    try b.addModuleDep(.{ .module = root, .name = "codec", .dep = codec });
    _ = try b.addExecutable(.{ .name = "exports-app", .root_module = root });
}
```

`exportArtifact` and `exportResource` publish the other product kinds. The resolved export carries an absolute origin and a kind, so the loader attributes a cross-package module to the package that actually contains it instead of rejecting it for leaving the consumer's source root. Export names are package-local and unique; a duplicate is a configuration error, and an unknown name from a consumer is too.

### Packages that need no build program

The strongest statement of "most packages never need build logic" is that a conventional package needs no `build.ara` at all. `araba build` synthesizes the graph by deterministic lexical discovery: `src/lib.ara` is the default module (exported as `lib`), `src/main.ara` or a flat `main.ara` is an executable named after the package, each `tests/*.ara` is a test artifact, each `examples/<name>/main.ara` is an executable, and each `benches/*.ara` is a benchmark executable. Discovery order is lexical and fixed, so the derived graph — and its cache identity — does not depend on directory iteration order.

The finalizer then derives an ordinary `test` step that runs every suite in order and an ordinary `bench` step that builds and runs every benchmark, while `test:<name>` and `bench:<name>` still address one product. Two products that share a name across namespaces — a test and an artifact, or two artifacts — are a configuration error rather than a silent preference, because `araba build <name>` would otherwise be ambiguous. Declaring a `build.ara` replaces conventional synthesis instead of merging two artifact sets.

The same convention is why a dependent needs no wiring to import a path dependency: the dependency's `src/lib.ara` is already the resolution target of its alias.

## A build graph of typed values, not strings

A build graph is only as trustworthy as its values. Most build systems treat a path as a string and a command as a string. That one decision is why a build can silently read outside its package, write to a location another step also writes, or invalidate a cache because a declaration moved. A string cannot say *who may write this*, *what produces it*, or *where it came from*. Ara's `build.ara` surface uses category-typed graph values instead, and the finalizer rejects the shapes that cannot be hermetic.

Every graph path carries an authorization category:

```text
PackageSourcePath      read-only file/dir under the package's published source
WorkspaceSourcePath    root-authorized workspace input
DependencySourcePath   read-only path inside a resolved dependency
DeclaredInputPath      an araba.aon `.inputs` value
GeneratedFile          an output with exactly one producer step
GeneratedDirectory     an output tree with exactly one producer step
OutputPath             an install/final destination
CachePath              an executor-owned cache location
SystemPath             an explicitly declared host/system path
```

Only `SystemPath` may be absolute or contain `..`. Every other category is rejected at configuration if it is absolute or traverses upward, and at make time the path is resolved through symlinks and must stay inside its root. A symlink planted inside a package can no longer escape it. The constructors are explicit — `b.path`, `b.workspacePath`, `b.dependencyPath`, `b.declaredInput`, `b.outputPath`, `b.cachePath`, `b.systemPath` — so a reviewer can see the authority a build program asked for.

A generated output is declared as a step's `outputs` with a generated category. There is no producerless form: a `GeneratedFile` or `GeneratedDirectory` cannot be constructed without a live step. Using a generated handle as another step's input automatically adds the producer edge, so the dependency is in the graph because the value was used, not because a build author remembered to wire it. Two outputs whose trees overlap — the same path, or a file inside another output's generated directory — are rejected before anything runs. Each output has one owner, and the graph proves it.

A directory input is a deterministic glob with a declared traversal policy (follow symlinks, hidden files, depth, extensions, includes/excludes). The finalizer expands it into the concrete, sorted list of matched files, so invalidation is reproducible and a directory input can be content-fingerprinted. There is no directory-iteration-order dependence and no implicit "read whatever is there."

A command step names a typed tool handle — an explicitly authorized system executable, or a resolved dependency's exported artifact — and an exact argument array. There is no shell command string. Environment keys and values, working-directory category, timeout, capture policy, and sandbox permissions are all explicit and all part of the cache identity. Shell use is still possible, but only by declaring a shell executable as the tool, where it stays visible in `araba build --graph`. The runner validates declared outputs after the command runs, so a tool that silently produced nothing is a diagnostic at the step, not a mystery three steps later.

Work that is not a process command is declared as a `custom` step with typed inputs/outputs and an explicit `cacheable`/`deterministic` status — an uncached step says so in the graph, together with its declaration, its `build.ara` source location, and the capability it requests. Every node and edge in the graph carries its `build.ara` source location, and outputs are promoted atomically once a step completes. Hermeticity and cacheability are properties of the graph, not conventions the build author has to remember.

### A generated file you can import

A generated output that nothing can consume is just a side effect. Because a
generated path is a typed value with exactly one producer, declaring a module
whose *root* is that value makes the generated program an ordinary module in the
graph:

```ara
const answer = Path { .category = .generated_file, .root_relative = "generated/answer.ara" };
_ = try b.addSystemCommand(.{ .name = "generate", .tool = shell, .args = [...], .outputs = [answer] });
const answer_mod = try b.addModule(.{ .name = "answer", .root = answer });
try b.addModuleDep(.{ .module = root, .name = "answer", .dep = answer_mod });
```

Source then writes `const answer = @import("answer");`. The finalizer rejects a
generated root with no producer, derives the producer edge automatically, and the
executor runs that producer before the executable's modules load. The generated
file keeps its package-relative origin and content identity — it is not a
compile-time rewrite of the source. The same model covers C: a step that produces
`generated/answer.h` is listed as a typed header on `addCModule`, and
`@import("answer.h")` resolves through the ordinary header-keyed binding with the
producer edge and include-root identity intact. There is no second import grammar
and no producerless header.

A cacheable, deterministic step — command or custom — gets a result cache keyed on
everything observable about it: graph identity, tool identity and content digest,
argument array, typed inputs with their digests, outputs, declared environment
*values*, workdir, timeout, capture policy, sandbox permissions,
host/target/profile, and glob fingerprints. Environment values participate so that
a changed input misses the cache, and they are still never printed by
`araba build --graph` or by a failure diagnostic. A hit restores the declared
outputs through the same atomic promotion path a fresh run uses.

None of this is reachable through the old string API, because there is no old
string API: the untyped tool and executable entry points were deleted rather than
deprecated, and the C-module options take typed `Path` arrays only, with the
string-to-path converter removed. A build program that wants a path says which
category of authority it means.

## Resolution: one version per package

Dependency resolution has one rule that is easy to state and easy to get wrong: **a package version appears at most once in a target dependency graph**. Satisfy requirements one edge at a time and you can end up with two copies of the same package in one build — two sets of types with the same name, two pieces of global state, and an error that surfaces far from its cause. Ara enforces the rule across the whole target graph, not per edge.

Suppose your app depends on two libraries, `a` and `b`. `a` asks for `widgets ^1.0`; `b` asks for `widgets *`. If the registry has `1.0.0`, `1.5.0`, and `2.0.0`, a per-edge resolver picks `1.5.0` for `a` and `2.0.0` for `b` and happily builds both. Nothing errors — until `a` and `b` try to exchange a `widgets` value and the compiler says they are different types. Ara resolves this by unification: it collects every requirement on a registry package in the target graph and selects the highest published version satisfying **all** of them, then re-resolves. In the example, `2.0.0` fails `^1.0`, so both `a` and `b` get `1.5.0`. One package, one identity.

When no version satisfies every requirement, the build fails with an explanation that names every requirer and requirement, in the style of PubGrub:

```text
no single version of registry package 'widgets' satisfies every requirement in
this target graph; the package model requires one version per package:
  - 'a@1.0.0' requires ^1.0
  - 'b@1.0.0' requires ^2.0
publish a version of 'widgets' satisfying all of them, or narrow the requirements
```

That is a build failure, not a coin flip. There is no "pick the newest and hope" fallback, and no silent coexistence. If `araba.lock` already records two selected versions of one package — an older, internally inconsistent lock — an ordinary or `--frozen` build reports it as stale rather than quietly diverging from it. `araba pkg resolve` is the explicit repair: it unifies and rewrites the lock. This keeps the guarantee that normal builds never rewrite resolution state.

`build_dependencies` run on the host and are deliberately outside target-graph unification. A code generator may use a different version of a package than the code it generates, because it never links into the target artifact. That is the single allowed exception, and it is stated rather than implied. A yank removes a version from *new* selection but never breaks a locked build: if the yanked version was the unified choice, `pkg update` re-unifies to the next highest version satisfying every requirement — one solver decision, not one per edge — while `--frozen` keeps resolving the pinned, yanked version.

The rule "one version per package" is what makes a dependency graph a graph of types rather than a pile of coincidentally-named copies. Enforcing it centrally — with a real conflict explanation and a repair path — is the difference between a resolver that usually works and one whose failures are diagnosable.

## Determinism: a lockfile you can kill

Lockfiles are written rarely, by processes that are usually fast, on machines that are usually healthy. That is exactly the profile of code whose failure modes go unnoticed until a CI runner is preempted mid-write and leaves a truncated file that turns into a confusing parse error two weeks later. Ara treats the lock write as a crash-safety problem, and treats `--frozen` as a precise contract rather than a vague promise.

`araba.lock` is written to a temporary file, `fsync`ed, then atomically renamed into place, with an advisory guard in `.araba-cache/araba.lock.lock` serializing concurrent resolvers. A process killed between the write and the rename cannot expose partial bytes: the destination still holds the previous complete lock. That invariant is proven two ways: a deterministic unit test interrupts the write at the exact point before the rename and asserts the previous lock survives, no partial file is left behind, and a later write still replaces it; and a fault-injection harness reproduces it across process boundaries — several `araba pkg resolve` processes contend on the guard at once, and a resolver is `SIGKILL`ed mid-write across many rounds, with the surviving lock required to parse and verify after every round.

Testing across processes matters. In-process threads share an address space and an allocator; two independent resolvers share neither, and only the second case exercises the advisory lock the way CI and a developer's editor will.

`--frozen` implies `--locked`: a complete `araba.lock` must exist and match, the lock is never rewritten, and the network is never touched at the Git or registry layer. It is the right mode for CI. It does **not** sandbox a `build.ara` step — a step that spawns a process can still reach the network; bounding that is the domain of the declared-authority model below, and we would rather say so than imply a guarantee the compiler does not yet enforce.

A path dependency inside a workspace records only the `sha256` of its `araba.aon`, not its source tree. Editing a workspace member's source therefore does not invalidate a locked or frozen build — local iteration stays fast. Editing its manifest is drift and fails until `araba pkg resolve` runs. Immutable sources (Git and registry) always hash their full tree. The rule is simple to state and test: `--frozen` bounds resolution and the network, not local source bytes. CI that needs byte-level pinning of workspace members should depend on them as Git or registry sources. The build modes make the guarantee operational:

- `--locked` — fail if the lock would change;
- `--frozen` — resolve nothing;
- `--offline` — never touch the network.

So a CI build either reproduces the committed resolution or fails loudly. There is no "it worked on my machine because the resolver picked something new."

### Immutability beyond the lockfile

The same principle applies to everything a build or a CI run consumes, not just package sources. A version *label* is not a version: a reference that its owner can retarget means the same commit of your project can run a different body of code on two consecutive days. Third-party automation consumed at build or CI time is therefore pinned to immutable commit identifiers (or digest-pinned images), so a retargeted tag fails the gate instead of silently changing what runs.

Determinism also applies downward into testing. A fuzz corpus of hand-written probes proves the harness runs; it does not prove the grammar is exercised. Ara's fuzzer seeds are drawn from the committed surface — the full final-syntax grammar, a representative compile-fail program, and real macro and record-layout inputs — and the seeds are deliberately host-neutral: raw toolchain dumps embed the host's built-in universe and differ between Linux and macOS, so the committed seeds are the inputs the repository itself writes, with addresses and paths stripped. A reproducible pipeline pins every input it consumes, including the ones that look like labels.

## Publishing what you declare

A package manager has one job it cannot get wrong: the bytes a consumer downloads must be the bytes the publisher intended to ship. Most of the failure modes here are not exotic attacks; they are accidents. A broad glob sweeps up `zig-out/`. A symlink points at a build cache outside the tree. Two paths name the same file and the archive carries it twice. Each one silently changes what a version means.

The manifest already knows what a package is. It also declares what it publishes:

```ara
.{
    .manifest_version = 1,
    .package = .{
        .name = "atlas.http",
        .version = "0.3.0",
        .publish = .{
            .include = ["src/**", "native/**", "LICENSE", "README.md"],
            .exclude = ["native/tests/**"],
        },
    },
}
```

`araba pkg publish` writes exactly that set. `araba pkg check` runs the same selection, so a package that fails the check cannot produce a different archive later. The manifest itself is always included: a published package without an `araba.aon` is unusable.

Patterns are relative globs. Absolute paths and any `..` segment are rejected when the manifest is parsed, with a source span on the offending literal. The filesystem-level checks run at publish and check time:

- every selected file is resolved through symlinks and must stay inside the package root, so a symlink cannot publish bytes from outside the package;
- two paths that canonicalize to the same real file are an error, not two archive entries;
- VCS, cache, and build-output directories are never walked, so `zig-out`, `zig-cache`, `.araba-cache`, `node_modules`, and `target` cannot be swept in by a broad include.

An escape is reported against the include pattern that selected it, so the fix is a manifest edit rather than a debugging session. Selection is ordered by lexical relative path. The content digest hashes normalized `/`-separated paths and file bytes — never permissions, timestamps, or the host path separator. That is the same digest the resolver recomputes from a published tree and compares against `araba.lock`, so publication and verification cannot disagree. A package's identity does not depend on which machine published it or which filesystem it sat on. Publishing an existing `(name, version)` with different bytes is refused; re-publishing identical bytes is a no-op. Immutability is the default rather than an operator policy.

Publication and the build graph agree on the same promise. A publishable package (not `.private`, with a name) may only reference source, native, and declared inputs that its `.package.publish` selection includes. Finalization checks every module root, test root, native source and object, and declared input against the resolved publication plan; a referenced-but-unpublished file is an error naming the path, instead of a package that publishes because it built and then fails to build where it is consumed.

Supply-chain safety is usually described as a problem of signatures and registries. Those matter, but the first requirement is simpler: the publisher and the consumer must agree on *what the package is*. Ara makes that agreement a declared, path-safe, deterministic file set — and enforces it at both ends.

## One toolchain version, one release gate

A package system also has to answer "which toolchain is this?", and a toolchain
without a single version story cannot be verified by anyone but the people who
built it. The compiler used to report one number from the CLI, carry another in its
build file, and say nothing machine-readable about schemas, editions, or what a
release actually contained.

`version.aon` is now the only place the semantic version, the accepted source
edition, and the diagnostic, manifest, and runtime schema versions are written. The
build injects them into compiler options, and `araba --version`,
`araba --build-info`, the language server's `serverInfo`, the toolchain package
manifests, the editor packages, the release metadata, and the SBOM all consume that
one file. A CI job fails the matrix when any copy drifts or when two diagnostics
share a code, so "derived from one source" is enforced rather than intended.

A package pins the contract it expects rather than trusting a coincidence:

```aon
.package = .{
    .edition = "2026",
    .ara_version = ">=0.1.0",
}
```

A mismatch is `error[A5018]` reported at the offending span. There is no
legacy-syntax edition and no migration flag for the pre-cutover spelling — the hard
cutover stays hard, which is what keeps the surface small enough to guarantee
anything about it.

What a release contains is derived from the same identity. Every Tier 1 host
(Linux x86_64, macOS arm64) produces checksummed binaries, a self-contained
toolchain tarball, a CycloneDX 1.5 SBOM, and release metadata; each host's
`SHA256SUMS` is signed keylessly through the CI identity and its build provenance
attested; and publication is immutable — a job refuses to replace an existing
version. The SBOM enumerates the adapted third-party components, the bundled
toolchain pieces, and every pinned C library with its license, tree hash, and
advisory URLs, so "what is in this binary" is a question with a machine-readable
answer.

The gate and the verification path are one pair of commands: publication is
refused while any listed blocker is open, and `tools/release.py verify-release
<dir>` re-checks a downloaded directory — checksums, SBOM, metadata, and signatures
when present. A dry-run mode exercises the whole sign-and-verify path end to end
without publishing. The written policies match the gate: the license, security,
support, and changelog files are in place, and [Upgrade and migration](/docs/guide/migration)
is the practical map across hard cutovers and minor bumps. Source editions,
diagnostic and manifest schema versioning, lockfile integrity, debugger and
language-server expectations, native string semantics, and C ABI stability are all
covered by that contract — and the Ara-internal ABI deliberately promises nothing,
because the compiler's own module boundary is not a public interface.

### What you unpack

A downloaded compiler that still asks you to install LLVM, `clang`, and Zig is not
a release; it is a build recipe with a tarball on top. For Tier 1 hosts that
dependency set is gone. The toolchain archive contains:

- `araba`, `araba-lsp`, and `araba-dap` with **LLVM statically linked** — a loader
  dump on the shipped binary shows no `libLLVM*`, `libclang*`, or `liblld*`.
- `lib/araba/zig/`: a self-contained Zig plus `clang` and `clang++` shims that
  drive `zig cc` and `zig c++`, which is where `clang`, `LLD`, and the libc headers
  and CRT actually come from.
- `lib/araba/{std,runtime,packages}/`: the sources `@import("std")` resolves
  against, located **relative to the executable**, not to an install prefix baked
  in at build time.

Driver resolution probes beside the executable before any child process starts,
and the language server activates the same layout, so moving an unpacked toolchain
still compiles and still completes the standard library. `araba --build-info`
reports which mode a binary is in — `self-contained` or `development`, where a
checkout keeps using the host's `clang` and `zig`. `--freestanding` does not shrink
the bundle; it only skips the hosted `main` trampoline. What remains a host
requirement is the operating system's own C library and SDK, which every Tier 1
machine already has.

The bundle is declared rather than implied: a ledger records LLVM, `clang`, `LLD`,
Zig, and `zstd` with version, SPDX license, and role, and the release job turns
those entries into SBOM components alongside the pinned C libraries. Two failures
block a release: a shipped binary that regains a forbidden loader dependency, and a
clean-host smoke test — run with stubs for `clang`, `cc`, `ld`, `zig`, and
`llvm-config` refused — that cannot build a program importing `std`. This is
packaging, not a new backend: the compiler still generates through LLVM, it just
carries what it needs.

## Builds run under declared authority

A package build is arbitrary code that runs on your machine, often without you reading it. Most ecosystems treat that as unavoidable: the build script is a shell with the user's full privileges. Ara's model makes authority explicit and enforced — a build step may do exactly what it declared, and nothing else.

A build program declares what it needs. Those declarations are checked against the same effects mechanism that governs runtime code:

```ara
// This step may read declared inputs, but not perform I/O.
@effects(no_io)
fn generateTables(schema: Input) !Artifact { ... }

// This step may perform I/O; the documented upper bound is its authority.
@effects(io)
fn fetchToolchain() !Toolchain { ... }
```

A step that did not declare I/O cannot open a file; one that did not declare network access cannot make a request. Because effects are transitive, a helper called by a restricted step cannot smuggle in the capability either. The build is a capability graph, not a trust exercise.

Authority is only half the story; the other half is *inputs*, and that is what the typed graph above provides. A build is reproducible when its inputs are declared and content-addressed:

- source files, declared headers, and embedded inputs are named, and hash into cache identity;
- a generated file is an artifact with a producer in the graph, not a file that happens to exist;
- the lock file pins resolution, and `--locked` / `--frozen` / `--offline` fail rather than silently re-resolving or reaching the network.

The result is a build where "it worked on my machine" has a specific, checkable meaning: the same declared inputs and authority produce the same outputs.

A build script is a supply-chain attack surface. If a dependency can read `~/.ssh`, exfiltrate environment variables, or fetch code at build time, then installing it is running untrusted code with your privileges. Declared authority changes that calculus: a code-generation step that only transforms a schema cannot read your home directory, because it never declared `io` and the compiler rejects the attempt; the set of steps that may touch the network or the filesystem is small, explicit, and visible in the build graph; undeclared reads cannot influence the output, so two builds with the same declared inputs agree; and because compile-time evaluation is pure, a dependency cannot exfiltrate during `comptime` either.

A typed graph that says `network = false` is still only half a promise. Until the
operating system refuses the `connect`, a dependency's build program has the host
authority of whoever ran it — home directories, credentials, sibling checkouts, the
network. So the declarations are backed by the platform's own confinement, and the
same permission model covers every configure program and every command or custom
step at make time:

- **Filesystem.** Declared read roots (package, inputs, system tool paths) and
  declared write roots (cache, staged outputs); everything else is denied.
- **Network.** Off by default. A step that wants TCP declares `network` on the
  typed step *and* the invocation passes `--allow-sandbox`; the OS then allows or
  denies bind and connect.
- **Environment.** Declared keys only. `HOME`, `SSH_AUTH_SOCK`, an ambient `PATH`,
  and locale never reach the child unless the step listed them.

Linux enforces this with Landlock (filesystem plus TCP); macOS uses a
`sandbox-exec` seatbelt profile. A host with no backend fails closed unless
`--allow-unsafe-build` is explicit, and an unsafe run prints a warning and is never
written into the step cache — the flag is an escape hatch for unsupported kernels
and CI images, not a compatibility mode. The failure modes are pinned by fixtures:
a step that declares `network` without `--allow-sandbox` is refused with its
declaration site; reading an undeclared credential path fails at the OS boundary;
an undeclared outbound connect fails with `Permission denied`; and a symlink that
escapes the package root is rejected by containment before the step ever runs.
Because the permission set, the environment, the tools, and the workspace and lock
identity all fold into the cache key, the same declared step from two different
absolute checkout paths produces byte-identical output.

The network half of that story is narrower than the filesystem half, and the narrowing is a kernel-version fact rather than a design choice. Landlock gained TCP restriction in Linux 6.7. On an earlier kernel the filesystem rules are applied and the network rules are *not* — the backend does not fail, it silently omits what it cannot enforce, and the run still reports network denial as `enforced`. A step that declared `network = false` on such a host can open an outbound connection, and nothing in its output says so. Anything reading a sandbox report has to know that: `enforced` on the network axis means "a backend supporting TCP restriction was available and applied", and on a pre-6.7 kernel that is false. Two further gaps are permanent rather than versioned. Landlock governs TCP; UDP and Unix-domain sockets are outside it, so a sandboxed step is not prevented from reaching a local daemon over either. And the macOS backend is `sandbox-exec`, which Apple has deprecated in favour of the App Sandbox — it works, and it is what ships, but it is a deprecated mechanism carrying a security boundary, and anyone planning a hardened macOS build pipeline should know it.

What is not claimed: containment against kernel bugs, hostname-scoped network allowlists on backends that can only do all-or-nothing TCP, denial of UDP or Unix-domain sockets on any host, a Windows AppContainer backend, or network enforcement on a Linux kernel below 6.7 — unsupported hosts use the explicit opt-in today, and a pre-6.7 kernel with a usable Landlock backend is the one case where a host is neither "unsupported" nor actually enforcing the network axis. Detecting the kernel version and refusing to report `enforced` without it is the fix we owe, and it is not yet written. And `--frozen` remains a resolution contract; it is not a substitute for the sandbox. The lock file, content-addressed resolution, the locked/frozen/offline modes, the typed input graph, and the OS enforcement are all shipped; the declared-authority model is no longer a promise the executor merely checks in its own process — with the version caveat above recorded rather than left to be discovered.

## Native plugins: extension without a runtime

A plugin system is an admission that a program wants to be extended after it was built. The common answers are an embedded scripting language, a loose C ABI with void pointers, or recompiling the world. Ara's answer is a third option: shared libraries with a typed, versioned boundary that the compiler and tools understand.

A plugin is a shared library built by the same package and build graph as any other artifact. It exports a declared interface — a set of functions and types — and the host loads it dynamically. Because it is an ordinary build artifact, it participates in caching, cross-compilation, and reproducible builds rather than being a special case bolted onto the runtime.

```ara
// plugin entry points, exported with a C ABI so any host can load them
export(.c, name = "atlas_plugin_init")
fn init(host: *const Host) c_int { ... }

export(.c, name = "atlas_plugin_describe")
fn describe() [*c]const PluginInfo { ... }
```

The boundary between host and plugin is the dangerous part, so it is explicit: a declared interface rather than ad-hoc symbol names; a version checked at load, so a host refuses an incompatible plugin with a clear error instead of crashing; C-ABI types at the boundary, so layout and calling convention are pinned and a plugin can be built by a different toolchain; and ownership rules stated — who allocates, who frees, and whether a handle may outlive the call. A typed ABI is what turns "it worked until it didn't" into "the host rejected plugin version 2 because it needs 3."

Loading a shared library is not ambient. It is an effect, and a program that does it declares it, so a sandboxed or high-assurance build can forbid it — the same discipline that keeps build scripts from reaching the network. A plugin host can require `no_alloc` or `no_panic` adapters, and the compiler can check the host side of the boundary.

A scripting layer would add a second language, a second set of semantics, and a runtime in the middle of your program. A native plugin keeps one language, one set of ownership and error rules, and native performance — at the cost of a real ABI that has to be versioned and checked. Ara's bet is that the checked ABI is worth it: extensions become components, and the boundary is something the type system and the build can reason about instead of a convention.

That bet is now implemented end to end. `araba --shared src.ara out.so` and
`build.ara`'s `add_shared_library` emit a shared object with no hosted `main`, in
the same graph as any other artifact, and `araba build install` places the result
under `<prefix>/lib` alongside its graph dependencies. The boundary itself is one
exported C-ABI accessor:

```ara
export(.c)
fn plugin_descriptor() PluginApi { ... }
```

`PluginApi` is an `extern struct` carrying an `abi_version`, a C name, and
non-optional function pointers, and `dl.loadPlugin(PluginApi, path, 1)` validates
the version before it resolves anything, reporting missing symbols rather than
crashing on a null load. Writing that layout by hand is optional:
`@(plugin_export, version = N)` on an `interface` emits the same descriptor and
accessor during a shared build — sugar over one ABI, not a second one. A host does
not consult `LD_LIBRARY_PATH` either: `add_artifact_dependency(host, plugin)` fixes
build order and generates the plugin path table the host imports, and `araba doc
--emit-h` headers now carry `ARABA_EXPORT`, struct layouts, and function-pointer
typedefs instead of `void*`.

Out of scope, deliberately: loading Ara *modules* at runtime, hot reload, state
migration across versions, and any ABI compatibility promise beyond the explicit
`abi_version` check.

## Why this design

- **One format.** Data for identity, code only when logic is needed — and every `.aon` file is unambiguously data to every tool.
- **Resolution is not reimplemented.** Build programs consume a typed, already-resolved graph.
- **Values, not strings.** Paths carry their authority, generated outputs carry their producer, and commands are declared tools with argument arrays.
- **One version per package.** Unification across the whole target graph, with a conflict explanation and a repair path.
- **Reproducibility is a mode, not a hope.** Locked/frozen/offline builds fail rather than drift, the lock write is crash-safe, and every consumed input is pinned.
- **Publication is declared.** The published set is explicit, path-safe, and hashed with the same digest the resolver verifies.
- **Least privilege by construction.** Build steps declare what they may do, and the operating system enforces it.
- **Extension is a build artifact.** A plugin is a typed, versioned component, not a script interpreter.
- **One version.** Toolchain identity, edition, and schema versions come from one file, and a release is signed, attested, and inventoried.

The result is a package system that is small for the common case and still expressible for the hard one — without a second manifest format hiding in a build script.

## Further reading

- 🧭 [Developer Tools guide](/docs/guide/developer-tools) · [Native Plugins guide](/docs/guide/native-plugins) · [Standard Library guide](/docs/guide/standard-library)
- 💻 [Contribute on GitHub](https://github.com/SOG-web/araba)
