---
title: Design decisions
description: The language and library design decisions that are settled, and the questions still open, each with the issue that tracks it.
sidebar:
  label: Design decisions
  icon: help-circle
  order: 17
---

This page is the running record of design decisions for contributors. **Settled decisions** are rules the compiler and standard library already follow; change them only through an RFC. **Open decisions** are questions still being worked, each with its tracking issue. A decision moves from open to settled when its closing issue lands in `linear/done/`.

---

## Settled Decisions

<Accordion>
  <AccordionItem title="Inferred Public Error Sets" defaultOpen>
    Inferred error sets (`!T`) may only appear on non-`pub` functions. Public functions must name a concrete error set (`E!T`) or use `anyerror!T` (enforced via diagnostic `A3014`).
  </AccordionItem>
  <AccordionItem title="Local Resource View Escape (A3029)">
    Pointers and slices derived from a still-owned resource local cannot escape via return or store. Hand-offs must use the **Steal API** (`trust { forget(owner) }`).
  </AccordionItem>
  <AccordionItem title="Resource Interior API Warnings (A3030)">
    Returning or escaping a pointer/slice through a borrowed `*Resource` receiver triggers warning `A3030` to alert authors to call-site lifetime contracts.
  </AccordionItem>
  <AccordionItem title="FFI / libc Package Boundary (OLA-133 / OLA-9)">
    **Rule:** a portable `std.*` module may never call a C module (`libc.*` or
    a future platform package) from arbitrary call sites. High-level I/O modules
    (`std.fs`, `std.io`, `std.net`, `std.environment`, `std.tty`,
    `std.process_spawn`, `std.testing`) call `araba_runtime_*` hosted entry
    points (OLA-9). Those entry points live in `std/src/runtime/hosted.c` and
    are the CRT/OS boundary for hosted targets. Capability structs (`OsFs`,
    `OsConsole`, `OsEnvironment`, …) remain the swappable surface for tests and
    alternate OS backends. Nothing reaches the OS through a bare
    `const stdlib = @import("stdlib.h");` in those high-level modules (`std.cstr` may still
    use a C string header at the FFI edge).

    **`libc` package scope:** the C89/C99 CRT surface only — `stdio.h`,
    `stdlib.h`, `string.h`, `errno.h`, `FILE*`, varargs, and friends (see
    `std/araba.aon`). Raw OS syscalls (`epoll`, `mmap`, `clone`, `io_uring`,
    Win32 `HANDLE`-based APIs, ...) do not belong in `libc` — they belong in
    the future per-OS packages ([OLA-116](https://linear.app/olalekan-raheem/issue/OLA-116):
    `linux` / `macos` / `win32`), which will implement the same capability
    interfaces (`Fs`, `Console`, ...) with a different concrete struct
    (`LinuxFs` alongside `OsFs`, say), swappable the same way any capability
    struct is swappable — by constructing the alternative and passing it
    (`app.console = ...` for the fields `App` does carry; a plain local constructing
    `OsFs`/a test double, passed as `*const dyn Fs`, otherwise).

    **Native imports / translate-c:** the mechanism that turns a header into
    importable declarations stays purely mechanical plumbing — it is not itself a
    boundary. Both `libc` and the platform packages declare their C inputs
    through typed `build.ara` C modules (`b.addCModule` / `b.addCModuleImport`),
    not a manifest table ([OLA-471](https://linear.app/olalekan-raheem/issue/OLA-471)).

    **Naming:** `libc` stays a top-level package name (like `zlib`,
    `zstd`), not `std.c` — it is not part of the portable
    `std` surface, it is a sibling C module `std` happens to depend on.

    ```text
    portable std.* (io, fs, net, environment, tty, process_spawn, testing, ...)
            │  capability interfaces (Console, Fs, Environment, …)
            ▼
    OsFs / OsConsole / …  +  File/TcpStream methods via araba_runtime_*
            │
            ▼
    hosted.c (CRT/OS)      packages/{posix,linux,macos,win32} (OLA-116)
    ```

    Concrete migration proving the rule: `std/src/fs.ara` gained an `Fs`
    interface + `OsFs` (mirroring `std.io`'s `Console`/`OsConsole`); later,
    `std/src/process_spawn.ara` added `ProcessSpawner`/`OsProcessSpawner` the
    same way. OLA-9 moved remaining high-level `libc.*` call sites onto
    `araba_runtime_*` so swapping/virtualizing I/O does not depend on C
    globals in portable modules.

    **Hosted shim vs direct libc:** portable high-level `std` must not directly
    `const stdlib = @import("stdlib.h");`. `hosted.c` and platform packages may call CRT/syscalls
    freely. Direct `libc` from a capability impl is still fine when the call
    is already confined there and needs no glue — but prefer
    `araba_runtime_*` when the same operation is shared across modules
    (read/write/close, getenv, …). The capability struct's **public** surface
    must never expose a raw `[*c]T` — convert to `*T`/`?*T`/`*anyopaque` at
    the C call boundary, matching `File.handle`'s `?*anyopaque`.

  </AccordionItem>
  <AccordionItem title="Platform Packages: Layout and Naming (OLA-116)">
    **Settled.** Ara ships dedicated platform libraries as ordinary packages
    **outside** the language and **outside** portable `std`: `posix`
    (`packages/posix`, shared Unix libc surface), `linux` (`packages/linux`,
    Linux uapi + raw syscalls on top of `posix`), `macos` (`packages/macos`,
    Darwin/Mach/libSystem on top of `posix`), and `win32` (`packages/win32`,
    Win32/NT). The import name is the package directory name; a package's root
    module is `<name>` and every `src/<submodule>.ara` is `<name>.<submodule>`
    (for example `win32.file`, `macos.mach`). A platform package declares its
    C boundary through typed `build.ara` C modules (`b.addCModule` /
    `b.addCModuleImport`, OLA-471); application code uses portable `std`/`Io`
    and imports a platform package only for the raw OS surface.

    **Rule (portable std):** portable `std.*` must not grow raw OS uapi dumps.
    It must not `@import` a Linux uapi header (`linux/*.h`, `sys/epoll.h`,
    `sys/io_uring.h`, ...), a Darwin kernel header (`mach/*.h`, `sys/event.h`,
    ...), or a Windows SDK header (`windows.h`, `winsock2.h`, `winternl.h`,
    ...); those live in the platform packages. Capability interfaces + the
    hosted `araba_runtime_*` boundary, or `std.platform`'s per-target package
    selection, are the only portable-std doors to the OS. See
    `docs/design/platform-packages.mdx` for the per-package MVP scope, the
    cross-host fallback contract, and the OLA-116 audit.
  </AccordionItem>
  <AccordionItem title="Direct libc pthreads (OLA-382)">
    `runtime.thread.spawn`/`.join` call `libc.pthread_create`/
    `pthread_join` directly rather than a custom C shim — chosen
    specifically to prove the rule above holds for a real, awkward case.
    Getting there fixed two real C-header-translation bugs rather than
    routing around them: Clang spells nullability annotations
    (`_Nullable`/`_Nonnull`) directly into a type's `qualType` text on
    Apple SDK headers, which broke the text-based type-spelling parser's
    shape matching entirely; and `char *const argv[]`-shaped trailing
    `const` (a const *pointer*, not a pointer-to-const) was never stripped,
    so that shape silently fell through to a generic fallback instead of
    resolving to its real type. Both live in
    `compiler/c_frontend/types.zig`. The public `spawn`/`join` signature is
    `*anyopaque` throughout — zero `[*c]` types — converting to the raw C
    pointer shapes only inside the function bodies.

    **Resolved (OLA-388):** a bare (uncalled) qualified reference to a C module's own
    function, such as `libc.puts` used as a value, now resolves and yields a working
    function pointer. The e2e case `tests/bootstrap/c_module_bare_function_reference.ara`
    covers it.

  </AccordionItem>
  <AccordionItem title="Sync & Atomics (OLA-411 / OLA-412)">
    **`std.atomic` and `std.sync` ship** now that [OLA-382](https://linear.app/olalekan-raheem/issue/OLA-382)
    thread-backed spawn/join is real. Atomics wrap C11 `<stdatomic.h>`; mutex/rwlock/waitgroup
    wrap pthread (POSIX) or SRWLock/CRITICAL_SECTION (Windows). Public APIs never expose
    `[*c]`. Compiler-known `Send`/`Sync` and scoped task borrows reject unproven
    cross-task transfer/sharing in checked code. Logical races inside `trust`/FFI
    still require synchronization review and TSan — see
    [Sync & Atomics](/docs/design/sync-atomics) and RFC 0006 §Synchronization and races.
    Async-aware locks that suspend through `Io` instead of pinning a worker are a later phase.
  </AccordionItem>
  <AccordionItem title="Explicit context ABI typing (OLA-25)">
    Hosted `context` is no longer injected into every Ara function. Sema
    computes `needs_context` as a fixpoint over ambient `context` uses and
    callees; only those functions get a hidden context parameter.
    `Type.Function.inherits_context` is part of function-type equality, so a
    bare `fn() u8` and a contextful callee do not unify (`error[A3009]`,
    `tests/compile_fail/context_fn_pointer_mismatch.ara`); the diagnostic names
    the executor alternative. Executor workers use an explicit snapshot ABI
    `fn(*const anyopaque, A) R` (OLA-503): context-inheriting and context-free
    named functions both coerce in, and the `export(.c)` trampoline stays
    context-free (OLA-504). MIR passes the hidden argument only when
    `Call.inherits_context` is set; dyn/virtual calls from hosted
    `main(app: *App)` do not prepend App unless the slot needs it. Windows OS
    calls go through `packages/win32` (OLA-117).
    `--target=x86_64-windows-gnu` compiles `hosted.c` with `_WIN32`, which
    includes `hosted_win32.c` (OLA-432). CI is compile-only PE smoke, not wine.
  </AccordionItem>
  <AccordionItem title="Ambient App Fields vs. On-Demand Capabilities (OLA-6)">
    `process.App` carries only the capabilities nearly every hosted program
    needs by default and benefits from swapping once at startup: `allocator`,
    `console`, `clock`, `random`, `environment`. `Fs` (file access) and
    `ProcessSpawner` (spawn/wait/kill) are **not** `App` fields — most
    programs never touch a file or spawn a process, so those capabilities
    aren't part of the ambient default. `main` never has to run this
    calculus per capability, though: an ambient `App` field ceases to be a
    special case as soon as it exists — it is exactly `&OsX{}` constructed
    once at `App.startup` and reachable through `app.<field>` — so a program
    that does need `Fs`/`ProcessSpawner` constructs the capability itself
    where it's used (`std.fs.File.openFile(...)` directly, or
    `std.process_spawn.Child.spawn(app.allocator, argv)`), or passes a
    `*const dyn Fs`/`*const dyn ProcessSpawner` explicitly into whatever
    needs test-double swappability. `Fs` briefly *was* an `App` field
    (landed alongside [OLA-133](https://linear.app/olalekan-raheem/issue/OLA-133));
    removed once the ambient-vs-on-demand split above was decided.

    **Current state (2026-09-15):** subsequent runtime work extended the ambient
    set beyond that initial split — `io` (RFC 0006), then `fs`, `spawner`
    (`ProcessSpawner`), and a leveled `logger` are `App` fields again, and
    `runtime.process` exposes them as `fs()`/`spawner()`/`logger()`
    (`STD_RUNTIME_PLAYBOOK.md` Phase 1; `runtime/README.md`). Programs still
    construct alternative capability structs on demand whenever they need a
    test double or a non-default implementation. `shutdown` is runtime state
    (a hook table), not a capability.
  </AccordionItem>
  <AccordionItem title="Default-Available C Libraries (OLA-359)">
    **Default surface** (vendored under `std/vendor/` where applicable,
    declared by `std`'s typed native build graph, zero package config for
    consumers — `const zlib = @import("zlib.h");` / `const zstd = @import("zstd.h");` work directly; host C
    surfaces are exposed through `.h`-dispatched root containers):

    | Module | Source | Role |
    |---|---|---|
    | `zlib.h` | Vendored v1.3.1 | Deflate/inflate core API |
    | `zstd.h` | Vendored 1.5.6 (`ZSTD_DISABLE_ASM`) | `std.compress` / archives |
    | `xoshiro256.h` | Vendored | PRNG for `std.random` |
    | `araba_runtime.h` | In-tree `runtime/hosted.c` | Hosted process/runtime shims |
    | configured crypto headers | Vendored mbedTLS (TLS only) | `std.net.tls`; `std.crypto` is pure Ara (OLA-1630) |

    **Mechanism:** always **vendored source** through typed native-module translation
    (not system-detected `.so`/`.a`), so a clean machine only needs the host
    C toolchain to link. Unused modules are not forced into every binary —
    only imports pull object code.

    **Not default:** sqlite (and similar “batteries” DBs) stay opt-in via a
    package’s typed native build graph or a future wrapper. OS syscalls live in
    `packages/{posix,linux,macos,win32}` ([OLA-116](https://linear.app/olalekan-raheem/issue/OLA-116)),
    not this default C surface. Boundary rules: see “FFI / libc Package
    Boundary” above.

  </AccordionItem>
  <AccordionItem title="C Ergonomics — `.h` Imports, Auto-Coercions & printf Checking (OLA-C-ERG)">
    **Final import model:** a literal ending in `.h` invokes Clang and returns a C root container, for example `const math = @import("math.h");`; non-`.h` literals remain Ara/package logical imports. Header lookup is limited to selected toolchain and package/build-declared roots, while complex defines/sources/libraries stay in typed `build.ara`. The bootstrap `#import` directive and manifest `c_modules` table are removed (RFC 0015 / OLA-471 / OLA-477).

    **Six automatic coercions (landed):** `u32 ↔ c_uint` / `usize ↔ c_ulong`, `*T`/`[*]T` → `[*c]T`, `*T` → `[*c]void`, `null`/`?*T` → `[*c]T`, `"lit"`/`[N]T` → `[*c]T`, `export(.c) fn` → `[*c]fn`. Verified to remove ~80 `@ptrCast([*c]...)` sites in `std/`. Reverse (C → safe) stays explicit (`trust` + `.ptr`/`cstr`). Implementation in `compiler/sema/resolve/constants.zig` and `compiler/sema/function/calls.zig`.

    **`printf` format checking (landed as A3050):** literal format strings passed to the `printf` family are verified (`%s` vs `const char*`, `%d` vs `i32`); non-literal formats are unchecked. Macro shims (`FD_SET`, `WEXITSTATUS`, `htons`) synthesize invisible Clang wrappers via `CModule.shim_source`.

  </AccordionItem>
  <AccordionItem title="Linear Resources — `linear` containers (OLA-LIN)">
    **Classification:** a struct is a resource if it declares `drop fn`, contains a resource field/base, **or** is annotated `@(resource)` (affine, move-only, silent no-op drop) / `linear` containers (linear, must be consumed). Covers tokens with no destructor and fallible teardown (`close() !void`) where silent `drop` would hide errors.

    **`MoveState` enforcement:** `Uninitialized → Initialized → Moved`, branch join → `MaybeMoved`. Scope exit emits `A3047` (still `Initialized`) or `A3048` (branch-inconsistent) for linear types. Consumption via `move` param / `move self` method, `return move x`, destructuring by `move`, or `trust { forget(x) }`; borrowing does not consume. Zero runtime cost when `Moved` on all paths. See [RFC 0003](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0003-memory-capabilities.mdx) and `compiler/sema/function/resources.zig`.

  </AccordionItem>
  <AccordionItem title="Enums and Tagged Unions (final 1.0 syntax)">
    Unit tags use `const NetworkStatus = enum { connected, disconnected };`. Payload-bearing sum types use `const NetworkStatus = union(enum) { connected: u32, disconnected: void };`, with one exhaustive `switch` providing destructuring, guards, ranges, alternatives, expression results, and move-aware bindings. The old bootstrap payload-enum spelling is gone: there is no compatibility alias, and the repository corpus has been converted.
  </AccordionItem>
  <AccordionItem title="Zero-build Package Conventions (OLA-471)">
    A package that follows the conventional layout needs no `build.ara`; `araba build` synthesizes a typed graph by deterministic lexical discovery ([OLA-471](https://linear.app/olalekan-raheem/issue/OLA-471)):

    ```text
    src/lib.ara               → default module, exported as `lib`
    src/main.ara / main.ara   → executable named after the package
    tests/*.ara               → one test artifact per file
    examples/<name>/main.ara  → one executable per example
    benches/*.ara             → one benchmark executable per file
    ```

    The finalizer derives a generic `test` step (every suite, discovery order) and a generic `bench` step; `test:<name>` / `bench:<name>` still address one product. Products that share a name across namespaces (a test and an artifact, or two artifacts) are a configuration error, not a silent preference. An explicit `build.ara` replaces conventional synthesis rather than merging two artifact sets. The `src/lib.ara` default module is also how a dependent's literal alias import resolves, so no export wiring is required ([RFC 0008](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0008-packages-builds.mdx)).

    Publication and the build graph agree: a publishable package may not reference a source, native, or declared input that its `.package.publish` set excludes, and finalization rejects it with a diagnostic.
  </AccordionItem>
</Accordion>

---

## Open Decisions Under Active Review

### Permissiveness and conservative rejections (OLA-967)

Ara trades user-written lifetimes for inference. When the proof is genuinely
unavailable, a sound analysis must reject the *safe* program too — a
**permissiveness** cost, not a safety weakness. The guarantee never shrinks;
the metric tracks how often that happens and drives it down release over
release.

**Method.** A fixed corpus (`tests/permissiveness/corpus.json`) covers:

- annotated **false positives** — otherwise-correct programs the checker rejects
  conservatively (mostly RFC 0012 provenance gaps);
- **true negatives** — rejections that remain required for soundness;
- **accepted** programs — `tests/bootstrap/` proofs and OLA-459 dogfood verticals
  that must keep compiling.

`zig build test-permissiveness` (`tools/permissiveness_gate.py`) compiles each
entry with `--diagnostic-format=json`, checks the primary code and the compiler's
`permissiveness` metadata (`analysis_gap`, `fixing_issues`, `repair_locality`,
`fixes`), and compares the false-positive total to the committed baseline.

**Current values** (baseline `tests/permissiveness/baseline.json`):

| Metric | Value |
| --- | --- |
| Conservative false positives | **6** |
| By code | `A3038` ×2, `A3035` ×2, `A3032` ×2 |
| By analysis gap | `reconstruction` ×2, `stored_view` ×2, `dispatch_contract` ×2 |
| True-negative corpus | 4 fixtures (sanity) |
| Accepted corpus | 5 programs/packages (plus `dogfood_file_index`; HTTP/SQLite verticals enroll when OLA-459 e2e is green) |

Each false-positive entry lists its fixing issues in the corpus (`OLA-492`, `OLA-776`,
`OLA-779`, `OLA-778`, `OLA-966`, `OLA-781`). Several of those are closed, but the six entries above are still rejected today, so the baseline stays at 6 until the checker accepts them. Regressions fail CI; improvements require
`--update` and a release-note line. See [Release Process](/docs/design/release-process#permissiveness-trend-ola-967).

### Multiple Inheritance & Layout

- Reordering bases under optimization vs. strict declared offset guarantees.
- Primary-base and witness table prefix ABI stability.

### Interfaces and Traits

- **Landed (OLA-956):** associated-type bindings in `impl` blocks
  (`const Item: type = Token`), generic trait/interface methods (static and
  `dyn` inference per OLA-485), default-method inheritance, and controlled
  specialization (concrete > generic-struct > blanket; stricter blanket bounds
  beat looser ones). Unrelated overlapping blankets remain rejected.
- Binary stability guarantees for witness tables.
- Syntax for disambiguating inherited default-method collisions.

### Static contracts & refinement

- **Landed (OLA-957):** `where` clauses on functions / type factories / impls,
  range sugar (`lo..=hi` / `lo..hi`), refinement types (`T where …`), call-boundary
  checking of decidable predicates (`A4020` / `A4022`), and the `RangeFact`
  vocabulary for OLA-954. Undecidable predicates are assumed unless `@(checked)`.
- **Open:** MIR seeding of parameter intervals from satisfied `where` ranges;
  runtime lowering of `@(checked)` traps; differential optimizer probes that
  prove elision under a satisfied contract.

### Effects & Capabilities

- **Landed (OLA-955 / RFC 0019):** the `@effects(...)` declaration surface
  (`no_<effect>`, positive `<effect>`, `pure`), transitive effect inference for
  every HIR function, function-type effect rows for indirect calls, the
  `A4010`–`A4014` diagnostics, and hover/`araba doc` display.
- **Open:** whether function-type effect rows become part of structural type
  identity (today they are advisory, so `functionEql` is unchanged); enforcement
  that a call site requiring fewer effects may not receive a function with more;
  precise per-implementor rows for `dyn`/virtual dispatch (currently
  conservative); and reducing false positives from unknown foreign calls.
- **Open (restricted contexts):** binding `comptime` (RFC 0007) and build
  programs' declared authority (OLA-450) to the effect row. `comptime` purity is
  enforced today by the existing compile-time side-effect diagnostics (`A3040`).
- **Open (optimizer):** feeding the inferred row into RFC 0016 licenses
  (`readnone`/`no_alloc`/`nounwind`); the row is exposed on HIR but no
  transformation consumes it yet.

### Packages & Tooling

- **Settled by the package model, not open:** the manifest is `araba.aon` and the lockfile is the versioned `araba.lock` (see [RFC 0008](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0008-packages-builds.mdx)).
- Registry namespace governance and cryptographic artifact signing.
- **Landed (OLA-473 / OLA-450 build graph + sandbox, both closed):** the typed graph, payload v5,
  typed path categories, generated producers/edges, deterministic
  content-fingerprinted globs, declared tools, command-step and custom-step
  execution, a dependency's exported artifact running as a tool, overlap
  detection, default-deny sandbox permission checks, step-scoped workdirs,
  atomic promotion, and OS-level sandbox enforcement (Linux Landlock + macOS
  seatbelt, hermetic env, `--allow-unsafe-build` escape hatch).
  **Still open:** cooperative custom-step cancellation and the ambient clock
  remain process-level rather than a signal-aware make loop.
- Bootstrap editor stack (`araba-lsp` / `araba fmt` / VS Code + Zed) is landed for
  navigation + ownership v1; remaining gaps (call hierarchy, HIR-aware refs,
  virtual-document inspectors, package-manifest LSP) are inventoried in
  [Editor Support](/docs/editor-support) and [RFC 0010](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0010-tooling-lsp.mdx)
  — not open language decisions.
