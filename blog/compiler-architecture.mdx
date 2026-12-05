---
title: "Compiler Architecture: Identity, Incrementality, Cost, and Backends"
description: "Ara keys every semantic fact on stable identity, rebuilds around memoized queries instead of lazy loading, owns its proofs in typed MIR — including the compile-time evaluator and the passes that prune constant branches and elide proven bounds checks — separates optimization level from safety policy, runs a fast baseline backend beside LLVM, and bootstraps a self-hosted compiler against the Zig one as the semantic oracle."
date: 2026-09-17
type: blog
authors: ["The Ara Team"]
---

A compiler is only as good as the facts it refuses to derive twice. Ara's architecture is one long bet on that idea: give every declaration, type, and instantiation a stable identity; make derived facts memoizable queries; separate *how fast* from *what the program means*; use the safety proof as the license for optimization; and then compile the compiler itself in the language, with the bootstrap as the oracle. This dispatch walks those pieces, from the query core up through the backends and into the bootstrap chain.

## Identity over spelling

Most compiler bugs that look mysterious trace back to the same shortcut: the compiler recognized something by its name or its position in a file. Two types spelled `Buffer` in different modules collide; renaming a file invalidates everything; a macro-generated symbol fools a duplicate check. Ara's foundation is the opposite rule — semantics are keyed on identity.

- **`ContainerId`** — a file's root container, or a nested one.
- **`DefId`** — a specific declaration: a function, a field, a variant, a trait method.
- **`TypeId`** — a type, including its structure.
- **`InstantiationId`** — a particular generic instantiation.

These are assigned during resolution and never derived from source spelling, file path, flattened source position, or generated link symbol. An alias, a re-export, or a rename does not change what a value *is*.

Consider two modules that each define a `Reader` type. With name-based resolution, a call can bind to the wrong one, and the error surfaces far away. With identity, the call's target is the `DefId` that resolution proved, and two same-spelled declarations are simply two different things. The same applies to generic instantiations: two `Vec(u8)` values have the same identity, while `Vec(u8)` and `Vec(u16)` never accidentally share an instance, and a same-named template in another module does not collide with this one.

An incremental compiler needs to know what a change affects. If facts are keyed on names and paths, a rename looks like a rewrite, and a file move invalidates the world. With identity, a query can be memoized against the semantic inputs it actually depends on, and a change invalidates only its dependents. This is the substrate the query core is built on: resolution, typing, coherence, and later the HIR/MIR and backend layers all key on identity, so the cache and the language server can trust what "unchanged" means.

Hover, go-to-definition, references, and rename all need to answer "what is this, really?" Identity lets the language server answer with a `DefId` instead of guessing from text. Find-references finds the actual uses, not every occurrence of the same spelling; rename updates the declaration and its uses without touching an unrelated same-named symbol; completion offers members by the resolved type, not by a name heuristic.

Codegen must emit one definition per identity and dedupe declarations that came from the same source through different paths. Diagnostics must attach to the right span even after the source moved. And the optimizer's facts — alias scopes, lifetimes, provenance summaries — must survive monomorphization, which is only possible if an instantiation has an identity that outlives its spelling.

Names are for humans; identities are for the compiler. Ara commits to that separation everywhere, which is why a rename never changes behavior, two modules can use the same names safely, and every phase above resolution can be incremental without re-deriving what a thing is.

## Rebuilding around incrementality

The most common complaint about a young compiler is not code quality — it is waiting. Ara's pipeline recomputed unchanged work on every invocation, and importing the standard-library root eagerly resolved every domain whether you used it or not. This section is about why the obvious fix is wrong, and what we are building instead.

Two programs with the same behavior:

- `const std = @import("std");` and then use one domain.
- `const mem = @import("std.mem");` — the direct leaf.

The root form was **orders of magnitude** slower: roughly 147 Ara files, 52 C modules, and a 200-module graph, versus a small hand-counted closure for the leaf. Most of the cost was not parsing or codegen — it was translating every reachable C header and running semantic analysis over sibling modules the program never calls. The naive fix — "don't load an unreferenced sibling" — turns out to be **unsound**, for a reason that is easy to miss.

The resolver requires every syntactic import to have a target module. More importantly, contract-implementation discovery in Ara is **global**: semantic analysis attaches implementations from *every module in the graph*, because coherence is a whole-program property, not an import-scoped one. Drop a sibling that declares an implementation for a type used through another sibling, and you can silently change which implementation is selected — with no diagnostic. That means the deferral point cannot be the loader or module boundary. It has to be a **query-scoped** boundary: resolve only the declarations that are actually reached, keyed by stable semantic identity, while keeping the coherence facts intact. This is precisely why the language landed stable `ContainerId`/`DefId`/`InstantiationId` identities early.

The query core splits two things that used to happen together:

- **Declaration headers** — definitions, signatures, trait/impl targets, declared attributes and effect rows — are extracted cheaply for every reachable module, with no body type-checking. This builds a global **coherence index**.
- **Bodies** are materialized only when a query needs them: a reachable function, an exported symbol, a test, or an explicit whole-program mode.

With that split, `resolver.resolve` gets a target for every import from the header index instead of walking the graph, and implementation discovery consults the index. A module can be unresolved while its coherence contribution is still counted — so laziness is sound by construction, not by luck. On top of resolution, every derived fact becomes a **memoized query** with red-green invalidation: when an input changes, only its dependents recompute. "Delete the cache" then changes speed, never output.

A content-addressed cache for C-translation artifacts landed first, because translating headers is the cold bottleneck. On a leaf test suite:

| leaf test | cold | warm |
| --- | --- | --- |
| `math_test` | 29.4 s | **4.5 s** |
| `log_test` | 145.9 s | **17.4 s** |
| `compress_test` | 321.5 s | **33.2 s** |

Warm runs are roughly **one-tenth** of cold — the cache is real, and an edit to a header correctly forces a rebuild and then hits again. But warm-only is not enough. A fresh compile is still dominated by spawning the C frontend many times over the standard library, which is why the resolution split matters: it shrinks *what* has to be translated, not just whether the result was cached.

The query core is not only about speed. The same engine is the substrate for a **semantic, incremental language server** — an edit invalidates a suffix of the graph and hover/completion/reference run queries rather than name-based joins — and for the remaining incremental-compilation layers above resolution. A **fast baseline backend** for `Debug` and `--fast` complements it by removing LLVM from the edit-compile-run loop entirely, with LLVM retained for release profiles.

Rewrites are how compilers become unusable. So the plan is staged and boring: run the batch and query pipelines in **shadow mode**, require byte-identical diagnostics and resolution, keep deterministic output regardless of thread count or cache state, and gate each step with real measurements. No layer lands until it reproduces the previous behavior exactly. The goal is not a cleverly optimized compiler. It is a compiler that does not repeat itself — and that is safe to trust precisely because its laziness is confined to bodies, never to the facts that decide what your program means.

## An explicit cost model: profiles without surprises

"Fast mode" in most languages is a bundle of unrelated decisions: how much optimization, which checks survive, how overflow behaves, how much debug information is kept. Ara separates those axes so you can state what you want and predict what you get.

| Profile | Safety policy | Optimization |
| --- | --- | --- |
| `Debug` | all checks, full debug info | none (fast build) |
| `ReleaseSafe` | checks retained wherever unproven | optimized |
| `ReleaseFast` | proven-redundant checks removed; wrapping policy explicit | optimized |
| `ReleaseSmall` | same safety policy as Fast | size-optimized |

The important line is `ReleaseSafe`. It is not "safety off." It is *optimized code that keeps every check the compiler could not prove redundant*. If the range analysis proves an index in bounds, the bounds check goes; if it does not, the check stays. You never trade a trap for speed without a proof.

Profiles set a default, but the source can always state intent. Wrapping and checked arithmetic are expressible operations — and the difference is visible to the optimizer, which can then remove a redundant overflow check where the operation is declared wrapping, and keep it where it is not:

```ara
@effects(pure)
fn checksum(data: []const u8) u32 {
    var h: u32 = 2166136261;
    for (data) |b| {
        h = h ^ b;
        h = h *% 16777619; // explicitly wrapping: no overflow trap, no hidden check
    }
    return h;
}
```

The declaration of intent is also what lets a pure function stay pure: an operation that could trap would carry the panic effect, and a `@effects(no_panic)` function must not contain one.

The cost model has three enforceable pieces:

- **No hidden allocation.** A `@effects(no_alloc)` function cannot call anything that allocates. Where allocation is allowed, it goes through an explicit allocator you choose.
- **No hidden failure modes.** A function that may panic says so through its effect set; `no_panic` functions return errors instead.
- **No hidden cleanup.** Drop is deterministic, and a linear value must be consumed rather than silently leaked.

Together these mean the profile changes *how fast* code runs, not *what it does*. A checked operation that the compiler can prove redundant may disappear; one it cannot remains, with the same observable trap. Every production incident caused by an optimizer is a trust failure, so facts that license an optimization must be proven, `ReleaseSafe` keeps everything unproven, and a differential harness compares the program with each pass on and off. The cost model is not "we try not to break things." It is a set of contracts, each with a gate.

## Two backends: fast debug builds, optimized releases

Compilers optimize for two audiences that want opposite things. Release builds want the fastest, smallest code an optimizer can produce. The inner loop wants a binary *now*, so you can run the test and get on with it. Serving both with one backend means one of them loses — usually the inner loop.

LLVM is excellent at release code. It is also slow to run and a heavy dependency: every `Debug` build pays the optimization pipeline's setup, the codegen cost, and the requirement that LLVM dev libraries be present. For a language, that is the difference between "try it" and "wait two minutes." It also complicates bootstrapping and freestanding targets, which do not want an LLVM dependency in their critical path.

Ara's design is a **baseline backend tier** used by `Debug` and `--fast`, optimized for compile latency rather than generated-code quality, with LLVM kept for the release profiles:

| Profile | Backend | Contract |
| --- | --- | --- |
| `Debug` | baseline | fast compile, full debug info, checks on |
| `--fast` | baseline (default) or LLVM | fast compile, per-profile wrapping policy |
| `ReleaseSafe` | LLVM | checks retained where unproven |
| `ReleaseFast` | LLVM | optimized, unchecked per policy |
| `ReleaseSmall` | LLVM | size-optimized |

The tier is an implementation detail, overridable with a flag and recorded in `--build-info` and the artifact cache key. The baseline backend consumes the same typed MIR as LLVM — it never sees source — and may simply ignore the optimizer facts described in the next section to keep compile time low.

The hard requirement is that the tier is invisible to your program. For the same source and profile, both backends must produce the same observable behavior: exit codes, traps on checked paths, panic messages, resource cleanup, and the C ABI. The baseline tier emits enough debug information for breakpoints and stepping; LLVM remains the reference for optimized-code metadata. That equality is enforced, not assumed. A cross-backend differential mode compiles and runs the end-to-end corpus on both tiers and compares the observable results; any divergence blocks the build. It is the same discipline the optimizer uses: a change is only correct if it reproduces the old behavior exactly.

Maintaining two code generators is real cost, and a language should not add one for novelty. The justification is concrete: the inner loop becomes sub-second for typical modules, which changes how the language feels to use; the release path is unchanged where it matters; bootstrap and freestanding get a lighter path; and because the baseline backend may ignore the optimizer facts, correctness can never depend on them. The bias is deliberate: correctness and compile speed first, code quality by profile. A language should be fast to *build* before it is fast to run, or nobody will build enough to find out whether it runs fast.

The foundation has landed, and it is deliberately the boring half: the tier is a first-class selection. `--backend=baseline|llvm` fills the codegen options and is recorded in `--build-info`, in `<output>.profile.json`, and in the artifact/cache identity, so switching tiers invalidates the right artifacts. The profile→tier mapping is declared exactly as above — `Debug` and `--fast` point at the baseline tier, the release profiles at LLVM — but it is **not yet enabled by default**: until the generator passes the full cross-backend differential, every profile still resolves to LLVM. That restraint is the point: if `--backend=baseline` quietly used LLVM, the parity gate would be comparing LLVM against itself and would pass forever.

The implementation choice was measured, not asserted. Between Cranelift's C API and a native emitter, the decision is a **native emitter** for x86-64 and aarch64 first. Cranelift is a Rust dependency stack whose C interface is no longer a first-class artifact, and it would sit behind a deterministic, offline compiler build as a second type and ABI model. A native emitter adds nothing to the dependency graph, consumes the same typed MIR the compiler already verifies, and reuses the existing DWARF work for debug-info parity — which is exactly the bootstrap-independence motivation from the top of this section. A small probe emits and runs x86-64 and aarch64 machine code with no external dependency, so the choice rests on evidence.

The generator itself is real: it encodes machine code, writes a relocatable object directly (no LLVM dev libraries for the Ara module), and lowers verified MIR for blocks and phis, integer and floating-point arithmetic, aggregates, optionals and variants, slices and pointers, direct and indirect calls, and the bounds and overflow traps. It keeps every value in a frame slot with a fixed scratch-register discipline — correctness and compile latency before code quality — and it does not emit an object at all for a construct it cannot yet lower: that is a structured `error[A5010]` naming the construct, never a silent fall-back to LLVM. The cross-tier differential runs the end-to-end and optimizer corpora on both backends at the same profile and compares exit status, stdout, stderr, and identity; supported programs match exactly, and the remaining constructs are reported as named gaps rather than quietly skipped. The work still ahead of flipping `Debug`/`--fast` to baseline: the rest of the corpus, witness and virtual-table dispatch, aarch64, the DWARF line program, and removing `clang` from the link path.

### Emit only what runs

A fast backend does not help if the program handed to it is mostly dead. Until
November, importing one `std` module emitted every method of every type it
declared, and every C header constant as a nullary function, all with external
linkage, so neither LLVM nor the linker could drop them. Hello world reached
LLVM with **2,627** defined functions and 6.3 MB of IR.

Emission is now driven by reachability. Starting from the entry point, the
exports, and the symbols the linker can see, the backend emits only the
functions, interface witnesses, vtables, globals, and constants that reachable
code names, and gives every other definition `internal` linkage. The walk over
instructions is reflected at compile time, so a new instruction kind cannot be
silently skipped, and a missed edge fails at link time rather than changing
behavior. Sema applies the same idea earlier: an imported method's body is
analysed only when some demanded body names it. Hello world now emits **29**
functions and 105 KB of IR, and its warm build fell from about 6 s to about 1 s.
`test-compile-latency` fails if the count climbs past 100.

Two quadratic costs went with it. Debug info found each location's line by
counting newlines from the start of the file, which was about half of a large
build's time; it is now a binary search over a per-file line table. CFG folding
zeroed about 160 KB of tables per basic block; it now clears them in constant
time. A 34,000-line file builds in 9.1 s instead of 17.1 s, with byte-identical IR.

## Safety that pays for performance

Every systems language has a safety model. Almost none of them turn that model into a *performance* asset. Ara does. The thesis is one sentence: **the safety proof is also the performance budget.**

Ara proves a lot. The borrowing model proves that a checked pointer or slice does not outlive the storage that validates it, that a return value depends on the parameters it actually depends on, and that exclusive and shared views never overlap. Ownership and `drop` prove exactly-once cleanup. Effects prove a function does not allocate, block, or panic. Then the compiler lowers to LLVM, and LLVM — which must be correct for C and C++, where any pointer may alias any other — treats the result conservatively. The proof is used for diagnostics and discarded at the boundary. That leaves performance on the table and makes C/C++/Rust-style codegen the default even when Ara *knows* more.

So Ara makes those facts first-class optimizer inputs: alias scopes, `noalias`, `nonnull`, `dereferenceable`, `align`, `readonly`/`readnone`, lifetime scopes, `noescape`, `nounwind`/`willreturn`, and `invariant_load`. They are computed on typed MIR — deterministic, serializable into the incremental cache, and verifier-checked — then emitted as backend attributes and metadata. Why that changes codegen:

- **Alias facts.** A proven-non-aliasing return or parameter justifies `noalias` and `!alias.scope`. C and C++ cannot assert this; LLVM has to assume the worst.
- **Exclusive views.** From the `*T`/`*const` model the compiler knows when a value is uniquely borrowed, so it can cache loads and reorder stores.
- **Readnone and nounwind.** A proven-pure, non-throwing call stops being a barrier: it can be hoisted out of loops, common-subexpression-eliminated, and vectorized.
- **No alloc.** Escape analysis can prove a value never leaves its frame — stack promotion, and no conservative "this call might allocate" shadow.
- **Lifetimes and exactly-once drop.** Allocation/free pairs with a bounded, unobservable lifetime can be elided; redundant atomic or reference-count traffic on uniquely-owned values disappears.

The optimizer passes Ara already ships — devirtualization, bounds-check elimination, constant branch pruning — all need the same substrate. On top of it:

- `for (xs) |x| acc ^= hash(x)` with `@effects(pure) fn hash(...)` can vectorize, because the call is `readnone` rather than opaque.
- A `no_alloc, no_panic` encoder can be placed on a real-time path and inlined without the backend worrying about hidden heap traffic or unwind edges.
- A generic instantiation whose receiver and implementation are statically known becomes a direct, inlinable call instead of a vtable dispatch.

Each of those three is now a pass with its own IR-shape gate, because "the substrate exists" is not the same claim as "the transformation happens, and only where it is licensed."

**Constant branches leave before LLVM.** Typed MIR owns Ara's control-flow proofs, so a branch on a condition the compiler proved constant is folded and its dead arm pruned there, rather than left for the backend to tidy up:

```ara
fn literalBranch() u32 {
    if (false) {
        return 7;
    }
    return 21;
}
```

Before the pass, `ReleaseSafe` IR still contains `br i1 0` — a terminator the
optimizer never resolved. After folding and dead-block pruning it is an
unconditional jump and the dead arm is gone; a constant `switch` wildcard edge
folds the same way. The refusal half of the gate matters more than the folding
half: `if (flag)` on a value the compiler cannot resolve must still emit `br i1`
with the pass switched on. And because pruning rewrites the CFG, the resource
fixtures are compiled and run with each pass individually enabled and disabled,
with exit status and stdout required to match — including drop and `defer` order
through the pruned graph.

**Proven bounds checks disappear.** A ReleaseSafe build is supposed to mean
*optimized code that still traps where safety is unproven*, and the range pass is
that sentence made mechanical. A runtime `araba_bounds` call is removed only when
interval, induction, or constant proof shows the access cannot trap:

```ara
fn loopSum(values: []const u32) u32 {
    var total: u32 = 0;
    for (0..values.len) |i| {
        total = total + values[i];
    }
    return total;
}
```

The compare `i < values.len` seeds the interval `[0, len)`; the loop desugaring
captures `i` into an optional before incrementing, and the pass follows the value
through `variant` → `phi` → `extract_payload` to mark the body's index computation
as proven. With the pass on, `loopSum` emits zero bounds calls; with
`--no-pass=eliminate_bounds_checks` the call is back. A data-dependent neighbor in
the same program — an index derived from a runtime seed — keeps its trap, an
intentional out-of-bounds fixture still traps, and changed lengths, unknown
indexes, and unproven arithmetic all refuse elision rather than guess. Constant
overflow, division-by-zero, and align-1 `@alignCast` guards may be skipped only
when the fold itself cannot trap. Measured on that probe, textual IR drops by 516
bytes when the proven loop check disappears, and the unproven neighbor's count
does not move at all.

Both passes are auditable from the command line rather than by reading pass source:

```text
araba --explain-cfg    tests/optimizer/branch_probe.ara out    # folded_branch, folded_switch, pruned_blocks
araba --explain-bounds tests/optimizer/bounds_probe.ara out    # elided_bounds, refused_unknown_index, …
```

Each names every decision, in text or as JSON, and pipeline identity bumps when a
pass changes so a stale cache cannot reuse an old shape.

Optimizations that rely on unproven facts are how compilers get a reputation for breaking code. Ara's rule is the opposite: a fact is attached **only** when the provenance/ownership/effect analysis establishes it, joins are conservative intersections, and every transformation is gated by the differential and IR-shape harness: the suite compiles with the pass on and off and compares exit codes, output, checked traps, and resource cleanup. Unproven neighbouring cases must keep their checks. In `ReleaseSafe`, nothing unproven is ever removed. The bargain is safety analysis that only ever *removes* work, never adds hidden behavior, and a regression gate that makes "faster" a measured number rather than a claim. If it works, Ara is not "safe like Rust but slower" or "fast like C but unsafe." It is safe *because* it is precise, and fast for the same reason.

## Self-hosting: the bootstrap chain

A language that cannot compile itself has not finished answering the question "is it expressive enough?" Ara is honest about where it is: the production compiler is a bootstrap written in Zig, and the self-hosted compiler — written in Ara — is being built up against it as the semantic oracle.

The standard shape is a three-step bootstrap:

- **araba0** — the bootstrap compiler (today, written in Zig). It defines the semantics.
- **araba1** — the self-hosted compiler, built by araba0.
- **araba2** — the self-hosted compiler, built by araba1.

The gate is not "araba1 compiles." It is **equivalence**: araba2 must match araba1 (and therefore araba0) on the accepted conformance corpus and on observable program behavior — diagnostics, codegen, and runtime results. Only then can the self-hosted compiler become the reference and the bootstrap shrink to a small trusted kernel.

Self-hosting is not a rewrite for its own sake; it is the strongest test the language can run on itself. Along the way the compiler exercises exactly the parts a systems language must get right:

- deterministic ownership and cleanup in a long-lived program;
- generics, traits, and interfaces at compiler scale;
- error handling without exceptions;
- packages, caching, and reproducible builds;
- the ability to parse and lower its own source.

Each of those is a feature a compiler needs anyway — and each leans on the architecture above. The equivalence check is meaningful only because identities are stable (a rename in the compiler's own source must not change what a binary *is*), because the query core is deterministic (the same input must produce the same output regardless of cache state), and because the backend tiers agree observationally (both stages can compile the same source and the results must match). Building the compiler *in* the language is how you find out whether the abstractions survive contact with a real, large program.

The bootstrap does not disappear on day one. During the transition, araba0 remains the reference for behavior and the self-hosted compiler is compared against it continuously; identities and semantics are stable, so the same source compiles the same way regardless of which stage produced the binary; and the bootstrap compresses toward a small, auditable core — a deterministic parser for the committed surface, the query engine, the fact analyses, and the backends — so the trusted base shrinks rather than being replaced wholesale. That last point is the real goal. "Self-hosting" is not just a milestone badge; it is the path to a compiler whose trusted base is small enough to reason about, built with the safety and determinism the language sells.

Once the chain is reproducible, the toolchain stops needing a separate bootstrap language to be installed, cross-compilation gets simpler, and the compiler becomes a first-class demonstration of the language's own guarantees. Until then, the equivalence gate stays honest rather than claiming the milestone early — the same reason the optimizer and each backend tier have a measured gate rather than a status line.

## The through-line

Identity is what makes memoization sound; memoization is what makes edits fast; a separated cost model is what keeps a fast build honest; two backends are how the inner loop and the release profile each get the compiler they want; the safety proof is the input the optimizer was always missing; and self-hosting is the test that checks all of it against the language's own hardest program. The same rule runs through all of it: a fact is trusted only where the compiler can prove it, and everything else is reported honestly.

## Further reading

- 📘 [Language reference](/docs/language-reference)
- 📖 [Guide](/docs/guide)
- 💻 [Contribute on GitHub](https://github.com/SOG-web/araba)
