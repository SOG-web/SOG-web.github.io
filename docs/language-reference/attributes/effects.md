---
title: "@effects(...)"
description: State what a function is allowed to do, and have the compiler check it.
sidebar:
  label: "@effects(...)"
---

<RefHeader kind="Attribute · Function" />

For the full model, see the [effects reference](/docs/language-reference/effects).

## Syntax

```ara
@effects(pure)                        // no effects at all
@effects(alloc, panic)                // a ceiling: may allocate and panic, nothing else
@effects(no_alloc, no_io, no_panic)   // absence guarantees
fn name(...) R { ... }
```

## Rules

<Rules>
  <Rule n="R1">`@effects(...)` is optional. Every function gets an inferred effect row whether or not you write it. Writing it adds a check, and rows you write are advisory metadata, not part of the function type.</Rule>
  <Rule n="R2">The effects are `alloc`, `free`, `io`, `panic`, `async`, `block`, `atomic`, `unsafe`, and `nondet`. `pure` is the empty row.</Rule>
  <Rule n="R3">A positive entry (`alloc`, `io`) is part of a ceiling: the function may do those and nothing else. A `no_*` entry guarantees an effect is absent. A declaration may combine them.</Rule>
  <Rule n="R4">The compiler checks the body against the declaration, including calls reached directly, indirectly, through `dyn`, and through virtual methods. A body that performs an effect the declaration forbids is **A4010**.</Rule>
  <Rule n="R5">An unknown effect name or an empty list is **A4012**. A repeated or contradictory entry is **A4013**.</Rule>
  <Rule n="R6">The attribute applies only to functions. On anything else it is **A4014**.</Rule>
  <Rule n="R7">On an `export(.c)` function, a ceiling that still permits `alloc` or `panic` is rejected with **A4010**, even if the body never does either. Write `no_alloc` and `no_panic`.</Rule>
  <Rule n="R8">A restricted context, such as comptime or a pure initializer, rejects a call that crosses its ceiling (**A4011**).</Rule>
</Rules>

## Example: a pure helper called from a pure function

<Program
  file="pure.ara"
  code={`@effects(pure)
fn add(a: u32, b: u32) u32 {
    return a +% b;                 // wrapping add: cannot trap
}

@effects(pure)
fn twice(x: u32) u32 {
    return add(x, x);              // R4: a pure caller may call only pure code
}

@effects(no_alloc, no_io, no_panic)
fn tick(state: *u32) void {
    state.* = add(state.*, 1);
}

pub fn main() u8 {
    var state: u32 = 41;
    tick(&state);
    if (state != 42) return 1;
    if (twice(21) != 42) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A4010`](/docs/language-reference/diagnostics) | The body performs an effect the declared ceiling forbids | Remove the call, pass a buffer or allocator in, or widen the ceiling |
| [`A4011`](/docs/language-reference/diagnostics) | A restricted context calls across an effect ceiling | Call only code allowed in that context |
| [`A4012`](/docs/language-reference/diagnostics) | Unknown or empty effect row | Use an effect from the 1.0 set, or `pure` |
| [`A4013`](/docs/language-reference/diagnostics) | Repeated or contradictory entries | Keep one consistent set |
| [`A4014`](/docs/language-reference/diagnostics) | `@effects` placed on something that is not a function | Attach it to a function declaration |

<CompilerSays
  file="misplaced.ara"
  code={`@effects(pure)
const limit: u32 = 10;

pub fn main() u8 {
    return 0;
}`}
  mark={1}
  error="A4014"
  message="`@effects(...)` applies only to functions"
  help="attach `@effects(...)` to a function declaration"
  at="misplaced.ara:1:1"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/language-reference/effects">Effects and capabilities</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/effects">Effects guide</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/virtual">virtual, override, final</RelatedLink>
</Related>
