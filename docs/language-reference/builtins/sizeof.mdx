---
title: "@sizeOf / @alignOf / @typeName / @typeInfo"
description: Ask the compiler about a type at compile time.
sidebar:
  label: "@sizeOf · @alignOf · @typeName · @typeInfo"
---

<RefHeader kind="Builtin · Type" status="language.compile-time" />

## Syntax

```ara
@sizeOf(T)    // size in bytes
@alignOf(T)   // ABI alignment in bytes
@typeName(T)  // the type's name as a compile-time string
@typeInfo(T)  // the type's kind descriptor
```

## Rules

<Rules>
  <Rule n="R1">The argument is a type, not a value. Use [`@TypeOf`](/docs/language-reference/builtins/typeof) to get the type of an expression.</Rule>
  <Rule n="R2">`@sizeOf(T)` is the size of `T` in bytes, including padding. It is known at compile time, so it can size arrays and drive `comptime` code.</Rule>
  <Rule n="R3">`@alignOf(T)` is the ABI alignment of `T` in bytes. A struct is aligned to its most aligned field.</Rule>
  <Rule n="R4">`@typeName(T)` and `@typeInfo(T)` are compile-time queries. For field lists, enum cases, and kinds, the `reflect` helpers (`reflect.fields`, `reflect.kind`, `reflect.name`) are the documented route.</Rule>
  <Rule n="R5">Sizes follow the target. A pointer is 8 bytes on a 64-bit target. Do not hardcode a size that depends on one.</Rule>
</Rules>

## Example: size and alignment

<Program
  file="sizeof.ara"
  code={`const Point = struct {
    x: i32,
    y: i32,
};

pub fn main() u8 {
    if (@sizeOf(Point) != 8) return 1;   // R2: two 4-byte fields
    if (@alignOf(i32) != 4) return 2;    // R3
    if (@sizeOf(u8) != 1) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/typeof">@TypeOf / @field</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/comptime">comptime</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/comptime">Compile-time evaluation</RelatedLink>
</Related>
