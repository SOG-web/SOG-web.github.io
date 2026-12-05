---
title: orelse
description: Use a fallback when an optional is null.
sidebar:
  label: orelse
---

<RefHeader kind="Keyword · Operator" status="language.control-flow" />

## Syntax

```ara
optional orelse fallback
optional orelse return;
optional orelse return value;
```

## Rules

<Rules>
  <Rule n="R1">`a orelse b` has the value of `a` when the optional `a` (type `?T`) holds a value, and `b` when it is `null`. The result type is `T`.</Rule>
  <Rule n="R2">The fallback `b` is only evaluated when `a` is `null`.</Rule>
  <Rule n="R3">The fallback must have type `T`, or it must diverge: `return`, `break`, `continue`, or a `noreturn` call.</Rule>
  <Rule n="R4">`orelse` is for optionals. For an error union, use [`catch`](/docs/language-reference/keywords/try).</Rule>
  <Rule n="R5">`x == null` and `x != null` test an optional without unwrapping it. `x.?` unwraps it to a `(payload, ok)` pair without propagating.</Rule>
</Rules>

## Example: default and early exit

<Program
  file="orelse.ara"
  code={`fn find(found: bool) ?u8 {
    if (found) return 42;
    return null;
}

fn firstOrZero(found: bool) u8 {
    const v = find(found) orelse return 0;   // R3: diverging fallback
    return v;
}

pub fn main() u8 {
    const a = find(false) orelse 7;          // R1
    const b = find(true) orelse 7;
    if (a != 7 or b != 42) return 1;
    if (firstOrZero(false) != 0) return 2;
    if (firstOrZero(true) != 42) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The left side is not an optional, or the fallback type is not the payload type | Use `catch` for error unions; make the fallback a `T` |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/try">try / catch</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/guard">guard</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/literals">true, false, null</RelatedLink>
</Related>
