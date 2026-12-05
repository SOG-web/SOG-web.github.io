---
title: "Slices"
description: A pointer plus a length, including sentinel slices, and how to take a slice of an array.
sidebar:
  label: Slices
---

<RefHeader kind="Type · Pointer" status="language.provenance" />

## Syntax

```ara
[]T                    // slice, writable elements
[]const T              // slice, read-only elements
[:0]const u8           // sentinel slice: element at .len is 0

a[lo..hi]              // exclusive end
a[lo..=hi]             // inclusive end
a[lo..]                // to the end
a[..]                  // the whole thing
s.len                  // usize
s.ptr                  // many-item pointer to the first element
s[i]                   // checked index
```

## Rules

<Rules>
  <Rule n="R1">A slice is a pointer and a `usize` length. It does not own its elements: it views storage that something else owns.</Rule>
  <Rule n="R2">`s.len` is a `usize`. `s.ptr` is the raw many-item pointer (`[*]T`).</Rule>
  <Rule n="R3">`s[i]` is bounds-checked. An index at or past `.len` stops a checked build with a panic, and a constant out-of-range index on an array is a compile error.</Rule>
  <Rule n="R4">`a[lo..hi]` covers `lo` up to but not including `hi`. `a[lo..=hi]` includes `hi`, which must name an existing element.</Rule>
  <Rule n="R5">An exclusive range may start at the length: `a[a.len..]` is an empty slice. Any start or end past the length is out of range.</Rule>
  <Rule n="R6">`[:0]const u8` stores a `0` element at index `.len`, inside the same allocation. `s[s.len]` is in bounds and reads `0`. The sentinel is not counted in `.len`.</Rule>
  <Rule n="R7">A slice keeps a provenance root. It cannot outlive its owner, and the owner cannot be moved, dropped, or reallocated while the slice is live (**A3031**, **A3032**, **A3037**).</Rule>
  <Rule n="R8">A bare string literal cannot become a writable `[]u8`: a mutable view needs an owner. Copy it into an array first, then slice the array.</Rule>
</Rules>

## Example: slicing and the sentinel

<Program
  file="slices.ara"
  code={`fn sum(values: []const u8) u32 {
    var total: u32 = 0;
    for (values) |v| {
        total += v as u32;
    }
    return total;
}

pub fn main() u8 {
    const data: [5]u8 = [1, 2, 3, 4, 5];
    const mid = data[1..4];               // R4: elements 2, 3, 4
    if (mid.len != 3) return 1;           // R2
    if (mid[0] != 2) return 2;
    if (sum(mid) != 9) return 3;

    const tail = data[5..];               // R5: empty
    if (tail.len != 0) return 4;

    const incl = data[0..=1];             // R4: elements 1, 2
    if (incl.len != 2) return 5;

    const text: [:0]const u8 = "abc";
    if (text.len != 3) return 6;          // R6: sentinel not counted
    if (text[3] != 0) return 7;           // R6: but readable
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3031`](/docs/language-reference/diagnostics) | The owner is moved while a slice of it is live | Finish with the slice first, or re-slice after the move |
| [`A3032`](/docs/language-reference/diagnostics) | The owner is dropped while a slice of it is live | Keep the owner alive for the slice's last use |
| [`A3037`](/docs/language-reference/diagnostics) | A call declared `@(may_reallocate)` may invalidate the slice | Re-take the slice after the call |

<Related>
  <RelatedLink kind="Type" href="/docs/language-reference/types/arrays">Arrays</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/strings">Strings</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/pointers">Pointers</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/views">Pointers and memory</RelatedLink>
</Related>
