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

const { a, b } = pair;              // unified destructuring (OLA-2796): positional for tuples
const { _, last } = pair;           // `_` skips a position
const { x, y } = point;             // struct pattern: binds by field name
const { x, y: height, .. } = point; // rename + ignore the remaining fields

pub const total = (v: i32) i32 { return v; }  // optional const spelling of an fn declaration

pub const LIMIT: u32 = 100;         // module scope
var counter: u32 = 0;               // module-scope global
```

## Rules

<Rules>
  <Rule n="R1">`const` binds a name that cannot be assigned again. `var` binds a name that can. Assigning to a `const` is **A3008**.</Rule>
  <Rule n="R2">The type annotation is optional when the initializer fixes the type: `var total = base;` has the type of `base`.</Rule>
  <Rule n="R3">At module scope, `const` declares a compile-time constant. It is private to its module unless it is written `pub const`.</Rule>
  <Rule n="R4">A module-scope `var` is a real mutable global. Its initializer must be a compile-time constant, and its type must be an integer, float, or bool. Prefix it with `threadlocal` to give each thread its own copy.</Rule>
  <Rule n="R5">A statement-position binding may take the unified `{ ... }` pattern (OLA-2796): positional for tuples and fixed-size arrays, by field name for structs (shorthand, rename, nested patterns). Every struct field must be named unless the pattern ends with `..`; `_` skips a position, so a pattern never fails to match.</Rule>
  <Rule n="R6">Mutability belongs to the binding: `var { a, b }` makes every name mutable, and a single `var` entry (`{ var a, b }`) binds just that name mutable.</Rule>
  <Rule n="R7">The pattern form is statement-position only. A `{ ... }` pattern at module scope is a parse error.</Rule>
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
    const { a, b } = pair();          // R5: tuple pattern
    const { _, last } = pair();       // R5: one skipped position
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
