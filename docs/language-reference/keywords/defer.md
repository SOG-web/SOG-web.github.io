---
title: "defer / errdefer"
description: Schedule a cleanup expression to run when the enclosing scope exits.
sidebar:
  label: defer · errdefer
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
defer expression;
defer { statements };
defer drop value;
errdefer expression;
errdefer { statements };
errdefer drop value;
```

## Rules

<Rules>
  <Rule n="R1">`defer` runs on every exit from its lexical scope: falling off the end, `return`, `break`, `continue`, or returning an error.</Rule>
  <Rule n="R2">`errdefer` runs only when the enclosing function returns an error. On a normal return it is skipped.</Rule>
  <Rule n="R3">Cleanups run in reverse order of registration (last in, first out). A cleanup only runs if execution reached its `defer` line.</Rule>
  <Rule n="R4">The expression is evaluated when the cleanup runs, not when it is registered. It sees the current values of the variables it names.</Rule>
  <Rule n="R5">A loop body is its own scope, so a `defer` inside a loop runs at the end of every iteration.</Rule>
  <Rule n="R6">A bare assignment is not a cleanup expression. Wrap it in a block, `defer { x = 0; };`, or the compiler reports **A2714**.</Rule>
  <Rule n="R7">`defer drop value;` and `errdefer drop value;` are shorthand for the block forms `defer { drop value; };` and `errdefer { drop value; };`: the value's cleanup runs exactly once at scope exit (or on the error path), never immediately. `araba fmt` canonicalizes the shorthand to the block form.</Rule>
</Rules>

## Example: error path vs normal path

<Program
  file="parse.ara"
  code={`const ParseError = error { BadDigit };

var log: u32 = 0;

fn note(id: u32) void {
    log = log * 10 + id;
}

fn parse(digit: u8) ParseError!u8 {
    defer note(1);    // R1: every exit
    errdefer note(2); // R2: only when an error is returned
    if (digit > 9) return error.BadDigit;
    return digit;
}

pub fn main() u8 {
    const ok = parse(4) catch 0;   // logs 1
    const bad = parse(12) catch 0; // logs 2, then 1 (R3)
    if (ok == 4 and bad == 0 and log == 121) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Example: order and timing

<Program
  file="order.ara"
  code={`var log: u32 = 0;

fn note(id: u32) void {
    log = log * 10 + id;
}

fn work() void {
    defer note(1);
    defer note(2);
    defer note(3);
    note(9);
}

pub fn main() u8 {
    work();
    if (log == 9321) return 0; // body first, then 3, 2, 1 (R3)
    return 1;
}`}
  output=""
  exit={0}
/>

<Program
  file="loop.ara"
  code={`var log: u32 = 0;

fn note(id: u32) void {
    log = log * 10 + id;
}

pub fn main() u8 {
    var i: u32 = 1;
    while (i <= 3) {
        defer note(i); // R4 + R5: runs at the end of each iteration, reads i then
        i = i + 1;
    }
    if (log == 234) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A2714`](/docs/language-reference/diagnostics) | Cleanup body is an assignment (`defer x = 0;`) | Wrap it in a block: `defer { x = 0; };` |

<CompilerSays
  file="bad.ara"
  code={`pub fn main() u8 {
    var x: u8 = 1;
    defer x = 0;
    return x;
}`}
  mark={3}
  error="A2714"
  message="`defer` takes an expression or block"
  help="wrap assignments in a cleanup block: `errdefer { x = 1; };`"
  at="bad.ara:3:13"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/drop">drop and drop fn</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/try">try / catch</RelatedLink>
</Related>
