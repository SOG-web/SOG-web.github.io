---
title: "type"
description: The type of types. Use it for compile-time parameters, inline binders, and bound sets.
sidebar:
  label: type
---

<RefHeader kind="Keyword · Declaration" status="language.generics" />

## Syntax

```ara
fn Pair(comptime T: type, comptime U: type) type { ... }   // factory returns a type

fn swap(a: *T: type, b: *T) void { ... }                   // inline binder: any type
fn largest(a: T: Ordered, b: T) T { ... }                  // inline binder: must satisfy Ordered
fn render(v: *const T: Drawable + Split) void { ... }      // both bounds

const Renderable = type<Drawable, Split>;                  // reusable bound set
fn render2(v: *const T: Renderable) void { ... }
```

## Rules

<Rules>
  <Rule n="R1">`type` is the type of types. A `comptime T: type` parameter receives a type when the function is called, and a function that returns `type` is a type factory.</Rule>
  <Rule n="R2">An inline binder `a: T: type` introduces `T` at its first occurrence in the declaration. Every later `T` is the same type. Introducing it again is **A3062**. Reusing the name of a visible type is **A3063**.</Rule>
  <Rule n="R3">`T: Constraint` requires `T` to satisfy a trait, interface, or constraint set. Bounds join with `+`, never with commas.</Rule>
  <Rule n="R4">`type<A, B>` is a constraint value: a reusable set of bounds. It can be named with `const` and used as a bound, but it is not a runtime value. Writing `const v = type<A>;` and using `v` is rejected.</Rule>
  <Rule n="R5">A bound is always static and copied for each concrete type. Run-time erasure is never inferred. Write `dyn` for it.</Rule>
  <Rule n="R6">Generic types are applied with parentheses, as `Name(args)`. Arguments bind by position and unbound compile-time parameters are inferred. Angle-bracket application, `Name<T>`, is rejected.</Rule>
  <Rule n="R7">A type factory runs on a bounded compile-time interpreter. A factory that loops or recurses too long stops at its budget (**A3041**). It cannot perform I/O or read the clock (**A3040**).</Rule>
</Rules>

## Example: binders and bound sets

<Program
  file="binders.ara"
  code={`const Resettable = trait {
    fn reset(self: *Self) void;
};

const Printable = trait {
    fn label(self: *const Self) u8;
};

const Counter = struct {
    value: u8,
};

impl Resettable for Counter {
    fn reset(self: *Counter) void {
        self.value = 0;
    }
}

impl Printable for Counter {
    fn label(self: *const Counter) u8 {
        return self.value;
    }
}

fn swap(a: *T: type, b: *T) void {                    // R2
    const temp = a.*;
    a.* = b.*;
    b.* = temp;
}

fn process(item: *T: Resettable + Printable) u8 {     // R3
    item.reset();
    return item.label() + 42;
}

const Processable = type<Resettable, Printable>;      // R4

fn processReusable(item: *T: Processable) u8 {
    item.reset();
    return item.label() + 1;
}

pub fn main() u8 {
    var x: u8 = 1;
    var y: u8 = 2;
    swap(&x, &y);
    if (x != 2) return 1;

    var c: Counter = .{ .value = 9 };
    if (process(&c) != 42) return 2;
    c.value = 9;
    if (processReusable(&c) != 1) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3062`](/docs/language-reference/diagnostics) | The same type binder is introduced twice in one declaration | Introduce `T` once, then refer to it by name |
| [`A3063`](/docs/language-reference/diagnostics) | A binder shadows a visible type name | Pick a different binder name |
| [`A3046`](/docs/language-reference/diagnostics) | Invalid layout passed to a type builder (`reflect.Struct`, ...) | Fix the name or field list |
| [`A3041`](/docs/language-reference/diagnostics) | Compile-time evaluation exceeded its limit | Reduce the work or simplify the factory |

<CompilerSays
  file="rebound.ara"
  code={`fn rebound(a: T: type, b: T: type) T {
    return a;
}

pub fn main() u8 {
    return 0;
}`}
  mark={1}
  error="A3062"
  message="duplicate type binder 'T'"
  help="introduce the binder once with `T: Constraint` (or one `comptime T: ...`) and refer to it by bare name afterward"
  at="rebound.ara:1:27"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/generics-and-inheritance">Generics and inheritance</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/comptime">Compile-time execution</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trait">trait</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/fn">fn</RelatedLink>
</Related>
