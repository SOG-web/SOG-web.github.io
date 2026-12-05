---
title: "@src"
description: Capture the file path, line, and column of a source location at compile time.
sidebar:
  label: "@src"
---

<RefHeader kind="Builtin · Value" status="language.compile-time" />

## Syntax

```ara
const SourceLocation = struct {
    file: [:0]const u8,
    line: u32,
    column: u32,
};

fn expect(ok: bool, loc: SourceLocation = @src()) void { ... }
```

## Rules

<Rules>
  <Rule n="R1">`@src()` takes no arguments and synthesizes a struct literal holding the source location of the expression.</Rule>
  <Rule n="R2">The target type must come from context (a binding type, parameter type, or return type). Calling `@src()` with no struct type context is **A3009**.</Rule>
  <Rule n="R3">The target struct must declare `file`, `line`, and `column` fields — and no other fields. `file` receives a string slice of the source path (`[:0]const u8` or `[]const u8`), and `line` and `column` receive 1-based integer coordinates.</Rule>
  <Rule n="R4">When used as a default parameter (`loc: SourceLocation = @src()`), `@src()` is evaluated at the **call site**, so helper functions like `std.testing.testing.expect` report the caller's line and column.</Rule>
</Rules>

## Example: call-site location in a helper

<Program
  file="src_loc.ara"
  code={`const SourceLocation = struct {
    file: [:0]const u8,
    line: u32,
    column: u32,
};

fn here(loc: SourceLocation = @src()) u32 {   // R4: evaluated at call site
    return loc.line;
}

pub fn main() u8 {
    const line = here();
    if (line == 0) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | `@src()` lacks a target struct context, or the struct is missing/adds fields beyond `file`, `line`, and `column` | Provide a struct type with exactly `file`, `line`, and `column` |

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/this">@This</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/compileerror">@compileError</RelatedLink>
  <RelatedLink kind="Stdlib" href="/docs/api/std/tooling">std.testing</RelatedLink>
</Related>
