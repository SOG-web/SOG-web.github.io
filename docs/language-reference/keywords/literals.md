---
title: "true / false / null"
description: The boolean literals and the absent value of an optional.
sidebar:
  label: true · false · null
---

<RefHeader kind="Keyword · Expression" status="language.control-flow" />

## Syntax

```ara
true
false
null

const flag: bool = true;
var maybe: ?u8 = null;
```

## Rules

<Rules>
  <Rule n="R1">`true` and `false` are the two values of `bool`.</Rule>
  <Rule n="R2">`null` is the absent value of an optional (`?T`) and of a C pointer (`[*c]T`). It needs a type from context. `const x = null;` has none and is rejected.</Rule>
  <Rule n="R3">A plain `T` is never `null`. Wrap the type as `?T` to allow absence. A value of type `T` converts to `?T` on assignment or return.</Rule>
  <Rule n="R4">Test an optional with `x == null` and `x != null`. This works for every `?T`, not only pointers. Two optionals cannot be compared with each other.</Rule>
  <Rule n="R5">To use the payload, unwrap it: `if (x) |v| { ... }`, `x orelse fallback`, or `x.?`.</Rule>
</Rules>

## Example: absence and presence

<Program
  file="null.ara"
  code={`fn find(found: bool) ?u8 {
    if (found) return 5;   // R3: u8 converts to ?u8
    return null;           // R2: type comes from the return type
}

pub fn main() u8 {
    const yes = true;
    const no = false;
    if (yes == no) return 1;       // R1

    const a = find(true);
    const b = find(false);
    if (a == null) return 2;       // R4
    if (b != null) return 3;
    const v = a orelse 0;          // R5
    if (v == 5) return 0;
    return 4;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | `null` with no optional type to give it, or a comparison between two optionals | Annotate the type (`?u8`), or compare each side against `null` |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/orelse">orelse</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/if">if / else</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/and">and / or</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
</Related>
