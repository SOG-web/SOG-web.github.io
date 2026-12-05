---
title: "and / or"
description: Combine two bool conditions, evaluating the right side only when it is needed.
sidebar:
  label: and · or
---

<RefHeader kind="Keyword · Operator" status="language.control-flow" />

## Syntax

```ara
left and right
left or right
!value
```

## Rules

<Rules>
  <Rule n="R1">`and` and `or` take `bool` operands and give a `bool`. Ara spells them as words. `&&` and `||` are not used.</Rule>
  <Rule n="R2">`and` short-circuits. If the left side is `false`, the right side is not evaluated.</Rule>
  <Rule n="R3">`or` short-circuits. If the left side is `true`, the right side is not evaluated.</Rule>
  <Rule n="R4">`and` binds tighter than `or`, and both bind looser than comparisons. `a < b and c > d or e` reads as `((a < b) and (c > d)) or e`. Add parentheses when it helps the reader.</Rule>
  <Rule n="R5">`!x` is logical not. It also takes a `bool`.</Rule>
  <Rule n="R6">Because of R2 and R3, the left side can guard the right: `i < len and items[i] == x`. Side effects on the right happen only when that side runs.</Rule>
</Rules>

## Example: the right side may not run

<Program
  file="logic.ara"
  code={`var hits: u8 = 0;

fn touch() bool {
    hits = hits + 1;
    return true;
}

pub fn main() u8 {
    if (false and touch()) return 1;   // R2: touch() never runs
    if (true or touch()) {} else return 2; // R3: touch() never runs
    if (hits != 0) return 3;

    if (true and touch()) {} else return 4; // right side runs
    if (hits != 1) return 5;

    if (!(1 < 2 and 3 > 1 or false)) return 6; // R4
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | An operand is not a `bool` | Compare it first (`n != 0`) |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/if">if / else</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/literals">true, false, null</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/while">while</RelatedLink>
</Related>
