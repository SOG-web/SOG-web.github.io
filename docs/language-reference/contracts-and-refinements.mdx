---
title: Contracts and Refinements
description: Parameter constraints, named refinements with fallible validators, the canonical R.new constructor, and contextual construction.
sidebar:
  label: Contracts & Refinements
  icon: shield-check
  order: 5
---

# Contracts and Refinements

Ara has two distinct boundary checks. **Static constraints** are compile-time
predicates over constants; a decidable false is a compile error.
**Fallible refinements** carry a pure validator whose failure is an ordinary
error value at the boundary. The two share the `where` keyword but not their
semantics.

:::note[Status: preview]
The surface and semantics below are implemented in the bootstrap compiler and
covered by `test-unit` and `test-case-gate`. Generic/composite refinement sites
and optimizer facts derived from predicates remain open (OLA-1737, OLA-2645).
:::

## Parameter constraints

A precondition is written on the parameter type, not after the function
signature. This is the only form accepted in final syntax:

```ara
fn requirePositive(x: i32 where x > 0) i32 {
    return x;
}

fn digit(x: u8 where 0..=9) u8 {
    return x;
}
```

Earlier parameters are in scope in later constraints. At a call site the
compiler evaluates the predicate against compile-time-known arguments:
decidable false is `A4020`, a range outside its bounds is `A4022`, and an
undecidable predicate stays assumed unless `@(checked)` is present.

A **fallible block** is a different clause. It is never assumed:

```ara
const WriteError = error { InvalidLength, EmptyWrite };

fn checkedWrite(buffer: []const u8, length: usize where {
    if (length > buffer.len) return error.InvalidLength;
    if (length == 0) return error.EmptyWrite;
}) WriteError!void { ... }
```

The block is lowered to a pure, unnamed validator over the parameters in scope
at that point, and checked at the very start of the callee in declaration
order — including calls through a function pointer. With compile-time-known
arguments the block is evaluated during compilation and the failing error is
reported as `A4025`; otherwise the emitted check returns the error to the
caller. A block error must fit the callee's error set.

## Named refinements

A named refinement is a distinct semantic type with the same layout,
alignment, ABI, and `@sizeOf`/`@alignOf` as its base. Its identity is the
declaration (module and alias name), never a spelling or source position:

```ara
const DigitError = error { TooBig };

const Digit = refine u8 {
    @effects(pure)
    fn validate(value: u8) DigitError!void {
        if (value > 9) return error.TooBig;
    }
};
```

The postfix spelling is equivalent:

```ara
@effects(pure)
fn validateDigit(value: u8) DigitError!void {
    if (value > 9) return error.TooBig;
}
const Digit = u8 where validateDigit;
```

An inline block binds `value` implicitly:

```ara
const Port = u16 where {
    if (value == 0) return error.PortOutOfRange;
};
```

`const Digit = u8 where 0..=9;` is **not** a named refinement: it remains a
compile-time constrained alias whose type is still `u8`.

A validator must be a pure function taking exactly one parameter of the base
type and returning `E!void`. A different shape is `A4023`. An inferred effect
row that performs an effect is rejected for the same reason.

### Conversion rules

- `R → B` widens: the certificate is read-only analysis data and is dropped.
- `B → R` is rejected (`A3009`) unless the value is constructed.
- Distinct certificates over the same base do not unify.

## Construction

The canonical constructor is generated per refinement and has the spelling
`R.new(value: B) E!R`. Explicit construction is always available:

```ara
const key = try Key.new("username");
```

Contextual construction inserts the same checked call when the expected type
is a refinement and the supplied value has its base type. It happens at:

- a typed binding (`const d: Digit = 3;`);
- a function argument (`use(3)` where the parameter is `Digit`);
- a struct literal field and a written container element;
- a coercion to a known refined type.

It does **not** happen in a `return` expression: the function that creates the
value must produce the refinement itself. A value already carrying the same
certificate is never validated twice.

At a **call argument**, the inserted validator's error is folded into the call
expression's error union:

```ara
// `use` declares only `AllocError`, but this expression also carries the
// validator's `InvalidKey`. One `catch` sees both.
const value = use(raw_key) catch |err| {
    // handle AllocError and InvalidKey here
};
```

The callee's signature never changes. The validator runs before the callee, in
argument order; the first failing validation wins. A compile-time-known valid
value is validated during compilation and emits no runtime call. In contexts
without a call expression (typed bindings, fields, container writes, casts),
the error propagates through the enclosing function; `A4024` reports the case
where neither `try`/`catch` nor a compatible declared error set handles it.
A bare validated call statement is also `A4024`: a validation error must never
be silently discarded.

The validator call is the single validation path for both explicit and
contextual construction. Validation failure is an error value, never a trap,
abort, or assumed fact. Nested refinements compose their error sets and are
constructed from the inner refinement outward.

## Honest gaps

- `@(checked)` still means a boolean-predicate runtime check; its lowering and
  any optimizer facts derived from predicates are gated by OLA-1737. Fallible
  refinements do not depend on it because they never create an assumed fact.
- Contextual construction needs a concrete refinement expected type. A
  generic type parameter *instantiated* with a refinement works (`T.new`),
  but an unresolved type variable is not a candidate. The inserted constructor
  is recorded as a use site and hover reports "validation inserted here";
  other diagnostics still describe the unhandled error rather than the site.
- The bounded comptime evaluator handles foldable `if` conditions,
  `return error.X`, integer locals, bounded literal-array loops and `len` on
  string arguments; anything it cannot decide is left to the runtime check.

See [RFC 0029](/rfcs/0029-fallible-refinements-and-parameter-constraints) for
the design record and OLA-2645 for implementation tracking.
