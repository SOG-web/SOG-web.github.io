---
title: "where"
description: Attach a condition to a parameter or a type, checked at the call or at construction.
sidebar:
  label: where
---

<RefHeader kind="Keyword · Modifier" status="language.refinements" />

## Syntax

```ara
fn requirePositive(x: i32 where x > 0) i32 { ... }       // predicate
fn digit(x: u8 where 0..=9) u8 { ... }                   // range

fn checkedWrite(buffer: []const u8, length: usize where {   // fallible block
    if (length > buffer.len) return error.InvalidLength;
}) WriteError!void { ... }

const Port = u16 where validatePort;                     // postfix validator function
const Small = u8 where {                                 // inline block, binds `value`
    if (value > 20) return error.TooBig;
};
```

## Rules

<Rules>
  <Rule n="R1">A parameter precondition is written on the parameter type, as `x: T where predicate`. Earlier parameters are in scope in later predicates. There is no clause after the signature.</Rule>
  <Rule n="R2">A predicate is a boolean expression. When a call passes a compile-time-known argument and the predicate is decidably false, the call is rejected with **A4020**. A range (`0..=9`) that the argument falls outside of is **A4022**.</Rule>
  <Rule n="R3">A predicate the compiler cannot decide is assumed. Add `@(checked)` to turn it into a run-time check.</Rule>
  <Rule n="R4">A block form (`where { ... }`) is a fallible validator. It is never assumed. It returns an error to the caller, and that error must fit the callee's error set.</Rule>
  <Rule n="R5">With compile-time-known arguments a block is evaluated during compilation, and a failure is **A4025**. Otherwise a check is emitted at the very start of the callee, in declaration order.</Rule>
  <Rule n="R6">`const Name = Base where ...;` with a function or block names a refinement. The base type converts to it only through a checked constructor, `Name.new(value)`, or a contextual construction. See [`refine`](/docs/language-reference/keywords/refine).</Rule>
  <Rule n="R7">Contextual construction inserts the validator at a typed binding, a call argument, a struct field, or a container element. The error then propagates through the enclosing function. If neither `try`/`catch` nor a compatible error set handles it, that is **A4024**.</Rule>
  <Rule n="R8">`const Digit = u8 where 0..=9;` is a constrained alias, not a named refinement. Its type is still `u8`.</Rule>
</Rules>

## Example: parameter constraints

<Program
  file="constraints.ara"
  code={`fn requirePositive(value: i32 where value > 0) i32 {   // R1 + R2
    return value;
}

fn digit(value: u8 where 0..=9) u8 {
    return value;
}

pub fn main() u8 {
    const a = requirePositive(7);
    const b = digit(3);
    if (a != 7) return 1;
    if (b != 3) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: a fallible validator on an alias

<Program
  file="small.ara"
  code={`const TooBigError = error { TooBig };

const Small = u8 where {                  // R4: the block binds \`value\`
    if (value > 20) return error.TooBig;
};

fn pick(raw: u8) TooBigError!u8 {
    const s: Small = raw;                 // R7: validation inserted here; the error propagates
    return s;
}

pub fn main() u8 {
    const ok = pick(8) catch 99;
    const bad = pick(30) catch 99;
    if (ok != 8) return 1;
    if (bad != 99) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A4020`](/docs/language-reference/diagnostics) | A predicate is decidably false at this call | Satisfy the predicate or widen the contract |
| [`A4021`](/docs/language-reference/diagnostics) | A predicate cannot be decided | Rewrite it so the compiler can decide it, or use `@(checked)` |
| [`A4022`](/docs/language-reference/diagnostics) | A value falls outside its declared range | Use a value inside the range |
| [`A4024`](/docs/language-reference/diagnostics) | An inserted validation can fail but nothing handles the error | Use `try` or `catch`, or add the error to the function's set |
| [`A4025`](/docs/language-reference/diagnostics) | A validator fails at compile time | Use a valid argument |

<CompilerSays
  file="bad.ara"
  code={`fn requirePositive(x: i32 where x > 0) i32 {
    return x;
}

pub fn main() u8 {
    return @truncate(u8, requirePositive(0));
}`}
  mark={6}
  error="A4020"
  message="where clause is false at this call site"
  help="satisfy the `where` predicate at the call site, widen the contract, or use an `@(checked)` entry that traps at runtime"
  at="bad.ara:6:26"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/language-reference/contracts-and-refinements">Contracts and refinements</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/refine">refine</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/fn">fn</RelatedLink>
</Related>
