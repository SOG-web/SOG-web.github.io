---
title: return
description: Leave the current function, giving back a value if the function has one.
sidebar:
  label: return
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
return;
return expression;
return error.Name;
return (a, b);
```

## Rules

<Rules>
  <Rule n="R1">`return value;` ends the function and gives `value` to the caller. The value must have the declared result type.</Rule>
  <Rule n="R2">`return;` is for functions that return `void`.</Rule>
  <Rule n="R3">A function does not return its last expression. A non-`void` function must reach a `return` (or `unreachable`, a `noreturn` call, or an endless `loop`) on every path. Otherwise it is **A3068**.</Rule>
  <Rule n="R4">In a function returning an error union `E!T`, `return value;` succeeds and `return error.Case;` fails. The case must belong to `E`.</Rule>
  <Rule n="R5">A function whose result is a pack returns one tuple: `return (a, b);`. The unpunctuated `return a, b;` means the same, and the arity and types must match the declared pack.</Rule>
  <Rule n="R6">Pending [`defer`](/docs/language-reference/keywords/defer) cleanups run after the return value is computed and before control reaches the caller.</Rule>
  <Rule n="R7">`return` is also valid as the fallback of [`orelse`](/docs/language-reference/keywords/orelse) and `catch`, and as the body of a [`guard`](/docs/language-reference/keywords/guard) else branch.</Rule>
</Rules>

## Example: every path returns

<Program
  file="ret.ara"
  code={`const MathError = error { DivideByZero };

fn divide(a: u8, b: u8) MathError!u8 {
    if (b == 0) return error.DivideByZero;   // R4: failing return
    return a / b;                            // R4: successful return
}

fn sign(n: i32) u8 {
    if (n < 0) return 1;
    if (n == 0) return 2;
    return 3;                                // R3: no path falls off the end
}

fn log(value: u8) void {
    if (value == 0) return;                  // R2
}

pub fn main() u8 {
    log(0);
    const q = divide(84, 2) catch return 1;
    const z = divide(1, 0) catch 7;
    if (q == 42 and z == 7 and sign(-1) == 1 and sign(5) == 3) return 0;
    return 2;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3068`](/docs/language-reference/diagnostics) | A function with a result can reach the end of its body without returning | Return a value on every path |
| [`A3009`](/docs/language-reference/diagnostics) | The returned value does not match the declared result type, or a pack return has the wrong arity | Convert the value, or fix the signature |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics-functions">Functions</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/defer">defer / errdefer</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/try">try / catch</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/guard">guard</RelatedLink>
</Related>
