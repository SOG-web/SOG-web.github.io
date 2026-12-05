---
title: Type Extensions
description: Extending types with new methods via inherent and trait-bounded extend blocks.
sidebar:
  label: Extensions
---

<ChapterHeader part="Part III · Abstraction" minutes={6} needs="Structs & methods" needsHref="/docs/guide/structs-and-methods" />

An `extend` block adds methods to a type that already exists. The type can come from your own package, another package, or the standard library. You do not edit its struct, and you do not inherit from it.

<Objectives>
  <li>add methods to a struct with `extend`</li>
  <li>add methods to every type that implements an interface</li>
  <li>explain why methods in an `extend` block are never `pub`</li>
</Objectives>

<ComingFrom
  rust="An `extend` block plays the role of an inherent `impl Type { ... }` that you can write in a different module from the type. Trait-bounded extensions are close to Rust's extension traits, but there is no separate trait to name and import."
  zig="Zig attaches no methods to a type outside the type, so you write a free function and pass the value. `extend` lets you call the same code as a method, `c.increment()`, without changing the struct."
  cpp="`extend` is like adding member functions to a class you do not own. It is not inheritance, and the struct layout does not change. Visibility follows the type, so the methods are never marked `pub` one by one."
/>

## Inherent Struct Extensions

Write `extend` followed by the type, then the methods. `extend <Type> { }` takes the type directly. Do not write the `struct` keyword:

<Program
  file="counter_ext.ara"
  code={`const Counter = struct {
    value: u32,
};

extend Counter {
    fn increment(self: *Counter) void {
        self.value = self.value + 1;
    }

    fn reset(self: *Counter) void {
        self.value = 0;
    }
}

fn main() u8 {
    var c: Counter = .{ .value = 10 };
    c.increment();
    return @truncate(u8, c.value);
}`}
  exit={11}
  note="Call the extended methods with normal method syntax. The counter goes from 10 to 11."
/>

The methods in an `extend` block are never `pub` on their own. Their visibility follows the type that is extended. Marking one `pub` is an error:

<CompilerSays
  code={`const Counter = struct {
    value: u32,
};

extend Counter {
    pub fn increment(self: *Counter) void {
        self.value = self.value + 1;
    }
}

fn main() u8 {
    var c: Counter = .{ .value = 10 };
    c.increment();
    return @truncate(u8, c.value);
}`}
  mark={6}
  error="A4008"
  message="public declaration exposes a private struct"
  help="make the referenced item public or keep the containing declaration private"
  at="main.ara:6:12"
/>

Remove `pub` from the method. Its visibility then follows `Counter`.

---

## Trait-Bounded Generic Extensions

Attach utility methods to **any** type that satisfies a constraint. The binder `T: Readable` names the set of types, and the methods use `T` for the receiver:

<Program
  file="readable_ext.ara"
  code={`const Readable = interface {
    fn read(self: *const Self) u8;
};

extend T: Readable {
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

fn main() u8 {
    const s: Sensor = .{ .level = 21 };
    if (s.is_even()) {
        return 1;
    }
    return s.doubled();
}`}
  exit={42}
  note="Sensor implements Readable, so it gains doubled() and is_even() without any change to its struct. 21 is odd, so the program returns doubled(), 42."
/>

Any struct that implements `Readable` gets `doubled()` and `is_even()` automatically. You do not write a separate impl for each extension.

<Recap>
- `extend Type { ... }` adds methods to an existing type. It does not change the struct, and it is not inheritance.
- Methods inside `extend` are never `pub` individually. Their visibility follows the type.
- `extend T: Interface { ... }` adds methods to every type that implements the interface.
</Recap>

<QuickCheck
  question="You want `c.increment()` on a Counter that another package defines. Which change works, without editing the Counter definition?"
  options={[
    "Add `open` to the Counter struct",
    "*Write an extend block for Counter that declares increment",
    "Write `pub fn increment` inside an extend block"
  ]}
  explain="extend adds methods to a type you did not write, and the struct stays as it is. The methods are not marked pub; visibility follows the type."
  hint="The third option is the mistake shown above. It gives A4008."
/>

<NextUp prev="Closures & callables" prevHref="/docs/guide/closures-and-callables" next="Compile time" nextHref="/docs/guide/comptime" />
