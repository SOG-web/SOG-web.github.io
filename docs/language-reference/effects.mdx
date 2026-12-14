---
title: Effects and Capabilities
description: Effect rows and the @effects(...) attribute — direction, opt-in status, and the interaction with capability checks.
sidebar:
  label: Effects
  icon: zap
  order: 2
---

# Effects and Capabilities

Every Ara function carries an
**effect row** (allocation, release, I/O, panic, async, blocking, atomics,
unsafe escalation, and nondeterminism) that
the compiler infers and that a declaration may state explicitly:

- **Automatic inference (zero annotation tax):** You never have to write
  `@effects(...)` on ordinary functions; the compiler infers the effect row
  automatically across calls.
- **Machine-verified guardrails at critical boundaries:** Placing
  `@effects(pure)` on a parser, `@effects(no_alloc, no_panic)` on a C FFI
  entry, or `@effects(no_io)` on a hot path guarantees that no edit (human or
  AI-generated) can silently introduce raw pointer arithmetic, heap allocation,
  panics, or logging — the compiler rejects violations with `A4010`.
- **Optimizer license:** The compiler lowers inferred rows into MIR facts
  (`io_free`, `no_alloc`, `pure`) so LLVM can safely hoist, CSE, or elide calls
  ("no hidden costs"), and comptime/build contexts can reject forbidden effects.

:::note[Status: landed, optional]
`@effects(...)` is an opt-in declaration attribute: the parser accepts it, and
the effects pass checks the declaration against what the body actually does.
Inference remains the default — you never have to write the attribute to get
effect analysis, and rows you do write are advisory metadata rather than part
of function-type identity. A declaration whose body performs an effect its
stated ceiling forbids (directly or through an indirect, `dyn`, or virtual
call) is `A4010`; a restricted context that calls across an effect ceiling is
`A4011`; and the attribute itself is validated for unknown or empty rows
(`A4012`), repeated or contradictory rows (`A4013`), and placement on
something that is not a function (`A4014`).
:::

## `@effects(...)` attribute

`@effects(...)` is the final attribute spelling. A declaration can state an
effect ceiling, a set of absence guarantees, or the shorthand `pure`:

```ara
/// Pure: no allocation, I/O, panic, atomics, or other observable effects.
@effects(pure)
fn checksum(key: []const u8) u32 { ... }

/// May allocate and panic, but performs no I/O.
@effects(alloc, panic)
fn parse(text: []const u8) ParseError!Ast { ... }

/// An interrupt-safe tick: no allocation, I/O, or panic.
@effects(no_alloc, no_io, no_panic)
fn tick(state: *DeviceState) void { ... }
```

The attribute is **optional**: a function without it receives the inferred row
and is not subject to a new diagnostic. When present, the compiler checks the
declaration transitively against direct, indirect, `dyn`, and virtual calls.
The inferred row remains attached to typed HIR and is visible to tooling even
when the source declaration is unannotated.

## Effect rows

The row is a set over the following effect kinds. The source spelling of the
asynchronous kind is `async`; the compiler's internal enum tag is an
implementation detail.

| Effect | Meaning |
| --- | --- |
| `alloc` | May allocate memory |
| `free` | May release memory |
| `io` | May perform observable I/O |
| `panic` | May trap or abort |
| `async` | May suspend or await |
| `block` | May block the thread |
| `atomic` | May perform atomic operations |
| `unsafe` | May cross into trusted/raw or otherwise unchecked code |
| `nondet` | May read nondeterministic state |

`pure` is the empty row. `no_alloc`, `no_io`, and the other `no_*` forms are
absence guarantees, while positive entries such as `alloc` and `io` form a
ceiling. A declaration may combine them.

## Enforcement through dispatch and function values

When a ceiling exists on something callable only indirectly, the compiler
enforces it at three linked points (all reported as `A4010`; nothing here
fires unless a `@effects(...)` ceiling is actually declared, so unannotated
code is unaffected):

- **`dyn` (interface) calls.** An interface method may declare
  `@effects(...)`; that row is the *carried* row of every `dyn` call through
  the interface. To make the carry truthful, each witness implementation is
  checked against it: an implementation whose inferred row exceeds the
  contract is rejected (`implementation of Counter.bump is not allowed to
  perform panic`). Methods without a declared ceiling keep `dyn` dispatch
  conservative (unknown row), exactly as before.
- **Virtual calls.** A virtual method's row on an `open struct` is the union
  of the ceilings of its dispatchable overrides, clipped to the base
  declaration's ceiling. Every override is checked against
  `base ∩ own ceiling`, so the carried row is again a genuine upper bound
  (`override of virtual method area is not allowed to perform panic`).
- **Function values.** A function reference formed from an annotated
  declaration carries that declaration's row in its type. Assigning or
  passing such a value where the destination function type carries a
  different ceiling requires the value's row to fit it; a value with no
  declared ceiling cannot fill a type that carries one, because it cannot
  prove the fit.

These checks enforce rows at call sites and coercions; the row is still not
part of structural type *identity* (two function types differing only in
ceiling remain interchangeable under `Type.eql`), and a bare `fn(...)` type
written without any annotation still carries no row.

## FFI (`export(.c)`) ceilings are enforced

An `export(.c)` function crosses the C ABI boundary, so its `@effects(...)`
ceiling is a hard contract with a foreign caller that cannot see Ara's
allocator or unwinding bookkeeping. RFC 0019 names the two effects a C caller
may rely on being absent — "a C caller may rely on no allocation and no
unwinding" — so `alloc` and `panic` are the **boundary effects**. The check is
bound to the `export(.c)` context, not to the body: a declared ceiling that
still *permits* `alloc` or `panic` is rejected with `A4010` even when the body
provably never performs either effect, because the ceiling itself is the lie
the caller would read.

```ara
@effects(no_alloc, no_panic)
export(.c) fn classify(input: c_int) c_int { ... } // OK: guarantees both

@effects(no_io)
export(.c) fn risky(input: c_int) c_int { ... } // A4010: still permits alloc
```

The repair is to guarantee the effects' absence in the ceiling (`no_alloc` and
`no_panic`) and remove or guard them in the body, or — if the entry genuinely
needs such an effect — not hand it to a foreign caller through `export(.c)`.
Every other effect has an ordinary C-ABI behavior and stays permitted:
`io`/`block`/`nondet` are everyday C calls, `atomic`/`unsafe` are instructions
the caller performs itself, and `free` of a caller-owned pointer is the
standard C deallocator pattern. A `no_alloc`/`no_panic` ceiling composes with
the ordinary body-vs-ceiling check, so the inferred row (reaching transitively
through calls) must also stay `alloc`- and `panic`-free. An *unannotated*
`export(.c)` entry is never diagnosed here: declaring the ceiling is
caller-facing opt-in, and a blanket mandate is deliberately withheld until
erased `fn(...)` pointers can carry rows (see the residual on
[Enforcement through dispatch and function values](#enforcement-through-dispatch-and-function-values)).

## Raw memory access is an `unsafe` effect

Dereferencing, indexing, slicing, or accessing fields through raw or unchecked
pointers (`raw *T`, `raw []T`, `[*]T`, `[*:s]T`, `[*c]T`), pointer arithmetic
or casts (`@ptrAdd`, `@ptrFromInt`, `@ptrSlice`), and volatile access through a
raw pointer all carry the `unsafe` effect, alongside `trust` blocks and
`@forget`. Checked-pointer and checked-slice operations do not raise `unsafe`.

## Logging is an `io` effect

Every logging write is observable I/O, so the whole `std.log` surface carries
`io` in its inferred row:

- `io.Console` methods and `LogSink.emit` declare an `@effects(io)` ceiling, so
  a call through `*dyn Console` or `*dyn LogSink` — which is what
  `Logger.log`/`info`/`warn`/`err` and the structured `emit*` entry points do —
  provably carries `io`.
- The default human sink's row *is* `io`: `HumanSink.emit` renders into a stack
  buffer and writes it to the console. The test capture sink is the
  counterpart: `CaptureSink.emit` renders through concrete buffer helpers only
  and declares `@effects(no_io)`, which the compiler proves.
- Consequently a `@effects(no_io)` (or `pure`) function cannot log at all. The
  call is rejected with `A4010`, and because the carried row is exactly `{io}`
  the diagnostic names `io` — not some other effect — and its primary span is
  the offending call site.

```ara
@effects(no_io)
fn summarize(logger: *const log.Logger, count: u64) void {
    logger.info("done"); // A4010: `io` is not allowed by the declared `@effects(...)`
}
```

The row is not only a checking device. The effects pass publishes each
function's fixpoint row onto typed HIR, and the MIR fact pass lowers a row that
provably excludes `io` to the `io_free` fact (one vocabulary member of the
`FactSet` byte schema). A log-free hot path therefore carries `io_free` plus
the readnone-style memory facts its call graph licenses, while a function that
logs carries neither — which is what lets the optimizer hoist, CSE, or elide
the log-free one. `araba --emit-facts <source> <out>` writes the derived facts
per function, per block, and per call site.

## Relationship to capabilities

Capabilities describe what a context is *allowed* to do; effects
describe what a function *does*. A context that forbids an effect rejects a call
that carries it. Comptime and pure initializers are the first enforced
contexts; the release process records when each
check becomes a stable guarantee.

## Related

- [Provenance-aware optimization](/docs/language-reference#provenance-aware-optimization-facts)
- [Checked effects in the language reference](/docs/language-reference#checked-effects-effects)
- [Memory behavior and capabilities](/docs/guide/memory)
