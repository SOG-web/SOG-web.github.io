---
title: "A 15-minute tour of Àrà"
description: Eight small programs that cover values, functions, structs, tagged unions, errors, ownership, generics and C imports in Àrà.
sidebar:
  label: Tour
---

<ChapterHeader part="Start" minutes={15} />

This tour gives you one working program for each part of Àrà you will use
first. Every example is a complete file. Save it as `main.ara`, build it with
`araba main.ara app`, and run `./app`. The exit status of `main` is the result
we check here, so `echo $?` shows it.

<Objectives>
  <li>declare values and functions</li>
  <li>write a struct with methods and a tagged union with a `switch`</li>
  <li>handle an error with `try` and `catch`, and clean up with `defer`</li>
  <li>see one value have a single owner, and write a generic function</li>
  <li>call a C function from Àrà</li>
</Objectives>

## 1. Values and types

Declare a value with `const` when it never changes and `var` when it does. The
type follows the colon. `u8` is an unsigned 8-bit integer and `bool` is a
truth value. Comparisons such as `answer > 10` produce a `bool`.

<Program
  file="values.ara"
  code={`fn main() u8 {
    const answer: u8 = 40;
    var bonus: u8 = 2;
    bonus += 1;
    const big: bool = answer > 10;
    if (big) {
        return answer + bonus;
    }
    return 0;
}`}
  output=""
  exit={43}
  note="40 + 3. `main` returns a u8, and that value becomes the exit status."
/>

## 2. Functions

Parameters list their types, and the return type comes after the parameter
list. A function that returns a value uses `return`. The `main` function is the
entry point, and it is the only place the exit status comes from.

<Program
  file="functions.ara"
  code={`fn add(a: u8, b: u8) u8 {
    return a + b;
}

fn main() u8 {
    const x: u8 = add(40, 2);
    var y: u8 = x;
    y += 1;
    return y;
}`}
  output=""
  exit={43}
/>

## 3. Structs and methods

A struct is a named type declared with `const Name = struct { ... };`. Inside
it, `const Self = @This();` names the type for method receivers. A method takes
`self: *Self` to change the value and `self: *const Self` to only read it.
`pub` makes a declaration visible outside its file. A public function that
returns a struct needs the struct to be `pub` too.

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
  note="`@truncate(u8, total)` is the explicit narrowing. Ara rejects a plain `as` that could lose bits."
/>

## 4. Tagged unions and `switch`

`union(enum)` holds one of several cases, and each case can carry a payload. A
`switch` on it must cover every case. Use `=> |name|` to read the payload of
the active case. A case with no payload is written `void`.

<Program
  file="payload.ara"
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
  note="Leave out one arm and the compiler rejects the switch with error A3016."
/>

## 5. Errors: `!T`, `try`, `catch`, `defer`

An error union `ErrorSet!T` returns either a `T` or one of the errors in the
set. `try` passes an error to the caller. `catch` supplies a value when an
error happens. `defer` runs a statement when the enclosing block ends, on every
exit path.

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
  note="2 + 3 = 5 succeeds, and the bad digit falls back to 100."
/>

<Program
  file="defer.ara"
  code={`fn bump(p: *u8) void {
    p.* += 1;
}

fn main() u8 {
    var n: u8 = 0;
    {
        defer bump(&n);
        n += 10;
    };
    return n;
}`}
  output=""
  exit={11}
  note="The `defer` runs at the closing brace, after `n += 10`. The return sees 11."
/>

## 6. Ownership in one example

Plain values such as `u8` copy freely. A struct with a `drop fn` is a
**resource**. It has one owner at a time, and its `drop fn` runs exactly once,
when that owner goes out of scope. Hand a resource to another owner with
`move`. Assigning it with `=` without `move` is an error.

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
  note="10 from the write and 1 from the single drop. The moved-from `g` never drops."
/>

## 7. Generics with an inline binder

Write `T: type` in a parameter to make the function generic. The compiler
creates one copy for each type you use, so the code has no runtime cost. The
first use of `T` binds it to the argument's type, and later uses reuse that
binding.

<Program
  file="generic.ara"
  code={`fn largest(a: T: type, b: T) T {
    if (a > b) {
        return a;
    }
    return b;
}

fn main() u8 {
    return largest(3, 9);
}`}
  output=""
  exit={9}
/>

## 8. Calling C

A `.h` file name in an `@import` loads that C header. Its functions are called
with the same dot syntax as an Ara module. A string literal passed to a C
`char` pointer is converted for you.

<Program
  file="hello_c.ara"
  code={`const stdio = @import("stdio.h");
const stdlib = @import("stdlib.h");

fn main() u8 {
    stdio.printf("hello %d\\n", 42);
    const v: c_int = stdlib.abs(-42);
    return @truncate(u8, v);
}`}
  output="hello 42"
  exit={42}
  note="The C library does the printing. Ara compiles the calls and checks the format string against the argument types."
/>

## Where to go next

You have now seen the parts that most programs use. The rest follows the same
shape. Each page below takes one topic in depth.

- [The basics](/docs/guide/basics) covers every literal, operator, and declaration form.
- [Memory](/docs/guide/memory) explains owners, moves, drops and views in full.
- [The language reference](/docs/language-reference) lists every keyword, form and diagnostic.

<Recap>
- `const` and `var` declare values. The type follows the colon.
- A struct holds fields and methods. `pub` exposes a declaration.
- A `union(enum)` `switch` must cover every case.
- `ErrorSet!T` returns a value or an error. `try` forwards it, `catch` replaces it, and `defer` runs at scope end.
- A `drop fn` resource has one owner. Hand it over with `move`.
- `T: type` in a parameter makes a function generic.
- A `.h` import calls C directly.
</Recap>

<NextUp prev="Quickstart" prevHref="/docs/guide/quickstart" next="Basics" nextHref="/docs/guide/basics" />
