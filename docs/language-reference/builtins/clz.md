---
title: "@clz / @ctz / @popCount / @bitReverse / @byteSwap"
description: Count and rearrange the bits of an integer.
sidebar:
  label: "@clz · @ctz · @popCount · @bitReverse · @byteSwap"
---

<RefHeader kind="Builtin · Bits" status="language.final-syntax" />

## Syntax

```ara
@clz(x)         // -> u32   leading zero bits
@ctz(x)         // -> u32   trailing zero bits
@popCount(x)    // -> u32   set bits
@bitReverse(x)  // -> T     bit order reversed
@byteSwap(x)    // -> T     byte order reversed
```

`x` is an integer of type `T`.

## Rules

<Rules>
  <Rule n="R1">`@clz` counts zero bits from the top and `@ctz` from the bottom. For `0` both return the full bit width of `T`, not an undefined value.</Rule>
  <Rule n="R2">`@popCount(x)` is the number of bits set to `1`.</Rule>
  <Rule n="R3">`@bitReverse(x)` reverses the bit order and keeps the type.</Rule>
  <Rule n="R4">`@byteSwap(x)` reverses the byte order of a whole-byte integer and keeps the type. For `u8` and `i8` it does nothing.</Rule>
  <Rule n="R5">Each builtin maps to one machine instruction where the target has it, and folds to a constant when the operand is known at compile time.</Rule>
  <Rule n="R6">`std.math.clz`, `ctz`, `popCount`, `bitReverse`, and `byteSwap` are thin wrappers over these builtins.</Rule>
</Rules>

## Example: counting and swapping

<Program
  file="bits.ara"
  code={`pub fn main() u8 {
    const zero: u32 = 0;
    if (@clz(zero) != 32) return 1;       // R1
    if (@ctz(zero) != 32) return 2;       // R1

    const nibble: u32 = 15;
    if (@clz(nibble) != 28) return 3;
    if (@ctz(nibble) != 0) return 4;
    if (@popCount(nibble) != 4) return 5; // R2

    const low: u8 = 15;
    if (@bitReverse(low) != 240) return 6; // R3

    const word: u16 = 1;
    if (@byteSwap(word) != 256) return 7;  // R4
    return 0;
}`}
  output=""
  exit={0}
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/intcast">@intCast and conversions</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/standard-library">Standard library</RelatedLink>
</Related>
