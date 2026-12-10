---
title: "Function types"
description: The type of a function value, including parameter passing modes.
sidebar:
  label: Function types
---

<RefHeader kind="Type · Composite" />

## Syntax

```ara
fn(A, B) R                   // function type
fn(mut A) void               // exclusive borrow parameter
fn(move A) void              // owning parameter
export(.c) fn(c_int) c_int   // C calling convention

const f: fn(i32, i32) i32 = scale;
|x: i32| x + 1               // closure literal
```

## Rules

<Rules>
  <Rule n="R1">`fn(P1, P2) R` is the type of a function that takes parameters of types `P1`, `P2` and returns `R`. A named function converts to it.</Rule>
  <Rule n="R2">A parameter mode goes before the parameter type. An unmarked parameter is a read-only borrow, `mut` is an exclusive borrow, and `move` takes ownership.</Rule>
  <Rule n="R3">Modes are part of the type's identity. `fn(move A) void` and `fn(A) void` are different types, and neither substitutes for the other.</Rule>
  <Rule n="R4">A call through a function value uses the modes of its type. Passing `move x` to a borrowing parameter is **A3066**. Passing `x` to a `move` parameter that owns a resource is **A3022**.</Rule>
  <Rule n="R5">The call site repeats the mode: `step(mut c)`, `consume(move g)`.</Rule>
  <Rule n="R6">Default argument values do not travel with a function value. A call through `fn(i32, i32) i32` must pass every argument.</Rule>
  <Rule n="R7">A closure that captures nothing converts to a plain `fn(...)` value. A closure that captures state does not. A captureless closure literal may also initialize a top-level `const` (including a struct-associated `const`): it desugars to a synthetic function and the constant aliases it, so the name calls directly and passes as a `fn(...)` value like a named function. A top-level closure that captures a local is rejected (there is no local to capture).</Rule>
  <Rule n="R8">A `noreturn` result type marks a function that never returns. `void` marks one that returns nothing.</Rule>
  <Rule n="R9">An `export(.c) fn(...)` type has no source modes. Its boundary is the C ABI, so modes are ignored in its identity and at call sites.</Rule>
</Rules>

## Example: function values and modes

<Program
  file="fn_types.ara"
  code={`const Counter = struct {
    n: i32,
};

fn double(x: i32) i32 {
    return x * 2;
}

fn apply(f: fn(i32) i32, v: i32) i32 {
    return f(v);                             // R1
}

fn bump(c: mut Counter) void {
    c.n = c.n + 1;
}

pub fn main() u8 {
    if (apply(double, 21) != 42) return 1;   // R1

    var c: Counter = .{ .n = 1 };
    const step: fn(mut Counter) void = bump; // R2
    step(mut c);                             // R5
    step(mut c);
    if (c.n != 3) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3066`](/docs/language-reference/diagnostics) | A `move` argument given to a parameter that only borrows | Drop the `move`, or change the parameter to `move` |
| [`A3022`](/docs/language-reference/diagnostics) | A resource argument copied into an owning parameter | Write `move value` |
| [`A3009`](/docs/language-reference/diagnostics) | Argument mode or function-type mismatch | Match the mode at the call site and in the type |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics-functions">Functions</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/fn">fn</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/move">move</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/closures-and-callables">Closures and callables</RelatedLink>
</Related>
