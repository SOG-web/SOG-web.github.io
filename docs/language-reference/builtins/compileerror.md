---
title: "@compileError / @compileLog / @embedFile"
description: Fail the build with your own message, print values at compile time, or embed a file's bytes.
sidebar:
  label: "@compileError · @compileLog · @embedFile"
---

<RefHeader kind="Builtin · Comptime" status="language.compile-time" />

## Syntax

```ara
@compileError("message")        // alias: @compile_error
@compileLog(value, ...)         // alias: @compile_log
@embedFile("input-name")        // alias: @embed_file
```

## Rules

<Rules>
  <Rule n="R1">`@compileError(msg)` stops the build with `msg` as the diagnostic (**A3043**). It only fires when the compiler actually reaches it, so put it in a `comptime` branch that is taken for the bad case.</Rule>
  <Rule n="R2">Library code uses it to reject a type that does not fit: for example, a hash map refuses a key type it cannot hash.</Rule>
  <Rule n="R3">`@compileLog(a, b, ...)` prints its compile-time values and then fails the build. It is a debugging aid. Remove it before you commit.</Rule>
  <Rule n="R4">`@embedFile("name")` puts a file's bytes into the program as a constant. The argument is a name, not a path.</Rule>
  <Rule n="R5">The name must be declared under `.inputs` in `araba.aon`, which maps it to a file. An undeclared name is **A3045**.</Rule>
  <Rule n="R6">Declared inputs are part of the build's content address, so changing the file rebuilds what used it.</Rule>
</Rules>

## Example: embedding a file

`araba.aon` declares the input:

```ara
.{
    .manifest_version = 1,
    .package = .{ .name = "embed-file", .version = "0.1.0" },
    .inputs = .{
        .sample = "data/sample.txt",
    },
}
```

Then `main.ara` reads it by name:

<Program
  file="main.ara"
  code={`pub fn main() u8 {
    const bytes = @embedFile("sample");   // R4, R5
    if (bytes != "hello-embed\\n") return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

The file `data/sample.txt` holds the text `hello-embed` and a newline.

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3043`](/docs/language-reference/diagnostics) | `@compileError` was reached (also used for template checks) | Fix the input that led to it |
| [`A3045`](/docs/language-reference/diagnostics) | `@embedFile` names an input that is not declared in `araba.aon` | Add it under `.inputs` |

<CompilerSays
  file="bad.ara"
  code={`fn main() u8 {
    const bytes = @embedFile("missing");
    return @truncate(u8, bytes.len);
}`}
  mark={2}
  error="A3045"
  message="build input is not declared in araba.aon"
  at="bad.ara:2:29"
/>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/comptime">comptime</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/comptime">Compile-time evaluation</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/validatetemplate">@validateTemplate</RelatedLink>
</Related>
