---
title: "virtual / override / final"
description: Declare methods that a derived struct can replace, and call them through a base pointer.
sidebar:
  label: virtual · override · final
---

<RefHeader kind="Keyword · Modifier" status="language.contracts" />

## Syntax

```ara
const Base = open struct {
    const Self = @This();
    virtual fn compute(self: *const Self) u8 { ... }
};

const Derived = struct(Base) {
    const Self = @This();
    override fn compute(self: *const Self) u8 { ... }
    // or: override final fn compute(...) -- no further overrides
};

fn run(b: *const Base) u8 { return b.compute(); }
```

## Rules

<Rules>
  <Rule n="R1">`virtual fn` is allowed only inside an `open struct`. It is declared with a body, which the derived structs inherit unless they override it.</Rule>
  <Rule n="R2">A derived struct replaces a virtual method with `override fn`. A method with the same name as an inherited virtual method but no `override` is an error: "inherited virtual method requires override" (**A3009**).</Rule>
  <Rule n="R3">`override` must match an inherited virtual method and keep its signature. A mismatch is **A3009**.</Rule>
  <Rule n="R4">`final` is written on an override (`override final fn`). It forbids any further override. Overriding a final method is **A3009**.</Rule>
  <Rule n="R5">A call through a base pointer (`*const Base`) runs the most derived override. A call through the derived type runs the same code.</Rule>
  <Rule n="R6">Bases are inherited with `struct(Base)` and must be `open` (**A3026** otherwise).</Rule>
  <Rule n="R7">A virtual method's effect row on a base is the union of its overrides, clipped to the base declaration's `@effects(...)` ceiling. Every override is checked against it.</Rule>
  <Rule n="R8">A `drop fn` may not call a virtual method on its receiver.</Rule>
</Rules>

## Example: override through a base pointer

<Program
  file="virtual.ara"
  code={`const Base = open struct {
    const Self = @This();

    virtual fn compute(self: *const Self) u8 {
        return 20;
    }
};

const Derived = struct(Base) {
    const Self = @This();

    override final fn compute(self: *const Self) u8 {   // R2 + R4
        return 42;
    }
};

fn execute(b: *const Base) u8 {
    return b.compute();                  // R5: dispatched to Derived
}

pub fn main() u8 {
    const base: Base = .{};
    const d: Derived = .{ .Base = .{} };
    if (execute(&base) != 20) return 1;
    if (execute(&d) != 42) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | Missing `override`, overriding a final method, a signature mismatch, or `virtual` outside an `open struct` | Add `override`, drop the second override, or fix the signature |
| [`A3026`](/docs/language-reference/diagnostics) | Base struct is not `open` | Declare the base `open` |
| [`A4010`](/docs/language-reference/diagnostics) | An override does more than the base ceiling allows | Narrow the override or widen the ceiling |

<CompilerSays
  file="missing_override.ara"
  code={`const Base = open struct {
    const Self = @This();
    virtual fn value(self: *const Self) u8 {
        return 1;
    }
};

const Derived = struct(Base) {
    const Self = @This();
    fn value(self: *const Self) u8 {
        return 2;
    }
};

pub fn main() u8 {
    return 0;
}`}
  mark={8}
  error="A3009"
  message="inherited virtual method requires override"
  help="make both sides use the same type or apply an explicit conversion"
  at="missing_override.ara:8:7"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/generics-and-inheritance">Generics and inheritance</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/struct">struct</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/effects">@effects</RelatedLink>
</Related>
