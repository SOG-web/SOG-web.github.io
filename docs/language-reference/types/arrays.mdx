---
title: "Arrays"
description: Fixed-length sequences whose length is part of the type.
sidebar:
  label: Arrays
---

<RefHeader kind="Type · Aggregate" />

## Syntax

```ara
[N]T                        // N elements of T
const a: [3]u16 = [1, 2, 3];
var buf: [64]u8 = undefined;
var grid: [3][2]u8 = undefined;

a.len                       // usize, known at compile time
a[i]                        // checked index
a[lo..hi]                   // a slice view
```

## Rules

<Rules>
  <Rule n="R1">`[N]T` holds exactly `N` values of type `T`, stored inline. The length is part of the type, so `[3]u8` and `[4]u8` are different types.</Rule>
  <Rule n="R2">An array literal is a bracketed list: `[1, 2, 3]`. Its type and length come from the expected type or from the elements.</Rule>
  <Rule n="R3">The Zig spelling `[_]i32{ 1, 2, 3 }` is rejected with **A2710**. Write `[1, 2, 3]`.</Rule>
  <Rule n="R4">`a.len` is a `usize` and costs nothing at run time. It works on arrays, on `*const [N]T` through `.*`, on nested arrays (`grid[0].len`), and on a generic `[N]T` parameter.</Rule>
  <Rule n="R5">`a[i]` takes a `usize` index and is bounds-checked. A constant index past the end is a compile error. A runtime index past the end stops a checked build with a panic.</Rule>
  <Rule n="R6">`undefined` leaves the storage unwritten. Reading an element before writing it is undefined behavior.</Rule>
  <Rule n="R7">An array slices into a `[]T` or `[]const T` with `a[lo..hi]`. A slice borrows the array, so the array must outlive it.</Rule>
  <Rule n="R8">An array's total size must fit the target's largest addressable object (`maxInt(isize)` bytes), or the type is rejected with **A3065**.</Rule>
</Rules>

## Example: length, index, and nesting

<Program
  file="arrays.ara"
  code={`pub fn main() u8 {
    const fixed: [3]u16 = [1, 2, 3];       // R2
    if (fixed.len != 3) return 1;          // R4
    if (fixed[2] != 3) return 2;           // R5

    var buf: [4]u8 = undefined;            // R6
    buf[0] = 10;
    buf[3] = 40;
    if (buf[0] + buf[3] != 50) return 3;

    var grid: [3][2]u8 = undefined;
    if (grid.len != 3) return 4;           // R4
    if (grid[0].len != 2) return 5;
    grid[1][0] = 7;
    if (grid[1][0] != 7) return 6;

    const view = fixed[0..2];              // R7
    if (view.len != 2) return 7;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A2710`](/docs/language-reference/diagnostics) | Zig-style `[_]T{ ... }` literal | Write `[1, 2, 3]` |
| [`A3065`](/docs/language-reference/diagnostics) | The array type is larger than the target can address | Allocate and keep a slice instead |

<Related>
  <RelatedLink kind="Type" href="/docs/language-reference/types/slices">Slices</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/tuples">Tuples</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/views">Pointers and memory</RelatedLink>
</Related>
