---
title: "trust / unchecked"
description: Take responsibility for code the compiler cannot prove safe, and opt a pointer out of provenance checks.
sidebar:
  label: trust · unchecked
---

<RefHeader kind="Keyword · Modifier" status="language.provenance" />

## Syntax

```ara
trust { expression }
trust fn name(raw: raw *T) *T { ... }
trust impl Send for Type {}

unchecked *T
unchecked []T
```

## Rules

<Rules>
  <Rule n="R1">`trust` is an assertion: "I have checked this, and the compiler cannot". A `trust` expression or block is greppable, so a reviewer can find every one.</Rule>
  <Rule n="R2">Calling a `trust fn` needs a `trust` expression or block at the call site. Otherwise it is **A3028**.</Rule>
  <Rule n="R3">`asm` and `forget` are `trust`-only. See [`asm`](/docs/language-reference/keywords/asm).</Rule>
  <Rule n="R4">The usual use is the single adoption edge from a raw pointer to a checked one: a `trust fn` takes a `raw *T` parameter and returns a checked `*T`.</Rule>
  <Rule n="R5">`trust` does not waive ownership. A resource value still cannot be copied implicitly inside a `trust` block (**A3022**). Write `move`.</Rule>
  <Rule n="R6">Pointer builtins such as `@ptrFromInt` and `@ptrCast` are ordinary expressions, so wrapping them in `trust` is rejected (**A3028**). The raw target type (`raw *T`, `[*c]T`) is the marker, not the `trust` block.</Rule>
  <Rule n="R7">`trust impl Send for T {}` and `trust impl Sync for T {}` are the positive claims that a type is safe to share between tasks. Without `trust`, only the negative `impl !Send` is allowed.</Rule>
  <Rule n="R8">`unchecked` is a modifier on a pointer or slice type, as in `unchecked *T`. It opts that pointer out of provenance and borrow tracking, so it can be stored in a field or returned. It is not allowed on other types.</Rule>
  <Rule n="R9">A package build option, `require_unchecked`, enforces the `unchecked` spelling and reports **A5002** when a pointer type does not follow it.</Rule>
  <Rule n="R10">A `trust` expression, or a call to a `trust fn`, carries the `unsafe` effect. `@effects(pure)` rejects it.</Rule>
</Rules>

## Example: a claim at one place

<Program
  file="trust.ara"
  code={`trust fn double(x: u8) u8 {
    return x * 2;
}

const Point = struct {
    x: i32,
    y: i32,
};

fn slotOf(p: *Point) unchecked *Point {   // R8
    return p;
}

pub fn main() u8 {
    const v = trust { double(21) };       // R2: the call site names the claim
    var point = Point { .x = 7, .y = 1 };
    const escaped = slotOf(&point);
    if (v == 42 and escaped.x + escaped.y == 8) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3028`](/docs/language-reference/diagnostics) | A `trust fn` called without `trust`, `forget` or inline `asm` outside `trust`, or a pointer builtin wrapped in `trust` | Wrap the call or asm in `trust { ... }`, or drop the `trust` around the builtin and spell a raw target type |
| [`A3022`](/docs/language-reference/diagnostics) | A resource value copied inside `trust` | Use `move` |
| [`A5002`](/docs/language-reference/diagnostics) | A build with `require_unchecked` found a pointer type that is not spelled `unchecked` | Spell the type `unchecked *T` |

<CompilerSays
  file="bad.ara"
  code={`trust fn double(x: u8) u8 {
    return x * 2;
}

pub fn main() u8 {
    return double(21);
}`}
  mark={6}
  error="A3028"
  message="calling a trust fn requires a trust expression or block"
  at="bad.ara:6:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory">Pointers and memory</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/asm">asm</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/concurrency">Concurrency</RelatedLink>
</Related>
