---
title: guard
description: Check a condition and leave the current scope early if it fails.
sidebar:
  label: guard
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
guard (condition) else { statements };
guard (optional) |value| else { statements };
guard (errorUnion) |value| else |err| { statements };
```

## Rules

<Rules>
  <Rule n="R1">`guard (c) else { ... }` continues past the statement when `c` is true. When `c` is false, the `else` body runs.</Rule>
  <Rule n="R2">The `else` body must diverge: it ends in `return`, `break`, `continue`, or a call to a `noreturn` function. Falling out of it is an error.</Rule>
  <Rule n="R3">A guard needs an `else` body. There is no guard without one.</Rule>
  <Rule n="R4">With a capture, `guard (x) |v| else { ... }` requires `x` to be an optional or error union. On success `v` is bound for the rest of the enclosing block, not just inside a nested body. That is the difference from `if (x) |v|`.</Rule>
  <Rule n="R5">`else |err|` is allowed only together with a capture, and only for an error union. An optional has no error to bind.</Rule>
</Rules>

Use `guard` to keep the main path of a function unindented: reject the bad cases first, then work with the good value.

## Example: early exit with a capture

<Program
  file="guard.ara"
  code={`fn lookup(key: u8) ?u8 {
    if (key == 1) return 41;
    return null;
}

fn plusOne(key: u8) u8 {
    guard (key != 0) else {          // R1, R2
        return 0;
    }
    guard (lookup(key)) |v| else {   // R4: \`v\` lives on below
        return 0;
    }
    return v + 1;
}

pub fn main() u8 {
    if (plusOne(1) != 42) return 1;
    if (plusOne(0) != 0) return 2;
    if (plusOne(7) != 0) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The `else` body can fall through, the condition of a captured guard is not an optional or error union, or `else |err|` is used on an optional | End the `else` body with `return`, `break`, `continue`, or a `noreturn` call |

<CompilerSays
  file="bad.ara"
  code={`pub fn main() u8 {
    const x: u8 = 5;
    guard (x == 5) else {
        const y: u8 = 1;
    }
    return x;
}`}
  mark={3}
  error="A3009"
  message="guard else body must diverge with return, break, continue, or a noreturn call"
  at="bad.ara:3:5"
/>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/if">if / else</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/return">return</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/orelse">orelse</RelatedLink>
</Related>
