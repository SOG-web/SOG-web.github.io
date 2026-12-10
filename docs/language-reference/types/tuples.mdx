---
title: "Tuples"
description: Fixed groups of values of different types, and multi-value returns.
sidebar:
  label: Tuples
---

<RefHeader kind="Type · Aggregate" />

## Syntax

```ara
()                           // empty tuple
(T,)                         // one element
(T, U, V)                    // several elements
const point: (i32, i32) = (10, 20);

point.0                      // positional access
const { a, b } = pair;       // destructure (positional)
const { _, b } = pair;       // skip a position
const { a, b, .. } = triple; // ignore trailing positions

fn lookup() ([]const u8, u32) {
    return key, generation;  // same as return (key, generation);
}
```

## Rules

<Rules>
  <Rule n="R1">A tuple type lists its element types in parentheses. `()` is the empty tuple, `(T,)` has one element, and tuples nest.</Rule>
  <Rule n="R2">`(x)` is a grouped expression, not a tuple. A one-element tuple needs the trailing comma.</Rule>
  <Rule n="R3">Elements are read by position: `t.0`, `t.1`, and `t.0.0` for a nested tuple. The position is a compile-time constant.</Rule>
  <Rule n="R4">A function with a tuple result type returns one tuple. `return a, b;` and `return (a, b);` are the same. Using the unpunctuated form as a sub-expression (after `catch`, `orelse`, or in an argument list) ends at the comma.</Rule>
  <Rule n="R5">`const { a, b } = value;` binds every position at once (OLA-2796 unified destructuring — structs bind by field name, tuples and fixed-size arrays by position). `_` skips a position and `..` ignores the trailing positions. The binding is statement-position only.</Rule>
  <Rule n="R6">Mutability belongs to the binding: `var { a, b }` makes every name mutable, and a single `var` entry (e.g. `{ var a, b }`) binds just that name mutable.</Rule>
  <Rule n="R7">The count and types of a `return` list or a `{ ... }` pattern must match the tuple. A mismatch, or destructuring a non-tuple (`const { a, b } = 5;`), is **A3009**.</Rule>
  <Rule n="R8">`reflect.len(T)` and `reflect.elem_type(T, i)` query a tuple type at compile time. A non-tuple type is **A3064**.</Rule>
</Rules>

## Example: multiple values out

<Program
  file="tuples.ara"
  code={`fn lookup(key: []const u8, generation: u32) ([]const u8, u32) {
    return key, generation;                 // R4
}

fn classify(pair: ([]const u8, u32)) bool {
    return pair.1 > 0;                      // R3
}

pub fn main() u8 {
    const { value, generation } = lookup("t1", 7);     // R5
    const { a, b } = lookup("t2", 9);                  // R5
    const { _, current } = lookup("t3", 11);           // R5
    if (!classify(lookup("t4", 13))) return 1;
    if (generation != 7) return 2;
    if (value.len != a.len) return 3;
    if (current + b != 20) return 4;

    const nested = ((1, 2), 3);
    if (nested.0.0 != 1) return 5;          // R3
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | Return list or binder list does not match the tuple type | Match the arity and element types |
| [`A3064`](/docs/language-reference/diagnostics) | `reflect.len` or `reflect.elem_type` on a non-tuple type | Query a tuple type |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics">Values and types</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/functions">Function types</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/return">return</RelatedLink>
</Related>
