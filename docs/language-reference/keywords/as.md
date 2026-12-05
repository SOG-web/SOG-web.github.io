---
title: as
description: Convert a value to another type when nothing can be lost.
sidebar:
  label: as
---

<RefHeader kind="Keyword · Operator" status="language.final-syntax" />

## Syntax

```ara
value as Type
@as(Type, value)
value as? Type
```

## Rules

<Rules>
  <Rule n="R1">`value as T` is a *lossless* conversion. It is accepted only when the compiler can show that every value of the source type fits in `T`, or the value is a constant that fits.</Rule>
  <Rule n="R2">Widening is lossless: `u8 as usize`, `i32 as i64`. Narrowing is not: `i32 as u8` is **A3015**.</Rule>
  <Rule n="R3">A constant that is out of range for `T` is `value_out_of_range` (**A3003**), not a silent wrap.</Rule>
  <Rule n="R4">`@as(T, value)` is the same operation in builtin spelling.</Rule>
  <Rule n="R5">To narrow on purpose, name the behavior: `@truncate` wraps, `@saturate` clamps, and `@intCast` returns `?T` (`null` when the value does not fit).</Rule>
  <Rule n="R6">`value as? T` is a checked conversion that gives `?T`. It applies to an integer source, giving `null` when the value does not fit, and to a `dyn` interface value, giving `null` when the concrete type is not the target.</Rule>
  <Rule n="R7">`as` is a binary operator with low precedence on its left: write `(a + b) as usize` when you mean the sum.</Rule>
</Rules>

## Example: widening and a deliberate narrowing

<Program
  file="as.ara"
  code={`pub fn main() u8 {
    const bytes: [3]u8 = [10, 20, 30];
    var total: usize = 0;
    for (bytes) |b| {
        total = total + (b as usize);   // R2: widen before adding into usize
    }

    const wide: i32 = 300;
    const narrow = @truncate(u8, wide);   // R5: 300 wraps to 44
    if (total == 60 and narrow == 44) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3015`](/docs/language-reference/diagnostics) | `as` would lose information, or the types are not numeric | Use `@truncate`, `@saturate`, or `@intCast` |
| [`A3003`](/docs/language-reference/diagnostics) | A constant does not fit in the target type | Choose a wider type or a smaller constant |

<CompilerSays
  file="narrow.ara"
  code={`fn scale(x: i32) i32 {
    return x * 10;
}

pub fn main() u8 {
    const result = scale(4);
    return result as u8;
}`}
  mark={7}
  error="A3015"
  message="'as' requires a lossless conversion; use @truncate for deliberate narrowing"
  at="narrow.ara:7:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics">Basics: converting between number types</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trust">trust / unchecked</RelatedLink>
</Related>
