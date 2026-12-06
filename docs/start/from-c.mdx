---
title: "Àrà for C programmers"
description: "How C habits map onto Àrà: header imports instead of #include, typed integers, optional pointers instead of NULL, tagged unions, and cleanup that runs by itself."
sidebar:
  label: From C
---

<ChapterHeader part="Start" minutes={8} />

Àrà is built to work with C. A C header becomes a typed module, and a call to
a C function looks like a call to an Àrà function. What changes is the
language around the calls: integer conversions are explicit, a pointer that may
be absent is declared as optional, and cleanup is attached to the type rather
than left to your memory.

## What carries over

- The same machine model: fixed-size integers, structs, pointers, arrays and enums.
- Direct calls into C libraries, with no binding code to write.
- Values you can place exactly, such as `extern struct` with C's layout.
- Control over where memory comes from. Allocators replace `malloc` and `free`.

## Side by side

| C | Àrà |
| --- | --- |
| `#include <stdio.h>` | `const stdio = @import("stdio.h");` |
| `printf("hi %d\n", n);` | `stdio.printf("hi %d\n", n);` |
| `int` | `i32`, or `c_int` at the C boundary |
| `unsigned char` | `u8` |
| `size_t` | `usize` |
| `const char *s = "hi";` | `const s: CStr = "hi";` |
| `struct P { int x; int y; };` | `const P = struct { x: i32, y: i32 };`; `extern struct` for C's layout |
| `enum Color { RED, GREEN };` | `const Color = enum { red, green };` |
| tagged data with a `tag` field | `union(enum) { ... }` with an exhaustive `switch` |
| `NULL` | `null`, only on an optional pointer `?*T` |
| `int a[4] = {4, 8, 15, 16};` | `const a: [4]u8 = [4, 8, 15, 16];` |
| `a[i]`, `*p` | `a[i]`, `p.*` |
| `#define N 4` | `const N: usize = 4;` |
| `malloc` / `free` | an allocator with `defer`; see the [heap chapter](/docs/guide/memory/heap) |

## Calling C is a direct import

`const stdio = @import("stdio.h");` loads the header. The compiler reads it with
clang, so the types and function signatures come from the header itself.
A string literal passed where C wants a `char *` is converted for you, and the
compiler checks a `printf` format string against the argument types.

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
/>

## Integers never convert silently

C converts between integer types for you, and it can lose bits without a
warning. Àrà's `as` only converts when no value is lost. To narrow on purpose,
call `@truncate` and name the target type.

<CompilerSays
  code={`const total: u32 = read_total();
return total as u8;`}
  mark={2}
  error="A3015"
  message="'as' requires a lossless conversion; use @truncate for deliberate narrowing"
  help="use a supported explicit conversion with compatible source and destination types"
  at="main.ara:2:8"
/>

## `NULL` becomes an optional pointer

A C pointer may be null at any time. In Àrà a pointer that may be absent has
an optional type, `?*T`. Test it with `if (q) |ptr|`, which binds the pointer
only when it is present.

<Program
  file="nullable.ara"
  code={`fn main() u8 {
    var x: u8 = 5;
    const p: ?*u8 = null;
    const q: ?*u8 = &x;
    if (q) |ptr| {
        return ptr.* + 1;
    }
    _ = p;
    return 0;
}`}
  output=""
  exit={6}
  note="`q` is present, so the branch runs and returns 5 + 1."
/>

## Enums and tagged unions have exhaustive `switch`

A C `switch` falls through when you forget a `break`, and it does not check
that you covered every value. An Àrà `switch` covers every case or it does not
compile, and an arm does not fall into the next one.

<Program
  file="color.ara"
  code={`const Color = enum {
    red,
    green,
    blue,
};

fn code(c: Color) u8 {
    return switch (c) {
        .red => 1,
        .green => 2,
        .blue => 3,
    };
}

fn main() u8 {
    return code(Color.green);
}`}
  output=""
  exit={2}
/>

## Arrays are values with a length

A fixed array knows its size, and you index it with `a[i]`. Slices take the
form `a[0..]` and carry their length with them. The array literal is written
`[4, 8, 15, 16]`, and its type comes from the binding.

<Program
  file="array.ara"
  code={`fn main() u8 {
    const nums: [4]u8 = [4, 8, 15, 16];
    return nums[2];
}`}
  output=""
  exit={15}
/>

## Traps

- **Only literals convert to `[*c]const c_char`.** That includes multi-line `"""..."""` and raw `r"..."` literals, and a `const` bound to a literal. A `var`, a parameter, or a dynamic slice `[]const u8` may lack a trailing NUL, so convert it with a helper or a NUL-terminated buffer.
- **Header names are simple.** An absolute path, a `..` segment or an environment variable is rejected. Put the header on the include path declared in the build.
- **C layout is opt-in.** A plain `struct` makes no layout promise. Use `extern struct` when a C library needs the layout.
- **An untagged `union` does not record which field is live.** Use `union(enum)` for data you read safely.
- **Preprocessor defines belong to the build.** A header that needs `#define` values is declared as a typed C module in `build.ara`. Write a plain `#define N 4` as a `const` instead. See the [C interop chapter](/docs/guide/c-interop).

<Recap>
- `@import("header.h")` loads a C header as a typed module.
- Integers convert only when no value is lost. Narrow with `@truncate(T, value)`.
- A pointer that may be null has the type `?*T`. Use `null` only there.
- `switch` is exhaustive, and an arm does not fall through.
- Arrays and slices know their length. A plain `struct` makes no layout promise.
</Recap>

Read more in [C interop](/docs/guide/c-interop), [the basics](/docs/guide/basics), and [the memory chapter](/docs/guide/memory).

<NextUp prev="A 15-minute tour" prevHref="/docs/start/tour" next="Basics" nextHref="/docs/guide/basics" />
