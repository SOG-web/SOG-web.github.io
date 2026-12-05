---
title: "@memset / @memcpy / @memmove"
description: Fill or copy bytes in bulk, over slices or over a pointer and a length.
sidebar:
  label: "@memset · @memcpy · @memmove"
---

<RefHeader kind="Builtin · Memory" status="language.provenance" />

## Syntax

```ara
@memset(dst, byte)              // slice form
@memset(dst, byte, length)      // pointer form
@memcpy(dst, src)               // slice form
@memcpy(dst, src, length)       // pointer form
@memmove(dst, src)              // slice form, overlap allowed
@memmove(dst, src, length)      // pointer form, overlap allowed
```

## Rules

<Rules>
  <Rule n="R1">The two-argument form works on slices. `@memset` needs a mutable `[]u8` destination; `@memcpy` and `@memmove` need mutable byte slices. A destination that is not a byte slice is a type error.</Rule>
  <Rule n="R2">`@memcpy(dst, src)` copies `dst.len` bytes. If `src` is shorter, the program traps. The regions must not overlap.</Rule>
  <Rule n="R3">`@memmove` is `@memcpy` with overlap defined: the result is as if the bytes went through a temporary.</Rule>
  <Rule n="R4">The three-argument form takes a byte pointer (`[*]u8` or `[*c]u8`) and an explicit `length`. The pointer type marks the length as unbound, so the compiler does not bound-check it.</Rule>
  <Rule n="R5">A zero length is a no-op in every form.</Rule>
  <Rule n="R6">The memory must be valid for the whole count, and suitably aligned. Use [`@alignCast`](/docs/language-reference/builtins/ptrcast) when alignment cannot be proved at the call site.</Rule>
</Rules>

## Example: slice forms

<Program
  file="mem.ara"
  code={`pub fn main() u8 {
    var dst: [8]u8 = [0, 0, 0, 0, 0, 0, 0, 0];
    @memset(dst, 7);                       // R1
    if (dst[0] != 7) return 1;
    if (dst[7] != 7) return 2;

    var src: [8]u8 = [1, 2, 3, 4, 5, 6, 7, 8];
    @memcpy(dst, src);                     // R2
    if (dst[0] != 1) return 3;
    if (dst[7] != 8) return 4;

    var overlap: [5]u8 = [10, 20, 30, 40, 50];
    @memmove(overlap[1..5], overlap[0..4]); // R3: shift right by one
    if (overlap[0] != 10) return 5;
    if (overlap[1] != 10) return 6;
    if (overlap[4] != 40) return 7;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | `@memset` destination is not a mutable `[]u8` (or a byte pointer in the explicit-length form) | Pass a byte slice, or a `[*]u8` with a length |

<CompilerSays
  file="bad.ara"
  code={`fn main() u8 {
    var words: [4]u32 = [0, 0, 0, 0];
    @memset(words, 1);
    return 0;
}`}
  mark={3}
  error="A3009"
  message="@memset expects a mutable `[]u8` destination (use the explicit length form for raw pointers)"
  at="bad.ara:3:5"
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/ptrcast">@ptrCast / @alignCast</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/ptradd">@ptrAdd / @ptrSlice</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/trust-and-raw">Pointers and memory</RelatedLink>
</Related>
