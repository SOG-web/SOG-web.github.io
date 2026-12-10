---
title: "fn"
description: Declare a function, a method, or a compile-time type factory.
sidebar:
  label: fn
---

<RefHeader kind="Keyword · Declaration" status="language.final-syntax" />

## Syntax

```ara
fn name(a: T, b: mut U, c: move V, d: u32 = 1) R { ... }
pub fn name(...) R { ... }
fn method(self: *Self) R { ... }          // inside a container
fn Name(comptime T: type, ...) type { ... }  // type factory
fn first(a: T: type, b: T) T { ... }      // inline type binder
fn area({ x, y, .. }: Point) i32 { ... }  // destructuring parameter (OLA-2796)
pub const area2 = (p: Point) i32 { ... }  // optional const binding spelling of fn
fn(A) R                                   // function type
fn(mut A) R
fn(move A) R
```

## Rules

<Rules>
  <Rule n="R1">Every parameter type and the return type are written out. Use `void` when nothing is returned.</Rule>
  <Rule n="R2">An unmarked parameter is a read-only borrow. `mut` is an exclusive, writable borrow. `move` takes ownership. The call site repeats the mode: `f(x)`, `f(mut x)`, `f(move x)`.</Rule>
  <Rule n="R3">A function that returns a non-`void` type must return a value on every path, or the compiler reports **A3068**. A path may also end in `unreachable`, a `noreturn` call, or an endless `while (true)`.</Rule>
  <Rule n="R4">Trailing parameters may have defaults. A call may omit only the final defaulted arguments. Defaults do not travel with a function value.</Rule>
  <Rule n="R5">A function inside a container whose first parameter is `self` is a method (`value.method()`). One without `self` is a static function (`Type.new()`).</Rule>
  <Rule n="R6">A function that returns `type` is a type factory. It runs at compile time and is applied as `Name(args)`. A `comptime` parameter must be known when the function is called.</Rule>
  <Rule n="R7">An inline binder (`a: T: type`, `a: T: Contract`) introduces `T` at its first use. Later uses of `T` in the same declaration refer to the same type.</Rule>
  <Rule n="R8">A function type carries its parameter modes. `fn(move A) void` and `fn(A) void` are different types. A `move` argument given to a borrowing parameter is **A3066**.</Rule>
  <Rule n="R9">`main` takes no parameters (or one `*process.App`) and returns an integer, `void`, `noreturn`, or an `E!T` or `?T` over those. Anything else is **A3001**.</Rule>
  <Rule n="R10">The whole declaration may optionally be written `pub const name = (params) Ret { body }` (visibility and attributes left of `const`, no trailing `;` after a block body). It is the same declaration as `fn name(params) Ret { body }`, and `araba fmt` prints the `fn` spelling (OLA-2796).</Rule>
  <Rule n="R11">A parameter may be a `{ ... }` destructuring pattern (OLA-2796). Its mode follows the parameter mode: borrow by default, `move` consumes and moves the fields out, `mut` borrows mutably; a `var` entry binds that name mutable.</Rule>
</Rules>

## Example: modes, defaults, and return paths

<Program
  file="modes.ara"
  code={`const Counter = struct {
    value: u32,
};

fn bump(c: mut Counter, by: u32 = 1) void {   // R2 + R4
    c.value = c.value + by;
}

fn read(c: Counter) u32 {                     // R2: read-only borrow
    return c.value;
}

fn scale(value: i32, factor: i32 = 2, offset: i32 = 1) i32 {
    return value * factor + offset;
}

fn sign(x: i32) i32 {
    if (x > 0) {
        return 1;
    }
    return 0;                                 // R3: every path returns
}

pub fn main() u8 {
    var c: Counter = .{ .value = 40 };
    bump(mut c);                              // by defaults to 1
    bump(mut c, 1);
    if (read(c) != 42) return 1;
    if (scale(3) != 7) return 2;              // 3 * 2 + 1
    if (scale(3, 4) != 13) return 3;          // 3 * 4 + 1
    if (sign(5) != 1) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: a type factory

<Program
  file="factory.ara"
  code={`fn Pair(comptime T: type, comptime U: type) type {   // R6
    return struct {
        const Self = @This();
        first: T,
        second: U,

        fn get_first(self: *const Self) T {
            return self.first;
        }
    };
}

fn swap(a: *T: type, b: *T) void {                   // R7: b reuses T
    const temp = a.*;
    a.* = b.*;
    b.* = temp;
}

pub fn main() u8 {
    const p = Pair(u8, u16) { .first = 40, .second = 2 };
    if (p.get_first() != 40) return 1;
    var x: u8 = 1;
    var y: u8 = 2;
    swap(&x, &y);
    if (x != 2) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3068`](/docs/language-reference/diagnostics) | The end of the body is reachable without a return value | Return on every path, or end the path with `unreachable` |
| [`A3066`](/docs/language-reference/diagnostics) | `move` argument passed to a borrowing parameter | Declare the parameter `move`, or drop `move` at the call |
| [`A3022`](/docs/language-reference/diagnostics) | Bare argument passed to a `move` parameter of a resource type | Write `move x` at the call |
| [`A3001`](/docs/language-reference/diagnostics) | `main` has an unsupported signature | Use a supported return type and no extra parameters |

<CompilerSays
  file="sign.ara"
  code={`fn sign(x: i32) i32 {
    if (x > 0) {
        return 1;
    }
}

pub fn main() u8 {
    return 0;
}`}
  mark={1}
  error="A3068"
  message="function can reach the end of its body without returning a value"
  help="return a value on every path that reaches the end of the body, or end that path with `unreachable` (or a `noreturn` call) if it cannot happen"
  at="sign.ara:1:4"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics-functions">Functions</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/move">move and mut</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/type">type</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/generics-and-inheritance">Generics and inheritance</RelatedLink>
</Related>
