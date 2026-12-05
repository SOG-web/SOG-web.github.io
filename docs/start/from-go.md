---
title: "Àrà for Go programmers"
description: "What carries over from Go to Àrà, a side-by-side table of common constructs, and the differences that matter most: no garbage collector, errors as types, methods inside structs, and value-first loops."
sidebar:
  label: From Go
---

<ChapterHeader part="Start" minutes={8} />

Go and Àrà both aim for simple code with few surprises. Both return errors as
values, both run `defer` in reverse order, and both have slices. Àrà has no
garbage collector, so every value has an owner, and the compiler checks the
owner's cleanup. Errors are part of the function's type, so you handle them
with `try` and `catch` where Go would write `if err != nil`.

## What carries over

- Slices and a `len`-style length, written `xs.len`.
- `defer` runs when the enclosing block ends, in reverse order.
- Errors returned as values and checked by the caller.
- Small, explicit types. Constants and enums replace `iota`.

## Side by side

| Go | Àrà |
| --- | --- |
| `x := 5` | `const x = 5;` or `var x = 5;` |
| `var x int32 = 5` | `var x: i32 = 5;` |
| `func add(a, b uint8) uint8 {` | `fn add(a: u8, b: u8) u8 {` |
| `nil` | `null`, only for an optional type `?T` |
| `(T, error)` result | `E!T` result |
| `if err != nil { return err }` | `const v = try f();` |
| `defer f()` | `defer f();` |
| `for i, v := range xs {` | `for (xs, 0..) |v, i| {` |
| `len(xs)` | `xs.len` |
| `[]T` | `[]T`; take a slice with `xs[0..]` |
| `func (c *Counter) Add(n uint32)` | `pub fn add(self: *Self, n: u32) void` inside the struct |
| `const ( Red = iota; Green )` | `const Color = enum { red, green };` |
| `switch v { ... }` | `switch (v) { ... }`, which must cover every case |
| `interface` | `interface` or `trait`, with `impl Trait for Type` |
| `go f()` | structured tasks: `Io.async` and `TaskGroup` in [errors and cleanup](/docs/guide/errors-and-cleanup) |

## No garbage collector: cleanup is attached to the value

Go frees memory when the collector runs. Àrà frees a resource when its owner
leaves scope. A struct with a `drop fn` is a resource, so its cleanup runs
exactly once and at a known point. Plain values such as numbers need no cleanup.

<Program
  file="owner.ara"
  code={`const Guard = struct {
    const Self = @This();

    count: *u8,

    drop fn(self: *Self) void {
        self.count.* += 1;
    }
};

fn main() u8 {
    var drops: u8 = 0;
    {
        var g: Guard = .{ .count = &drops };
        var owned = move g;
        owned.count.* += 10;
    };
    return drops;
}`}
  output=""
  exit={11}
  note="The `drop fn` runs once, at the closing brace. It does not wait for a collector."
/>

## Errors are part of the type

`E!T` says that a function returns either a `T` or an error from the set `E`.
`try` returns the error to the caller, as `if err != nil { return err }` does.
`catch` supplies a value in its place.

<Program
  file="errors.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn read_two(a: u8, b: u8) ParseError!u8 {
    const x = try parse_digit(a);
    const y = try parse_digit(b);
    return x + y;
}

fn main() u8 {
    const ok = read_two('2', '3') catch 0;
    const bad = read_two('2', 'x') catch 100;
    return ok + bad;
}`}
  output=""
  exit={105}
  note="2 + 3 = 5, and the bad digit falls back to 100."
/>

## Methods live inside the struct

Go attaches a method to a type with a receiver, and the method can sit
anywhere in the package. In Àrà the methods are declared inside the struct body,
and the receiver is `self: *Self`. The `pub` keyword exposes a method and
the struct to other files.

<Program
  file="counter.ara"
  code={`pub const Counter = struct {
    const Self = @This();

    value: u32,

    pub fn new(initial: u32) Counter {
        return .{ .value = initial };
    }

    pub fn add(self: *Self, amount: u32) void {
        self.value = self.value + amount;
    }

    pub fn read(self: *const Self) u32 {
        return self.value;
    }
};

fn main() u8 {
    var counter = Counter.new(40);
    counter.add(2);
    const total: u32 = counter.read();
    return @truncate(u8, total);
}`}
  output=""
  exit={42}
/>

## Loops give the value first, then the index

Go's `range` puts the index first. In Àrà the loop lists the sequence, then the
value binding, then the index binding. Write `0..` to get the index.

<Program
  file="find.ara"
  code={`fn find(values: []const u8, target: u8) ?usize {
    for (values, 0..) |value, index| {
        if (value == target) {
            return index;
        }
    }
    return null;
}

fn main() u8 {
    const nums: [4]u8 = [4, 8, 15, 16];
    const idx = find(nums[0..], 15) orelse 99;
    return @truncate(u8, idx);
}`}
  output=""
  exit={2}
/>

## Traps

- **There is no `:=`.** Every binding is `const` or `var`, and a type may follow the colon.
- **`nil` is only for optional types.** Declare a pointer that may be absent as `?*T`, and test it with `if (q) |ptr|`.
- **`as` converts only when no value is lost.** Use `@truncate(T, value)` to narrow on purpose.
- **Index the bytes of a `str`.** `text[0]` is rejected, so write `text.asBytes()[0]`.
- **Connect a type to an interface with `impl`.** Go satisfies an interface from its method set alone. In Àrà you write `impl Trait for Type`.
- **Concurrency is structured.** Use `Io.async` and `TaskGroup`, described in [errors and cleanup](/docs/guide/errors-and-cleanup), rather than starting a free-running task.

<Recap>
- There is no garbage collector. A resource's `drop fn` runs once, when its owner leaves scope.
- `E!T` with `try` and `catch` replaces the `(T, error)` pattern.
- Methods are declared inside the struct and take `self: *Self`.
- `for (xs, 0..) |value, index|` lists the value first.
- `nil` is `null`, and only an optional type can hold it.
</Recap>

Read more in [the basics](/docs/guide/basics), [structs and methods](/docs/guide/structs-and-methods), and [errors and cleanup](/docs/guide/errors-and-cleanup).

<NextUp prev="A 15-minute tour" prevHref="/docs/start/tour" next="Basics" nextHref="/docs/guide/basics" />
