---
title: "@intCast / @truncate / @saturate / @bitCast / @as"
description: Convert between number types, naming what happens to a value that does not fit.
sidebar:
  label: "@intCast · @truncate · @saturate · @bitCast"
---

<RefHeader kind="Builtin · Conversion" status="language.final-syntax" />

Ara never converts a number silently when it could lose information. You pick the conversion, and its name says what happens to a value that does not fit.

## Syntax

```ara
@as(T, value)        // lossless only         -> T
@intCast(T, value)   // checked               -> ?T
@truncate(T, value)  // wraps (drops high bits) -> T
@saturate(T, value)  // clamps to T's range   -> T
@bitCast(T, value)   // reinterpret the bits  -> T
```

The target type comes first, then the value. `value as T` is the operator spelling of `@as`.

## Rules

<Rules>
  <Rule n="R1">`@as(T, v)` compiles only when the compiler can prove nothing is lost: widening, or a constant that fits. Otherwise it is **A3015**.</Rule>
  <Rule n="R2">`@intCast(T, v)` returns `?T`. You get a value when `v` fits in `T`, and `null` when it does not. Unwrap it with `orelse`, `switch`, or a `null` check.</Rule>
  <Rule n="R3">`@truncate(T, v)` keeps the low bits of `v` and drops the rest. The result wraps (`300` as a `u8` is `44`). Use it when wrapping is what you mean.</Rule>
  <Rule n="R4">`@saturate(T, v)` clamps `v` to the smallest or largest value of `T`.</Rule>
  <Rule n="R5">`@bitCast(T, v)` reinterprets the bits of `v` as `T` without changing them. Both types must have the same size, for example `f32` and `u32`, or `i32` and `u32`.</Rule>
  <Rule n="R6">Keep operands simple. Bind a computed value to a `const` first (`const sum = a + b;`), then pass `sum`.</Rule>
</Rules>

## Example: choosing the conversion

<Program
  file="convert.ara"
  code={`pub fn main() u8 {
    const wide: u16 = 300;
    const small: u16 = 42;

    const widened = @as(u32, small);      // R1: nothing is lost
    if (widened != 42) return 1;

    const wrapped = @truncate(u8, wide);  // R3: 300 wraps to 44
    if (wrapped != 44) return 2;

    const clamped = @saturate(u8, wide);  // R4: clamps to 255
    if (clamped != 255) return 3;

    const fits = @intCast(u8, small) orelse return 4; // R2: 42 fits
    if (fits != 42) return 5;

    const too_big = @intCast(u8, wide);   // R2: 300 does not fit
    if (too_big != null) return 6;

    return 0;
}`}
  output=""
  exit={0}
/>

## Example: reinterpreting bits

<Program
  file="bits.ara"
  code={`pub fn main() u8 {
    const negative: i32 = -1;
    const as_unsigned = @bitCast(u32, negative); // R5: same 32 bits
    if (as_unsigned != 4294967295) return 1;

    const one: f32 = 1.0;
    const pattern = @bitCast(u32, one);          // R5: the IEEE-754 bits
    if (pattern != 1065353216) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3015`](/docs/language-reference/diagnostics) | `@as` or `as` would lose information, or the types are not numeric | Use `@truncate`, `@saturate`, or `@intCast` |
| [`A3009`](/docs/language-reference/diagnostics) | Signed and unsigned operands are mixed | Convert one side explicitly |

<CompilerSays
  file="main.ara"
  code={`fn scale(x: i32) i32 {
    return x * 10;
}

fn main() u8 {
    const result = scale(4);
    return result as u8;
}`}
  mark={7}
  error="A3015"
  message="'as' requires a lossless conversion; use @truncate for deliberate narrowing"
  at="main.ara:7:12"
/>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/as">as</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/basics">Basics: converting between number types</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/clz">@clz and bit builtins</RelatedLink>
</Related>
