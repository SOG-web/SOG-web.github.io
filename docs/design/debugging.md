---
title: "Debugging and runtime observability"
description: "The contract between the compiler, the debug adapter, and the runtime for debugging Ara programs."
---

Debugging and runtime observability contract (OLA-465).

## DAP backends by host

`araba-dap` is one adapter front-end over portable debugger backends. No
backend promises identical features; the adapter reports the resolved engine
in the `initialize` response (`body.__araba.selected`) and only advertises
the requests it actually implements.

| Host | Backend | Engine |
| --- | --- | --- |
| Linux | `gdb-mi` | GNU GDB `--interpreter=mi2` |
| macOS | `lldb-dap` | LLVM/Xcode `lldb-dap` (LLDB has no MI) |
| Windows | `lldb-dap` | `lldb-dap` when installed; otherwise unavailable |

Windows debugging is **deferred** and registered as an explicit
`unsupported` capability (`tooling.dap.windows`, OLA-791): there is no
native Windows `test-dap` job and no `cppvsdbg`/WinDbg integration. The
adapter still selects `lldb-dap` when one is on `PATH`; otherwise `launch`
fails with a diagnostic naming `C:\Program Files\LLVM\bin\lldb-dap.exe` (or
the Visual Studio C++ tools).

Selection is host-aware (LLDB first on macOS/Windows, GDB first on Linux).
`ARABA_DEBUGGER=gdb|lldb-dap|auto` overrides it at process start, and a
launch request's `debugger` argument overrides that. A requested backend
that is not installed fails `launch` with an install hint; it never silently
degrades to a stub session.

### Capabilities

`initialize` advertises only implemented requests. Both engines forward
conditional and function breakpoints, modules, loaded sources, and exception
info (OLA-792): `supportsConditionalBreakpoints`, `supportsFunctionBreakpoints`,
`supportsModulesRequest`, `supportsLoadedSourcesRequest`, and
`supportsExceptionInfoRequest` track the selected backend. The GDB/MI path
emits `-break-insert -c <cond>` and `-break-insert <function>`, lists modules
via `-file-list-shared-libraries`, loaded sources via
`-file-list-exec-source-files`, and answers `exceptionInfo` from a
`signal-received` stop; `lldb-dap` receives the corresponding DAP requests. A
source's breakpoints are sent to `lldb-dap` in one `setBreakpoints` request
(that engine replaces the source's whole set per request), while the GDB/MI
path inserts each additively. `supportsSetVariable` is not advertised until
implemented.

## Ara debug metadata

`--emit-debug-info` emits DWARF (DWARF 4) through libLLVM:

- a `DICompileUnit` per translation unit with `isOptimized` set from the
  resolved profile and `DW_AT_APPLE_optimized` on Darwin;
- a `DISubprogram` for every emitted function **including the synthesized
  hosted `main` trampoline**, which is what lets optimized builds keep the
  line table for inlined user code;
- `DILocation` on every instruction and a `DILocalVariable` per named local,
  each with its own declaration line/file span;
- `DISPFlagOptimized` on subprograms compiled by an optimizing profile.

OLA-790 adds aggregate metadata for the final-syntax declarations:

- a `DICompositeType` (`DW_TAG_structure_type`) per `const Name = struct`,
  with one `DW_TAG_member` per field carrying the target-derived bit size and
  offset that MIR codegen uses (`resolve.typeLayout` /
  `resolve.structFieldOffset`), so a debugger expands a struct exactly as the
  program lays it out;
- a `DICompositeType` (`DW_TAG_enumeration_type`) per `enum` with one
  `DIEnumerator` per case;
- for `union(enum)`, a structure DIE carrying the discriminant (an enumeration
  named `Tag.tag`) plus a nested `DW_TAG_union_type` payload (`Tag.payload`)
  with one member per case at offset zero — the compact `{ tag, payload }`
  layout, not every case flattened onto the union's own offset zero;
- for imported C records, Clang's authoritative bit offsets and bit-field
  widths;
- a typed pointer DIE whose `baseType` is the pointee's composite, so a
  by-reference aggregate parameter (which arrives as `ptr`) still expands.

Each composite carries a spelling-independent `identifier` derived from the
OLA-477 semantic identity threaded through HIR/MIR (OLA-1281): a source
declaration uses its `MemberDefId`
(`araba.member.<module>.<container>.<member>.<kind>`), and a monomorphized
type-factory instance uses its `InstantiationId` (`araba.inst.…`). Container
DIEs also carry their declaration `file`/`line`. A monomorphized subprogram
keeps its unique symbol in `linkageName` while its display `name` decodes the
instance arguments (`identity$i32` → `identity(i32)`, `Pair$i32` → `Pair(i32)`),
and its `InstantiationId` is retained as a companion `DILocalVariable` whose
type DIE carries the `identifier` (LLVM's textual `DISubprogram` has no ODR
identifier field). Aggregate metadata is emitted only when the profile requests
debug info (the Debug preset does; the optimizing presets do not unless asked),
and its size scales with the aggregates a program actually references.

`--runtime-metadata` adds `__araba_runtime_meta` (`v2`, OLA-1141): a C-friendly
`[N x i32]` table with a magic/version header, source-path offsets into
`__araba_runtime_strings`, per-function symbol/name/source-span/block/
instruction/resource-local rows, and a v2 extension carrying one row per
resource local (`{function_row, local, name, declaration span}`) and one row per
move/consume or drop site (`{function_row, local, kind, site span}`). The v1
header prefix, source offsets, and function rows are unchanged, so a v1 reader
that branches on the version word still parses the table; only the extension is
new. It is optional and sized to the program, and it is registered as used, so
linker garbage collection (`--gc-sections`) keeps it in the linked executable on
every target. A build without `--runtime-metadata` carries no table; if a
downstream tool later removes the symbol table entirely, the table goes with it.
Either way tooling reports that plainly rather than guessing.

On Darwin the linker emits a debug map rather than copying DWARF into the
executable, so a `--emit-debug-info` build also produces `<output>.dSYM`
(via `dsymutil`). If `dsymutil` is missing the build keeps its intermediate
objects and warns, because the debug map then resolves against those
objects.

### Two-tier debug-info parity (RFC 0018)

`--backend=baseline` selects the RFC 0018 baseline tier. The first native
x86-64 Mach-O emitter is implemented and passes the observable-behavior
differential, but it does **not** emit DWARF yet: a baseline artifact carries no
line program, so breakpoints and stepping work only on the LLVM tier today. The
tier contract requires the baseline generator to emit DWARF sufficient for
breakpoints and stepping and to use the same runtime entry points so a program
is debuggable identically on either tier; that metadata parity is OLA-1181
residual. This build's debug info is therefore still emitted entirely through
libLLVM (as above) and is safe to rely on for `Debug` builds. The parity gate
already gates observable behavior; debug-info parity joins it when the line
program lands.

## Optimized-code policy

- **Debug** (`-O0`) keeps every local and exact line mapping.
- **ReleaseSafe** (`-O2`) keeps line tables and stack frames; the line
  table may attribute a span to the outermost surviving statement, and
  locals that are constant-folded or live only in registers may be absent.
  When a local is present its value is exact — the adapter never reports a
  stale value as authoritative.
- The adapter's ownership scope is **static metadata**, never a live view: the
  GDB/LLDB engines expose no live ownership state. When the launched artifact
  was built with `--runtime-metadata`, the adapter reads
  `__araba_runtime_meta` (`v2`) and renders the selected frame's resource
  locals, move/consume points, and drop sites for that function, each labelled
  `(static metadata)` with its source site. It is not presented as a running
  heap graph, and it never invents a local, a move, or a drop. Without the
  table the scope keeps an explicit informational entry. Because the table is
  embedded artifact metadata (retained via `@llvm.used`), the same scope is
  accurate under ReleaseSafe when `--debug-info --runtime-metadata` are set —
  Phase F of `tests/dap_protocol/run.py` covers both Debug and ReleaseSafe
  (OLA-965).

The DAP protocol tests (Phase E, OLA-789) step the desugared forms the
backend lowers — `switch` with payload destructuring, labeled value blocks,
monomorphized generic calls, closure literals, `dyn` overrides, and
`defer`/resource-drop cleanup — and assert the stop line, the source frame,
and the surviving local. A multithread fixture asserts every thread is
reported and each thread's `stackTrace` is stable; see
[`tests/dap_protocol/README.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tests/dap_protocol/README.md)).

Phase G (OLA-790) stops in a monomorphized instance and asserts the decoded
frame, then stops where a struct, enum, and `union(enum)` local are live and
asserts each local's DWARF type name; on `lldb-dap` it expands the struct
local and reads its fields by value.

## Panic and crash diagnostics

`runtime.panic` writes `file:line: message` to stderr and aborts
(`SIGABRT`). For hosted builds the message is followed by a best-effort
native backtrace **by default** (OLA-795): a program that simply imports
`runtime.panic` and panics gets the trace without installing anything.
Installing a hook (`setHook` / `installBacktraceHook`) *replaces* that
default — the hook owns the trace output while `report` still owns the
single `file:line: message` line, so the message is never duplicated
(OLA-541). `setHook(null)` restores the default trace.

The trace is best-effort and profile-independent: it is on for every hosted
profile. Debug and ReleaseSafe retain line tables and symbols, so frames
resolve to functions; `ReleaseFast`/`ReleaseSmall` may be stripped and show
fewer symbolic frames, but the unwind attempt stays on because it never
affects correctness.

Symbolization is layered (OLA-849 / OLA-1580). `execinfo` (`backtrace_symbols`)
names dynamic symbols when the host provides it; on other POSIX hosts a
`_Unwind_Backtrace` collector supplies instruction pointers without names.
On top of that, a bounded DWARF reader resolves frames the dynamic symbol
table does not cover: it reads embedded `.debug_info` from the executable
(ELF), and on Darwin the adjacent `<output>.dSYM` that `--emit-debug-info`
already produces. `DW_AT_name` is preferred and symbol names are demangled
(stripping `araba.$root.` prefixes), while `.debug_line` resolves `file:line`
for symbolized frames. When neither the binary nor an adjacent artifact
carries debug data, the trace falls back to native symbolization/addresses and
prints a single-line hint pointing at `--emit-debug-info`. The reader
never allocates or recurses and runs inside the same reentrancy guard as the
collector, so a malformed artifact degrades to addresses rather than
recursing or panicking. The same reader is exposed as
`araba_runtime_symbolize` for `std.debug.resolveFrame` /
`formatStackSymbolized`, so checking-allocator diagnostics
(`std.mem.safe.SafeAllocator`) name frames without a second DWARF
implementation.

The default trace can be disabled without a hook by setting
`ARABA_PANIC_BACKTRACE=0` (any value whose first character is `0`).

Freestanding targets (`--freestanding`) keep only the minimal contract:
the backtrace call is compiled out (`builtin.is_freestanding`) and the
output is the bare message plus `abort`, with no `execinfo`/`_Unwind`
dependency. A freestanding program only pulls `runtime.panic` in by
importing it.

Bounds, overflow, division-by-zero, invalid-shift, alignment, memory-length, and
checked `unreachable` / unwrap traps emitted by the compiler format a
message with the failing values (`panic: index out of bounds: index 5, len 3 at ...`,
`panic: integer overflow: 250 + 10 does not fit in u8 at ...`,
`panic: shift amount is too large: shift 32 >= 32 at ...`) and flush stdio first,
so output printed before the failure is not lost. When the program imports
`runtime.panic`, that message goes through `panicC` (backtrace, then abort). A
hosted program that does not import it writes the message to stderr itself and
then traps. Freestanding builds, and for now Windows and wasm targets, keep the
message-less trap. Running via `araba run` also prints a clear termination
diagnostic on stderr when a child terminates by a signal.

## Local observability

All observability is local and opt-in; there is no network telemetry and no
environment or secret values are included in crash output.

- `--timings=json` — structured phase/build timing record.
- `--cache-stats`, `--explain-rebuild` — C-object cache hits/misses and the
  profile/target cache key behind a rebuild.
- `--verbose` — the resolved profile policy before compiling.
- `--trace-alloc` — allocation/drop/task events on stderr as
  `araba-trace <kind> ... v1`:

  - `araba-trace alloc size=<bytes> ptr=<hex> v1`
  - `araba-trace free ptr=<hex> v1`
  - `araba-trace drop <name> v1`
  - `araba-trace task <event> handle=<hex> v1`

  The schema is versioned by the trailing `v1`; consumers must branch on the
  version before parsing other fields. Both runtime schemas are registered in
  [`version.aon`](https://github.com/SOG-web/araba/blob/compiler-rewrite/version.aon)) (`.runtime_trace_schema_version`,
  `.runtime_metadata_schema_version`, OLA-794) and checked by
  `tools/version_check.py`, so a consumer learns the version from the release
  identity and a breaking bump is caught by `zig build test-version`.

## Related

- [Profiles](/docs/design/profiles)) — the profile defaults and `builtin.mode`.
- [Freestanding](/docs/design/freestanding)) — the no-libc surface.
- [Release gates](/docs/design/release-gates)) — the experimental `araba-dap` status.
