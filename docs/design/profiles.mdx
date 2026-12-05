---
title: "Code-generation profiles"
description: "The four build profiles (debug, release-safe, release-fast, release-small) and the axes each one sets."
---

Production code-generation profiles (OLA-453).

One canonical profile option selects optimization and safety defaults;
every axis can be overridden independently. `debug`, `release-safe`,
`release-fast`, and `release-small` are the only profile names. Profiles
are a *defaults* mechanism, not a mode bit: `--opt`, `--checked`,
`--bounds-checks`, `--assertions`, `--debug-info`, `--strip`,
`--frame-pointers`, `--panic`, `--lto`, `--function-sections`,
`--data-sections`, and `--sanitize` each override exactly one axis.

## Defaults

| Profile | Optimization | Checked arithmetic | Bounds checks | Assertions | Debug info | Strip | Frame pointers | Panic |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `debug` | `none` (O0) | on | on | on | full | off | on | trap |
| `release-safe` | `default` (O2) | on | on | on | off | off | off | trap |
| `release-fast` | `aggressive` (O3) | off | off | off | off | off | off | trap |
| `release-small` | `size` (Oz) | on | on | off | off | on | off | trap |

Optimization and overflow/bounds policy are independent axes. `release-safe`
is optimized **and** checked; it is the production default. `release-fast`
is the only profile whose defaults remove safety checks, and that removal is
explicit and recorded in artifact metadata. `release-small` keeps its
checks while optimizing for size.

## Backend tier (RFC 0018)

[RFC 0018](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0018-two-tier-backend.mdx)) splits code generation into two tiers
behind the profile contract: LLVM for optimized release code, and a fast
**baseline** tier for the edit-compile-run loop. The profile is still the
user-visible contract; the tier is an implementation detail.

| Profile | Declared tier (RFC 0018) | Effective tier in this build |
| --- | --- | --- |
| `debug` | baseline | LLVM |
| `release-fast` (`--fast`) | baseline | LLVM |
| `release-safe` | LLVM | LLVM |
| `release-small` | LLVM | LLVM |

The tier is selected with `--backend=baseline|llvm` and is recorded in
`--build-info`, `<output>.profile.json`, and the artifact/cache identity, so a
tier change rebuilds affected artifacts. The baseline tier now has a first
native emitter (`compiler/backend/x86_64/`) covering the x86-64 Mach-O subset;
it is still **experimental**, and the **effective default stays LLVM for every
profile** until baseline parity is proven. This is recorded as
`profile.baselineDefaultEnabled = false`; enabling the mapping is the single
change that makes `Debug`/`--fast` default to baseline, and it happens only
with a green `--require-baseline` differential. A construct the baseline tier
does not lower yet (witness/virtual-table dispatch, some std-library shapes)
fails with a structured `A5010` naming it — never a silent fall-back to LLVM,
which would make the parity gate compare LLVM against itself. Targets other
than x86-64 Mach-O report `A5009` until their emitter lands.

The baseline tier accepts the same typed MIR as LLVM, may ignore the RFC 0016
facts for speed, and must reproduce observable behavior exactly (exit codes,
checked traps, panic messages, resource cleanup, and the C ABI). It targets the
Tier-1 hosts first (x86-64, aarch64); other targets stay on LLVM. The spike
decision ([OLA-961](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-961.md))) selected a native emitter
over Cranelift; the implemented subset and residual are tracked by
[OLA-1181](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1181.md)). See
[`compiler/backend/baseline.zig`](https://github.com/SOG-web/araba/blob/main/compiler/backend/baseline.zig)
for the record.

### Backend validation

`--backend=baseline` is rejected with an actionable message (rather than
producing a broken artifact) when it cannot honor the request:

- any `--sanitize` (the baseline tier does not instrument Ara-generated code);
- any `--lto` (the baseline tier emits native objects directly and does not
  participate in LLVM LTO);
- a target that is not a Tier-1 host (the baseline tier supports x86-64 and
  aarch64 first; other targets fall back to `--backend=llvm`).

## CLI

```sh
araba build --profile=release-safe
araba --profile=release-fast --opt=2 src/main.ara out
araba --profile=release-small --no-strip --debug-info src/main.ara out
araba --profile=debug --backend=baseline src/main.ara out   # RFC 0018 tier (x86-64 Mach-O subset; A5010 for unsupported constructs)
```

Profile spellings are case- and separator-insensitive
(`release-safe` / `ReleaseSafe` / `release_safe`). Optimization levels
accept `0..3`, `s`/`z`, and `none`/`less`/`default`/`aggressive`/`size`; the
`-O0`…`-O3`/`-Os`/`-Oz` short forms also work. Overrides are:

- `--opt=<level>` / `-O<level>`
- `--checked` / `--no-checked` (`--fast` is the historical alias for
  `--profile=release-fast` with unchecked arithmetic)
- `--bounds-checks` / `--no-bounds-checks`
- `--assertions` / `--no-assertions`
- `--debug-info` (`--emit-debug-info`) / `--no-debug-info`
- `--strip` / `--no-strip`
- `--frame-pointers` / `--no-frame-pointers`
- `--panic=trap|abort` (unwinding is a non-goal; rejected)
- `--lto=off|thin|full`
- `--function-sections` / `--data-sections` (and `--no-…`)
- `--sanitize=address|undefined|thread` (comma-separated; `asan`/`ubsan`/`tsan`)
- `--pass=<name>` / `--no-pass=<name>` — internal differential controls

### Rejected combinations

The compiler rejects incompatible options with an actionable message rather
than emitting a broken artifact:

- `--sanitize=address` together with `--sanitize=thread` (shared shadow
  memory and interceptors);
- any sanitizer under `--freestanding` (the runtimes need libc);
- `--sanitize=thread` for Windows targets;
- `--strip` together with `--debug-info`;
- `--panic=abort` under `--freestanding`;
- `--lto` on targets without an LTO-capable toolchain;
- `--trace-alloc` under an unchecked profile.

## `builtin.mode`

`@import("builtin")` exposes the resolved profile at comptime:

```ara
const builtin = @import("builtin");

fn main() u8 {
    comptime if (builtin.mode == .release_fast) return 0;
    if (builtin.is_debug) return 1;
    if (builtin.is_release_safe) return 2;
    if (builtin.is_release_small) return 3;
    return 9;
}
```

`builtin.Mode` has four cases (`debug`, `release_safe`, `release_fast`,
`release_small`) and the module also exposes `is_debug`,
`is_release_safe`, `is_release_fast`, `is_release_small`, `checked`,
`optimize`, and `assertions`. `std.debug.assert` / `assertAt` / `assertTrue`
branch on `builtin.assertions`: enabled under Debug/ReleaseSafe, removed at
comptime under ReleaseFast/ReleaseSmall. `todo` and `unreachable` always
abort.

## LLVM / codegen mapping

| Optimization | NewPM pipeline | Codegen level |
| --- | --- | --- |
| `none` | (skipped) | `None` |
| `less` | `default<O1>` | `Less` |
| `default` | `default<O2>` | `Default` |
| `aggressive` | `default<O3>` | `Aggressive` |
| `size` | `default<Oz>` | `Default` |

The optimization pipeline runs inside libLLVM before object emission, so it
applies to the Ara-generated module rather than relying on downstream
link-time guessing. `--lto=thin|full` emits LLVM bitcode for the linker
plugin and passes the matching `-flto` to C dependencies and the link;
`--lto=off` emits a native object. Function/data sections are emitted for C
dependencies and paired with link-time dead-section elimination
(`--gc-sections` on ELF/COFF, `-dead_strip` on Mach-O); dead generic
instances are otherwise removed by LLVM's global DCE in optimized profiles.
`--strip` removes symbols at link time (and module debug info), and is
skipped automatically when a sanitizer needs symbol metadata.

## MIR / LLVM optimization contract

OLA-453 defines the profile contract for the OLA-474 typed-MIR passes; the
passes themselves are implemented by OLA-474 and are not faked here. All five
`compile-time-opportunities.md` items — deterministic comptime evaluation
(OLA-462), static devirtualization, target-correct bounds-check elimination,
constant CFG/dead-block pruning, and compile-time Ara/C format verification —
are mandatory Ara 1.0 deliverables, not optional profile extras. The per-item
status is the compile-time baseline design note.

| Pass | Debug | ReleaseSafe | ReleaseFast | ReleaseSmall |
| --- | --- | --- | --- | --- |
| `constant_folding` | on | on | on | on |
| `simplify_cfg` | on | on | on | on |
| `devirtualize` | off | on | on | on |
| `eliminate_bounds_checks` | off | on | on | on |
| `prune_dead_blocks` | off | on | on | on |
| `verify_formats` | off | on | on | off |

ReleaseSafe enables the proof-based passes **without** weakening checked
semantics: an unproven bounds check remains. The OLA-954
`eliminate_bounds_checks` pass removes a runtime `araba_bounds` (or a proven
constant overflow/div/align guard) only when typed-MIR range analysis proves
the site cannot trap; neighboring unproven accesses stay checked under the
same ReleaseSafe build (`tools/bounds_gate.py`). Pass choices are separate from
overflow/bounds policy — a proved redundant check disappears regardless of
profile, while an explicitly unchecked profile (`release-fast`,
`--no-checked`, `--no-bounds-checks`) is a policy change recorded in
metadata. Source-level wrapping (`+%`) and saturating (`+|`) operations
(OLA-959) never receive overflow checks in any profile; ordinary `+`/`-`/`*`
under an unchecked profile wrap without inserting helpers, and `--checked`
restores traps without changing those explicit forms. Internal differential
testing uses `--pass=`/`--no-pass=` with the
pass names above; those names are not a stable user interface, and the
pass/pipeline version participates in cache identity.

## Sanitizers

- **ASan** and **TSan** instrument Ara-generated code: the emitter marks
  functions with the `sanitize_address`/`sanitize_thread` attribute and
  libLLVM runs the matching NewPM pass before emission. C dependencies
  compile with `-fsanitize=…` and the final link adds the runtime.
- **UBSan** instruments Ara-generated code and C dependencies. LLVM 20 has no
  IR-level UBSan pass (clang lowers UBSan in its frontend), so the Ara backend
  emits `__ubsan_handle_*` checks for signed overflow, division by zero,
  invalid shifts, and out-of-bounds indexing during MIR→LLVM lowering
  (OLA-711). C dependencies still compile with `-fsanitize=undefined`, and the
  final link adds the runtime.
- Unsupported target combinations (for example TSan on Windows, any
  sanitizer under `--freestanding`) are rejected with an actionable
  diagnostic. When the libLLVM object path is unavailable and the compiler
  falls back to textual IR, a warning states that Ara-generated code is not
  instrumented (C dependencies still are).

## Cache and artifact identity

The resolved profile identity — profile name, backend tier, optimization,
checked/bounds/assertions/debug-info/strip/frame-pointer policy, panic strategy,
LTO, section policy, sanitizer set, pipeline version, and enabled passes — is
part of the C-dependency cache key and is written next to every linked
artifact as `<output>.profile.json` (and reported by `--build-info`). Changing
any axis rebuilds affected artifacts.

## Observability

- `--timings=json` prints a JSON timing record.
- `--cache-stats` reports C-object cache hits/misses and artifact size.
- `--explain-rebuild` reports the profile/target cache key behind a rebuild.
- `--verbose` prints the resolved profile policy before compiling.

No network telemetry is emitted.
