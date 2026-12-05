---
title: "enum"
description: Declare a type whose values are one of a fixed list of named cases.
sidebar:
  label: enum
---

<RefHeader kind="Keyword · Declaration" status="language.final-syntax" />

## Syntax

```ara
const Color = enum {
    red,
    green,
    blue,
};

const c: Color = .green;
const d: Color = @enumFromInt(2);

switch (c) {
    .red => { ... }
    .green => { ... }
    .blue => { ... }
}

const Phase = linear enum { ... };   // must be consumed; see `linear`
```

## Rules

<Rules>
  <Rule n="R1">An enum is bound with `const Name = enum { ... };`. Each case is a bare name with no payload. A case that needs a payload belongs in a [`union(enum)`](/docs/language-reference/keywords/union).</Rule>
  <Rule n="R2">A case is written `.name` when the enum type is known from context, or `Color.name` otherwise.</Rule>
  <Rule n="R3">Cases are numbered from 0 in declaration order. `@activeTag(value)` reads the number, `@tagName(value)` reads the name, and `@enumFromInt(n)` builds a value from a number when the type is known from context.</Rule>
  <Rule n="R4">`switch` over an enum must cover every case or end with a `_` arm. A missing case is **A3016**.</Rule>
  <Rule n="R5">`std.meta.enums.enumFromName` and `enumFromInt` decode a name or number into a checked `?E`, so bad input becomes `null`.</Rule>
  <Rule n="R6">A named enum case that does not exist is **A3020**.</Rule>
</Rules>

## Example: cases, tags, and exhaustive switch

<Program
  file="colors.ara"
  code={`const Color = enum {
    red,
    green,
    blue,
};

fn code(c: Color) u8 {
    return switch (c) {      // R4: all three cases are covered
        .red => 1,
        .green => 2,
        .blue => 3,
    };
}

pub fn main() u8 {
    const c: Color = .green;              // R2
    if (code(c) != 2) return 1;
    if (@activeTag(c) != 1) return 2;     // R3: green is the second case
    const d: Color = @enumFromInt(2);     // R3
    if (code(d) != 3) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3016`](/docs/language-reference/diagnostics) | `switch` does not cover every case | Add the missing arms or a `_` arm |
| [`A3020`](/docs/language-reference/diagnostics) | Case is not declared by the enum | Use a case the enum declares |

<CompilerSays
  file="missing.ara"
  code={`const Color = enum { red, green, blue };

fn name(c: Color) []const u8 {
    return switch (c) {
        .red => "red",
        .green => "green",
    };
}

pub fn main() u8 {
    return 0;
}`}
  mark={4}
  error="A3016"
  message="switch does not cover every case"
  help="add arms for every missing case or add a `_` fallback arm"
  at="missing.ara:4:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/pattern-matching">Pattern matching</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/union">union</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/switch">switch</RelatedLink>
</Related>
