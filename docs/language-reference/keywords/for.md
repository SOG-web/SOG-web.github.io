---
title: for
description: Visit every item of a range, array, slice, or iterator.
sidebar:
  label: for
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
for (0..n) |i| { statements }
for (0..=n) |i| { statements }
for (items) |item| { statements }
for (items, 0..) |item, index| { statements }
label: for (items) |item| { statements }
```

## Rules

<Rules>
  <Rule n="R1">`for (source) |item|` runs the body once per element, in order, and binds the element to `item` for that pass.</Rule>
  <Rule n="R2">`a..b` is a half-open range and stops before `b`. `a..=b` includes `b`. The bounds may be runtime values. The loop variable is a `usize`.</Rule>
  <Rule n="R3">An array or slice binds each element by value.</Rule>
  <Rule n="R4">A second source `0..` paired with a second capture gives an index: `for (items, 0..) |item, index|`.</Rule>
  <Rule n="R5">Any type with an `into_iterator` method (returning something with `next() ?T`) works. `for` calls `into_iterator` once, then `next` until it returns `null`.</Rule>
  <Rule n="R6">`break` and `continue` work as in `while`, and a label lets a nested loop target the outer one.</Rule>
  <Rule n="R7">`comptime for` unrolls the loop while the program is built. See [`comptime`](/docs/language-reference/keywords/comptime).</Rule>
</Rules>

## Example: ranges, slices, and an index

<Program
  file="for.ara"
  code={`pub fn main() u8 {
    var total: usize = 0;
    for (0..4) |i| {           // R2: 0, 1, 2, 3
        total = total + i;
    }
    const values: [4]u8 = [10, 20, 30, 40];
    for (values[1..3]) |v| {   // R3: 20, 30
        total = total + (v as usize);
    }
    var index_total: usize = 0;
    for (values, 0..) |item, index| {   // R4
        index_total = index_total + index;
    }
    if (total == 56 and index_total == 6) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The source is not iterable, or a range bound is not an integer | Iterate a range, array, slice, or a type with `into_iterator` |
| [`A3015`](/docs/language-reference/diagnostics) | An element is added into a narrower integer without a conversion | Widen with `as`, or narrow deliberately with `@truncate` |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/iterators-and-loops">Loops and iterators</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/while">while</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/break">break / continue</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/comptime">comptime</RelatedLink>
</Related>
