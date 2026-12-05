---
title: "Integers"
description: Fixed-width signed and unsigned whole-number types, their literals, overflow rules, and conversions.
sidebar:
  label: Integers
---

<RefHeader kind="Type · Primitive" />

## Syntax

```ara
i8  i16  i32  i64  i128  isize   // signed
u8  u16  u32  u64  u128  usize   // unsigned
c_char c_short c_ushort c_int c_uint
c_long c_ulong c_longlong c_ulonglong   // C-ABI integers

const dec: i32 = 42;
const hex: u8 = 0xFF;
const bin: u8 = 0b1010;
const oct: u8 = 0o17;
```

## Rules

<Rules>
  <Rule n="R1">The letter gives the signedness (`i` signed, `u` unsigned) and the number gives the width in bits. A `u8` holds 0 to 255. An `i8` holds -128 to 127.</Rule>
  <Rule n="R2">`usize` and `isize` are as wide as a pointer on the target. Lengths, indices, and sizes are `usize`.</Rule>
  <Rule n="R3">The `c_*` types have the width of the matching C type on the target. They convert implicitly to and from the layout-equal Ara integer (`c_uint` and `u32`, `c_ulong` and `usize`) at a C call boundary.</Rule>
  <Rule n="R4">Literals are decimal, `0x` hexadecimal, `0b` binary, or `0o` octal. A literal that does not fit its destination type is rejected at compile time with **A3003**.</Rule>
  <Rule n="R5">Literal arithmetic takes its type from the runtime operand, wherever the literal sits: `16 + port_len` is a `usize` when `port_len` is.</Rule>
  <Rule n="R6">`+`, `-`, and `*` are checked in `debug`, `release-safe`, and `release-small`: an overflow stops the program with a panic. Under `--fast`, `--no-checked`, or `release-fast` they wrap around instead. `/` and `%` also trap on a zero divisor in checked builds.</Rule>
  <Rule n="R7">`+%`, `-%`, `*%` always wrap. `+|`, `-|`, `*|` always saturate (clamp at the type's smallest or largest value). They behave the same in every profile. `/` and `%` have no wrapping or saturating form.</Rule>
  <Rule n="R8">A conversion that could lose information is never implicit. Use `value as T` (or `@as(T, value)`) when nothing is lost, `@truncate(T, value)` to wrap deliberately, `@intCast(T, value)` to get `?T` (`null` when it does not fit), `@saturate(T, value)` to clamp, and `@bitCast(T, value)` to reinterpret equal-size bits.</Rule>
  <Rule n="R9">Mixing signed and unsigned operands in one arithmetic expression is **A3009**. Convert one side first.</Rule>
  <Rule n="R10">Shifting by the type's bit width or more is **A3004** when the count is a compile-time constant, and a panic at run time in a checked build. Mask the count (`count & 31` for a `u32`) to make it safe.</Rule>
</Rules>

## Example: literals, wrapping, and conversions

<Program
  file="integers.ara"
  code={`pub fn main() u8 {
    const hex: u8 = 0xFF;
    const bin: u8 = 0b1010;
    if (hex != 255) return 1;          // R4
    if (bin != 10) return 2;           // R4

    const small: u8 = 200;
    const wide: u32 = small as u32;    // R8: widening is lossless
    if (wide + 100 != 300) return 3;

    const wrapped: u8 = 250 +% 10;     // R7: wraps to 4
    if (wrapped != 4) return 4;
    const capped: u8 = 250 +| 10;      // R7: clamps at 255
    if (capped != 255) return 5;

    const big: u32 = 300;
    if (@intCast(u8, big) != null) return 6;  // R8: 300 does not fit a u8
    const low = @truncate(u8, big);           // R8: 300 mod 256
    if (low != 44) return 7;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3003`](/docs/language-reference/diagnostics) | A value does not fit the destination integer type | Use a wider type or a value that fits |
| [`A3004`](/docs/language-reference/diagnostics) | Arithmetic overflow, including a constant shift count at or past the bit width | Use `+%`/`+|`, widen the type, or mask the shift count |
| [`A3009`](/docs/language-reference/diagnostics) | Operand types do not match, such as signed with unsigned | Convert one side with `as` or `@intCast` |

<CompilerSays
  file="main.ara"
  code={`fn main() u8 {
    const port_len: usize = 3;
    const base = 16 + port_len;
    const byte_value: u8 = 1;
    const x = 300 + byte_value;
    return @truncate(u8, base + x);
}`}
  mark={5}
  error="A3003"
  message="value does not fit in u8"
  help="use a wider type or a value that fits the destination type"
  at="main.ara:5:15"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics">Values and types</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/floats">Floats</RelatedLink>
  <RelatedLink kind="Reference" href="/docs/language-reference/operators">Operators</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/as">as</RelatedLink>
</Related>
