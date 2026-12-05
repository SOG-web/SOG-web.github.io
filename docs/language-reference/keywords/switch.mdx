---
title: switch
description: Choose a branch by matching a value against patterns, and require that every case is covered.
sidebar:
  label: switch
---

<RefHeader kind="Keyword · Expression" status="language.control-flow" />

## Syntax

```ara
switch (value) {
    pattern => expression,
    pattern | pattern => expression,
    low..=high => expression,
    pattern if guard => expression,
    .Case => |payload| expression,
    _ => expression,
}
```

## Rules

<Rules>
  <Rule n="R1">`switch (value) { ... }` is the only multi-way branch. Ara has no `match`. It is an expression, so it can be returned or bound, and it can also be used as a statement.</Rule>
  <Rule n="R2">A `switch` is exhaustive. Every possible value must reach an arm, or the compiler reports **A3016**.</Rule>
  <Rule n="R3">An enum or union is covered by naming every case. Integers and strings cannot be listed in full, so they need a catch-all arm.</Rule>
  <Rule n="R4">The catch-all arm is `_ => ...`. The spelling `else => ...` is accepted as the same wildcard.</Rule>
  <Rule n="R5">`a | b => ...` shares one arm between several values. `lo..=hi` is an inclusive range, and `lo..hi` stops before `hi`.</Rule>
  <Rule n="R6">`pattern if cond => ...` adds a guard. An arm with a guard does not count towards coverage.</Rule>
  <Rule n="R7">A union or tagged-union arm may bind its payload: `.Active => |session| ...`. A struct or tuple pattern may bind fields: `(x, 0) => ...`.</Rule>
  <Rule n="R8">Two arms that cover the same case are **A3017**, and a second wildcard is also **A3017**.</Rule>
  <Rule n="R9">When `switch` is used as a value, every arm produces the same type.</Rule>
</Rules>

## Example: ranges, alternatives, and a fallback

<Program
  file="grades.ara"
  code={`fn grade(score: u8) u8 {
    return switch (score) {
        90..=100 => 4,        // R5: inclusive range
        80..=89 => 3,
        70..=79 | 60..=69 => 2, // R5: shared arm
        _ => 0,               // R3, R4: integers need a catch-all
    };
}

pub fn main() u8 {
    if (grade(95) != 4) return 1;
    if (grade(85) != 3) return 2;
    if (grade(65) != 2) return 3;
    if (grade(10) != 0) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: enums, payloads, and guards

<Program
  file="status.ara"
  code={`const Status = union(enum) {
    Connected: u32,
    Disconnected,
    Retrying: u8,
};

fn code(s: Status) u8 {
    return switch (s) {
        .Connected => |ip| if (ip == 1) 1 else 2, // R7: payload capture
        .Disconnected => 3,
        .Retrying => |n| n,
    };
}

fn sign(n: i32) u8 {
    return switch (n) {
        0 => 0,
        _ if n < 0 => 1,  // R6: guarded arm
        _ => 2,
    };
}

pub fn main() u8 {
    const a = Status { .Connected = 1 };
    const b = Status { .Disconnected };
    const c = Status { .Retrying = 37 };
    if (code(a) + code(b) + code(c) != 41) return 1;
    if (sign(-4) != 1 or sign(0) != 0 or sign(9) != 2) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3016`](/docs/language-reference/diagnostics) | The switch does not cover every case, or an integer, string, or tuple switch has no catch-all | Add the missing arms, or add `_ => ...` |
| [`A3017`](/docs/language-reference/diagnostics) | Two arms cover the same case, or there are two wildcard arms | Remove the repeated arm |

<CompilerSays
  file="colors.ara"
  code={`const Color = enum { red, green, blue };

fn name(c: Color) u8 {
    return switch (c) {
        .red => 1,
        .green => 2,
    };
}

pub fn main() u8 {
    return name(.red);
}`}
  mark={4}
  error="A3016"
  message="switch does not cover every case"
  help="add arms for every missing case or add a `_` fallback arm"
  at="colors.ara:4:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/pattern-matching">Switch, patterns and destructuring</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/enum">enum</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/union">union</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/if">if / else</RelatedLink>
</Related>
