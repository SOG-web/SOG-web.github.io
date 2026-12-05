---
title: "impl"
description: Declare that a type satisfies a trait or interface, and supply its methods.
sidebar:
  label: impl
---

<RefHeader kind="Keyword · Declaration" status="language.contracts" />

## Syntax

```ara
impl Contract for Type {
    const Assoc: type = u8;          // associated type or constant, if the contract has them
    fn method(self: *const Type) u8 { ... }
}

impl Contract for T: Bound {         // blanket impl for every T that satisfies Bound
    fn method(self: *const T) u8 { ... }
}

private impl Contract for Type { ... }   // visible only in this module
```

## Rules

<Rules>
  <Rule n="R1">`impl Contract for Type` declares that `Type` satisfies `Contract`. Contract is a [`trait`](/docs/language-reference/keywords/trait) or an [`interface`](/docs/language-reference/keywords/interface). Nothing is implied by a type having matching methods, except for a public inherent witness (see the interface page).</Rule>
  <Rule n="R2">The impl must supply every required method, associated type, and associated constant. A missing method is **A3009**. Methods the contract defines with a body are inherited.</Rule>
  <Rule n="R3">A method already declared for the same contract and type is **A3011**. A second `impl Contract for Type` for the same pair is also **A3011**.</Rule>
  <Rule n="R4">The package must own the contract or the target type. An impl where it owns neither is an orphan (**A3024**).</Rule>
  <Rule n="R5">A blanket impl (`impl Contract for T: Bound`) applies to every type that satisfies the bound.</Rule>
  <Rule n="R6">When several impls apply, the most specific wins. A concrete `impl Contract for Type` beats a blanket impl. A stricter blanket (`T: A + B`) beats a looser one (`T: A`). Two unrelated overlapping blankets are rejected when the impls are declared.</Rule>
  <Rule n="R7">`private impl` is visible only in the module that declares it. Other modules do not see the witness, even if they import that module (**A3025**).</Rule>
</Rules>

## Example: blanket impl and specialization

<Program
  file="specialize.ara"
  code={`const Readable = trait {
    fn read(self: *const Self) u8;
};

const Scaled = trait {
    const Output: type;
    fn scaled(self: *const Self) u8;
};

const Sensor = struct {
    level: u8,
};

const Gauge = struct {
    level: u8,
};

impl Readable for Sensor {
    fn read(self: *const Sensor) u8 {
        return self.level;
    }
}

impl Readable for Gauge {
    fn read(self: *const Gauge) u8 {
        return self.level;
    }
}

impl Scaled for T: Readable {                 // R5: blanket
    const Output: type = u8;
    fn scaled(self: *const T) u8 {
        return self.read() * 2;
    }
}

impl Scaled for Sensor {                      // R6: more specific, wins for Sensor
    const Output: type = u8;
    fn scaled(self: *const Sensor) u8 {
        return self.read() + 1;
    }
}

pub fn main() u8 {
    const s: Sensor = .{ .level = 21 };
    const g: Gauge = .{ .level = 21 };
    if (s.scaled() != 22) return 1;           // concrete impl: 21 + 1
    if (g.scaled() != 42) return 2;           // blanket impl: 21 * 2
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The impl is missing a required method, associated type, or constant | Add the missing member |
| [`A3011`](/docs/language-reference/diagnostics) | Duplicate method, or duplicate impl for one contract and type | Keep one |
| [`A3024`](/docs/language-reference/diagnostics) | The package owns neither the contract nor the type | Move the impl to the package that owns one of them |
| [`A3025`](/docs/language-reference/diagnostics) | A `private impl` is used from another module | Use the impl inside its module |

<CompilerSays
  file="dup.ara"
  code={`const Marked = trait {
    fn mark(self: *Self) void;
};

const Item = struct {
    value: u8,
};

impl Marked for Item {
    fn mark(self: *Item) void { self.value = 1; }
}

impl Marked for Item {
    fn mark(self: *Item) void { self.value = 2; }
}

pub fn main() u8 {
    return 0;
}`}
  mark={13}
  error="A3011"
  message="duplicate implementation for contract and type"
  help="rename or remove one function declaration"
  at="dup.ara:13:1"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/interfaces">Traits and interfaces</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trait">trait</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/interface">interface and dyn</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/extend">extend</RelatedLink>
</Related>
