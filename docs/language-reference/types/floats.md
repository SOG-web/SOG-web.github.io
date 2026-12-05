---
title: "Floats"
description: IEEE floating-point types f16, f32, f64, and f128, and how their literals and operators behave.
sidebar:
  label: Floats
---

<RefHeader kind="Type · Primitive" />

## Syntax

```ara
f16  f32  f64  f128

const half: f64 = 0.5;
const big: f64 = 1.5e3;
const tiny: f64 = 2.5E-2;
```

## Rules

<Rules>
  <Rule n="R1">The number is the width in bits: `f16`, `f32`, `f64`, `f128`.</Rule>
  <Rule n="R2">A float literal has digits on both sides of the point (`0.5`, not `.5` or `5.`) or an exponent (`1e3`, `2.5E-2`). `1e3` is a float even without a point.</Rule>
  <Rule n="R3">`+`, `-`, `*`, `/` and the six comparisons work on floats. The wrapping, saturating, bitwise, and shift operators are integer-only.</Rule>
  <Rule n="R4">Compound assignment (`+=`, `-=`, `*=`, `/=`) works on a `var` of float type.</Rule>
  <Rule n="R5">`value as f64` widens a narrower float without loss. Narrowing, or converting between integer and float, is never silent.</Rule>
  <Rule n="R6">Float arithmetic does not trap. The checked-overflow profile rules apply to integers only.</Rule>
</Rules>

## Example: arithmetic and widening

<Program
  file="floats.ara"
  code={`pub fn main() u8 {
    const a: f64 = 0.5;
    const b: f64 = 1.5;
    if (a + b != 2.0) return 1;       // R3
    if (!(a < b)) return 2;           // R3

    var acc: f64 = 1.0;
    acc *= 4.0;                       // R4
    acc -= 0.5;
    if (acc != 3.5) return 3;

    const narrow: f32 = 0.25;
    const wide: f64 = narrow as f64;  // R5
    if (wide != 0.25) return 4;

    const sci: f64 = 1e3;             // R2
    if (sci != 1000.0) return 5;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | Operand types differ (`f32` with `f64`, or float with integer) | Convert one side explicitly |

<Related>
  <RelatedLink kind="Type" href="/docs/language-reference/types/integers">Integers</RelatedLink>
  <RelatedLink kind="Reference" href="/docs/language-reference/operators">Operators</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/basics">Values and types</RelatedLink>
</Related>
