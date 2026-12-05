---
title: "extend"
description: Add methods to an existing type, or to every type that satisfies a contract.
sidebar:
  label: extend
---

<RefHeader kind="Keyword · Declaration" status="language.contracts" />

## Syntax

```ara
extend Counter {
    fn increment(self: *Counter) void { ... }
}

extend T: Readable {                 // every type that implements Readable
    fn doubled(self: *const T) u8 { ... }
}
```

## Rules

<Rules>
  <Rule n="R1">`extend Type { ... }` adds inherent methods to a type that already exists. Write the type directly: no `struct` keyword.</Rule>
  <Rule n="R2">The type may come from your package, another package, or the standard library. The struct itself does not change, and the layout does not change. It is not inheritance.</Rule>
  <Rule n="R3">`extend T: Interface { ... }` adds the methods to every type that implements the contract. The binder names the receiver type inside the block.</Rule>
  <Rule n="R4">Methods in an `extend` block are never marked `pub` one by one. Their visibility follows the extended type. Writing `pub` on one is an error.</Rule>
  <Rule n="R5">Extension methods are called with ordinary method syntax: `c.increment()`.</Rule>
  <Rule n="R6">Two inherent methods with the same name on one type are a duplicate declaration (**A3011**).</Rule>
</Rules>

## Example: inherent and bounded extensions

<Program
  file="extensions.ara"
  code={`const Counter = struct {
    value: u32,
};

extend Counter {                       // R1
    fn increment(self: *Counter) void {
        self.value = self.value + 1;
    }

    fn reset(self: *Counter) void {
        self.value = 0;
    }
}

const Readable = interface {
    fn read(self: *const Self) u8;
};

extend T: Readable {                   // R3
    fn doubled(self: *const T) u8 {
        return self.read() * 2;
    }

    fn is_even(self: *const T) bool {
        return self.read() % 2 == 0;
    }
}

const Sensor = struct {
    level: u8,
};

impl Readable for Sensor {
    fn read(self: *const Sensor) u8 {
        return self.level;
    }
}

pub fn main() u8 {
    var c: Counter = .{ .value = 10 };
    c.increment();                     // R5
    if (c.value != 11) return 1;
    c.reset();
    if (c.value != 0) return 2;

    const s: Sensor = .{ .level = 21 };
    if (s.is_even()) return 3;         // 21 is odd
    if (s.doubled() != 42) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A4008`](/docs/language-reference/diagnostics) | A method inside `extend` is marked `pub` | Remove `pub`; visibility follows the type |
| [`A3011`](/docs/language-reference/diagnostics) | Duplicate method name on one type | Rename or remove one |

<CompilerSays
  file="pubext.ara"
  code={`const Counter = struct {
    value: u32,
};

extend Counter {
    pub fn increment(self: *Counter) void {
        self.value = self.value + 1;
    }
}

pub fn main() u8 {
    var c: Counter = .{ .value = 10 };
    c.increment();
    return 0;
}`}
  mark={6}
  error="A4008"
  message="public declaration exposes a private struct"
  help="make the referenced item public or keep the containing declaration private"
  at="pubext.ara:6:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/extensions">Type extensions</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/impl">impl</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/pub">pub and private</RelatedLink>
</Related>
