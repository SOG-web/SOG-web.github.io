---
title: Values and types
description: How a program starts and ends, how to name values with var and const, and the basic kinds of value you will use every day - numbers, text, and tuples.
sidebar:
  label: Values and types
---

<ChapterHeader part="Part I · Basics" minutes={16} status="language.final-syntax" needs="Quickstart" needsHref="/docs/guide/quickstart" />

A program is a list of instructions that works on **values**: numbers, text, yes/no answers.
This chapter shows how an Ara program starts and ends, how you give a value a name,
and what the basic kinds of value look like. Most examples report their result as an
**exit status**, a small number a program hands back to the shell when it finishes. That
lets you run each example and check it from the terminal.

<Objectives>
  <li>write a `main` whose return value becomes the exit status</li>
  <li>name values with `var` and `const`, and know which one to reach for</li>
  <li>use integers safely: overflow, wrapping, saturating, and conversions</li>
  <li>write text and tuple literals, and read the error the compiler gives for a bad one</li>
</Objectives>

## Entry point

Every program has a `main` function. The program starts there, and the value `main`
returns becomes the exit status:

<Program
  file="entry.ara"
  code={`fn main() u8 {
    var total = 0;
    for (0..6) |i| {
        total = total + 7;
    }
    return total;
}`}
  exit={42}
  note="Six sevens make 42, and that is the exit status."
/>

Compile and run it, then ask the shell for the status:

```bash
araba entry.ara entry && ./entry; echo $?
```

`fn main() u8` reads as "a function named `main` that gives back an unsigned 8-bit
integer". The `u8` is a *type*: it says what kind of value this is and how big it is. An
exit status is one byte, so `u8` fits it.

`main` takes no parameters, or a single `app: *process.App` (see the
[runtime lifecycle](/docs/api/runtime/lifecycle) and
[Ambient Context](/docs/language-reference/ambient-context) for `context.*` capability injection). Its return type decides the exit status:

| Return type | Exit status |
| --- | --- |
| any integer (`u8`, `i32`, ...) | the value, cast to `i32` |
| `void` | `0` |
| `noreturn` | the body never returns, so there is no status |
| `E!T` or `anyerror!T` | on success, the payload `T` follows the rows above; on error, `error: <name>` goes to stderr and the status is `1` |
| `?T` | on a value, the payload `T` follows the rows above; on `null`, the status is `1` |
| a struct implementing `std.process.ExitStatus` | the result of its `toExitCode` method |

`E!T` is an *error union* and `?T` is an *optional*. [Errors and cleanup](/docs/guide/errors-and-cleanup)
teaches both. For now, notice only that `main` may return them.

`std.process.ExitCode` is the ordinary way to pick an exact status:

```ara
const process = @import("std.process");

fn main() process.ExitCode {
    return process.ExitCode.failure(2);
}
```

Any return type that is not in the table is rejected with diagnostic `A3001`.

<QuickCheck
  question="A program's `main` returns `void`. What status does the process report?"
  options={[
    "1",
    "*0",
    "The program is rejected at compile time",
  ]}
  explain="A `void` return maps to status 0. Only a return type outside the table above is rejected, with A3001."
/>

## Variables and constants

A **binding** gives a name to a value. Ara has two ways to make one:

| Keyword | Meaning |
| --- | --- |
| `const` | set once, where it is declared. It never changes. |
| `var` | a variable. You may assign to it again. |

<Program
  file="bindings.ara"
  code={`fn main() u8 {
    var count: u8 = 40;
    const step: u8 = 2;
    count = count + step;
    return count;
}`}
  exit={42}
  note="`count` changes once. `step` never does."
/>

The `: u8` after a name is its type. You can leave it off when the value already says
what the type is: `var total = 0;` works. Start with `const`, and change it to `var`
only when you find you need to assign again. The compiler tells you when you were
wrong:

<CompilerSays
  code={`fn main() u8 {
    const step: u8 = 2;
    step = 3;
    return step;
}`}
  mark={3}
  error="A3008"
  message="cannot assign to a read-only value"
  help="declare the binding with `var` if mutation is intended"
  at="main.ara:3:5"
/>

### Values known at compile time

Some values are known while the compiler runs, before the program does. The keyword
`comptime` asks for that. A `comptime` parameter must receive a literal or another
compile-time value. Passing a runtime `var` there is `error[A3042]`:

<Program
  file="comptime_param.ara"
  code={`fn add_c(comptime a: i32, b: i32) i32 {
    return a + b;
}

fn main() u8 {
    const limit: u16 = 6;
    if (limit != 6) return 1;
    return @truncate(u8, add_c(42, 0));
}`}
  exit={42}
  note="`add_c` takes its first argument at compile time, so the call site passes a literal."
/>

Three compile-time builtins report problems while compiling:

- `@compileError("message")` fails the build with `error[A3043]`.
- `@compileLog(...)` prints compile-time values, then fails with `error[A3044]`.
- `@embedFile("name")` embeds a file's bytes. The name must be declared under `.inputs` in `araba.aon`, or you get `error[A3045]`.

The full story is in [Compile-time execution](/docs/guide/comptime).

### Names at the top of a file

At the top level of a file, `const` declares a compile-time constant. Add `pub` to let
other files that import this one use it. Without `pub` it stays private:

```ara
pub const max_items: usize = 100;
const scale: i32 = 5;
```

Every file is a **module**. A literal `@import` returns one, and you bind it to a name.
`.h` names go through the C frontend; everything else resolves to Ara and package files:

```ara
const math_constants = @import("math.constants");
const circle_pi = math_constants.pi;
pub const constants = @import("math.constants");
```

A top-level `var` is a real, mutable global. It is not a compile-time value like `const`.
Its initializer must still be a compile-time constant, and its type must be an integer,
float, or bool. Structs, pointers, and slices are not allowed there:

```ara
var request_count: i32 = 0;

fn recordRequest() void {
    request_count = request_count + 1;
}
```

`pub` and `module.name` access work the same as for `const`:

```ara
// counters.ara
pub var total: i32 = 0;

// main.ara
const counters = @import("counters");
counters.total = counters.total + 1;
```

Prefix `var` with `threadlocal` to give every operating-system thread its own copy.
A write on one thread is invisible to the others. [Concurrency](/docs/guide/concurrency)
covers when that helps.

```ara
threadlocal var request_depth: i32 = 0;
```

## Comments

Line comments use `//` through the end of the line. Block comments use `/* ... */` and
**nest**, as in Zig, so an inner `/* ... */` does not close the outer one:

```ara
// line comment
/// doc-style line comment (same to the compiler; editors highlight it as docs)
const answer = 40 /* trailing */ + 2;
/* multi-line
 * block
 */
/* outer /* inner */ still outer */
```

An unterminated `/*` is lexical error `A1001`.

## Syntax diagnostics

When the parser meets something it did not expect, it says what it wanted. Leave the
`;` off `const a = 5` and it reports `expected ;` at the end of that line. The parser
keeps going after an error, so your editor can show a second mistake instead of hiding
it behind the first.

<CompilerSays
  code={`fn main() u8 {
    const a = 5
    return 42;
}`}
  mark={2}
  error="A2001"
  message="expected `;`"
  help="check the surrounding delimiters and statement syntax"
  at="main.ara:2:16"
/>

Ara also rejects spellings borrowed from other languages, and each rejection names the
spelling to use instead:

| You wrote | Ara spelling | Diagnostic |
| --- | --- | --- |
| `[_]i32{ 1, 2, 3 }` | `[1, 2, 3]` | `A2710` |
| `inline for (...)` | `comptime for (...)` | `A2711` |
| `0...9` in a `switch` pattern | `0..=9` | `A2712` |
| `fn(x: i32) i32 { ... }` as a value | `\|x: i32\| ...` | `A2713` |
| `errdefer x = 1;` | `errdefer { x = 1; };` | `A2714` |

The span and recovery rules are in
[Syntax diagnostics and recovery](/docs/language-reference/surface#syntax-diagnostics-and-recovery).

## Numbers

Integer types are `i8` through `i128`, `u8` through `u128`, and the pointer-sized `isize`
and `usize`. The letter says whether the type is signed (`i`) or unsigned (`u`), and the
number is the size in bits. A `u8` holds 0 to 255. Floating-point types are `f16`, `f32`,
`f64`, and `f128`. See [integers](/docs/language-reference/types/integers) and
[floats](/docs/language-reference/types/floats) for the full lists.

A number that does not fit its type is a mistake. Ara catches it, in one of two ways. If the compiler
can see it, it refuses to build:

<CompilerSays
  code={`fn main() u8 {
    const port_len: usize = 3;
    const base = 16 + port_len;
    const byte_value: u8 = 1;
    const x = 300 + byte_value;
    return @truncate(u8, base + x);
}`}
  mark={5}
  error="A3003"
  message="value does not fit in u8"
  help="use a wider type or a value that fits the destination type"
  at="main.ara:5:15"
/>

If the value is only known while running, a checked build **traps**: it stops with a
message instead of carrying on with a wrong answer. Which builds are checked is decided
by the build profile. `debug`, `release-safe`, and `release-small` check `+`, `-`, `*`,
`/`, and `%` for overflow and for division by zero. Under `--fast`, `--no-checked`, or
`release-fast`, `+`, `-`, and `*` wrap around instead.

### Operators that say what you mean

You can state your intent no matter which profile is active:

| Operator | Behavior |
| --- | --- |
| `+`, `-`, `*` | ordinary arithmetic; traps or wraps depending on the build profile |
| `+%`, `-%`, `*%` | always wrap around |
| `+\|`, `-\|`, `*\|` | always saturate: clamp at the type's smallest or largest value |
| `/`, `%` | no wrapping or saturating form exist |

<Program
  file="numbers.ara"
  code={`fn main() u8 {
    var total: u8 = 0;
    total += 40;
    total *= 2;
    total /= 4;
    const wrapped: u8 = 250 +% 10;
    const capped: u8 = 250 +| 10;
    if (capped != 255) return 1;
    return total + wrapped + 18;
}`}
  exit={42}
  note="20 + 4 + 18. `250 +% 10` wraps around to 4, and `250 +| 10` saturates at 255."
/>

Every one of these operators, plus the bitwise operators (`&`, `|`, `^`) and shifts
(`<<`, `>>`), has a compound form: `x += v` means `x = x + v`, with `x` evaluated once.
The target must be a `var` of integer or float type. `_ += v` is rejected; write
`_ = expr;` to throw a value away. [Operators](/docs/language-reference/operators) lists them all.

```ara
const mask: u8 = 0b1111 | 0b0010;
const shifted: u8 = 1 << 4;
const remainder: i32 = 10 % 3;
```

### Converting between number types

Ara never converts a number silently when it could lose information. You pick the
conversion, and its name says what happens to a value that does not fit:

| Operation | Behavior |
| --- | --- |
| `@as(T, value)` or `value as T` | only when the compiler can prove nothing is lost (widening, or a constant that fits) |
| `@truncate(T, value)` | deliberately wraps or truncates. The name is the warning label. |
| `@intCast(T, value)` | returns `?T`: a value when it fits, `null` when it does not |
| `@saturate(T, value)` | clamps to the smallest or largest value of `T` |
| `@bitCast(T, value)` | reinterprets the bits. Both types must be the same size. |

Mixing signed and unsigned operands in arithmetic is `A3009`, and the fix is one of the
conversions above.

### Shift counts

Shifting a value by its own bit width or more has no meaningful answer. When the count
is known at compile time that is a compile error (`A3004`). When it is only known at
run time, a checked build traps:

<Program
  file="shift.ara"
  code={`fn scaled(value: u32, count: u32) u32 {
    return value << count;
}

fn main() u8 {
    var count: u32 = 32;
    return @truncate(u8, scaled(1, count));
}`}
  exit={101}
  output=""
  note="A checked build stops with a panic message on stderr and a nonzero status. The message is `panic: shift amount is too large: shift 32 >= 32 at ...`."
/>

To make the count safe by construction, mask it. The compiler proves `count & 31 < 32` and
drops the check:

```ara
fn scaled(value: u32, count: u32) u32 {
    return value << (count & 31); // no runtime check needed
}
```

## String literals

Text in double quotes is UTF-8 **text** by default, with type `str`. When the context already
expects another type, the same spelling becomes that type: a slice of bytes, or a C string.
You never need a `b` or `c` prefix:

<Program
  file="strings.ara"
  code={`fn main() u8 {
    const text: str = "hi";
    const bytes: []const u8 = "hi";
    const c_name: CStr = "hi";
    if (text.len != 2) {
        return 1;
    }
    if (text == "hi") {
        return 42;
    }
    _ = bytes;
    _ = c_name;
    return 2;
}`}
  exit={42}
  note="One spelling, three types. The expected type picks which."
/>

When a literal is used as a `[:0]const u8` or `CStr`, a trailing NUL byte is stored for C. That
byte is not part of `.len`. Owned `String` and `CString` values are never made
implicitly from a literal. [Strings](/docs/guide/strings) is the full chapter.

### Forms of literal

| Form | Notes |
| --- | --- |
| `'A'`, `'\n'`, `'\x41'`, `'\u{41}'` | A character literal is a `char` by default. With `: u8` it accepts one byte only. |
| `'λ'`, `'\u{3BB}'` | A Unicode scalar `char`, never a silent single-byte cast. |
| `"""..."""` | A multiline string. Escapes still apply and newlines are kept. |
| `r"..."`, `r"""..."""` | A raw string. Backslashes are literal. |
| `"a" + "b"` | Compile-time concatenation of known string constants. |
| `f"hi {name}"` | Compile-time interpolation. Embeds must be compile-time strings or integers. |

Text equality compares exact UTF-8 bytes. To join text at run time, use `String` or
`StringBuilder` from `std.text.string`, or `BytesBuilder` from `std.mem.bytes`. There is
no allocating `+`. See [Native strings](/docs/language-reference/native-strings).

### Literals passed to C

A literal passed to a C parameter that expects `[*c]const c_char` or `[*c]const u8` becomes a
pointer to its first byte. You do not need a `[N]c_char` array:

```ara
const stdio = @import("stdio.h");

fn main() u8 {
    stdio.printf("hello %d\n", 42);
    return 0;
}
```

Every literal form gets this treatment (`"..."`, `"""..."""`, `r"..."`), as do `f"..."`
interpolations that fold to a literal and a `const` bound to a literal (`const banner = "hi";`
then `stdio.puts(banner)`), whether it is local, module-level, or imported from another module.
A `var`, a `str` parameter, or a dynamic `[]const u8` is a pointer and a length and may lack
the trailing NUL. Give C an
explicit helper or a buffer you NUL-terminate yourself. See [C interop](/docs/guide/c-interop).

### A literal is never writable

A literal's bytes live in read-only storage. A bare literal has type `str`, a *borrowed*
view of text. Writing `var` on the binding only lets you point the name at other text. It
does not make the bytes writable:

<CompilerSays
  code={`fn main() u8 {
    var word = "hello world";
    word.asBytes()[0] = 'H';
    return 0;
}`}
  mark={3}
  error="A3008"
  message="cannot assign to a read-only value"
  help="declare the binding with `var` if mutation is intended"
  at="main.ara:3:5"
/>

Indexing a `str` with an integer is rejected too. Use `asBytes()[i]`, `codepoints()`, or
`graphemes()`. To get bytes you may change, copy the literal into a sized array. An
array of known size can live on the stack:

<Program
  file="stack_text.ara"
  code={`fn main() u8 {
    var storage: [12]u8 = "hello world";
    var word: []u8 = storage[0..11];
    word[0] = 'H';
    if (word[0] != 'H') return 1;
    return 42;
}`}
  exit={42}
  note="The explicit array type `[12]u8` asks for an owned copy of the bytes."
/>

Three types are worth telling apart: `[]u8` is a mutable view of bytes, `str` is a borrowed
UTF-8 view, and `String` is an owned, growable UTF-8 value that lives on the heap and is
cleaned up once. For heap text see [Owned heap text](#owned-heap-text).

## Tuples

A **tuple** groups two or more values, which may have different types. Read a field by
position with `.0`, `.1`, and so on:

```ara
const point: (i32, i32) = (10, 20);
const x = point.0;
const nested = ((1, 2), 3);
const first = nested.0.0;
```

A tuple can also be taken apart in one step, where you bind it:

<Program
  file="tuples.ara"
  code={`fn lookup(key: []const u8, generation: u32) ([]const u8, u32) {
    return key, generation;
}

fn classify(pair: ([]const u8, u32)) bool {
    return pair.1 > 0;
}

pub fn main() u8 {
    const value, const generation = lookup("t1", 7);
    const (a, b) = lookup("t2", 9);
    const _, current_generation = lookup("t3", 11);
    if (!classify(lookup("t4", 13))) return 1;
    if (generation != 7) return 2;
    if (value.len != a.len) return 3;
    if (current_generation + b != 20) return 4;
    return 42;
}`}
  exit={42}
  note="`return a, b;` means `return (a, b);`, and `const a, b = v;` means `const (a, b) = v;`. One file can mix both spellings."
/>

`_` skips a position. A `var` list makes every name in it mutable. A mixed list such as
`const a, var b = value;` is rejected, because mutability belongs to the whole binding,
not to one name.

:::note[Punctuation]
`(x)` is just a grouped expression, not a tuple. A one-element tuple is `(x,)` and the
empty tuple is `()`. A `return a, b;` that disagrees with the declared result, a binder list
over something that is not a tuple (`const a, b = 5;`), or a binder list with the wrong
number of names (`const (a, b) = (1, 2, 3);`) is `A3009`.
:::

When the pieces have meanings a reader should see at the call site, such as
`result.value` and `result.generation`, return a named struct instead. Names keep hover,
completion, and diagnostics pointing at words rather than numbers. Structs are the next
chapter but one, after [Functions](/docs/guide/basics-functions) and
[Control flow](/docs/guide/basics-control-flow). The type reference is
[tuples](/docs/language-reference/types/tuples).

## Details

These rules matter at the edges. Skip them on a first read.

### How a literal gets its type

An integer literal with no suffix takes its type from context. A typed `const`, a
parameter, a return type, a call argument, a slice bound, or an explicit `@as(T, literal)`
all provide that context. A value above 255 is accepted when the target type can hold it.

In an expression that mixes a literal with a typed operand, the literal takes the
operand's type before the range check, whatever else surrounds it. In
`const base = 16 + port_len`, `return 16 + port_len`, `takes(16 + port_len)`, and
`buffer[15..15 + port_len]`, the literal becomes a `usize` because `port_len` is, and
the order of the operands does not matter. An all-literal expression with no context
keeps the default `u8`, and an explicit type settles it:
`const annotated: usize = 16 + 4`. `usize` and `isize` ranges follow the target's
pointer width.

### Compile-time conditionals

`comptime if (cond)` needs a condition the compiler can evaluate: a compile-time value, or a
call to a trivial predicate that returns one. `comptime { ... }` is shorthand for
`comptime if (true) { ... }`. A `comptime if` is allowed only in statement position, and a
conditional declaration at file scope is not accepted.

### Run-time panic messages

On hosted targets, a failed run-time check flushes buffered output and then writes a message
to stderr:

| Failure | Message |
| --- | --- |
| integer overflow | `panic: integer overflow: 250 + 10 does not fit in u8 at file.ara:3:19` |
| wide integer overflow | `panic: integer overflow in i128 (+)` plus the source location |
| index out of bounds | `panic: index out of bounds: index 5, len 3 at ...` |
| division by zero | `panic: division by zero at ...` |
| shift count too large | `panic: shift amount is too large: shift 32 >= 32 at ...` |
| checked `unreachable` or unwrap | the failed condition (`reached unreachable code`, `attempt to unwrap null`, `attempt to unwrap error`, or `integer cast overflow`) with `file:line:col` |

With `runtime.panic` linked, the message goes through its handler, which also prints a
backtrace. A freestanding build has no C library and keeps only the bare trap.

### Owned heap text

Text you can change on the heap needs an allocator and `String` from `std.text.string`:

```ara
const alloc = @import("std.mem.alloc");
const string = @import("std.text.string");

fn build_text(allocator: *const dyn alloc.Allocator) !void {
    var owned = try string.String.from(allocator, "Ara");
    defer owned.deinit();
    try owned.append("!");
}
```

<Recap>
- `main` returns the exit status. `void` means `0`, and a return type outside the table is `A3001`.
- `const` is set once. `var` can be assigned again. Start with `const`.
- `comptime` values must be known while compiling.
- `+` traps or wraps depending on the build profile. `+%` always wraps and `+|` always saturates. Conversions are explicit.
- A `"..."` literal is text by default, and its bytes are read-only. A tuple groups values by position.
</Recap>

<NextUp prev="Quickstart" prevHref="/docs/guide/quickstart" next="Functions" nextHref="/docs/guide/basics-functions" />
