---
title: Printing with console.log
description: std.console — print any values with no format string, like console.log in JavaScript.
sidebar:
  label: Console
  icon: terminal
  order: 13
---

`std.console` prints any values you give it, separated by spaces and ending with a
newline. You do not write a format string or convert anything to text.

## When to reach for it

Use it when you want to see a value: while debugging, in a small tool, or in an
example. It is the quick tool.

| You need | Use instead |
| --- | --- |
| Exact layout: padding, hex, alignment, precision | [`std.io.printf`](/docs/api/std/io), which takes a format string checked at compile time |
| Leveled, timestamped, or structured output | [`std.log`](/docs/api/std/log) |
| Output that tests can capture | `console.logTo(console, args)` with an `io.Console` you pass in |
| A value turned into a string you keep | `console.format(buffer, args)`, or [`std.text`](/docs/api/std/text) |

## Import

```ara
const console = @import("std.console");
```

## A first example

```ara
const console = @import("std.console");

const Point = struct { x: i32, y: i32 };
const Color = enum { red, green };

fn main() u8 {
    const name = "araba";
    const count: u32 = 3;
    const ok = true;
    const p = Point { .x = 1, .y = -2 };
    const c = Color.green;

    console.log("just one value");
    console.log(count);
    console.log((name, count, ok));
    console.log((c, p));
    console.log(.{ .count = count, .ok = ok });
    return 0;
}
```

```text
just one value
3
araba 3 true
green Point { x: 1, y: -2 }
count=3 ok=true
```

## Key types and functions

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `log(args)` | Print one line to standard output | no | no; renders in a 2 KiB stack buffer |
| `err(args)` | Print one line to standard error | no | no |
| `dbg(args)` | Print to standard error, prefixed with `[file:line]` of the call | no | no |
| `logTo(console, args)` / `errTo(console, args)` | Print to an explicit `io.Console`, such as `app.console` or a test double | no | no |
| `format(buffer, args)` | Write the text into your buffer and return its length | `null` if the buffer is too small | writes into your buffer |

The argument is one of three shapes:

| You write | It prints |
| --- | --- |
| `console.log(value)` | that one value |
| `console.log((a, b, c))` | the values, separated by single spaces |
| `console.log(.{ .a = a, .b = b })` | `a=<value> b=<value>`: the names label the values |
| `console.log((p,))` | one struct value, as `Point { x: 1, y: -2 }` |

The parentheses form a *tuple*: a list of values. The `.{ .name = value }` form is
a *struct literal*: the same list with a name on each value. Use it when you want
to see which value is which, because a function cannot see the name of your
variable. A one-element tuple needs the trailing comma: `(p,)`.

How each kind of value prints:

| Value | Output |
| --- | --- |
| integers, floats, booleans | as you would write them: `3`, `2.5`, `true` |
| strings (`"text"`, `[]const u8`, `str`) | the text, with no quotes |
| enums and errors | the case name: `green` |
| optionals | the value, or `null` |
| structs | `Name { field: value, ... }`, recursively |
| tagged unions | `Case: payload` |
| `@(secret)` values | `[redacted]` |
| arrays and non-byte slices | `[e0, e1, ...]` (truncated after 32 elements) |

## Common patterns

### Label values while debugging

`dbg` is for the print you plan to delete. It tells you where each print came from,
so you can find it again.

```ara
const console = @import("std.console");

fn main() u8 {
    const count: u32 = 3;
    const total: u32 = 40;
    console.dbg(.{ .count = count, .total = total });
    return 0;
}
```

```text
[main.ara:6] count=3 total=40
```

### Build a string instead of printing

```ara
const console = @import("std.console");

fn main() u8 {
    const user = "ada";
    const id: u32 = 7;
    var buf: [64]u8 = [0];
    const n = console.format(buf[0..], (user, id)) orelse return 1;
    if (n != 5) return 2; // "ada 7"
    return 0;
}
```

### Print a whole struct as one value

A bare struct is read as a list of named values and prints `x=1 y=-2`. Wrap it in a
one-element tuple to print it as a single `Point { ... }`:

```ara
const console = @import("std.console");

const Point = struct { x: i32, y: i32 };

fn main() u8 {
    const p = Point { .x = 1, .y = -2 };
    console.log(p);    // x=1 y=-2
    console.log((p,)); // Point { x: 1, y: -2 }
    return 0;
}
```

## Pitfalls

- **One line, one buffer.** Each call renders into a 2 KiB stack buffer and writes
  it with a single `print`, so lines from different threads do not mix mid-line.
  A line longer than the buffer is cut and ends with `...[truncated]`. It is never
  silently dropped.
- **Printing cannot report failure.** Console writes are best-effort. If you must
  know that a write succeeded, write through a file or stream
  ([`std.io`](/docs/api/std/io)).
- **`format` returns `null` when the buffer is too small.** Handle it with
  `orelse`. A `null` is not an empty string.
- **No allocation, no ownership.** Nothing here allocates, so there is nothing to
  free. The result of `format` lives in the buffer you passed. See
  [Memory in Àrà](/docs/guide/memory) if you keep that slice past the buffer's
  lifetime.
- **Secrets stay hidden.** A value marked `@(secret)` prints `[redacted]`. That
  protects logs. It is not encryption.

## Status

<Status id="std.core" />

## Full API

[std.console](/docs/api/generated/std/console) lists every declaration.
