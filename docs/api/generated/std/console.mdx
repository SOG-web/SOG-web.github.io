---
title: "std.console"
description: "Generated API reference for std.console."
sidebar:
  label: "std.console"
---

# API Reference: `std.console`

Source: `console.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

`console.log` for Ara: print any values, no format string.

If you debug by printing (most of us do), this is the function you want. You
do not write a template, count `{}` slots, or convert anything to text: hand
it your values and it prints them, separated by spaces, followed by a
newline. Numbers, booleans, strings, enums, errors, optionals, structs, and
unions all work, because every value goes through `std.text.render`.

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

console.log("just one value");          // just one value
console.log(count);                     // 3
console.log((name, count, ok));         // araba 3 true
console.log((c, p));                    // green Point { x: 1, y: -2 }
console.log(.{ .count = count, .ok = ok }); // count=3 ok=true
return 0;
}
```

## The argument

| You write | It prints |
| --- | --- |
| `console.log(5)` or `console.log("text")` | the one value |
| `console.log((a, b, c))` | the values, separated by single spaces |
| `console.log(.{ .a = a, .b = b })` | `a=<value> b=<value>`: the names label each value |
| `console.log((p,))` | one value that is itself a struct (the trailing comma makes it a tuple) |

A bare struct value (`console.log(p)`) is read as a *list of named
arguments* (`x=1 y=-2`), not as one struct to print, so wrap it in a
one-element tuple, `(p,)`, to see `Point { x: 1, y: -2 }`.

Strings print as plain text without quotes, numbers and booleans as you
would write them, enums by case name, optionals as the value or `null`,
and structs as `Name { field: value, ... }`. A secret (`@(secret)`) value
prints `[redacted]`. Arrays and non-byte slices print as their type name
for now.

## Where it goes

| Function | Destination |
| --- | --- |
| `log(args)` | standard output |
| `err(args)` | standard error |
| `dbg(args)` | standard error, prefixed with `[file:line]` of the call |
| `logTo(console, args)` / `errTo(console, args)` | an explicit `io.Console`, for example `app.console`, or a fake one in tests |
| `format(buffer, args)` | nowhere: returns the text in your buffer |

Each call renders one line into a 2 KiB stack buffer and writes it with a
single `print`, so lines from different threads are not interleaved
mid-line. A line longer than the buffer is cut and ends with `...[truncated]`
instead of being dropped.

`console.dbg` is the "where did this print come from?" variant:

```text
[src/main.ara:12] count=3 total=40
```

---

## Structs

### `const SourceLocation = struct`

Where `@src()` points; filled in by the compiler at the call site.


**Fields:**

- `file`
- `line`
- `column`

## Functions

### `fn marker(``)`

### `fn put(`buf, pos, text`)`

### `fn putNumber(`buf, pos, value`)`

### `fn putValue(`buf, pos, value`)`

### `fn compose(`buf, args`)`

Render `args` (without the newline) into `buf`; returns the byte count. If the
text did not fit, it is cut and ends with the truncation marker.


### `fn withMarker(`buf, pos`)`

Append the truncation marker at `pos` (room is always reserved).


### `fn format(`dest, args`)`

Render `args` into `dest` exactly as `log` would (no trailing newline) and
return the length, or `null` if `dest` is too small for the whole text.
Use it to build a string instead of printing.


### `fn line(`buf, prefix_pos, args`)`

### `fn logTo(`console, args`)`

Print the values to `console`'s standard output.


### `fn errTo(`console, args`)`

Print the values to `console`'s standard error.


### `fn log(`args`)`

Print the values to standard output, separated by spaces, plus a newline.


### `fn err(`args`)`

Like `log`, to standard error.


### `fn dbg(`args, loc`)`

Print the values to standard error prefixed with `[file:line]` of the call,
so a stray print is easy to find and remove. Name the values with a struct
literal to see what each one is: `console.dbg(.{ .count = count })`.


