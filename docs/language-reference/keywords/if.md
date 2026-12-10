---
title: "if / else"
description: Run code only when a condition holds, or unwrap an optional or error union.
sidebar:
  label: if · else
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
if (condition) { statements }
if (condition) { statements } else { statements }
if (condition) { statements } else if (condition) { statements } else { statements }
if (condition) statement;
if (condition) statement else statement;

if (optional) |value| { statements }
if (optional) |value| { statements } else { statements }
if (errorUnion) |value| { statements } else |err| { statements }

const x = if (condition) a else b;
```

## Rules

<Rules>
  <Rule n="R1">The condition is in parentheses and must be a `bool`. A number or a pointer is not a condition; compare it (`n != 0`, `p != null`).</Rule>
  <Rule n="R2">Braces are required around a multi-statement body: `if (c) { x = y; z = 1; }`. A single statement may omit them: `if (c) x = t2 - t1;`, `if (c) return 40;`. No `;` goes before `else` — write `if (c) x = 1 else x = 2;`, not `if (c) x = 1; else x = 2;`.</Rule>
  <Rule n="R3">Chains are tested top to bottom. The first branch whose condition is true runs, and the rest are skipped.</Rule>
  <Rule n="R4">`if (x) |v| { ... }` takes an optional (`?T`) or an error union (`E!T`). If `x` has a value, `v` is bound to it inside the body only. A `null` or an error skips the body.</Rule>
  <Rule n="R5">With an error union, `else |err|` binds the error inside the `else` body. Leave off `|err|` to ignore it.</Rule>
  <Rule n="R6">`if (c) a else b` is an expression. It needs an `else`, so every path has a value, and both branches must have the same type.</Rule>
</Rules>

## Example: branches and captures

<Program
  file="branch.ara"
  code={`fn find(found: bool) ?u8 {
    if (found) return 40;
    return null;
}

fn classify(n: i32) u8 {
    if (n < 0) {
        return 1;
    } else if (n == 0) {
        return 2;
    } else {
        return 3;
    }
}

pub fn main() u8 {
    // R3: the first true branch wins.
    if (classify(-5) != 1 or classify(0) != 2 or classify(9) != 3) return 1;

    // R4: the capture only exists inside the body.
    var total: u8 = 0;
    if (find(true)) |v| {
        total = total + v;
    }
    if (find(false)) |v| {
        total = total + v;
    } else {
        total = total + 2;
    }

    // R6: \`if\` as a value.
    const bonus: u8 = if (total == 42) 0 else 1;
    return total - 42 + bonus;
}`}
  output=""
  exit={0}
/>

## Example: errors in the else branch

<Program
  file="errors.ara"
  code={`const FileError = error { Failed };

fn risky(ok: bool) FileError!u8 {
    if (ok) return 9;
    return error.Failed;
}

pub fn main() u8 {
    var total: u8 = 0;
    if (risky(true)) |v| {
        total = total + v;       // R4: payload
    } else |err| {
        total = total + 100;
    }
    if (risky(false)) |v| {
        total = total + v;
    } else |err| {
        total = total + 1;       // R5: runs on the error path
    }
    if (total == 10) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The condition is not a `bool`, or the two branches of an `if` expression differ in type | Compare explicitly (`n != 0`), or make both branches the same type |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics-control-flow">Control flow</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/guard">guard</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/switch">switch</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/orelse">orelse</RelatedLink>
</Related>
