---
title: Language Reference
description: Normative language reference for the committed Ara 1.0 surface, plus pointers to the overview and guide.
sidebar:
  label: Language Reference
  icon: book
  order: 3
---

# Language Reference

This section records the committed Ara 1.0 language surface and its direction. The progressive tutorial lives in the [guide](/docs/guide); a single-page tour is the [overview](/docs/overview).

:::note[Ara 1.0 syntax is committed]
The container-oriented syntax documented here is the committed Ara 1.0 surface.
The bootstrap parser, the repository corpus, the standard library, the
self-hosted compiler sources, and the tools have migrated to it, and CI rejects
active legacy syntax. There is no compatibility edition and no alias for the
removed forms (named containers, declaration-style imports, `match`, old loop
binders). See the [surface inventory](surface) for the mechanically checked
keyword and attribute tables.
:::

## Canonical Ara 1.0 surface

- Every source file is an implicit compile-time container; file-level `@This()` denotes that root container.
- `const m = @import("logical.module");` binds an imported file's root container. Re-export with `pub const m = @import("logical.module");`.
- A `.h` import dispatches to the C frontend. Function-local imports use the owning package's source/build include roots; an untaken compile-time branch may name an unavailable target-only header. See [C interoperability](/docs/guide/12-c-interop).
- `const alias = m.member;` is a selective-import member alias: `alias` denotes the declaration `m.member` (its resolved identity), not a new local, so calls through `alias` resolve to that declaration.
- Named types and contracts are bindings such as `const Name = struct { ... };`, `const Tag = enum { ... };`, `const Value = union(enum) { ... };`, `const Contract = trait { ... };`, and `const Service = interface { ... };`.
- With an expected struct type, `.member(args)` calls that struct's static member: `const store: Store = .new(allocator);` resolves like `Store.new(allocator)`. The member must have no `self` receiver; ordinary visibility, argument, trust and return-type checks apply. Without an expected type, use the explicit `Store.new(...)` spelling. Tagged-union contextual variant construction keeps its existing behavior.
- Concrete containers normally bind `const Self = @This();`. Inside a trait or interface, contract `Self` means the implementing type; `@This()` would mean the contract container itself.
- Generic types are ordinary type-returning functions, such as `fn Buffer(comptime T: type) type { return struct { ... }; }`, instantiated as `Buffer(u8)`.
- Static generic algorithms prefer inline inferred binders: `fn maximum(a: T: Ordered, b: T) T`. Multiple bounds use `+`, as in `T: Drawable + Split`.
- Reusable bound sets are constraint values: `const Renderable = type<Drawable, Split>;`, followed by an inferred binder such as `value: T: Renderable`.
- Runtime erasure is always explicit: `*const dyn Drawable`. A constraint value or `T: Constraint` never implies dynamic dispatch.
- Control flow uses `switch (value) { ... }` and `for (items) |item| { ... }`.

## Traits, associated types, and specialization

Traits and interfaces may declare **associated types** (`const Item: type;`) and
**associated constants** (`const FACTOR: Self.Output = 2;`). An `impl` binds
them with `const Item: type = ConcreteType` or an unannotated type expression.
Resolution is by semantic identity (`DefId`/`InstantiationId`), not spelling.

**Generic methods** on traits and interfaces monomorphize for static dispatch.
Through `*const dyn Interface`, type parameters are inferred from arguments;
a generic method is not a vtable slot until monomorphized at the call.

**Default methods** are statically selected witnesses, not virtual slots.
Conflicting inherited defaults across multiple bounds require an explicit override.

**Specialization** selects the most-specific applicable impl for a concrete type:

| Rank | Form | Example |
| ---- | ---- | ------- |
| 1 | concrete | `impl Scaled for Counter { ... }` |
| 2 | generic struct | `impl Iterator for List(T: type) { ... }` |
| 3 | blanket | `impl Scaled for T: Readable { ... }` |

Among blanket impls, `impl for T: A + B` beats `impl for T: A` when both apply.
Unrelated overlapping blankets (`impl for T: Left` and `impl for T: Right`) remain
a coherence error. `Send`/`Sync` auto-trait obligations are checked on the
selected impl body; specialization does not bypass provenance or effect facts.

## Contracts and refinement (`where`, `refine`)

A **`where` clause** is written on a parameter type (`x: i32 where x > 0`),
never after the function signature or on an `impl`. It may be a compile-time
boolean predicate over parameters, `@sizeOf`/`@alignOf`, and integer
comparisons, range sugar (`where 0..=9`), or a fallible block. Decidable false
is `A4020`/`A4022`; an undecidable boolean predicate stays assumed unless
`@(checked)` requests an explicit runtime check. A fallible block is never
assumed — it validates through a pure validator and returns an error.

A named refinement (`refine B { fn validate ... }`, `B where validator`, or
`B where { ... }`) is a distinct semantic type with the base's layout. It is
constructed with `try R.new(value)` or implicitly at a typed context.

```ara
const Digit = refine u8 {
    @effects(pure)
    fn validate(value: u8) error{TooBig}!void {
        if (value > 9) return error.TooBig;
    }
};

fn requirePositive(x: i32 where x > 0) i32 { return x; }
fn digit(x: u8 where 0..=9) u8 { return x; }
```

`const Digit = u8 where 0..=9;` remains a constrained alias whose type is
still `u8`. See [Contracts and Refinements](/docs/language-reference/contracts-and-refinements)
for the full semantics, diagnostics, and honest gaps.

## Tagged-union representation

A `union(enum)` is stored as one discriminant plus one payload area sized and aligned to the largest case, never one field per case. The discriminant is the smallest integer that names every inhabited case (8, 16, or 32 bits); a union whose cases are all unit-only is a bare discriminant. `@sizeOf`/`@alignOf` and codegen derive these numbers from the selected target through the shared layout math, so reflection and the emitted aggregate cannot drift.

Ordinary Ara aggregate layout — including this compact tagged-union storage — is target-dependent but deterministic for a compiler version and **compiler-private**: it is not a stable binary ABI unless a type explicitly requests a specified representation (`extern struct`, `packed struct`, or a C raw union). Nullable pointer types do not yet use a niche representation; that remains future work.

## Packed representation

A `packed struct` is byte-packed with the C `__attribute__((packed))` / `#pragma pack(1)` rule: each field begins at the running byte sum of the fields before it, with no interior padding and no tail padding, and the record's alignment is 1. Reflection (`@sizeOf`/`@alignOf`/field offsets) and codegen both derive that layout from the shared packed-aggregate math, so a typed Ara mirror of a packed C record has the same size, alignment, and stride. The emitted LLVM body is a packed `<{ ... }>` record, and a packed constant uses the matching `<{ ... }>` literal.

Sub-byte integer types are not available, so `packed` does not yet perform bit-level packing of sub-byte fields; bit-fields remain represented through C-imported records (`has_clang_layout`), not authored Ara types.

## Maximum object size

A by-value type's byte size is computed with saturating arithmetic in `u64`: a
size that does not fit collapses to a sentinel rather than overflowing, so no
input can trap the compiler or wrap into a small plausible-looking number. The
sentinel is always rejected before codegen, so a type that cannot exist never
reaches the backend.

The ceiling itself is a **target fact**: the largest object a target can
address is `maxInt(isize)` for its pointer width — 2^63 − 1 on a 64-bit target,
2^31 − 1 on a 32-bit one. A declaration, local, parameter, or global whose
layout exceeds it is reported as `A3065` (type too large for the target) at the
point its size is fixed. The same source can therefore be accepted for
`x86_64-linux-gnu` and rejected for `wasm32-wasi`, and both answers are
correct.

```ara
// A3065 on a 32-bit target; accepted on a 64-bit one (2 GiB).
const Wide = struct { data: [268435456]u64 };
```

Storage that is *not* part of a type is not subject to the ceiling: a `[]T` or
`*T` names an object whose size is chosen at runtime, so an arbitrarily large
buffer stays expressible behind a view.

## Shift counts

`<<` and `>>` take a count of the *same type* as the shifted value (there are
no sub-byte integer types, so there is no separate `u5`-style count type). A
count must be in `0..@bitSizeOf(T)`, and what happens outside that range
depends on where the count is known:

| Where the count is known | Behavior |
| --- | --- |
| Compile time (both operands constant) | `A3004` — "shift count is out of range for this integer width". A compile-time error, not a trap. |
| Runtime, checked build (`debug`, `release-safe`, `release-small`, `--checked`) | **Panics** with `panic: shift amount is too large`. |
| Runtime, unchecked build (`release-fast`, `--fast`, `--no-checked`) | The count is reduced modulo the bit width, i.e. `n & (@bitSizeOf(T) - 1)`. Total, never undefined. |
| Runtime, `--sanitize=undefined` | Reports through UBSan (`shift-out-of-bounds`), even under `--fast`. |

The checked promise is deliberate. The shift is the one arithmetic operator
whose invalid operand is not an overflow of a *value* but a *count*, and LLVM
defines a shift whose count is at least the bit width as **poison** — poison
that reaches a branch, an address, or a store is undefined behavior, so an
optimized build may fold a caller's branch either way. A checked build that let
that through would be promising safety it does not deliver, so it traps
instead, with the same single message on every width, in both directions, and
on both code-generation backends.

The unchecked rule is equally deliberate, and the opposite choice — keeping
poison — was rejected: it would leave undefined behavior in the fastest tier for
a program that is otherwise perfectly ordinary, and the x86-64 baseline tier's
hardware `shl` masks the count to 5 or 6 bits anyway. Reducing the count modulo
the width is what the hardware already does, so the two tiers agree, and an
unchecked shift is total rather than undefined.

A checked build's count check is elided when the compiler proves the count is
in range — a count masked with `& (@bitSizeOf(T) - 1)`, or a loop counter whose
induction interval stays below the width. An unproven count keeps its check.
`--explain-bounds` names each decision and its reason.

A **negative signed count** is out of range and is treated as such: the check
compares the count's bit pattern, so `-1i32` is rejected exactly like
`4294967295u32`.

## Checked effects (`@effects`)

A function may declare an **effect ceiling** with the `@effects(...)` attribute.
Every function also gets
an **inferred** effect row; unannotated code is first-class and gains no
diagnostic. The attribute is an opt-in assertion, never a requirement.

The 1.0 effect kinds are:

| Effect   | Meaning                                                              |
| -------- | ------------------------------------------------------------------- |
| `alloc`  | may allocate (including through a passed allocator)                  |
| `free`   | may release                                                         |
| `io`     | may perform I/O (files, sockets, console, side-effecting clocks)     |
| `panic`  | may trap/panic (`unreachable`, bounds/overflow, failed unwrap)       |
| `async`  | may suspend or capture a task context                                |
| `block`  | may block the current thread                                         |
| `atomic` | performs atomics or shared-memory access                             |
| `unsafe` | uses `trust`/raw escalation                                          |
| `nondet` | reads nondeterministic state (time, entropy, environment)            |

Entries are one of:

- `no_<effect>` — a guarantee that the function does **not** perform it;
- `<effect>` — a documented upper bound (the function may perform it);
- `pure` — shorthand for denying every effect.

Inference is transitive across the call graph: a declared ceiling holds even
when the callee is unannotated, because the callee's inferred row is checked.
Function *types* carry effect rows, so an indirect call through a function value
whose type comes from an annotated declaration is checked against that row;
`dyn`/virtual dispatch and unknown foreign calls are conservatively effectful.

```ara
/// No allocation, I/O, panic, blocking, or nondeterminism.
@effects(no_alloc, no_io, no_panic, no_block, no_nondet)
fn isrTick(now: u64, state: *DeviceState) void {
    state.ticks.* += 1;
    state.last.* = now;
}

/// `pure` denies every effect, so this is usable from `comptime` and ISRs.
@effects(pure)
fn checksum(data: []const u8) u32 {
    var h: u32 = 2166136261;
    for (data) |b| { h = (h ^ b) * 16777619; }
    return h;
}

/// Documented upper bound: may allocate and do I/O, but promises no panic.
@effects(no_panic)
fn readConfig(path: []const u8) ConfigError!Config { ... }
```

A body that exceeds its ceiling, or breaks a `no_*` guarantee, is diagnostic
`A4010`, reported at the offending call (or the declaration when the effect is
local, such as a `trust` expression), with the declared ceiling as a secondary
location and a local repair. Unknown effect names are `A4012`, contradictory or
repeated entries are `A4013`, and `@effects` on a non-function is `A4014`.

Inference is always available to tooling:
hover and `araba doc` show the
declared `@effects(...)`, and the inferred row is attached to every HIR
function. `comptime` purity is enforced today by the existing compile-time
side-effect checks (`A3040`); binding that path to the effect row and
build-program declared authority are tracked follow-ups.

## Permissiveness and conservative rejections

Compiler-inferred provenance sometimes rejects programs that are memory-safe
but not yet provable. Those rejections are a **permissiveness** cost: the
safety guarantee does not shrink, but the analysis is conservative. Examples
include `A3038` (no inferable return summary), `A3035` (stored checked view
without a representable owner), `A3032` under a conservative `dyn`/virtual
contract or when a callee receives writable caller storage and may retain a
view argument in it (`@(retains(...))` narrows direct and `.iface` calls; indirect `dyn`/function-pointer calls stay conservative).

JSON diagnostics (`--diagnostic-format=json`) attach a `permissiveness` object
to every error: `can_be_false_positive`, `analysis_gap` (`summaries`,
`stored_view`, `reconstruction`, `inference`, `dispatch_contract`),
`fixing_issues`, and `repair_locality` (`local`, `function`, `module`). The
`fixes` array names the smallest practical repair (`trust fn`, `raw` type,
`RefCell` borrow, and so on).

The false-positive rate is measured continuously on a fixed corpus
(`tests/permissiveness/`; gate `zig build test-permissiveness`). Regressions
fail CI; improvements update the committed baseline and the release notes.

## Compile-time evaluation semantics and budgets

Compile-time code is ordinary Araba evaluated by the compiler's typed-MIR
interpreter, so compile-time and runtime share one set of operational
semantics. Evaluation is **pure and hermetic**: it has no I/O, threads, clocks,
randomness, environment access, or runtime address. Calling C or exported
functions, indirect calls, `int_to_ptr`/`ptr_to_int`, inline assembly, C
varargs, `trap`, and atomic/host-address intrinsics are forbidden and report
`A3040`. A deterministic operation the interpreter does not implement yet is
`A3052` (never a silent divergence), and an undefined temporary or local is
`A3042` (a comptime value was required but not known).

Evaluation is **resource-bounded**. The interpreter enforces, per query:

- a maximum instruction count (including terminators),
- a maximum number of live call frames (call depth),
- a maximum total call count,
- a cumulative allocation-byte budget, and
- a cumulative allocation-object budget.

Cumulative allocation accounting means an allocate-and-discard loop still
terminates. Exceeding any budget reports `A3041` naming the exhausted limit;
evaluation never hangs or exhausts host memory. Checked arithmetic reports
`A3004` on overflow, `A3005` on division by zero, and `A3003` on an
out-of-range index or field access, matching runtime semantics. All comptime
memory is released with the query arena, and no comptime pointer escapes into
runtime as a host address.

Results are **deterministic and cache-safe**. A compile-time query is
memoized only when the compiler can preserve its diagnostics and limits; the
cache key is content-addressed over the semantic function identity, canonical
argument values, target and profile, the resource limits, declared input
digests, and the compiler schema, so a changed input, target, budget, or
compiler version misses rather than reuses a stale value. Same-key recursion is
reported as a cycle. `@embedFile` reads only manifest-declared inputs and their
content participates in that identity; `@compileLog` output is deterministic
and ordered.

## Integer and overflow model

Integer arithmetic is explicit about overflow. Ordinary `+`, `-`, and `*`
follow the profile checked-arithmetic axis; `+%`/`-%`/`*%` always wrap;
`+|`/`-|`/`*|` always saturate. See
[Numbers, Operators, and Conversions](/docs/guide/basics#numbers-operators-and-conversions)
for the source forms. Profile defaults and the `--checked` / `--no-checked` /
`--fast` overrides follow the toolchain profile model. The range-proof
optimizer pass may remove a checked overflow guard only when typed-MIR proof
shows the site cannot trap; wrapping and saturating operations never receive
overflow checks.

Unsuffixed integer literals adopt a non-literal operand's type in binary
arithmetic without an expected-type annotation. Signedness mixes, narrowing
conversions, and out-of-range shift counts are diagnostics with repair
guidance (`as`, `@intCast`, `@truncate`, `@saturate`).

## Function results

A function whose declared result is not `void` or `noreturn` (and is not an
error union or optional with a `void` payload) must not be able to reach the
end of its body. Reachability is structural: `return`, `unreachable`, a
`noreturn` call, and a `while (true)`/`loop` that no `break` leaves all end a
path, and a `break` that only exits an inner loop does not leave the outer
one. A reachable end is `error[A3068]`. See
[Functions](/docs/guide/basics#functions).

## Compile-time platform selection

The compiler provides `@import("builtin")` with the selected target as comptime
constants (`os`, `arch`, `abi`, `endian`, `pointer_bit_width`, `target`, `mode`),
plus the resolved build policy (`is_freestanding`, `single_threaded`) and the
`is_wasm` architecture predicate.
A `comptime if` over them prunes the untaken branch **before** name, import, and
type resolution, so one file can hold platform-specific code whose non-target
imports do not exist on the build host. `std.platform` is the supported
front end and selects `packages.posix`/`packages.linux`/`packages.macos`/
`packages.win32` per target.

```ara
const platform = @import("std.platform");

fn main() u8 {
    comptime if (platform.os == .windows) {
        const win32 = @import("win32");
        if (win32.GENERIC_READ() == 0) {
            return 1;
        }
    } else {
        const posix = @import("posix");
        if (posix.getpid() <= 0) {
            return 2;
        }
    }
    return 42;
}
```

Exit code `42`. Use `platform.os`/`platform.arch` (comptime values) in the
condition; `platform.isLinux()` and friends are runtime predicates. See
[`std.platform`](/docs/api/std/platform) and
[Platform packages](/docs/api/packages/platform).

## Provenance-aware optimization facts

The compiler lowers proven alias/ownership/access facts into first-class optimizer
facts. It adds no user syntax; the language-visible face is the declared
stability/effect attributes (`@(stable_address)`, `@(may_reallocate)`) listed in
the [surface inventory](surface) and the effect rows.

The substrate is implemented: MIR carries a typed, canonical,
address-free fact set, the MIR verifier rejects inconsistent facts, and the LLVM
backend lowers them to parameter/return attributes (`noalias`, `readonly`,
`nonnull`, `align`, `dereferenceable`) and `!alias.scope`/`!noalias` metadata.
Two CLI flags are the audit surface:

- `araba --emit-facts <src> <out>` writes the fact set for every defined
  function to `<out>.dump` in a human-readable form; `--emit-facts=json` writes
  the same data as JSON. Both stop before backend emission, like `--dump=mir`.
- `araba --no-facts <src> <out>` strips every fact before codegen. It is the
  differential baseline: facts are metadata only, so `--facts` and `--no-facts`
  must have identical observable behavior.

The transformations that consume the facts remain future work and change no
observable behavior in any profile.

## Incremental query core

The compiler is replacing the batch driver with a demand-driven, memoized query
engine keyed by stable semantic identities (`ContainerId`/`DefId`/`TypeId`). It
is an implementation direction: no language surface changes.

## Two-tier backend

A fast baseline code-generation tier serves `Debug`/`--fast`
alongside LLVM for `Release*`. Profiles remain the user-visible contract; the
tier is an implementation detail, so it adds no language surface.

## Effects and capabilities

Effect rows and the optional `@effects(...)` attribute are documented in the
[effects reference](effects). Inference is the default; the declaration is
opt-in.

## Compiler architecture

The target compiler architecture composes the query core,
the provenance/effect framework, the fact-driven optimizer, pluggable backends,
and a staged self-host path. It adds no language surface of its own.

## Runtime-checked exclusivity

The optional `Cell`/`RefCell`-style containers, borrow guards, and their
lifetime contract are documented in the
[exclusivity reference](exclusivity).

## Anchored views and retention contracts (proposed)

[RFC 0027](/rfcs/anchored-views-and-retention) is **proposed and not
implemented.** Nothing in this section describes current behavior; it records
the direction so the [memory guide](/docs/guide/memory/views) and the
[exclusivity reference](exclusivity) can point at one place while the design is
under review.

The direction keeps RFC 0012's guarantees and replaces its mechanism. Today the
compiler records a set of provenance roots per pointer, re-walks the source text
after every statement matching variable *names* to guess whether a pointer is
still in use, and re-analyzes whole function bodies in a bounded re-sweep loop.
RFC 0027 instead:

- records, at the moment a checked view is created, **which owner its storage
  belongs to** (its *anchor*);
- computes **liveness** as one backward pass over the MIR control-flow graph —
  a view is live at a point exactly when it is read again on some path from
  there;
- adds the one interprocedural fact the model currently lacks: **whether a
  function keeps an argument**, which is what makes a view stored inside a
  container safe.

The research claim is that Araba's existing unique-ownership discipline
(`move`, `drop fn`, `linear struct`) makes the anchor *syntactic* rather
than something to be solved, so lifetime relationships are never inferred and no
lifetime is ever named. Two consequences are load-bearing:

- **No new keyword and no annotation.** The only addition is one declaration
  attribute, `@(retains(...))`, for a `trust fn` to declare its retention by
  hand.
- **Every program that compiles today still compiles**, because real liveness is
  more accurate than the name-matched scan it replaces in both directions.

Runtime cost stays zero: no metadata, no emitted code, no ABI change. Status, the
full rule set, the alternatives, and the measurement obligations are in the RFC.

## Formatting and logging

Formatting and logging add a standard-library surface rather than new syntax: one comptime
template (`std.fmt.template`) whose destination entry point selects the sink, a
placeholder grammar of `{`, an optional name or index, an optional `:spec`, `}`
(with `{{`/`}}` literals), reflection-derived scalar rendering
(`std.fmt.render`), typed log records (`std.log`), provenance-backed secret
redaction (`std.text.secret`, `@(secret)`), and hygienic interpolation via
`@captureTemplate(tpl)`, which synthesizes the argument struct from named
placeholders in the lexical scope. The spec body is the existing `std.fmt`
grammar: fill, alignment, sign, `#`, zero padding, width, precision, dynamic
`*`, and the type bytes `b c d e E f g o p s x X`. Compile-time placeholder
validation (`@validateTemplate`) and automatic aggregate rendering through
auto-derived `Format` implementations are part of the shipped surface.

## Runtime observability guarantees

These are language-visible debugging contracts for hosted builds:

- A failed runtime check (bounds, checked overflow, division by zero) on a
  hosted target prints what failed, with its operands, after flushing buffered
  output, whether or not `runtime.panic` is imported. Freestanding builds keep
  the bare trap.
- A hosted `runtime.panic` emits a best-effort native backtrace by default.
  With `--emit-debug-info`, frames symbolize through embedded DWARF (and an
  adjacent Darwin `.dSYM`) even under ReleaseSafe / after strip; without debug
  data the address-only fallback remains.
- `--runtime-metadata` embeds `__araba_runtime_meta` (`v2`). Debuggers that read
  it report resource locals and move/drop sites as **static metadata**, never as
  a live ownership graph. The table is accurate under optimizing profiles when
  paired with `--debug-info`.
- Schema versions for the runtime trace and metadata tables live only in
  `version.aon` and are checked by `tools/version_check.py`.

## Quick links by topic

- **Syntax & types** — [Chapter 1](/docs/guide/basics), [overview](/docs/overview)
- **Ambient `context` & capabilities** — [Ambient Context](/docs/language-reference/ambient-context), [`runtime.process`](/docs/api/runtime/process)
- **Reflection (`reflect`)** — [Compile-Time Reflection](/docs/language-reference/reflect)
- **Memory / `trust` / drop** — [Chapter 10](/docs/guide/memory); linear resources (`linear struct`)
- **C interop / `export(.c)`** — [Chapter 12](/docs/guide/c-interop) (`.h` C root containers and auto-coercions)
- **rich exhaustive `switch` / tagged unions** — [Chapter 6](/docs/guide/pattern-matching)
- **Packages / `build.ara`** — [Chapter 14](/docs/guide/developer-tools)
- **Stdlib** — [Chapter 13](/docs/guide/standard-library)
