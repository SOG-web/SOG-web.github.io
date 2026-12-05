---
title: "@validateTemplate / @renderStaticTemplate / @captureTemplate / @formatPlan"
description: Check and prepare format templates at compile time.
sidebar:
  label: "@validateTemplate · @renderStaticTemplate · @captureTemplate · @formatPlan"
---

<RefHeader kind="Builtin · Comptime" status="language.compile-time" />

A *template* is a format string with placeholders such as `{name}`, `{}`, or `{0}`. These builtins let the compiler work on the template before the program runs. They back `std.text.template` and `std.log`.

## Syntax

```ara
@validateTemplate(template, Args)   // -> void
@renderStaticTemplate(template)     // -> []const u8
@captureTemplate(template)          // -> anonymous struct
@formatPlan(template)               // -> []const u8
```

## Rules

<Rules>
  <Rule n="R1">The template must be a compile-time string.</Rule>
  <Rule n="R2">`@validateTemplate(tpl, Args)` checks the placeholders of `tpl` against the fields of the argument struct type `Args`. A mismatch is **A3043**, with the main span on the placeholder and a second span on the argument.</Rule>
  <Rule n="R3">`@renderStaticTemplate(tpl)` folds a template with no placeholders into a constant byte string. `{{` and `}}` become `{` and `}`. A template that still has a real placeholder is **A3043**.</Rule>
  <Rule n="R4">`@captureTemplate(tpl)` reads the named placeholders in `tpl` and builds the argument struct from the local variables of the same names. It compiles to the same code as writing the struct by hand.</Rule>
  <Rule n="R5">`@captureTemplate` rejects a missing name and a positional placeholder (`{}` or `{N}`) with **A3043**. A captured `Secret` is still redacted when rendered.</Rule>
  <Rule n="R6">`@formatPlan(tpl)` parses a template into a versioned bytecode plan, stored as read-only data. The typed `std.text.template.format` functions run the plan without rescanning the source at run time.</Rule>
</Rules>

## Example: folding a static template

<Program
  file="template.ara"
  code={`const str = @import("std.text.str");

pub fn main() u8 {
    const folded = @renderStaticTemplate("Total: 100 {{exact}}"); // R3
    if (!str.eql(folded, "Total: 100 {exact}")) return 1;
    if (!str.eql(@renderStaticTemplate("hello"), "hello")) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3043`](/docs/language-reference/diagnostics) | A placeholder does not match the argument struct, a static template has a placeholder, or a captured name is missing | Rename the placeholder, add the field, or bind the local |

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/compileerror">@compileError</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/secret">@(secret)</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/standard-library">Standard library</RelatedLink>
</Related>
