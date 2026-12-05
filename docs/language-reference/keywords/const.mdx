---
title: "const / var"
description: Bind a name to a value that cannot change (const) or can change (var).
sidebar:
  label: const · var
---

<RefHeader kind="Keyword · Declaration" status="language.final-syntax" />

## Syntax

```ara
const name = expr;
const name: Type = expr;
var name: Type = expr;
var name: Type = undefined;

const (a, b) = pair;                // pattern binders: statement position only
const a, b = pair;                  // same binding, parentheses omitted
const _, last = pair;               // `_` skips a position
const .{ .x = x, .y = y } = point;  // struct pattern

pub const LIMIT: u32 = 100;         // module scope
var counter: u32 = 0;               // module-scope global
```

## Rules

<Rules>
  <Rule n="R1">`const` binds a name that cannot be assigned again. `var` binds a name that can. Assigning to a `const` is **A3008**.</Rule>
  <Rule n="R2">The type annotation is optional when the initializer fixes the type: `var total = base;` has the type of `base`.</Rule>
  <Rule n="R3">At module scope, `const` declares a compile-time constant. It is private to its module unless it is written `pub const`.</Rule>
  <Rule n="R4">A module-scope `var` is a real mutable global. Its initializer must be a compile-time constant, and its type must be an integer, float, or bool. Prefix it with `threadlocal` to give each thread its own copy.</Rule>
  <Rule n="R5">A statement-position binding may take a pattern: a tuple, a nested tuple, or a struct pattern. Every position is bound or skipped with `_`, so a pattern never fails to match.</Rule>
  <Rule n="R6">Mutability belongs to the whole binding. A binder list uses one keyword, and `const a, var b = value;` is rejected. `araba fmt` writes the keyword once.</Rule>
  <Rule n="R7">The pattern forms are statement-position only. A tuple pattern or binder list at module scope is a parse error.</Rule>
  <Rule n="R8">`var x: T = undefined;` reserves storage without an initial value. Assign it before you read it.</Rule>
</Rules>

## Example: constants, variables, and patterns

<Program
  file="bindings.ara"
  code={`pub const limit: u32 = 40;  // R3: a module-scope constant
var calls: u32 = 0;         // R4: a real global with a constant initializer

fn bump() void {
    calls = calls + 1;
}

fn pair() (u32, u32) {
    return (1, 2);
}

pub fn main() u8 {
    const base: u32 = limit;
    var total = base;        // R2: the type comes from base
    bump();
    bump();
    total = total + calls;   // R1: var may be reassigned
    const (a, b) = pair();   // R5: tuple pattern
    const _, last = pair();  // R5 + R6: one keyword, one skipped position
    if (total != 42) return 1;
    if (a + b != 3) return 2;
    if (last != 2) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3008`](/docs/language-reference/diagnostics) | Assignment to a `const` binding | Declare the binding with `var` |
| [`A3006`](/docs/language-reference/diagnostics) | Name is not declared in this scope | Declare it or correct the spelling |

<CompilerSays
  file="bad.ara"
  code={`pub fn main() u8 {
    const answer = 40;
    answer = 42;
    return answer;
}`}
  mark={3}
  error="A3008"
  message="cannot assign to a read-only value"
  help="declare the binding with `var` if mutation is intended"
  at="bad.ara:3:5"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics">Values and types</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/pattern-matching">Pattern matching</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/pub">pub and private</RelatedLink>
</Related>
