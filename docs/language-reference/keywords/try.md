---
title: "try / catch"
description: Forward an error to your caller with try, or handle it on the spot with catch.
sidebar:
  label: try · catch
---

<RefHeader kind="Keyword · Expression" status="language.control-flow" />

## Syntax

```ara
try expression
expression?
expression catch fallback
expression catch |err| fallback
expression catch |err| { statements }
expression catch |err| switch (err) { ... }
```

## Rules

<Rules>
  <Rule n="R1">An *error union* `E!T` holds either a `T` or an error from the set `E`. `try expr` gives the `T`, or returns the error from the current function.</Rule>
  <Rule n="R2">`expr?` is postfix sugar for `try expr`. It chains: `db.find(id)?.name()?`.</Rule>
  <Rule n="R3">`try` needs an error union operand and an enclosing function that itself returns an error union. Otherwise it is **A3019**.</Rule>
  <Rule n="R4">The error set of the operand must be a subset of the function's declared set. A case the function cannot return is a compile error. A function may declare a combined set, `error(A, B) { Extra }`, and `try` accepts any subset of it.</Rule>
  <Rule n="R5">`expr catch fallback` gives the `T` on success, or `fallback` on error. The fallback must have type `T`, or it must diverge (`return`, `break`, `continue`).</Rule>
  <Rule n="R6">`catch |err|` binds the error. The body can be an expression, a block, or a `switch (err)` over the error cases. An `err` can also be compared with `==` against an `error.Case`.</Rule>
  <Rule n="R7">`expr catch null`, with an optional target type, discards the error and gives `?T`.</Rule>
  <Rule n="R8">Cleanups from [`errdefer`](/docs/language-reference/keywords/defer) run when `try` returns an error.</Rule>
</Rules>

## Example: forward and handle

<Program
  file="trycatch.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parseDigit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn readValue(byte: u8) ParseError!u8 {
    return try parseDigit(byte);          // R1: forward the error
}

fn describe(byte: u8) u8 {
    return readValue(byte) catch |err| switch (err) {   // R6
        error.Empty => 1,
        error.BadDigit => 2,
    };
}

pub fn main() u8 {
    if (describe('7') != 7) return 1;
    if (describe('x') != 2) return 2;
    const fallback = parseDigit('x') catch 0;            // R5
    const absent: ?u8 = parseDigit('x') catch null;      // R7
    if (fallback == 0 and absent == null) return 0;
    return 3;
}`}
  output=""
  exit={0}
/>

## Example: combined error sets

<Program
  file="combined.ara"
  code={`const AllocError = error { OutOfMemory };
const DecodeError = error { BadDigit, Empty };

const CodecError = error(AllocError, DecodeError) {
    BadMagic,
};

fn decodeOne(bytes: []const u8) DecodeError!u8 {
    if (bytes.len == 0) return error.Empty;
    return bytes[0];
}

fn decode(bytes: []const u8) CodecError!u8 {
    // R4: DecodeError is a subset of CodecError, so \`try\` accepts it.
    return try decodeOne(bytes);
}

pub fn main() u8 {
    const bytes = [5];
    const v = decode(bytes[0..]) catch 0;
    if (v == 5) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3019`](/docs/language-reference/diagnostics) | `try` on a value that is not an error union, or inside a function that returns no error union | Use `try` only on `E!T` values, in a function that returns `E2!U` |
| [`A3009`](/docs/language-reference/diagnostics) | The operand's error set is not a subset of the function's set | Add the case to the function's set, or handle it with `catch` |

<CompilerSays
  file="bad.ara"
  code={`pub fn main() u8 {
    return try 42;
}`}
  mark={2}
  error="A3019"
  message="try requires an error union"
  at="bad.ara:2:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/orelse">orelse</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/defer">defer / errdefer</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/switch">switch</RelatedLink>
</Related>
