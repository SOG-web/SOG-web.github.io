---
title: "@ptrCast / @ptrFromInt / @intFromPtr / @alignCast"
description: Reinterpret a pointer, turn it into an address and back, or assert its alignment.
sidebar:
  label: "@ptrCast · @ptrFromInt · @intFromPtr · @alignCast"
---

<RefHeader kind="Builtin · Pointer" status="language.provenance" />

A *raw* pointer (`raw *T`, `[*]T`, `[*c]T`) is one the compiler has not proved points at live memory. These builtins make and reshape pointers. The raw target type is the marker that the result is unproved, so the builtins themselves need no `trust`.

## Syntax

```ara
@intFromPtr(pointer)          // -> usize   (alias: @ptrToInt)
@ptrFromInt(PtrType, address) // -> PtrType (alias: @ptrFrom)
@ptrCast(PtrType, pointer)    // -> PtrType
@alignCast(pointer, alignment) // -> same pointer type
```

The target pointer type comes first for `@ptrFromInt` and `@ptrCast`.

## Rules

<Rules>
  <Rule n="R1">`@intFromPtr(p)` returns the address of `p` as an integer. It is an ordinary expression. Wrapping it in `trust` is rejected as **A3028**.</Rule>
  <Rule n="R2">`@ptrFromInt(T, n)` builds a pointer of type `T` from the integer `n`. Declare the result raw (`raw [*]u8`, `[*]u8`, or `[*c]u8`). The compiler cannot know the address is valid.</Rule>
  <Rule n="R3">`@ptrCast(T, p)` reinterprets `p` as pointer type `T`. A cast that is not a trivial retype between checked pointers needs a raw target type. Otherwise the compiler reports **A3036**.</Rule>
  <Rule n="R4">A raw pointer never silently becomes a checked pointer (**A3036**). Adopting one takes a `trust fn` claim.</Rule>
  <Rule n="R5">`@alignCast(p, n)` checks at run time that the address of `p` is a multiple of `n`, and traps if it is not. It returns `p` unchanged: Ara pointer types do not carry an alignment, so this is a checked precondition, not a retype.</Rule>
  <Rule n="R6">The alignment passed to `@alignCast` must be a compile-time nonzero power of two. Anything else is a compile error.</Rule>
</Rules>

## Example: address round trip and reinterpretation

<Program
  file="ptr.ara"
  code={`pub fn main() u8 {
    var value: u8 = 42;
    const many: [*]u8 = &value;

    const address = @intFromPtr(many);                         // R1
    const rebuilt: raw [*]u8 = @ptrFromInt([*]u8, address);    // R2
    if (rebuilt[0] != 42) return 1;

    var words: [2]u32 = [7, 9];
    const first: [*]u32 = &words[0];
    const bytes: [*]u8 = @ptrCast([*]u8, first);               // R3
    if (bytes[0] != 7) return 2; // little-endian hosts

    var cell: u64 = 0;
    const checked: *u64 = &cell;
    const aligned = @alignCast(checked, 8);                    // R5
    aligned.* = 55;
    if (cell != 55) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3036`](/docs/language-reference/diagnostics) | A raw or unproved pointer is used where a checked pointer is required, or a non-trivial cast targets a checked type | Make the target `raw`, or adopt the pointer through a `trust fn` |
| [`A3028`](/docs/language-reference/diagnostics) | `trust { @ptrCast(...) }` or `trust { @intFromPtr(...) }`: pointer manufacture no longer takes `trust` | Remove the `trust` wrapper |

<CompilerSays
  file="bad.ara"
  code={`fn takes_checked(p: *u8) void {
    _ = p;
}

fn main() u8 {
    const p: raw *u8 = @ptrFromInt(*u8, 1);
    takes_checked(p);
    return 0;
}`}
  mark={8}
  error="A3036"
  message="raw/unproved pointer cannot silently substitute for a checked pointer"
  at="bad.ara:8:19"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/trust-and-raw">Pointers and memory</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/ptradd">@ptrAdd / @ptrSlice</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trust">trust</RelatedLink>
</Related>
