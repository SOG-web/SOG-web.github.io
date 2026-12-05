---
title: loop
description: Repeat a block until a break, and optionally hand a value out of the loop.
sidebar:
  label: loop
---

<RefHeader kind="Keyword · Expression" status="language.control-flow" />

## Syntax

```ara
loop { statements }
label: loop { statements }
const x = loop { break value; };
```

## Rules

<Rules>
  <Rule n="R1">`loop { ... }` has no condition. It runs until something leaves it: `break`, `return`, or a call that never returns.</Rule>
  <Rule n="R2">`continue` jumps back to the top of the body.</Rule>
  <Rule n="R3">`break value;` ends the loop and makes `value` the value of the whole `loop` expression. All `break`s in one loop carry the same type.</Rule>
  <Rule n="R4">A `loop` that no `break` can leave never reaches the code after it. The compiler counts that as the end of a path, so a function can end with such a loop without a `return`.</Rule>
  <Rule n="R5">A loop can carry a label (`spin: loop { ... }`) so a nested loop can `break :spin`.</Rule>
</Rules>

## Example: a loop that produces a value

<Program
  file="loop.ara"
  code={`pub fn main() u8 {
    var n: u8 = 0;
    const found = loop {
        n += 1;
        if (n < 6) {
            continue;       // R2
        }
        break n * 7;        // R3: the loop's value
    };
    if (found == 42) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3010`](/docs/language-reference/diagnostics) | `break :name` names a label that is not in scope | Spell the label of an enclosing loop |
| [`A3068`](/docs/language-reference/diagnostics) | A function with a result can reach its end because a `loop` has a `break` path | Return a value after the loop, or remove the `break` |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/while">while</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/for">for</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/break">break / continue</RelatedLink>
</Related>
