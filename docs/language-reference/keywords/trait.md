---
title: "trait"
description: Declare a compile-time contract that generic functions can require of a type.
sidebar:
  label: trait
---

<RefHeader kind="Keyword · Declaration" status="language.contracts" />

## Syntax

```ara
const Resettable = trait {
    const Value: type;               // associated type
    const DEFAULT: Self.Value;       // associated constant

    fn reset(self: *Self) void;      // required method
    fn get(self: *const Self) Self.Value;

    fn is_default(self: *const Self) bool {   // default method
        return self.get() == Self.DEFAULT;
    }
};

fn show(item: *const T: Resettable) u8 { ... }   // static bound
```

## Rules

<Rules>
  <Rule n="R1">A `trait` is a static contract. It is resolved at compile time, and a function with a trait bound is copied for each concrete type. There is no run-time dispatch. For dispatch at run time, use an [`interface`](/docs/language-reference/keywords/interface).</Rule>
  <Rule n="R2">Inside a trait, `Self` means the implementing type. A method without a body is required. A method with a body is a default that every impl inherits.</Rule>
  <Rule n="R3">A trait may declare associated types (`const Value: type;`) and constants (`const DEFAULT: Self.Value;`). An impl that leaves a required one out is rejected. A constant with a default may be omitted.</Rule>
  <Rule n="R4">A type satisfies a trait through an `impl Trait for Type { ... }` declaration. See [`impl`](/docs/language-reference/keywords/impl).</Rule>
  <Rule n="R5">A bound is written on a parameter: `T: Trait`. Several bounds join with `+`, not commas. A reusable set is a constraint value, `type<A, B>`.</Rule>
  <Rule n="R6">A bound never erases a type. Erasure is always spelled `dyn`, and only an `interface` can be erased.</Rule>
  <Rule n="R7">An associated constant is read by its impl's qualified name (`Counter.DEFAULT`), as `Self.DEFAULT`, or by its bare name inside an `impl` or `extend` body for that type. A trait default method reads it as `Self.DEFAULT`. Associated constants are ordinary compile-time constants: any constant expression works (integers, `bool`, floats, strings, enum cases, references to other constants).</Rule>
</Rules>

## Example: a trait with a default method

<Program
  file="resettable.ara"
  code={`const Resettable = trait {
    const Value: type;
    const DEFAULT: Self.Value;

    fn reset(self: *Self) void;
    fn get(self: *const Self) Self.Value;

    fn reset_and_get(self: *Self) Self.Value {   // R2: default method
        self.reset();
        return self.get();
    }

    fn is_default(self: *const Self) bool {
        return self.get() == Self.DEFAULT;       // R7
    }
};

const Counter = struct {
    value: u8,
};

impl Resettable for Counter {                    // R4
    const Value: type = u8;
    const DEFAULT: u8 = 0;

    fn reset(self: *Counter) void {
        self.value = 0;
    }

    fn get(self: *const Counter) u8 {
        return self.value;
    }
}

pub fn main() u8 {
    var c: Counter = .{ .value = 9 };
    if (c.is_default()) return 1;
    if (c.reset_and_get() != 0) return 2;
    if (!c.is_default()) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: a static bound

<Program
  file="bound.ara"
  code={`const Printable = trait {
    fn label(self: *const Self) u8;
};

const Counter = struct {
    value: u8,
};

impl Printable for Counter {
    fn label(self: *const Counter) u8 {
        return self.value;
    }
}

fn show(item: *const T: Printable) u8 {   // R5: T must satisfy Printable
    return item.label();
}

pub fn main() u8 {
    const c: Counter = .{ .value = 7 };
    if (show(&c) != 7) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | An impl is missing a required method, associated type, or constant; or a type does not satisfy a bound | Supply the missing member, or add the `impl` |
| [`A3006`](/docs/language-reference/diagnostics) | Unknown identifier | Check the spelling, or declare the name in this scope |
| [`A3062`](/docs/language-reference/diagnostics) | The same type binder introduced twice in one declaration | Introduce `T` once and refer to it by name |

<CompilerSays
  file="assoc.ara"
  code={`const Resettable = trait {
    const Value: type;
    const DEFAULT: Self.Value;

    fn reset(self: *Self) void;
    fn get(self: *const Self) Self.Value;
};

const Counter = struct {
    value: u8,
};

impl Resettable for Counter {
    const Value: type = u8;
    const DEFAULT: u8 = 0;

    fn reset(self: *Counter) void {
        self.value = MISSING_VALUE;
    }

    fn get(self: *const Counter) u8 {
        return self.value;
    }
}

pub fn main() u8 {
    return 0;
}`}
  mark={18}
  error="A3006"
  message="unknown identifier"
  help="declare the name in this scope or correct its spelling"
  at="assoc.ara:18:22"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/interfaces">Traits and interfaces</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/impl">impl</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/interface">interface and dyn</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/type">type</RelatedLink>
</Related>
