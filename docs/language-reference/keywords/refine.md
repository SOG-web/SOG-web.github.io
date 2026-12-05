---
title: "refine"
description: Declare a named type that is a base type plus a validated condition, built through a fallible constructor.
sidebar:
  label: refine
---

<RefHeader kind="Keyword · Declaration" status="language.refinements" />

:::note[Status: preview]
Named refinements are implemented in the bootstrap compiler. Generic and composite refinement sites, and optimizer facts derived from them, are still open.
:::

## Syntax

```ara
const DigitError = error { TooBig };

const Digit = refine u8 {
    @effects(pure)
    fn validate(value: u8) DigitError!void {
        if (value > 9) return error.TooBig;
    }
};

const d = try Digit.new(raw);      // canonical constructor: Digit.new(u8) DigitError!Digit
const e: Digit = 4;                // contextual construction
```

## Rules

<Rules>
  <Rule n="R1">`refine Base { fn validate ... }` declares a distinct type with the same layout, alignment, ABI, and size as `Base`. Its identity is the declaration, not its spelling.</Rule>
  <Rule n="R2">The validator is a pure function of one parameter of the base type that returns `E!void`. Any other shape is **A4023**, and so is a validator whose effect row performs an effect.</Rule>
  <Rule n="R3">The compiler generates `Name.new(value: Base) E!Name`. Calling it is explicit construction.</Rule>
  <Rule n="R4">A refinement widens to its base for free (`Digit` to `u8`). The base does not convert back without construction (**A3009**).</Rule>
  <Rule n="R5">Contextual construction inserts the same checked call where the expected type is the refinement and the value has the base type: a typed binding, a call argument, a struct field, or a container element. It does not happen in a `return` expression.</Rule>
  <Rule n="R6">A compile-time-known valid value is validated during compilation and costs nothing at run time. A known invalid value is **A4025**.</Rule>
  <Rule n="R7">A validation failure is an error value. It is never a trap and never an assumed fact. If nothing handles the error, the inserted check is **A4024**.</Rule>
  <Rule n="R8">`const Name = u16 where validatePort;` and `const Name = u8 where { ... };` are the postfix spellings of the same thing.</Rule>
</Rules>

## Example: construct, widen, and reject

<Program
  file="digit.ara"
  code={`const DigitError = error { TooBig };

const Digit = refine u8 {
    @effects(pure)
    fn validate(value: u8) DigitError!void {   // R2
        if (value > 9) return error.TooBig;
    }
};

fn parse(raw: u8) DigitError!u8 {
    const d = try Digit.new(raw);              // R3: explicit construction
    return d;                                  // R4: widens to u8
}

fn use(d: Digit) u8 {
    return d;
}

pub fn main() u8 {
    const ok = parse(7) catch 99;
    const bad = parse(12) catch 99;
    if (ok != 7) return 1;
    if (bad != 99) return 2;
    const lit: Digit = 4;                      // R5 + R6: checked at compile time
    if (use(lit) != 4) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A4023`](/docs/language-reference/diagnostics) | Validator has the wrong shape or performs an effect | One base-typed parameter, return `E!void`, stay pure |
| [`A4024`](/docs/language-reference/diagnostics) | Inserted validation can fail and nothing handles it | `try` or `catch` it, or add the error to the enclosing set |
| [`A4025`](/docs/language-reference/diagnostics) | A known value fails validation at compile time | Use a valid value |
| [`A3009`](/docs/language-reference/diagnostics) | Base value used where the refinement is required, in a `return` | Construct it first |

<CompilerSays
  file="badvalidator.ara"
  code={`const D = refine u8 {
    fn validate(value: u8) bool {
        return value < 10;
    }
};

pub fn main() u8 {
    return 0;
}`}
  mark={2}
  error="A4023"
  message="a refinement validator must return an error union with a void payload"
  help="declare `fn validate(value: Base) Error!void` with exactly one parameter, a pure body, and an explicit error set"
  at="badvalidator.ara:2:5"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/language-reference/contracts-and-refinements">Contracts and refinements</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/where">where</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/error">error</RelatedLink>
</Related>
