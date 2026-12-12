---
title: Compile time
description: Compile-time parameters, type factories that return a new struct, comptime if and comptime for, and the reflection queries that inspect a type while the program is built.
sidebar:
  label: Compile time
---

<ChapterHeader part="Part IV · Advanced" minutes={12} status="language.compile-time" needs="Extensions" needsHref="/docs/guide/extensions" />

Ara can run part of your program while it compiles. Mark a parameter `comptime`
and the compiler needs its value at build time. Write a type factory and the
compiler builds a new struct for each type you pass in. A branch that cannot
apply is removed before it is checked. This page shows each tool, and the error
you get when a value is not known early enough.

<Objectives>
  <li>pass a value to a `comptime` parameter</li>
  <li>write a type factory that returns a struct</li>
  <li>choose code with `comptime if` and repeat code with `comptime for`</li>
  <li>read a type's fields with `reflect`</li>
  <li>raise a compile-time evaluation's budget with `@comptimeBudget`</li>
</Objectives>

## A comptime parameter

A `comptime` parameter must receive a value the compiler knows before it builds
the program. A literal works.

<Program
  file="scale.ara"
  code={`fn scale(comptime factor: u8, value: u8) u8 {
    return value * factor;
}

fn main() u8 {
    return scale(2, 20);
}`}
  exit={40}
  note="The call is 20 * 2. The factor is fixed at build time, so it is part of the function, not a value the program reads."
/>

A value that only exists at run time is rejected:

<CompilerSays
  code={`fn scale(comptime factor: u8, value: u8) u8 {
    return value * factor;
}

fn main() u8 {
    var n: u8 = 2;
    return scale(n, 20);
}`}
  mark={7}
  error="A3042"
  message="comptime parameter requires a compile-time argument"
  help="use a literal, a comptime binding, or a call whose arguments are all compile-time known"
  at="main.ara:7:18"
/>

Replace `n` with the literal `2` and the call compiles. A local variable is
rejected even when you never change it.

## Type factories

A function that takes `comptime T: type` and returns `type` builds a type.
Each distinct argument produces its own struct. The struct body can use `T`
just like any other type name, and `const Self = @This();` names the struct
being built.

<Program
  file="pair.ara"
  code={`fn Pair(comptime T: type) type {
    return struct {
        const Self = @This();

        first: T,
        second: T,

        fn sum(self: *const Self) T {
            return self.first + self.second;
        }
    };
}

fn main() u8 {
    const pair = Pair(u8){ .first = 20, .second = 22 };
    return pair.sum();
}`}
  exit={42}
/>

`Pair(u8)` and `Pair(i64)` are two different types. The compiler generates the
code for each one separately, so the factory costs nothing at run time.

## comptime if prunes the other branch

`comptime if` chooses a branch while the program is built. The branch that is
not taken is removed before its names are resolved. In the next program the
untaken branch calls a function that does not exist, and the build still
succeeds.

<Program
  file="prune.ara"
  code={`fn main() u8 {
    comptime if (@sizeOf(u32) == 8) {
        return not_defined_anywhere();
    } else {
        return 42;
    }
}`}
  exit={42}
  note="@sizeOf(u32) is 4, so the first branch is removed. The name not_defined_anywhere is never looked up."
/>

Use `comptime` as a block when you want compile-time work without a condition:

```ara
comptime {
    const table_size: usize = 64;
}
```

A condition for `comptime if` must be known at build time. A run-time `if`
is still the right tool for values that change while the program runs.

## comptime for repeats code

`comptime for` unrolls its loop while the program is built. The loop variable
is known at build time, but the body is ordinary code. It can read run-time
values and call run-time functions.

<Program
  file="unroll.ara"
  code={`fn main() u8 {
    var total: u8 = 0;
    comptime for (0..4) |i| {
        total = total + @truncate(u8, i);
    }
    return total;
}`}
  exit={6}
  note="0 + 1 + 2 + 3. The loop is unrolled into four additions."
/>

## Reflection

`reflect` queries answer questions about a type at build time. `reflect.fields`
returns one entry per field, in source order. `reflect.kind` and
`reflect.signed` return values you can use in `comptime if`, so a generic
function can handle each type differently:

<Program
  file="describe.ara"
  code={`const Point = struct {
    x: i32,
    y: i32,
    z: i32,
};

fn fieldCount(comptime T: type) usize {
    var count: usize = 0;
    comptime for (reflect.fields(T)) |_field| {
        count = count + 1;
    }
    return count;
}

fn describe(comptime T: type) u8 {
    comptime if (reflect.kind(T) == "struct") return 1;
    comptime if (reflect.signed(T)) return 2;
    return 0;
}

fn main() u8 {
    const n = fieldCount(Point);
    const a = describe(Point);
    const b = describe(i32);
    return @truncate(u8, n) * 10 + a + b * 4;
}`}
  exit={39}
  note="Three fields give 30. Point is a struct, so describe gives 1. i32 is signed, so it gives 2, and 2 * 4 adds 8."
/>

The guide to [structs and methods](/docs/guide/structs-and-methods) lists the
full set of reflection queries, including `@typeName`, `@sizeOf`, and tuple
introspection.

## Build-time errors

A compile-time check that fails stops the build with a message you wrote
yourself. `@compileError` is the tool for a check that the language cannot
express directly:

<CompilerSays
  code={`fn main() u8 {
    comptime if (@sizeOf(u8) != 2) {
        @compileError("u8 must be two bytes");
    }
    return 0;
}`}
  mark={3}
  error="A3043"
  message="u8 must be two bytes"
  help="fix the condition that triggered @compile_error, or remove the call"
  at="main.ara:3:9"
/>

<QuickCheck
  question="A function takes `comptime n: usize`. You pass it a variable that is set while the program runs. What happens?"
  options={[
    "It compiles, and n is read at run time",
    "*The build fails with A3042: a comptime parameter needs a compile-time argument",
    "The compiler quietly uses 0",
  ]}
  explain="A comptime parameter is part of the function's code, so its value must be known when the program is built. Pass a literal or a comptime binding."
  hint="Ask whether the compiler can build a different copy of the function for each value that the program only learns at run time."
/>

## When compile time runs out of budget

Compile-time evaluation is bounded so a runaway `comptime` computation cannot
hang the build: by default it may execute 1M instructions, recurse 1000 frames
deep, make 100k calls, and allocate 16 MiB — a breach is `A3041`. Real
metaprogramming (a generated table, a comptime parser, a recursive type
factory) can legitimately need more. `@comptimeBudget` raises the budgets of
the evaluation it appears in — raise-only, up to compiler hard ceilings — and
emits nothing at runtime.

<Program
  file="nest_budget.ara"
  code={`fn nest(n: usize) usize {
    @comptimeBudget(.{ .depth = 4096 });
    if (n == 0) return 0;
    return 1 + nest(n - 1);
}

fn main() u8 {
    comptime const v = nest(200);
    return @truncate(u8, v);
}`}
  exit={200}
  note="2000 frames would breach the default 1000-frame budget with A3041; the budget statement inside nest raises this evaluation's depth limit (4096 is the hard ceiling) before the recursion descends."
/>

Place the statement inside the function being evaluated, before the expensive
work — or at a call site, where it widens the `comptime` folds that follow in
the same function. The full field list, ceilings, and diagnostics are in the
[`@comptimeBudget` reference](/docs/language-reference/builtins/comptimebudget).

<Recap>
- A `comptime` parameter needs a value known at build time.
- `@comptimeBudget(.{ ... })` raises one evaluation's budgets (raise-only, hard ceilings apply); `A3041` help text names it.
- A type factory `fn Name(comptime T: type) type` builds one struct per argument.
- `comptime if` removes the untaken branch before its names are checked.
- `comptime for` unrolls a loop, and its body can still use run-time values.
- `reflect` queries read a type's fields and kind while the program is built.
</Recap>

<NextUp prev="Extensions" prevHref="/docs/guide/extensions" next="Effects" nextHref="/docs/guide/effects" />

## Reference

- [Language reference: compile-time evaluation](/docs/language-reference/surface#compile-time-evaluation)
- [Language reference: generics and constraints](/docs/language-reference/surface#generics-and-constraints)
- [Diagnostics](/docs/language-reference/diagnostics)
