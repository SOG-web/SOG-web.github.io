---
title: Interfaces, Traits & Polymorphism
description: Static-only trait contracts with associated types and constants, nominal dynamic interfaces (dyn), interface inheritance, witness tables, dynamic casting, and the Pod structural bound.
sidebar:
  label: Traits & interfaces
---

<ChapterHeader part="Part III · Abstraction" minutes={14} status="language.contracts" needs="Generics & inheritance" needsHref="/docs/guide/generics-and-inheritance" />

Ara has two polymorphic mechanisms, and they work at different times. A **trait** is resolved at compile time. Every function that takes a trait bound is copied for each concrete type, so there is no run-time cost. An **interface** is resolved at run time through a witness table, so one `dyn` pointer can hold any type that implements it. This page covers both, then the `Pod` bound for zero-copy views of binary data.

<Compare>
  <CompareCard title="trait" tag="compile time">
    Static contracts. Bounded functions are monomorphized, so there is no run-time dispatch. Traits can have associated types and constants.
  </CompareCard>
  <CompareCard title="interface" tone="violet" tag="run time, via dyn">
    Nominal contracts. A `*const dyn Interface` pointer dispatches through a witness table. Interfaces can inherit from other interfaces and support dynamic casts.
  </CompareCard>
</Compare>

<Objectives>
  <li>write a trait with a default method and an associated constant</li>
  <li>constrain a generic function with `+` and a reusable `type<...>` bound set</li>
  <li>call an interface through `*const dyn` and downcast it with `dyn.cast`</li>
  <li>decide whether a type qualifies for the `Pod` bound</li>
</Objectives>

<ComingFrom
  rust="Traits feel like Rust traits, with monomorphized bounds and associated types. Ara's `interface` is the closest thing to a trait object, but it is nominal: a type joins it with an explicit `impl`, and `dyn` is always written out."
  zig="Zig has no traits. Its `anytype` parameters are checked after instantiation. Ara checks the bound at the signature, so a missing method is reported where the bound is written."
  cpp="A `trait` is a concept, and an `interface` is an abstract base class with explicit `impl` blocks instead of inheritance from a vtable base. Dispatch goes through the `dyn` pointer, not through a vtable stored in the object."
/>

## 1. Static Traits (`trait`)

A trait defines a compile-time contract. A function that takes a trait bound is monomorphized, so calling it costs nothing at run time. This `Resettable` trait has an associated constant, `DEFAULT`, a required pair of methods, and a default method that other impls inherit:

<Program
  file="resettable.ara"
  code={`const Resettable = trait {
    const Value: type;
    const DEFAULT: Self.Value;

    fn reset(self: *Self) void;
    fn get(self: *const Self) Self.Value;

    fn reset_and_get(self: *Self) Self.Value {
        self.reset();
        return self.get();
    }

    fn is_default(self: *const Self) bool {
        return self.get() == Self.DEFAULT;
    }
};

const Counter = struct {
    value: u8,
};

impl Resettable for Counter {
    const Value: type = u8;
    const DEFAULT: u8 = 0;

    fn reset(self: *Counter) void {
        self.value = 0;
    }

    fn get(self: *const Counter) u8 {
        return self.value;
    }
}

fn main() u8 {
    var c: Counter = .{ .value = 9 };
    const before: u8 = if (c.is_default()) 1 else 0;
    return c.reset_and_get() + 42 + before;
}`}
  exit={42}
  note="reset_and_get resets the counter to 0 and returns 0. The default method is_default reads Self.DEFAULT. The value was 9 before reset, so before is 0."
/>

A default method can read an associated constant through `Self.DEFAULT`, as `is_default` does. Inside an `impl` body, neither `Self.DEFAULT` nor a bare `DEFAULT` resolves in this build. The impl below writes the value out instead:

<CompilerSays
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
        self.value = Self.DEFAULT;
    }

    fn get(self: *const Counter) u8 {
        return self.value;
    }
}

fn main() u8 {
    return 0;
}`}
  mark={18}
  error="A3006"
  message="unknown identifier"
  help="declare the name in this scope or correct its spelling"
  at="main.ara:18:22"
/>

## Inferred bounds and constraint values

Several bounds are written with `+`. A reusable set is a constraint value, written with `type<...>` and used as a bound:

<Program
  file="bounds.ara"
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

fn process(item: *T: Resettable + Printable) u8 {
    item.reset();
    return item.label() + 42;
}

const Processable = type<Resettable, Printable>;

fn processReusable(item: *T: Processable) u8 {
    item.reset();
    return item.label() + 1;
}

fn main() u8 {
    var c: Counter = .{ .value = 9 };
    return process(&c);
}`}
  exit={42}
  note="process resets the counter to 0, so label() is 0 and the result is 42. Multiple bounds use +, not commas."
/>

`T: Constraint` is always static. A bound never erases a type. Erasure needs an explicit `dyn` (see section 2).

## Specialization

When more than one impl applies to a type, the compiler keeps the most specific one:

- a concrete `impl Trait for Type` beats a blanket `impl Trait for T: Bound`;
- a stricter blanket (`T: A + B`) beats a looser one (`T: A`);
- two unrelated overlapping blankets are rejected when the impls are declared.

<Program
  file="specialization.ara"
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

impl Readable for Sensor {
    fn read(self: *const Sensor) u8 {
        return self.level;
    }
}

impl Scaled for T: Readable {
    const Output: type = u8;
    fn scaled(self: *const T) u8 {
        return self.read() * 2;
    }
}

impl Scaled for Sensor {
    const Output: type = u8;
    fn scaled(self: *const Sensor) u8 {
        return self.read() + 1;
    }
}

fn main() u8 {
    const s: Sensor = .{ .level = 21 };
    return s.scaled();
}`}
  exit={22}
  note="Sensor is Readable, so the blanket impl applies too. The concrete impl for Sensor wins, giving 21 + 1 = 22 instead of 42."
/>

Generic interface methods reached through `dyn` infer their type parameters from the call. Specialization and devirtualization can rewrite a proven-local receiver to a direct call. The behavior does not change. See [Details](#details).

---

## 2. Dynamic Interfaces (`interface` & `dyn`)

An interface is a nominal contract for run-time dispatch. Its methods can have default bodies. An interface can inherit from another one, which adds the inherited methods to its own contract:

<Program
  file="speaker.ara"
  code={`const Speaker = interface {
    fn speak(self: *const Self) u8;

    fn doubled(self: *const Self) u8 {
        return self.speak() * 2;
    }
};

const LoudSpeaker = interface(Speaker) {
    fn volume(self: *const Self) u8;
};

const Alarm = struct {
    level: u8,
};

impl LoudSpeaker for Alarm {
    fn speak(self: *const Alarm) u8 { return self.level; }
    fn volume(self: *const Alarm) u8 { return 11; }
}

fn play(speaker: *const dyn Speaker) u8 {
    return speaker.doubled();
}

fn test_cast(speaker: *const dyn Speaker) u8 {
    switch (dyn.cast(LoudSpeaker, speaker)) {
        some => |loud| {
            return loud.volume();
        },
        null => {
            return 0;
        },
    }
}

fn main() u8 {
    const a: Alarm = .{ .level = 10 };
    const v = play(&a);
    return v + test_cast(&a);
}`}
  exit={31}
  note="play doubles speak() to 20. test_cast downcasts with dyn.cast and gets volume() = 11. 20 + 11 = 31."
/>

Write one `impl LoudSpeaker for Alarm` that provides every method of the chain, here `speak` and `volume`. A separate `impl Speaker for Alarm` next to it repeats `speak`, which is a duplicate method declaration (`A3011`).

Pass values as `*const dyn Interface`, or as `*dyn Interface` when the method mutates the receiver. Writing `dyn` is required for run-time erasure. `T: Interface` is always static and monomorphized:

<Program
  file="adjustable.ara"
  code={`const Adjustable = interface {
    fn increment(self: *Self) u8;
};

const Counter = struct {
    value: u8,
};

impl Adjustable for Counter {
    fn increment(self: *Counter) u8 {
        self.value = self.value + 1;
        return self.value;
    }
}

fn adjust(adj: *dyn Adjustable) u8 {
    return adj.increment();
}

fn main() u8 {
    var c: Counter = .{ .value = 41 };
    return adjust(&c);
}`}
  exit={42}
  note="The counter goes from 41 to 42 through a *dyn Adjustable."
/>

Leaving out `dyn` is the usual mistake. The name is then read as a type, which does not exist:

<CompilerSays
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

fn main() u8 {
    const a: Alarm = .{ .level = 42 };
    return play(&a);
}`}
  mark={13}
  error="A3014"
  message="unknown or unsupported type"
  help="declare the type or use a type supported by the bootstrap compiler"
  at="main.ara:13:25"
/>

Write `*const dyn Speaker` instead.

### Dynamic casting with `dyn.cast`

`dyn.cast(Target, pointer)` returns an optional. Use it to ask whether a `dyn` value also implements a more specific interface, as `test_cast` does above.

### Inherent methods as interface witnesses

A type does not need a second declaration to satisfy an interface. When a struct already declares a **public** method with the contract method's name and a matching signature, that method is the witness. It serves concrete calls such as `alarm.speak()` and dynamic dispatch through `dyn Speaker`. The `impl` may leave the method out or repeat it. The inherent declaration stays authoritative either way.

<Program
  file="witness.ara"
  code={`const Speaker = interface {
    fn speak(self: *const Self) u8;
};

pub const Alarm = struct {
    level: u8,

    // Inherent witness: used for alarm.speak() and through dyn Speaker.
    pub fn speak(self: *const Alarm) u8 {
        return self.level;
    }
};

impl Speaker for Alarm {}

fn viaDyn(value: *const dyn Speaker) u8 {
    return value.speak();
}

fn main() u8 {
    const alarm: Alarm = .{ .level = 42 };
    if (alarm.speak() != 42) {
        return 1;
    }
    if (viaDyn(&alarm) != 42) {
        return 2;
    }
    return 42;
}`}
  exit={42}
  note="Status 1 would mean the concrete call failed, and 2 the dyn call. Neither did."
/>

A public inherent method whose signature does not satisfy the contract method it names is an error. The error points at the inherent declaration. Rename one declaration, or fix the signature. Two inherent methods with the same name in one type remain a genuine duplicate (`A3011`).

---

## 3. The `Pod` Structural Bound & Zero-Copy Views

`Pod` (plain old data) is a built-in structural constraint. Use it on an inferred binder, `value: *const T: Pod`, or on an explicit compile-time parameter, `comptime T: type<Pod>`. A type satisfies `Pod` when:

- it is a `packed struct` or `extern struct`, or it is a fixed array, integer, or float. An ordinary default-layout struct does not qualify, even with no pointers or destructors;
- it has no pointers or references (`*T`, `[]T`);
- it has no destructors (`drop fn`) and no virtual methods;
- its fields are recursively `Pod`.

<Program
  file="pod.ara"
  code={`const Plain = packed struct {
    a: u8,
    b: u8,
};

fn sized(value: *const T: Pod) usize {
    return @sizeOf(T);
}

fn main() u8 {
    const p: Plain = .{ .a = 1, .b = 2 };
    return @truncate(u8, sized(&p));
}`}
  exit={2}
  note="Plain is packed, so it is Pod. Its size is 2 bytes."
/>

An ordinary struct is rejected by the bound:

<CompilerSays
  code={`const Loose = struct {
    a: u8,
};

fn sized(value: *const T: Pod) usize {
    return @sizeOf(T);
}

fn main() u8 {
    const p: Loose = .{ .a = 1 };
    return @truncate(u8, sized(&p));
}`}
  mark={10}
  error="A3009"
  message="Pod bound requires structs to be packed or repr(c)"
  at="main.ara:10:14"
/>

Add `packed` (or `extern`) to the struct to make it `Pod`.

### Zero-copy binary reinterpretation (`std.mem.mem`)

`std.mem.mem` views bytes as a `Pod` type without copying them. `mem.view` is a checked trust claim: it also checks size and alignment, so it returns an optional. The fragment below compiles for `x86_64-linux-gnu`:

```ara
const mem = @import("std.mem.mem");

pub const Point = packed struct {
    x: u16,
    y: u16,
};

fn parse_point(raw_bytes: []const u8) ?Point {
    // mem.view is a checked trust claim; it also validates size and alignment.
    switch (trust { mem.view(Point, raw_bytes) }) {
        some => |pt_ptr| return pt_ptr.*,
        null => return null,
    }
}

fn parse_points_slice(raw_bytes: []const u8) ?[]const Point {
    return mem.view_slice(Point, raw_bytes);
}

fn serialize_point(pt: *const Point) []const u8 {
    return mem.bytes(Point, pt);
}
```

---

<QuickCheck
  question="You write `fn play(speaker: *const Speaker) u8` for an interface Speaker, and then call it with a pointer to an Alarm. What is the problem?"
  options={[
    "Nothing. A pointer to any interface dispatches at run time",
    "*The name Speaker is read as a type, not as a dyn contract. Write *const dyn Speaker",
    "Alarm has to be packed to be passed"
  ]}
  explain="Run-time dispatch needs an explicit dyn. Without it, Speaker is not an erased type, and the compiler reports A3014."
  hint="Only `dyn` asks for an erased, run-time pointer. A bare interface name does not."
/>

## Details

**Devirtualization.** Release profiles may devirtualize a `dyn` call when the concrete receiver is proven. For example, a local value is coerced to `*const dyn Interface` and never replaced. The call becomes a direct, inlinable callee, and the observable behavior does not change. An opaque parameter, or any ambiguous points-to set, keeps the witness-table dispatch. Audit the result with `araba --explain-devirtualization`.

**Associated constants in impls.** An impl's constant is read through a default method (`Self.DEFAULT` in section 1), not by its bare name inside an impl body.

<Recap>
- A `trait` is a compile-time contract. Bounded functions are monomorphized, so there is no run-time cost.
- Use `+` to combine bounds. Use `type<A, B>` for a reusable bound set.
- An `interface` dispatches at run time. Write `*const dyn Interface` (or `*dyn Interface` to mutate), and use `dyn.cast` to downcast.
- An impl for an inheriting interface supplies every method in the chain. Do not repeat them in a second impl.
- `Pod` is for `packed` or `extern` structs with no pointers, destructors, or virtual methods.
</Recap>

<NextUp prev="Generics & inheritance" prevHref="/docs/guide/generics-and-inheritance" next="Closures & callables" nextHref="/docs/guide/closures-and-callables" />
