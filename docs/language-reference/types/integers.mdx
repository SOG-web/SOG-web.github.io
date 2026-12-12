---
title: "Integers"
description: Signed and unsigned whole-number types at any bit width, their literals, overflow rules, and conversions.
sidebar:
  label: Integers
---

<RefHeader kind="Type · Primitive" />

## Syntax

```ara
i8  i16  i32  i64  i128  isize   // signed
u8  u16  u32  u64  u128  usize   // unsigned
u3  i17  u65535                  // arbitrary widths, 1..=65535 bits (RFC 0032)
c_char c_short c_ushort c_int c_uint
c_long c_ulong c_longlong c_ulonglong   // C-ABI integers

const dec: i32 = 42;
const hex: u8 = 0xFF;
const bin: u8 = 0b1010;
const oct: u8 = 0o17;
```

## Rules

<Rules>
  <Rule n="R1">The letter gives the signedness (`i` signed, `u` unsigned) and the number gives the width in bits. A `u8` holds 0 to 255. An `i8` holds -128 to 127. Any width from 1 to 65535 bits may be written (`u3`, `i17`, `u65535`); the standard widths above are the same types under their short names (`u8` is `u8`). A width of 0 or above 65535 is rejected.</Rule>
  <Rule n="R11">Storage rounds up to the next power-of-two byte size (`u3` occupies one byte, `u9` two, `u129` thirty-two), with the target's scalar alignment. Inside a `packed struct` fields are bit-exact instead: `packed struct { a: u3, b: u5 }` is one byte, `a` at bit 0 and `b` at bit 3, and sub-byte fields are read and written as bit-fields (their address cannot be taken). Compile-time evaluation supports widths up to 128 bits; wider arithmetic at compile time is error `A3052` (runtime code supports the full range). Arbitrary-width types have no C equivalent: `export(.c)` signatures reject them.</Rule>
  <Rule n="R2">`usize` and `isize` are as wide as a pointer on the target. Lengths, indices, and sizes are `usize`.</Rule>
  <Rule n="R3">The `c_*` types have the width of the matching C type on the target. They convert implicitly to and from the layout-equal Ara integer (`c_uint` and `u32`, `c_ulong` and `usize`) at a C call boundary.</Rule>
  <Rule n="R4">Literals are decimal, `0x` hexadecimal, `0b` binary, or `0o` octal. A literal that does not fit its destination type is rejected at compile time with **A3003**.</Rule>
  <Rule n="R5">Literal arithmetic takes its type from the runtime operand, wherever the literal sits: `16 + port_len` is a `usize` when `port_len` is.</Rule>
  <Rule n="R6">`+`, `-`, and `*` are checked in `debug`, `release-safe`, and `release-small`: an overflow stops the program with a panic. Under `--fast`, `--no-checked`, or `release-fast` they wrap around instead. `/` and `%` also trap on a zero divisor in checked builds.</Rule>
  <Rule n="R7">`+%`, `-%`, `*%` always wrap. `+|`, `-|`, `*|` always saturate (clamp at the type's smallest or largest value). They behave the same in every profile. `/` and `%` have no wrapping or saturating form.</Rule>
  <Rule n="R8">A conversion that could lose information is never implicit. Use `value as T` (or `@as(T, value)`) when nothing is lost, `@truncate(T, value)` to wrap deliberately, `@intCast(T, value)` to get `?T` (`null` when it does not fit), `@saturate(T, value)` to clamp, and `@bitCast(T, value)` to reinterpret equal-size bits.</Rule>
  <Rule n="R9">Mixing signed and unsigned operands in one arithmetic expression is **A3009**. Convert one side first.</Rule>
  <Rule n="R10">Shift counts are width-typed (RFC 0032). A compile-time-known count at or past the bit width is **A3004**. A runtime count must be an unsigned integer type no wider than `Log2Int` of the shifted type — the smallest unsigned width holding every valid count (`std.math.Log2Int(u32)` is `u5`, `Log2Int(u8)` is `u3`) — otherwise the shift is **A3009** and the diagnostic names the count type to use; truncate with `@truncate(Log2Int(T), n)` to convert. Signed counts are always rejected. For non-power-of-two widths a `Log2Int` count can still reach the width (`u2` counts for `u3` reach 3), so checked builds keep the runtime panic ("shift amount is too large") there; for power-of-two widths the type rule makes out-of-range counts unrepresentable.</Rule>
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

## Example: arbitrary widths, packed bit-fields, typed counts

<Program
  file="widths.ara"
  code={`const Rec = packed struct {
    a: u3,
    b: u5,
    c: i9,
};

pub fn main() u8 {
    if (@sizeOf(Rec) != 3) return 1;       // R11: 3 + 5 + 9 bits, bit-exact
    var r = Rec { .a = 5, .b = 17, .c = -100 };
    if (r.a != 5 or r.b != 17 or r.c != -100) return 2;
    r.b = 31;
    if (r.b != 31) return 3;

    const word: u32 = 1;
    var count: usize = 5;
    const shifted = word << @truncate(u5, count);  // R10: Log2Int(u32) is u5
    if (shifted != 32) return 4;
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
| [`A3009`](/docs/language-reference/diagnostics) | Operand types do not match, such as signed with unsigned, or a shift count wider than `Log2Int(lhs)` or signed | Convert one side with `as` or `@intCast`; truncate counts to `Log2Int(T)` |
| [`A3052`](/docs/language-reference/diagnostics) | Compile-time evaluation of integer arithmetic wider than 128 bits | Compute at runtime, or narrow the type to 128 bits for the comptime part |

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
