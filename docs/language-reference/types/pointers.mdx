---
title: "Pointers"
description: Checked single-item pointers, raw many-item pointers, C pointers, and the opaque pointer.
sidebar:
  label: Pointers
---

<RefHeader kind="Type · Pointer" status="language.provenance" />

## Syntax

```ara
*T                 // non-null, writable, single item
*const T           // non-null, read-only, single item
?*T                // nullable pointer
[*]T               // many items, no length (raw)
[*:0]T             // many items ending in a 0 sentinel (raw)
[*c]T              // C pointer, may be null (raw)
*anyopaque         // opaque handle
?*anyopaque

&place             // take an address
ptr.*              // dereference
```

## Rules

<Rules>
  <Rule n="R1">`*T` points at exactly one `T` and is never null. `*const T` is the read-only form. For a nullable pointer, write `?*T`.</Rule>
  <Rule n="R2">`&place` takes the address of a variable, field, or element. `ptr.*` reads or writes through a pointer.</Rule>
  <Rule n="R3">`*T`, `[]T`, and their `const` forms are *checked*: they come from a live place or a verified allocation, and the compiler tracks that the owner outlives the pointer. Returning a pointer to a plain local is **A3035**.</Rule>
  <Rule n="R4">`[*]T`, `[*:0]T`, and `[*c]T` are *raw*. The type itself says "this address is not proved". Indexing or dereferencing them is unchecked and needs no `trust`.</Rule>
  <Rule n="R5">A raw pointer never converts silently to a checked one. Adopting one is **A3036** unless a `trust fn` makes the claim.</Rule>
  <Rule n="R6">Passing an Ara pointer to C is implicit: `*T` and `[*]T` convert to `[*c]T`, `null` converts to `[*c]T`, and a string literal converts to `[*c]const c_char`. The reverse direction needs `@ptrCast` after a null check.</Rule>
  <Rule n="R7">`*anyopaque` has no readable pointee. It is for a handle whose layout belongs to another library.</Rule>
  <Rule n="R8">Pointer arithmetic and integer conversion use builtins (`@ptrAdd`, `@ptrFromInt`, `@intFromPtr`) and produce raw pointers.</Rule>
</Rules>

## Example: write through a pointer

<Program
  file="pointers.ara"
  code={`fn bump(p: *u8) void {
    p.* = p.* + 1;                  // R2
}

pub fn main() u8 {
    var x: u8 = 41;
    bump(&x);                       // R2
    if (x != 42) return 1;

    const view: *const u8 = &x;     // R1
    if (view.* != 42) return 2;

    const maybe: ?*u8 = &x;         // R1
    if (maybe) |p| {
        p.* = 7;
    }
    if (x != 7) return 3;

    const none: ?*u8 = null;
    if (none != null) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3035`](/docs/language-reference/diagnostics) | A returned pointer points into a plain local | Return a value, or allocate and return the owner |
| [`A3036`](/docs/language-reference/diagnostics) | A raw pointer is used as a checked pointer | Adopt it through an audited `trust fn` |
| [`A3029`](/docs/language-reference/diagnostics) | A view into an owned resource escapes before the owner's drop | Keep the owner alive, or hand it off explicitly |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/views">Pointers and memory</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/slices">Slices</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trust">trust</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/c-interop">C interop</RelatedLink>
</Related>
