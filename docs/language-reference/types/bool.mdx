---
title: "bool"
description: The true/false type produced by comparisons and consumed by conditions.
sidebar:
  label: bool
---

<RefHeader kind="Type · Primitive" />

## Syntax

```ara
const yes: bool = true;
const no: bool = false;
const both = yes and !no;
const either = yes or no;
```

## Rules

<Rules>
  <Rule n="R1">`bool` has two values, `true` and `false`.</Rule>
  <Rule n="R2">Comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`) produce a `bool`.</Rule>
  <Rule n="R3">`!` negates a `bool`. `and` and `or` combine two of them and short-circuit: the right side is skipped when the left side already decides the answer.</Rule>
  <Rule n="R4">`and` binds tighter than `or`. Both bind looser than comparisons, so `a < b and c < d` needs no parentheses.</Rule>
  <Rule n="R5">`==` and `!=` also work on two `bool` values.</Rule>
  <Rule n="R6">A `bool` is one byte. A top-level `var` of type `bool` is allowed when its initializer is a compile-time constant.</Rule>
</Rules>

## Example: short-circuit and precedence

<Program
  file="bool.ara"
  code={`var calls: u8 = 0;

fn touch() bool {
    calls += 1;
    return true;
}

pub fn main() u8 {
    const t = true;
    const f = false;
    if (!(t or f and f)) return 1;   // R4: t or (f and f)
    if (f or t and f) return 2;      // R4: f or (t and f)

    if (f and touch()) return 3;     // R3: touch() is skipped
    if (t or touch()) { }            // R3: touch() is skipped
    if (calls != 0) return 4;

    if (t and touch()) { }           // evaluated
    if (calls != 1) return 5;

    const same = (1 < 2) == t;       // R2 + R5
    if (!same) return 6;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | An operand is not a `bool` where one is required | Compare explicitly (`n != 0`) instead of using a number as a condition |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/and">and / or</RelatedLink>
  <RelatedLink kind="Reference" href="/docs/language-reference/operators">Operators</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/if">if / else</RelatedLink>
</Related>
