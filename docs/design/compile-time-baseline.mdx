---
title: Compile-Time & Optimizer Baseline
description: Ara 1.0 required compile-time evaluation and typed-MIR optimization baseline (OLA-474, OLA-462).
sidebar:
  label: Compile-Time Baseline
  icon: gauge
  order: 44
---

## Compile-time and optimizer baseline (OLA-474)

All five items in [`compile-time-opportunities.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/compile-time-opportunities.md))
are **mandatory Ara 1.0 deliverables**, not open-ended "later" opportunities. They are
owned by [OLA-474](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-474.md)); deterministic comptime evaluation
workstream is implemented through OLA-462. Every pass must preserve observable
behavior, fall back to the original safe operation when proof is incomplete, and
participate in cache identity. A source pattern is never promised to be optimized
without a maintained IR/benchmark gate.

This page is the status ledger for the
[1.0 candidate gate](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-444.md)) and the
[profiles contract](/docs/design/profiles)) reference. `ReleaseSafe` may remove a check only when
Ara's typed MIR proves it redundant; LLVM optimization alone is not the language proof.

## Status

| # | Required 1.0 item | Owner | Implementation today | Semantic-equivalence tests | Focused IR-shape gate | Profiles | Targets | Measured impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Deterministic comptime function evaluation | OLA-462 / OLA-958 (gate: OLA-474) | Bounded typed-MIR `compiler/comptime/` evaluator: exhaustive instruction classification, instruction/frame/call/byte/object budgets (`A3040`/`A3041`/`A3042`/`A3052`), aggregates/optionals/error-unions/tagged-unions/slices/floats/bit intrinsics/`str`/`char`/bytes, cross-frame places, versioned structural type encoding + `TypeInterner` (cache schema 3, OLA-1312), and a hermetic content-addressed result cache wired through Sema (`cache.zig`, OLA-1311); OLA-958 closed | `compiler/comptime/eval_tests.zig` + `budget.zig` + `cache.zig` + `types/encode.zig` unit corpus (differential pure-ops + Sema cache wiring + generate origins + type round-trip/identity) | deterministic result/usage/cache-key assertions active; warm Sema-path hits observable in unit stats | all (profile-independent) | all | not yet measured |
| 2 | Static devirtualization of proven receivers | OLA-474 / OLA-953 | Landed for proven local `dyn` receivers (`compiler/mir/devirtualize.zig`); open-struct virtual with zero adjustment + function-pointer singleton also rewrite; non-zero adjustment thunks refused | pass-on/off differential active (`test-optimizer` + `tools/devirt_gate.py`) | proof: `localDispatch` indirect calls → 0 / direct `Square.area`; refusal: `opaqueArea` keeps indirect call | release-safe, release-fast, release-small | Tier 1 targets | see measured table below |
| 3 | Bounds-check elimination from range/provenance proof | OLA-474 / OLA-954 | Landed for proven induction/constant ranges (`compiler/mir/bounds.zig`); data-dependent / mutated / unproven neighbors keep `araba_bounds` | pass-on/off differential active (`test-optimizer` + `tools/bounds_gate.py`) | proof: `loopSum` `araba_bounds` → 0; refusal: `checkedPick` keeps `araba_bounds` | release-safe, release-fast, release-small | Tier 1 targets (target `usize` width is part of the proof) | see measured table below |
| 4 | Constant branch pruning and dead MIR block elimination | OLA-474 | Landed for constant terminators (`compiler/mir/cfg.zig`); `--explain-cfg`; dead blocks removed and phis repaired | pass-on/off differential active (`test-optimizer` + `tools/cfg_gate.py`); resources drop/defer differential | proof: `literalBranch`/`literalSwitch` `constant_branches` → 0; refusal: `runtimeBranch` keeps `br i1` | debug (simplify), release-safe, release-fast, release-small | all | see measured table below |
| 5 | Compile-time Ara/C format-string verification | OLA-474 | Landed: C printf-family by link/export identity (A3050 type/arity/`%n`); Ara `std.text.template` via `@validateTemplate` (A3043 arity/named/positional/spec) + `@formatPlan` bytecode executed by typed entry points | C mismatch/`%n`/spelling-refusal; `ola474_template_*_spec_mismatch`; `ola474_format_plan` | `tools/format_plan_gate.py`: typed path → `executePlan` (no `araba_fmt_runtime_scan_marker`); Arg-slice `formatToSink` keeps the marker | release-safe, release-fast (off in release-small) | Tier 1 targets (C default promotions are type-class today) | not yet measured |

The required [OLA-735](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-735.md)) `test-optimizer` gate now
runs on every required Linux/macOS job: a pass-on/off differential matrix
(identical exit status including checked traps, stdout, and resource cleanup),
refusal IR shapes (an unproven indirect call, bounds call, or branch must
survive), and proof shapes against committed caps. The differential and refusal
halves are active today; OLA-953 landed `devirtualize.proof.local`, OLA-954
landed `bounds.proof.loop`, OLA-474 landed `branch.proof.literal-if` /
`branch.proof.literal-switch`, and OLA-474 closed format verification with
`tools/format_plan_gate.py` (typed `executePlan` vs runtime scan marker). The
gate still fails on a shape regression. OLA-474 requires the item-specific
positive proofs, diagnostics, and machine-readable counts before any item may
be marked fully landed; the [Continuous Integration workflow](/docs/design/ci)) must run
those gates. The [capability registry](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)) records the
surface as `experimental` until measured impact baselines land under OLA-455.
With OLA-474 closed, [OLA-456](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-456.md)) may treat the
compile-time/optimizer baseline gate as satisfied once its other readiness
checks pass.

## Provenance/ownership fact substrate (RFC 0016 / OLA-951)

OLA-951 lands the *substrate* every OLA-474 pass consumes. It adds no
transformation and changes no observable behavior: facts are metadata carried on
the typed MIR (`compiler/mir/facts.zig`, computed in
`compiler/mir/fact_compute.zig`) and lowered deterministically to LLVM
attributes and `!alias.scope`/`!noalias`/`!invariant.load` metadata. A fact is
attached only when an existing proof establishes it; ambiguity attaches nothing.

| Fact | Computed from |
| --- | --- |
| `noalias` (`param`/return/call argument) | exclusive (`*T`/`[]T`/`[*]T`) parameters and call arguments (RFC 0012 exclusivity, OLA-775), gated on the function reaching no global/function/manufactured pointer; and `ReturnProvenance.owned_result` returns |
| `readonly` | shared (`*const T`/`*const [*]T`) parameters; a function whose every block has no write and cannot trap |
| `readnone` | a function whose every block performs no memory access and cannot trap |
| `nounwind` | no inline asm and every direct callee `nounwind` (greatest fixpoint over the call graph) |
| `willreturn` | acyclic CFG, non-`noreturn`, no call/`trap`/bounds check/checked arithmetic (a conservative, profile-independent no-trap predicate) |
| `alias_scope` / `noalias(scope)` | a load/store whose address is rooted at a non-escaping local; the scope set is the other non-escaping locals |
| `nonnull` / `align` / `dereferenceable` | checked-pointer ABI (`*T`/`*const T`/`[*]T`, not `[*c]T` and not C exports): never-null contract plus target pointee layout; `dereferenceable(N)` only for single `*T`/`*const T` |
| `dereferenceable_or_null` | `[*c]T` parameters with a sized pointee (nullable C pointer contract) |
| `lifetime` / `noescape` | non-escaping locals (intra-procedural escape graph already used for alias scopes) |
| `invariant_load` | loads through a never-stored-through `*const` parameter, or loads of a non-escaping local that is never written and never passed to `@(may_reallocate)`; dropped on mutation/reallocation/escape |

**Invalidation.** Mutation through a shared/exclusive store, a
`@(may_reallocate)` call that touches a view's root, or an escaping address
drops `invariant_load` / `lifetime` / scoped `noalias` as appropriate.
`tools/facts_gate.py` asserts the positive IR shapes and the refusal cases.

Facts are canonical (ordered, deduplicated) and address-free; `FactSet.encode`/
`decode` is the stable byte form for the RFC 0017 query cache. The persistent
MIR/fact cache itself is OLA-960 — until that lands, the encode/decode unit
tests are the round-trip gate, and OLA-960 must wire this payload rather than
invent a parallel schema. The MIR verifier rejects internally inconsistent
facts and enforces the conservative join rule: `function_facts` must equal the
intersection of every block's facts. `--emit-facts` dumps the fact set (human,
or `--emit-facts=json`, written to `<out>.dump` via the existing dump-stage
plumbing); `--no-facts` strips every fact for the differential baseline.
`tools/facts_gate.py` (run by `test-optimizer`) asserts the documented
attributes/metadata, refusal/invalidation cases, a clean `--no-facts` baseline,
`--facts`/`--no-facts` behavioral equivalence, and cross-run determinism.

Measured impact (OLA-952 / `escape_elide`, ReleaseSafe, `tests/optimizer/escape_probe.ara`):

| Axis | Pass off | Pass on | Delta |
| --- | --- | --- | --- |
| Textual LLVM IR size | 7195 B | 8342 B | +1147 B (lifetime markers + metadata) |
| `atomicrmw` in `localAtomic` | 1 | 0 | elided under proven uniqueness |
| `llvm.lifetime.start` + `!araba.stack_promote` in `frameLocal` | 0 | ≥1 | stack-promotion license observable |
| Observable exit/stdout | 42 / empty | 42 / empty | identical (differential) |

The IR grows slightly because lifetime markers and promotion metadata are
emitted; the runtime win is the removed atomic RMW on uniquely owned
frame-local cells. Full heap→stack rewrite of `rawAlloc`/`create` pairs remains
residual (license computed, rewrite not yet landed). OLA-954 consumes the
same fact substrate for bounds elision (landed below). The
[capability registry](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)) keeps the broader optimization
surface `experimental` until the remaining OLA-474 items land.

Measured impact (OLA-953 / `devirtualize`, ReleaseSafe, `tests/optimizer/devirtualize_probe.ara`):

| Axis | Pass off | Pass on | Delta |
| --- | --- | --- | --- |
| Textual LLVM IR size | 5651 B | 5672 B | +21 B (direct symbol spelling vs register) |
| `indirect_calls` in `localDispatch` | 1 | 0 | proven local `dyn` receiver → direct `Square.area` |
| `indirect_calls` in `opaqueArea` | 1 | 1 | parameter-rooted dyn refused (unchanged) |
| Observable exit/stdout | 42 / empty | 42 / empty | identical (differential) |

Closed-world monomorphization for this slice is the direct-call rewrite itself
(LLVM may then inline). Package-reachability specialization of generic trait
methods and non-zero virtual-adjustment thunks remain residual.

Measured impact (OLA-954 / `eliminate_bounds_checks`, ReleaseSafe,
`tests/optimizer/bounds_probe.ara`):

| Axis | Pass off | Pass on | Delta |
| --- | --- | --- | --- |
| Textual LLVM IR size | 11954 B | 11438 B | −516 B (removed `araba_bounds` call + helper use) |
| `bounds_calls` in `loopSum` | 1 | 0 | induction `for (0..len)` proves index in range |
| `bounds_calls` in `checkedPick` | 1 | 1 | data-dependent index refused (unchanged) |
| Observable exit/stdout | 42 / empty | 42 / empty | identical (differential) |

ReleaseSafe never removes an unproven check: the neighboring `checkedPick`
access keeps its trap under the same profile that elides `loopSum`. OLA-957
`where` / refinement contracts contribute a `RangeFact` vocabulary for the
same pass; seeding MIR parameter intervals from a satisfied clause and the
matching differential probe remain residual (undecidable unmarked clauses stay
assumed, never silent UB when `@(checked)`). Overflow /
div-by-zero / alignment elision is limited to constant proofs in this slice;
full interval arithmetic for those sites remains residual.

Measured impact (OLA-474 / `simplify_cfg` + `prune_dead_blocks`, ReleaseSafe,
`tests/optimizer/branch_probe.ara`):

| Axis | Pass off | Pass on | Delta |
| --- | --- | --- | --- |
| `constant_branches` in `literalBranch` | 1 | 0 | constant `if (false)` → jump |
| `constant_branches` in `literalSwitch` | 1 | 0 | constant wildcard edge folded |
| `branches` in `runtimeBranch` | ≥1 | ≥1 | data-dependent branch refused |
| Observable exit/stdout | 42 / empty | 42 / empty | identical (differential) |

### Comptime evaluator evidence (OLA-462 / OLA-958)

The interpreter is deterministic and hermetic by construction, so its evidence
is expressed as stable counts rather than wall-clock numbers:

- **Budgets.** `compiler/comptime/limits.zig` defines instruction, live-frame,
  total-call, cumulative-byte, and cumulative-object limits; `budget.zig` is
  the accounting allocator. Exceeding a budget is `A3041` with a message naming
  the limit; the unit tests drive a loop counter, a recursive function, and an
  allocation-starved call to each failure and assert the diagnostic.
- **Classification.** `interp.classify` is an exhaustive switch over
  `Mir.Instruction`, so a new instruction cannot compile until its comptime
  support/effect is decided. `classifyIntrinsic` splits the intrinsic subset
  into supported bit operations, not-yet-implemented memory/alignment forms
  (`A3052`), and forbidden atomic/host-address forms (`A3040`).
- **Cache identity.** `cache.zig` (schema 3) keys on the SHA-256 of the
  interpreter schema, compiler identity, target, profile, limits, declared-input
  digests, callee identity, and canonical argument bytes — including
  serializable `bytes` and versioned structural `ty` / `tagged` values from
  `compiler/types/encode.zig`. `TypeInterner` re-interns decoded types into the
  session tables (optional `ContainerMap`). Unit tests assert key determinism
  and sensitivity to arguments, target, and limits; hit/miss; refusal of
  place-bearing results; same-key cycle detection; type round-trip/canonical
  identity; and that an entry from a different schema is treated as a miss
  rather than reused.
- **Usage report.** `evalFunctionReport` returns `Usage`
  (instructions/calls/peak-depth/allocated bytes/objects) and the call trace;
  the unit corpus asserts instruction/call counts are identical across repeated
  evaluations of the same query.
- **Sema wiring (OLA-1311).** The compile path owns a session-scoped
  `comptime.Cache` and passes target/profile/declared-input context into every
  `evalComptime` / `tryEvalComptimeCall`. Speculative LSP analysis leaves the
  cache null. Warm reuse is observable in unit `Cache.stats` hits.

OLA-474 closed as the combined Ara 1.0 optimization gate; OLA-958 closed the
hermetic/cached interpreter completion (children OLA-1311 / OLA-1312).

## Platform primitives and the baseline

The OLA-991/OLA-912 platform intrinsics are direct-to-LLVM codegen, not
optimizer passes, so they add no row to the required-item table and no new
proof obligation: `@wasmMemoryGrow` lowers to `llvm.wasm.memory.grow` on a wasm
target (and is rejected with A5005 elsewhere), and `@returnAddress()` /
`@frameAddress()` lower to `llvm.returnaddress(0)` / `llvm.frameaddress(0)` on
every target. The frame-pointer walk in `std.debug.captureStack` is gated on
`builtin.has_frame_pointers`, so a profile that omits frame pointers (`--no-frame-pointers`
or the release presets) carries no walk at all. None of these changes the IR
shapes the `test-optimizer` differential/refusal cases pin, and none is a
stable-target performance promise: the wasm target remains `unsupported` in the
capability registry until the object/link/WASI path lands (OLA-1251).

## Resolution loading baseline (OLA-968 / OLA-633)

[OLA-633](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-633.md)) was the largest single-compile cost: a
program that binds the `std` root (`const std = @import("std");`) used to load
and typecheck every re-export sibling, while a direct leaf import of the one
module it uses was roughly two orders of magnitude cheaper. OLA-968 landed the
query-scoped resolution core and coherence header index; OLA-633 then made the
package loader demand-driven: public namespace re-exports are recorded without
loading, materialized on first SIR reach, and untaken siblings are stripped
before resolve so they are never parsed, sema-analyzed, or C-translated.
Reachable modules still contribute declaration headers to the coherence index
(RFC 0017 coherence rule 1).

Reproduction (Linux x86_64, LLVM 20, Debug `araba`):

```ara
// root.ara
const std = @import("std");
fn main() u8 {
    if (std.math.max(i32, 3, 5) != 5) return 1;
    return 0;
}
```

```ara
// leaf.ara
const math = @import("std.math");
fn main() u8 {
    if (math.max(i32, 3, 5) != 5) return 1;
    return 0;
}
```

`zig-out/bin/araba --cache-stats <probe> <out>` (warm C-translation cache):

| Probe | Before cold / warm (OLA-968 baseline) | After warm (OLA-633) | C translation (warm) | Modules in graph |
| --- | --- | --- | --- | --- |
| `root.ara` (`@import("std")`) | 1086 s / 497 s | ~0.15 s | 1 hit / 0 misses | 4 (demand plan `header_only=3`) |
| `leaf.ara` (`@import("std.math")`) | 11.6 s / 3.7 s | ~0.16 s | 1 hit / 0 misses | 3 (demand plan `header_only=2`) |

Root and leaf are now the same order of magnitude. The registered fixture is
`tests/bootstrap/ola633_std_root_math.ara`. `araba --explain-loading` reports
`shadow parity: checked=168 mismatches=0` (root) / `checked=166 mismatches=0`
(leaf) with `demand plan: bodies=1 …`.

## Emission and compile-latency baseline (OLA-2601–2604)

A hands-on audit ([OLA-2600](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-2600.md)), measurements in
[`audits/last-mile/2026-11-16/`](https://github.com/SOG-web/araba/blob/compiler-rewrite/audits/last-mile/2026-11-16/README.md)))
found that a warm build of `examples/hello` was dominated by work the program
never needed. Four changes landed:

- **Debug-info line lookup** is a binary search over a per-source line table
  (`compiler/source/line_index.zig`), not a newline scan from the start of the
  file for every location ([OLA-2601](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-2601.md))).
- **CFG constant folding** uses generation-stamped tables cleared in O(1), not
  about 160 KB of fixed tables zeroed per block and per call
  ([OLA-2602](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-2602.md))).
- **Reachability-driven emission** (`compiler/mir/reachability.zig`): an executable
  emits only the functions, interface witnesses, vtables, globals, and constants
  reachable from its entry, exports, and linker-visible symbols, and non-exported
  definitions are `internal`. Imported method bodies are demanded by name in
  `sema/body_demand.zig` ([OLA-2603](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-2603.md))).
- **Cache identity** includes a content hash of the compiler's own sources, so a
  rebuilt development compiler never reuses another binary's objects, and
  `--build-info` reports `compiler_optimize` ([OLA-2604](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-2604.md))).

Measured on Linux x86-64 with ReleaseFast compilers, before and after on the same host:

| Case | Before | After |
| --- | --- | --- |
| `examples/hello` defined LLVM functions | 2,627 | 29 |
| `examples/hello` textual IR | 6.3 MB | 105 KB |
| `examples/hello` debug binary | 1.32 MB | 173 KB |
| `examples/hello` warm build | 6.2 s | 1.0–1.3 s |
| `examples/hello` `check` | 1.3 s | 0.9 s |
| `examples/hello` `--no-cache` build | 8.5 s | 7.3 s (C header translation now dominates) |
| 34,409-line generated file, `--no-cache` | 17.1 s | 9.1 s |

The IR for the measured inputs is byte-identical before and after the
line-table and CFG-table changes. `zig build test-compile-latency` now also fails
when `examples/hello` emits more than 100 defined functions. A Debug-built
compiler (the plain `zig build` default) compiles programs about 2–3× slower than
these figures; build with `-Doptimize=ReleaseSafe` to use the language.

## Two-tier backend latency baseline (RFC 0018 / OLA-961/OLA-1181)

[RFC 0018](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0018-two-tier-backend.mdx)) adds a baseline code-generation
tier for `Debug`/`--fast` so the edit-compile-run loop is not gated on LLVM.
The first native emitter has landed: `compiler/backend/x86_64/` lowers verified
MIR to a relocatable Mach-O object directly (no LLVM dev libs, no `clang -c`)
for scalars, integer/float arithmetic, aggregates/optionals/variants,
slices/pointers, direct/indirect calls, and bounds/overflow traps. Constructs
the slice does not lower yet (witness/virtual-table dispatch, some std-library
shapes) return a named `A5010` instead of falling back to LLVM, and
`profile.baselineDefaultEnabled` stays `false`, so no profile selects the tier
by default. `test-backend-parity` runs the e2e/optimizer corpora on both tiers
at `--profile=debug`: 21 supported programs compare identical exit status,
stdout, stderr, and identity, and the remaining 3 are reported as named `A5010`
skips (escalated to failures by `--require-baseline`).

### Measured codegen phase (this repository, x86-64 macOS)

`--backend-timings` reports the backend phase split; `construction` is the
MIR→machine lowering (baseline) or MIR→LLVM-IR build (LLVM), and LLVM's
`parse`+`emit` cover libLLVM parse and object emission. Best of three warm runs;
the shared system-link step is shown for context.

| Probe | LLVM construction+parse+emit (ms) | Baseline construction (ms) | Link (ms, both) |
| --- | --- | --- | --- |
| `tests/backend_parity/arithmetic.ara` | ~12.5 | ~0.58 | ~1220 |
| `tests/backend_parity/slices.ara` | ~16.7 | ~0.59 | ~1090 |
| `tests/backend_parity/aggregates.ara` | ~14.0 | ~0.82 | ~1140 |

The baseline backend generates the Ara module object roughly 15–25× faster than
the LLVM tier for these programs. End-to-end compile latency is currently
dominated by the system link step both tiers share, so the tier does not yet
change the wall-clock inner loop; removing `clang` from the link path is its own
residual (OLA-1181).

The numbers below are the LLVM-tier `Debug` reference from the original slice;
the baseline column above is the first measured improvement. Reproduction:
`zig-out/bin/araba --profile=debug --backend-timings --backend=<tier> <probe> <out>`
on macOS (x86-64), LLVM 20, a Debug-built `araba`.

| Probe | LLVM Debug compile (ms, best of two) |
| --- | --- |
| `tests/optimizer/branch_probe.ara` | 1976 |
| `tests/bootstrap/main.ara` | 1852 |
| `tests/bootstrap/global_variables/main.ara` | 1907 |

## Tagged-union storage baseline (OLA-452)

[OLA-452](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-452.md)) is a representation baseline, not an
optimizer pass, but it removes memory that every later proof would otherwise have
to work around: a `union(enum)` is now one discriminant plus one payload area
sized/aligned to the largest case, instead of one inline field per case. The
numbers come from the shared `compiler/types/layout.zig` math that sema
`@sizeOf`/`@alignOf`, the emitted LLVM aggregate, and drop glue all read, so the
reduction cannot drift from reflection.

| Shape | Previous sum-of-fields | Compact max-payload |
| --- | --- | --- |
| `union(enum) { small: u8, big: u64, none }` | 24 bytes | 16 bytes |
| `union(enum) { w: u128, n: u8 }` | 48 bytes | 32 bytes |
| `union(enum) { bytes: [3]u16, word: u32 }` | 16 bytes | 12 bytes |

The focused gate is the IR-shape pair in `compiler/root.zig` (one `%union.N`
aggregate with a computed payload offset; `trunc`/`zext` for a wide tag) plus the
`tests/bootstrap/compact_union*.ara` fixtures, registered in `build.zig` with
`.exit_code = 42`. Niche elision (`?*T` as a single word) is **not yet landed**;
the current `?*T` still pays a discriminant plus the pointer, and is recorded as
OLA-452 residual.

## Optimizer/performance regression gate (OLA-964)

`zig build test-perf` (`tools/perf_gate.py`) is the continuously enforced
performance gate that sits beside `test-optimizer` and `test-baselines`. It
compiles representative microbenchmarks (including the OLA-474 optimizer
probes) with `--perf-report=json` and fails on configured regressions in:

| Axis | Source | Match |
| --- | --- | --- |
| Code size | `<out>.perf.json` `artifact_bytes` on `x86_64-linux-gnu` | within `tolerance` (default 10%) |
| Check / IR shape | `--dump=llvm_ir` `bounds_calls` / `checked_calls` / `blocks` | exact |
| Pass counters | `<out>.perf.json` `pass_counters.*` | exact |
| Fact totals | `<out>.perf.json` `facts.*` | exact (attached facts may only rise via deliberate `--update`) |
| Compile / runtime latency | wall clock | absolute ceiling only |
| Peak RSS | `<out>.perf.json` `peak_rss_kb` (Linux) | reported, never fails |

`--perf-report=json` writes `<output>.perf.json` and unifies OLA-688 backend
timings, OLA-951 fact totals, and per-pass transformation counters
(`simplify_cfg`, `prune_dead_blocks`, `devirtualize`,
`eliminate_bounds_checks`, `escape_elide`). Thresholds may only tighten;
`--update` aborts if a count would rise or a ceiling would loosen. Methodology
and update procedure: [`tests/perf/README.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tests/perf/README.md)).
Cold/warm compile-latency cache reuse remains
`zig build test-compile-latency` (OLA-930 W3 / nightly `perf-long`).
Cross-backend comparisons stay observational while the baseline tier is paused.

## Optimized-code debugging (OLA-965)

The optimizer (OLA-951–954) and effects (OLA-955) change IR shape; production
observability must keep pace. LLVM is the only production backend (the Ara
baseline tier is paused — OLA-961/OLA-1181), so debugging contracts target LLVM
debug info and the hosted runtime:

- **Panic symbolization (OLA-849).** Hosted panic backtraces resolve frames
  through embedded DWARF (and Darwin `.dSYM`) in addition to
  `backtrace_symbols_fd`, so `--release-safe` / stripped builds with
  `--emit-debug-info` still print function names. Address-only remains the
  fallback when no debug data is present.
- **DAP stepping matrix (OLA-789).** Phase E of `tests/dap_protocol` covers
  desugared constructs (`switch`, labeled blocks, generics, closures, `dyn`,
  `defer`/drop, threads) under Debug; Phase C covers ReleaseSafe line tables
  and surviving locals.
- **Ownership under the optimizer (OLA-793 / OLA-965).**
  `__araba_runtime_meta` v2 is static artifact metadata. Phase F asserts the
  Ownership / Resources scope under both Debug and ReleaseSafe when
  `--runtime-metadata --debug-info` are set — the adapter never invents live
  ownership state.

See [Debugging and observability](/docs/design/debugging)) for the full contract and
[`tests/dap_protocol/README.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tests/dap_protocol/README.md)) for the
phase matrix.

## Reading the table

- **Semantic-equivalence tests** run each pass enabled/disabled and assert identical
  observable output, preserved checked failures, and exactly-once resource cleanup.
- **Focused IR-shape gates** assert a specific instruction/call disappears only in
  proven cases; whole-module snapshots are deliberately avoided.
- **Profiles** come from the [codegen profile contract](/docs/design/profiles)); optimization and
  checked/unchecked policy remain separate axes.
- **Measured impact** is a deterministic count first (calls/devirtualized, checks
  eliminated, blocks removed, formats verified), then stable runtime thresholds on
  controlled runners — never noisy wall-clock alone.

## Related

- [`compile-time-opportunities.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/compile-time-opportunities.md)) — the ledger and verification methodology.
- [RFC 0007: Compile-Time Execution](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0007-comptime.mdx)) — the comptime model.
- [RFC 0009: Compiler Architecture](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0009-compiler-architecture.mdx)) — the standing compile-time-resolution requirement.
- [Production code-generation profiles](/docs/design/profiles)) — per-profile pass enablement.
- [Release gates and known limitations](/docs/design/release-gates)) — the Ara 1.0 gate this feeds.
