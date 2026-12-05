---
title: "@ptrAdd / @ptrSlice"
description: Move a raw pointer by elements, or view raw memory as a slice.
sidebar:
  label: "@ptrAdd · @ptrSlice"
---

<RefHeader kind="Builtin · Pointer" status="language.provenance" />

## Syntax

```ara
@ptrAdd(pointer, count)    // -> same pointer type
@ptrSlice(pointer, length) // -> []T
```

## Rules

<Rules>
  <Rule n="R1">`@ptrAdd(p, n)` returns `p` advanced by `n` elements (not bytes). It does no bounds check.</Rule>
  <Rule n="R2">`@ptrSlice(p, n)` builds a slice of `n` elements that starts at `p`. The compiler does not check that the memory exists.</Rule>
  <Rule n="R3">Both take a raw pointer (`[*]T`). They are ordinary expressions: the raw pointer type is what marks the result as unproved.</Rule>
  <Rule n="R4">You are responsible for the length. A wrong `count` or `length` reads or writes memory that is not yours.</Rule>
</Rules>

## Example: stepping through an array

<Program
  file="ptradd.ara"
  code={`pub fn main() u8 {
    var buffer: [3]u32 = [10, 20, 30];
    const raw: [*]u32 = &buffer[0];

    const second = @ptrAdd(raw, 1);       // R1: one element ahead
    if (second[0] != 20) return 1;

    const view: []u32 = @ptrSlice(raw, 3); // R2: three elements
    if (view[0] + view[1] + view[2] != 60) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3036`](/docs/language-reference/diagnostics) | A raw result is used where a checked pointer is required | Keep it raw, or adopt it through a `trust fn` |

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/ptrcast">@ptrCast and pointer builtins</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/trust-and-raw">Pointers and memory</RelatedLink>
</Related>
