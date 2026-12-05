---
title: comptime
description: Run code, pick branches, and unroll loops while the program is built.
sidebar:
  label: comptime
---

<RefHeader kind="Keyword · Modifier" status="language.compile-time" />

## Syntax

```ara
fn scale(comptime factor: u8, value: u8) u8 { ... }
fn Pair(comptime T: type) type { return struct { ... }; }

comptime if (condition) { ... } else { ... }
comptime for (items) |item| { ... }
comptime { statements }
```

## Rules

<Rules>
  <Rule n="R1">A `comptime` parameter must receive a value the compiler knows before it builds the program: a literal, a `comptime` binding, or a call whose arguments are all known. A runtime variable is **A3042**, even if you never change it.</Rule>
  <Rule n="R2">Each distinct comptime argument produces its own copy of the function or type. `Pair(u8)` and `Pair(i64)` are different types.</Rule>
  <Rule n="R3">`fn Name(comptime T: type) type` is a type factory. It returns a struct that can use `T`, and `const Self = @This();` names the struct being built.</Rule>
  <Rule n="R4">`comptime if` picks a branch while the program is built. The branch not taken is removed *before* its names, imports, and types are resolved, so it may mention things that do not exist. It is a statement-position form, not a conditional declaration at container scope.</Rule>
  <Rule n="R5">`comptime for` unrolls its loop. The iterable and the loop variable are known at build time, but the body is ordinary code and may read runtime values.</Rule>
  <Rule n="R6">`comptime { ... }` runs a block at build time.</Rule>
  <Rule n="R7">Compile-time evaluation is bounded. Exceeding a step or memory budget is **A3041**, and a side effect that cannot run at build time is **A3040**.</Rule>
  <Rule n="R8">`@compileError("message")` stops the build with your message (**A3043**). Use it for a check the language cannot express directly.</Rule>
</Rules>

## Example: parameter, branch, and unrolled loop

<Program
  file="comptime.ara"
  code={`fn scale(comptime factor: u8, value: u8) u8 {
    return value * factor;               // R1: factor is fixed at build time
}

fn Pair(comptime T: type) type {         // R3
    return struct {
        const Self = @This();

        first: T,
        second: T,

        fn sum(self: *const Self) T {
            return self.first + self.second;
        }
    };
}

fn pick() u8 {
    comptime if (@sizeOf(u32) == 8) {    // R4: this branch is removed unread
        return notDefinedAnywhere();
    } else {
        return 3;
    }
}

pub fn main() u8 {
    if (scale(2, 20) != 40) return 1;

    const pair = Pair(u8){ .first = 20, .second = 22 };
    if (pair.sum() != 42) return 2;

    var total: u8 = 0;
    comptime for (0..4) |i| {            // R5: unrolled into four additions
        total = total + @truncate(u8, i);
    }
    if (total != 6) return 3;

    if (pick() != 3) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3042`](/docs/language-reference/diagnostics) | A comptime parameter received a runtime value | Pass a literal or a comptime binding |
| [`A3041`](/docs/language-reference/diagnostics) | Compile-time evaluation exhausted a limit | Simplify the computation or break it up |
| [`A3040`](/docs/language-reference/diagnostics) | A compile-time call had a side effect | Move the effect to runtime code |
| [`A3043`](/docs/language-reference/diagnostics) | `@compileError` fired | Fix the condition that triggered it |

<CompilerSays
  file="bad.ara"
  code={`fn scale(comptime factor: u8, value: u8) u8 {
    return value * factor;
}

pub fn main() u8 {
    var n: u8 = 2;
    return scale(n, 20);
}`}
  mark={7}
  error="A3042"
  message="comptime parameter requires a compile-time argument"
  help="use a literal, a comptime binding, or a call whose arguments are all compile-time known"
  at="bad.ara:7:18"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/comptime">Compile-time evaluation</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/for">for</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/if">if / else</RelatedLink>
</Related>
