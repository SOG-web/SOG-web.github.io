---
title: "Àrà for Zig programmers"
description: What carries over from Zig to Àrà, a side-by-side table of common constructs, and the differences that matter most, with examples.
sidebar:
  label: From Zig
---

<ChapterHeader part="Start" minutes={8} />

Zig and Àrà look alike on the page. Both use `const` and `var`, `comptime`
parameters, `const Self = @This();` inside a struct, tagged unions with an
exhaustive `switch`, error sets with `!T`, `try`, `catch`, `defer` and
`errdefer`. The differences are in what the compiler checks: who owns a value,
which types a public function may expose, and how narrowing conversions are
written.

## What carries over

- The core syntax of declarations, functions, and control flow.
- `comptime T: type` parameters. Ara also accepts the shorter inline form `T: type`.
- Methods take `self: *Self` or `self: *const Self`, and `const Self = @This();` names the type.
- Error sets and `E!T`, with `try` and `catch` in the same roles.
- `defer` and `errdefer`, which run at scope exit.
- Optionals with `?T`, `null`, and `orelse`.
- Slices and the `for (items, 0..) |item, index|` loop form.

## Side by side

| Zig | Àrà |
| --- | --- |
| `const x: u8 = 1;` | `const x: u8 = 1;` |
| `const Self = @This();` in a struct | `const Self = @This();` in a `const Name = struct { ... };` |
| `fn f(comptime T: type) type` | `fn f(comptime T: type) type`, or the inline binder `a: T: type` |
| `const E = union(enum) { ... };` | `const E = union(enum) { ... };`; build a case with `E.number(7)` |
| `E!T`, `try`, `catch` | `E!T`, `try`, `catch` |
| `defer`, `errdefer` | `defer`, `errdefer`; an assignment in `errdefer` needs a block |
| `?T`, `null`, `orelse` | `?T`, `null`, `orelse` |
| `[_]u8{ 4, 8, 15, 16 }` | `const nums: [4]u8 = [4, 8, 15, 16];` |
| `nums[0..]` | `nums[0..]` |
| `@truncate(x)` | `@truncate(u8, x)`: the target type comes first |
| `@import("math/geometry.zig")` | `@import("math.geometry")`: a logical module name |
| `@import("stdio.h")` | `@import("stdio.h")`: a C header |

## Ownership: `drop fn` replaces the manual `deinit`

In Zig you call `deinit` yourself, usually with `defer`. In Ara a type with a
`drop fn` is a **resource**. It has exactly one owner, and its `drop fn` runs
once, when that owner goes out of scope. To hand a resource to another owner,
write `move`. Plain values such as numbers and plain structs still copy.

<Program
  file="guard.ara"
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
  note="The `drop fn` runs once, when `owned` leaves scope. `g` was moved-from, so it does not drop."
/>

A resource cannot be copied with `=`. The compiler stops the copy:

<CompilerSays
  code={`var a: Guard = .{ .count = &drops };
var b = a;`}
  mark={2}
  error="A3022"
  message="resource value cannot be copied implicitly"
  help="write `move value` to transfer it, take a pointer to view it, or call a type-defined duplication method"
  at="main.ara:2:9"
/>

## Public declarations cannot leak private types

Zig lets a `pub fn` return a type that is private to the file. Ara does not.
Every name in a public signature must also be public. The rule applies to
structs and error sets alike.

<Program
  file="pub_error.ara"
  code={`pub const ParseError = error { BadDigit };

pub fn parse(byte: u8) ParseError!u8 {
    if (byte == 0) {
        return error.BadDigit;
    }
    return byte;
}

fn main() u8 {
    return parse(3) catch 0;
}`}
  output=""
  exit={3}
  note="Drop `pub` from `ParseError` and the compiler reports A4008: public declaration exposes a private error set."
/>

## Narrowing needs `@truncate`

Ara's `as` only converts when no value can be lost. When you mean to drop
bits, call `@truncate` and give the target type first.

<Program
  file="narrow.ara"
  code={`fn main() u8 {
    const big: u32 = 300;
    return @truncate(u8, big);
}`}
  output=""
  exit={44}
  note="300 keeps its low eight bits, 300 - 256 = 44."
/>

<CompilerSays
  code={`const total: u32 = read_total();
return total as u8;`}
  mark={2}
  error="A3015"
  message="'as' requires a lossless conversion; use @truncate for deliberate narrowing"
  help="use a supported explicit conversion with compatible source and destination types"
  at="main.ara:2:8"
/>

## Array literals are `[1, 2, 3]`

Zig's `[_]T{ ... }` is not Ara. Write the array literal with its elements, and
give the type with the binding when you need one. A slice of the array is `nums[0..]`.

<Program
  file="sum.ara"
  code={`fn main() u8 {
    const nums: [4]u8 = [4, 8, 15, 16];
    const s: []const u8 = nums[0..];
    var total: u8 = 0;
    for (s) |n| {
        total += n;
    }
    const maybe: ?u8 = null;
    return total + (maybe orelse 0);
}`}
  output=""
  exit={43}
/>

<CompilerSays
  code={`const nums = [_]u8{ 4, 8, 15, 16 };`}
  mark={1}
  error="A2710"
  message="array literals are written `[1, 2, 3]`"
  help="write an array literal as `[1, 2, 3]`; element types are inferred or declared separately"
  at="main.ara:1:14"
/>

## Imports name modules, not files

`@import("math.geometry")` names a module. The compiler resolves it through the
package's module map, so `math.geometry` is found at `src/math/geometry.ara`.
A name that ends in `.h` loads a C header instead. There are no file-path imports.

## Traps

- **`errdefer` on an assignment needs a block.** Write `errdefer { x = 1; };`. The bare form `errdefer x = 1;` is rejected.
- **A tagged union is not a struct literal.** `.{ .number = 7 }` needs a struct type. Build the case as `Payload.number(7)`.
- **`!T` is for private functions.** A `pub` function must name its error set, or use `anyerror!T`.
- **`text[0]` is rejected on `str`.** Index the bytes with `text.asBytes()[0]`, or use `codepoints()` or `graphemes()`.

<Recap>
- Most Zig syntax carries over: `const`, `comptime` parameters, `union(enum)`, `try`, `catch`, `defer`, `errdefer`.
- Resources move explicitly with `move`, and their `drop fn` runs once when the owner leaves scope.
- A public declaration may expose only public types.
- `as` converts only when no value is lost. Use `@truncate(T, value)` to narrow on purpose.
- Array literals are `[1, 2, 3]`, and imports name modules.
</Recap>

Read more in the [basics](/docs/guide/basics), the [memory chapter](/docs/guide/memory), and [errors and cleanup](/docs/guide/errors-and-cleanup).

<NextUp prev="A 15-minute tour" prevHref="/docs/start/tour" next="Basics" nextHref="/docs/guide/basics" />
