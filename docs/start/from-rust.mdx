---
title: "Àrà for Rust programmers"
description: "What carries over from Rust to Àrà, a side-by-side table of common constructs, and the differences that matter most: explicit moves, no lifetimes, and explicit narrowing."
sidebar:
  label: From Rust
---

<ChapterHeader part="Start" minutes={8} />

Àrà shares Rust's core ideas: one owner per value, an exhaustive `match`
(written `switch` here), tagged enums, and cleanup that runs when a value goes
out of scope. It spells them differently, and it leaves out some of Rust's
machinery. There are no lifetime parameters, no implicit moves, and no
`unsafe` keyword.

## What carries over

- One owner for each resource, and cleanup that runs once when the owner goes away.
- Exhaustive pattern matching. The compiler rejects a `switch` that misses a case.
- Tagged enums that carry data.
- `Option` and `Result` as first-class types, handled with `orelse`, `catch` and `try`.
- Methods that take `self: *Self` or `self: *const Self`, and `impl Trait for Type`.

## Side by side

| Rust | Àrà |
| --- | --- |
| `let x = 5;` | `const x = 5;` |
| `let mut x = 5;` | `var x = 5;` |
| `fn add(a: u8, b: u8) -> u8` | `fn add(a: u8, b: u8) u8` |
| `struct Counter { value: u32 }` with `impl Counter` | `const Counter = struct { const Self = @This(); value: u32, ... };` with methods inside |
| `&mut self` | `self: *Self` |
| `&self` | `self: *const Self` |
| `enum E { A(u8), B }` | `const E = union(enum) { a: u8, b: void };` |
| `match v { ... }` | `switch (v) { ... }` |
| `Option<T>` | `?T`; `None` is `null` |
| `opt.unwrap_or(0)` | `opt orelse 0` |
| `Result<T, E>` | `E!T` |
| `?` on a `Result` | `try`, or the postfix `?` |
| `impl Drop for T` | `drop fn` inside the struct |
| `move x` | `move x`, required for resources only |
| `*p` | `p.*` |
| `x as u8` for narrowing | `@truncate(u8, x)`; `as` converts only when no value is lost |
| `unsafe { ... }` | `trust` blocks; see the [memory chapter](/docs/guide/memory/trust-and-raw) |
| `println!` | `stdio.printf` from the C `stdio.h` header |
| `Vec<T>`, `String` | allocator-backed containers; see the [memory chapter](/docs/guide/memory/heap) |

## Moves are explicit, copies are the default

Rust moves a non-`Copy` value on assignment. Àrà does the reverse for plain
values: a number or a plain struct copies. Only a resource, a type with a
`drop fn`, must be handed over with `move`. Assigning it without `move` is an error.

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
  note="Ten from the write, one from the single drop. The moved-from `g` never drops."
/>

<CompilerSays
  code={`var a: Guard = .{ .count = &drops };
var b = a;`}
  mark={2}
  error="A3022"
  message="resource value cannot be copied implicitly"
  help="write `move value` to transfer it, take a pointer to view it, or call a type-defined duplication method"
  at="main.ara:2:9"
/>

## `Option` and `Result` are types, not library wrappers

`?T` is an optional value, and `orelse` supplies a fallback. `E!T` is a value
or an error from the set `E`. `try` forwards an error to the caller, and the
postfix `?` does the same thing in a function that returns an error union.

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
  note="15 is at index 2. A missing value would fall back to 99."
/>

<Program
  file="parse.ara"
  code={`const ParseError = error { BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn read_value(byte: u8) ParseError!u8 {
    return parse_digit(byte)?;
}

fn main() u8 {
    return (read_value('7') catch 0) + (read_value('x') catch 1);
}`}
  output=""
  exit={8}
  note="7 from the first call, and 1 from the fallback of the second."
/>

## `switch` replaces `match`

A `switch` on a tagged union must cover every case. Use `=> |name|` to read the
payload, the same role `match` arms play in Rust. A case can carry a `if` guard.

<Program
  file="shape.ara"
  code={`const Payload = union(enum) {
    number: u8,
    empty: void,
};

fn score(p: Payload) u8 {
    return switch (p) {
        .number => |n| n,
        .empty => 0,
    };
}

fn main() u8 {
    return score(Payload.number(7)) + score(Payload.empty);
}`}
  output=""
  exit={7}
/>

<CompilerSays
  code={`fn score(p: Payload) u8 {
    return switch (p) {
        .number => |n| n,
    };
}`}
  mark={2}
  error="A3016"
  message="switch does not cover every case"
  help="add arms for every missing case or add a `_` fallback arm"
  at="main.ara:2:12"
/>

## Cleanup runs in reverse order with `defer`

Rust has no `defer`. Àrà has it, and deferred statements run in reverse order
when the block ends. Use `drop fn` for cleanup that belongs to a value, and
`defer` for cleanup that belongs to a block.

<Program
  file="order.ara"
  code={`fn bump(p: *u8, by: u8) void {
    p.* = p.* * 10 + by;
}

fn main() u8 {
    var n: u8 = 0;
    {
        defer bump(&n, 1);
        defer bump(&n, 2);
    };
    return n;
}`}
  output=""
  exit={21}
  note="The second `defer` runs first, so n becomes 2 and then 21."
/>

## Generics take a type argument, not `<T>`

Write a generic type as a function that returns `type`, then apply it with
parentheses. Angle brackets are not part of the syntax.

<Program
  file="slot.ara"
  code={`fn Slot(comptime T: type) type {
    return struct {
        const Self = @This();
        value: T,

        fn get(self: *const Self) T {
            return self.value;
        }
    };
}

fn main() u8 {
    const s: Slot(u8) = .{ .value = 42 };
    return s.get();
}`}
  output=""
  exit={42}
/>

<CompilerSays
  code={`fn take(b: Box<u8>) u8 {
    return 0;
}`}
  mark={1}
  error="A2001"
  message="expected `)`"
  help="check the surrounding delimiters and statement syntax"
  at="main.ara:1:15"
/>

## Traps

- **No lifetime parameters.** The compiler tracks which owner each view depends on. It rejects the program when that owner moves, drops or reallocates while a view of it is live. See [views](/docs/guide/memory/views).
- **`as` is lossless only.** Use `@truncate(u8, value)` to narrow on purpose. Rust's `as` truncates silently, so check each cast.
- **`str` has no integer index.** Write `text.asBytes()[0]`, or use `codepoints()` or `graphemes()`.
- **A `pub` function must name its error set.** An inferred `!T` is for private functions only. Use a named set, or `anyerror!T`.
- **`trust` is not `unsafe`.** A `trust` block cannot copy a resource. It vouches for an address, not for ownership.

<Recap>
- Resources move only with `move`. Plain values copy.
- `?T`, `E!T`, `orelse`, `try` and the postfix `?` replace `Option` and `Result` handling.
- `switch` must be exhaustive. `defer` runs in reverse order.
- Generic types are functions that return `type`, applied as `Slot(u8)`.
- `as` converts only when nothing is lost. Narrow with `@truncate`.
</Recap>

Read more in [pattern matching](/docs/guide/pattern-matching), [errors and cleanup](/docs/guide/errors-and-cleanup), [generics](/docs/guide/generics-and-inheritance), and the [memory chapter](/docs/guide/memory).

<NextUp prev="A 15-minute tour" prevHref="/docs/start/tour" next="Memory, the map" nextHref="/docs/guide/memory" />
