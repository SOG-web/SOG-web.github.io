---
title: "E!T error unions"
description: A value that is either a result of type T or an error from a named error set.
sidebar:
  label: "E!T error unions"
---

<RefHeader kind="Type · Composite" />

## Syntax

```ara
const ParseError = error { Empty, BadDigit };
const CodecError = error(ParseError, IoError) { BadMagic };

fn parse(byte: u8) ParseError!u8 { ... }   // named set
fn helper() !u8 { ... }                    // inferred set (private only)
fn open() anyerror!void { ... }            // open set

try expr
expr?
expr catch fallback
expr catch |err| fallback
expr catch |err| { ... }
error.BadDigit
```

## Rules

<Rules>
  <Rule n="R1">`E!T` is either a `T` or an error from the set `E`. An error set is declared with `error { Case, ... }`.</Rule>
  <Rule n="R2">An error set may combine declared sets and add cases: `error(A, B) { Extra }`. Duplicate case names are one case.</Rule>
  <Rule n="R3">`return error.Case;` returns the error. `return value;` returns the payload.</Rule>
  <Rule n="R4">`try expr` (or postfix `expr?`) yields the payload, or returns the error from the current function. It accepts an error-set subset of the function's declared set.</Rule>
  <Rule n="R5">`expr catch fallback` yields the payload, or `fallback` on error. `catch |err| ...` binds the error. The fallback has the payload type, or it diverges.</Rule>
  <Rule n="R6">`switch (err)` over a bound error must list every case of the set exactly once.</Rule>
  <Rule n="R7">A bound error compares with `==` and `!=` against an `error.Case` literal. The whole union does not: `r == error.Case` on an `E!T` value is **A3009**.</Rule>
  <Rule n="R8">`!T` (no set before the `!`) infers the set from the body. It is allowed on private functions only. A `pub` function names its set or uses `anyerror!T`, or the compiler reports **A3014**.</Rule>
  <Rule n="R9">`catch` is the loosest binary operator and groups to the right, the same level as `orelse`.</Rule>
  <Rule n="R10">`if (eu) |v| { ... } else |err| { ... }` binds the payload or the error. `main` may return an error union: an error prints `error: <name>` and exits with status 1.</Rule>
</Rules>

## Example: forward, handle, and switch

<Program
  file="errors.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;                     // R3
    }
    return byte - '0';
}

fn twice(byte: u8) ParseError!u8 {
    const d = try digit(byte);                     // R4
    return d * 2;
}

pub fn main() u8 {
    const ok = twice('4') catch 0;                 // R5
    if (ok != 8) return 1;

    const bad = twice('x') catch |err| switch (err) {   // R5, R6
        error.Empty => 10,
        error.BadDigit => 20,
    };
    if (bad != 20) return 2;

    const absent: ?u8 = digit('x') catch null;     // optionals R8
    if (absent != null) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3014`](/docs/language-reference/diagnostics) | A `pub` function uses an inferred `!T` | Name the error set or use `anyerror!T` |
| [`A3009`](/docs/language-reference/diagnostics) | Comparing a whole error union, or a `catch` block that does not diverge | Capture the error and compare that, or make the block `return`/`break`/`continue` |

<CompilerSays
  file="main.ara"
  code={`pub fn risky() !u8 {
    return 1;
}`}
  mark={1}
  error="A3014"
  message="public functions must name an error set or use anyerror!T"
  at="main.ara:1:16"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/try">try / catch</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/error">error</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/optionals">?T optionals</RelatedLink>
</Related>
