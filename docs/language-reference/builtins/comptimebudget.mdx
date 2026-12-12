---
title: "@comptimeBudget"
description: Raise the resource budgets of one compile-time evaluation — more instructions, deeper recursion, more calls — without editing the compiler.
sidebar:
  label: "@comptimeBudget"
---

<RefHeader kind="Builtin · Compile time" status="language.compile-time" />

`@comptimeBudget(.{ ... })` (RFC 0007, OLA-1744 amendment) raises the budgets of
the enclosing compile-time evaluation: the instruction count, call depth, total
calls, and cumulative allocation bytes/objects the interpreter may spend before
it reports `A3041`. Table generators, comptime parsers, and recursive type
factories that outgrow a default budget raise it where the work happens instead
of editing `compiler/comptime/limits.zig`.

## Syntax

```ara
@comptimeBudget(.{ .instructions = 50000000, .depth = 4096, .calls = 1000000 });
```

## Rules

<Rules>
  <Rule n="R1">The argument is one compile-time anonymous struct literal. Fields are optional: `.instructions`, `.depth`, `.calls`, `.bytes`, `.objects`. An unknown field is error `A3076`; repeating a field is error `A3007`.</Rule>
  <Rule n="R2">Every field value must be a compile-time integer. A value computed at runtime is error `A3042`. An omitted field — or an explicit `0` — leaves that budget unchanged.</Rule>
  <Rule n="R3">The raise is monotone and capped. A field can only widen its budget, and only up to the compiler's hard ceiling: 100M instructions, 4096 frames of call depth, 10M calls, 512 MiB of cumulative allocation, 50M cumulative objects. Asking above a ceiling is error `A3003` naming the ceiling — never a silent clamp.</Rule>
  <Rule n="R4">Placement decides scope. Inside the function being evaluated at compile time, the raise applies from that statement to the end of the evaluation, including nested calls. At a call site, it widens the compile-time folds that follow in the same function analysis. It never leaks into other functions or compilations.</Rule>
  <Rule n="R5">At runtime the builtin emits nothing: a function carrying it runs identically whether or not it is also evaluated at compile time. The default budgets are 1M instructions, 1000 frames, 100k calls, 16 MiB, and 1M objects; breaches are `A3041`, and effective limits stay part of the comptime cache key, so a raised evaluation never reuses a result cached under narrower limits.</Rule>
</Rules>

## Example

<Program
  file="budget.ara"
  code={`fn nest(n: usize) usize {
    @comptimeBudget(.{ .depth = 4096 });
    if (n == 0) return 0;
    return 1 + nest(n - 1);
}

pub fn main() u8 {
    comptime const v = nest(2000);
    if (v != 2000) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3003`](/docs/language-reference/diagnostics) | A field asks above the hard ceiling for that budget | Lower the request to the ceiling the message names |
| [`A3007`](/docs/language-reference/diagnostics) | A field is repeated in the options struct | Keep one initializer per field |
| [`A3042`](/docs/language-reference/diagnostics) | The argument is not a compile-time struct literal, or a field value is not compile-time known | Write the options inline as `.{ ... }` with constant values |
| [`A3076`](/docs/language-reference/diagnostics) | Unknown option field | Use only `.instructions`, `.depth`, `.calls`, `.bytes`, `.objects` |
| [`A3041`](/docs/language-reference/diagnostics) | The evaluation still exceeded a (possibly raised) budget | Raise the named budget further, up to its hard ceiling, or reduce the compile-time work |

<CompilerSays
  file="bad.ara"
  code={`fn main() u8 {
    @comptimeBudget(.{ .depth = 99999 });
    return 0;
}`}
  mark={2}
  error="A3003"
  message="@comptimeBudget `.depth` option must be at most 4096 (the hard ceiling for compile-time budgets)"
  at="bad.ara:2:33"
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/sizeof">@sizeOf / @alignOf / @offsetOf</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/comptime">Compile time</RelatedLink>
</Related>
