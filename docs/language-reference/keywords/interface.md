---
title: "interface / dyn"
description: Declare a contract that is dispatched at run time, and write the erasure explicitly with dyn.
sidebar:
  label: interface · dyn
---

<RefHeader kind="Keyword · Declaration" status="language.contracts" />

## Syntax

```ara
const Speaker = interface {
    fn speak(self: *const Self) u8;

    fn doubled(self: *const Self) u8 {      // default method
        return self.speak() * 2;
    }
};

const LoudSpeaker = interface(Speaker) {    // inherits Speaker's contract
    fn volume(self: *const Self) u8;
};

fn play(s: *const dyn Speaker) u8 { ... }   // erased pointer
fn tune(s: *dyn Adjustable) u8 { ... }      // erased, mutable

dyn.cast(LoudSpeaker, s)                    // optional downcast
```

## Rules

<Rules>
  <Rule n="R1">An `interface` is a nominal contract for run-time dispatch. A call through a `dyn` pointer goes through a witness table.</Rule>
  <Rule n="R2">`dyn` is always written at the erasure site: `*const dyn Speaker`, or `*dyn Speaker` when a method mutates the receiver. A bare interface name used as a type is **A3014**, and a `dyn` passed by value is rejected.</Rule>
  <Rule n="R3">A type joins an interface with an explicit `impl Interface for Type`. See [`impl`](/docs/language-reference/keywords/impl).</Rule>
  <Rule n="R4">Methods may have default bodies. `interface(Parent)` inherits the parent's methods. One `impl` of the child supplies every method in the chain, and a second `impl` of the parent repeats them (**A3011**).</Rule>
  <Rule n="R5">`dyn.cast(Target, pointer)` returns an optional. Use `switch` to handle `some` and `null`.</Rule>
  <Rule n="R6">A public inherent method with the contract method's name and a matching signature is the witness. The `impl` may then be empty. A public inherent method with the right name but the wrong signature is an error at the inherent declaration.</Rule>
  <Rule n="R7">A bound like `T: Interface` is still static and copied per type. Only `dyn` erases.</Rule>
  <Rule n="R8">An interface method may carry `@effects(...)`. That row is carried by every `dyn` call, and each implementation is checked against it. See [`@effects`](/docs/language-reference/attributes/effects).</Rule>
</Rules>

## Example: dynamic dispatch and downcast

<Program
  file="speaker.ara"
  code={`const Speaker = interface {
    fn speak(self: *const Self) u8;

    fn doubled(self: *const Self) u8 {
        return self.speak() * 2;
    }
};

const LoudSpeaker = interface(Speaker) {     // R4
    fn volume(self: *const Self) u8;
};

const Alarm = struct {
    level: u8,
};

impl LoudSpeaker for Alarm {                 // R3 + R4: supplies speak and volume
    fn speak(self: *const Alarm) u8 { return self.level; }
    fn volume(self: *const Alarm) u8 { return 11; }
}

fn play(speaker: *const dyn Speaker) u8 {    // R2
    return speaker.doubled();
}

fn test_cast(speaker: *const dyn Speaker) u8 {
    switch (dyn.cast(LoudSpeaker, speaker)) {   // R5
        some => |loud| {
            return loud.volume();
        },
        null => {
            return 0;
        },
    }
}

pub fn main() u8 {
    const a: Alarm = .{ .level = 10 };
    if (play(&a) != 20) return 1;
    if (test_cast(&a) != 11) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3014`](/docs/language-reference/diagnostics) | An interface name used where a type is needed, without `dyn` | Write `*const dyn Name` |
| [`A3009`](/docs/language-reference/diagnostics) | A type does not implement the requested interface, or the impl is missing a method | Add the `impl` or the method |
| [`A3011`](/docs/language-reference/diagnostics) | The same method declared twice for one type | Keep one declaration |

<CompilerSays
  file="nodyn.ara"
  code={`const Speaker = interface {
    fn speak(self: *const Self) u8;
};

const Alarm = struct {
    level: u8,
};

impl Speaker for Alarm {
    fn speak(self: *const Alarm) u8 { return self.level; }
}

fn play(speaker: *const Speaker) u8 {
    return speaker.speak();
}

pub fn main() u8 {
    const a: Alarm = .{ .level = 42 };
    return play(&a);
}`}
  mark={13}
  error="A3014"
  message="unknown or unsupported type"
  help="declare the type or use a type supported by the bootstrap compiler"
  at="nodyn.ara:13:25"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/interfaces">Traits and interfaces</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trait">trait</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/impl">impl</RelatedLink>
</Related>
