---
title: Strings
description: Text in Ara is UTF-8 by default. Learn str for borrowed text, String for owned text, contextual literals, char, and CStr for C boundaries.
sidebar:
  label: Strings
---

<ChapterHeader part="Part II · Memory" minutes={8} status="language.native-strings" needs="Structs" needsHref="/docs/guide/structs-and-methods" />

Ara separates text by who owns it. A `str` is a borrowed view of valid UTF-8,
a `String` owns its bytes and frees them when it goes out of scope, and a
`CStr` is a view of bytes that end in a zero, which is what C expects. This
page shows how to pick between them, and how a plain `"..."` literal becomes
whichever one the context asks for.

<Objectives>
  <li>pick `str`, `String`, or `CStr` for a value</li>
  <li>let a `"..."` literal take its type from context</li>
  <li>index bytes and characters explicitly, never by accident</li>
  <li>build an owned `String` with an allocator</li>
</Objectives>

## Borrowed text: `str`

A `str` is what you get from a literal. It is read-only, always valid UTF-8,
and it knows its length. Read it through `.len`, `.isEmpty()` and `.asBytes()`.

<Program
  file="main.ara"
  code={`fn main() u8 {
    const text: str = "hello";
    if (text.len != 5) return 1;
    if (text.isEmpty()) return 2;
    const bytes = text.asBytes();
    if (bytes.len != 5) return 3;
    return 42;
}`}
  exit={42}
  note={`A str has the length of its bytes, not of its characters. "λ" is one character and two bytes.`}
/>

<ComingFrom
  rust="`str` is close to Rust's `&str`: a borrowed, UTF-8 view. The difference is that Ara checks the view's owner with the same provenance rules as every other pointer, so you never write a lifetime."
  zig="Zig has no text type. A string is a `[]const u8` of bytes. Ara keeps that byte view as `[]const u8`, and adds `str` for text whose UTF-8 validity the compiler knows."
  c="A C string is a `char *` that ends in `0`. Ara's `str` carries its length and never needs a terminator. Use `CStr` only at the C boundary."
/>

## One literal, four types

A `"..."` literal does not have a fixed type. It takes its **expected type**
from the declaration, parameter, return value or field it is written into. With
no expected type, it is a `str`.

| Written as | Type you get | Terminated by a zero? |
| --- | --- | --- |
| `const text: str = "hello";` | `str` | no |
| `const bytes: []const u8 = "hello";` | `[]const u8` | no |
| `const terminated: [:0]const u8 = "hello";` | `[:0]const u8` | yes |
| `const c_name: CStr = "hello";` | `CStr` | yes |

<Program
  file="literals.ara"
  code={`fn main() u8 {
    const text: str = "hello";
    const bytes: []const u8 = "hello";
    const terminated: [:0]const u8 = "hello";
    const c_name: CStr = "hello";
    if (text.len != 5) return 1;
    if (bytes.len != 5) return 2;
    if (terminated.len != 5) return 3;
    if (c_name.len != 5) return 4;
    return 42;
}`}
  exit={42}
/>

Contextual typing never allocates. A literal can become a borrowed view, but
it can never become an owner. That is why assigning a literal to `String`
fails:

<CompilerSays
  code={`const text_string = @import("std.text.string");

fn main() u8 {
    const bad: text_string.String = "nope";
    _ = bad;
    return 0;
}`}
  mark={4}
  error="A3058"
  message={`string literal cannot implicitly allocate a String; use \`try String.from(allocator, "...")\``}
  help={`construct explicitly with an allocator: \`try String.from(allocator, "...")\` or \`try CString.from(allocator, "...")\``}
  at="main.ara:4:37"
/>

## Characters: `char`

`char` holds one Unicode scalar value in 32 bits. It is not the C `char`. A
single-quoted literal defaults to `char`. When the expected type is `u8`, the
literal must fit in one byte, so `'B'` works without a `b` prefix. A non-ASCII
character such as `'λ'` does not silently become one byte.

<Program
  file="chars.ara"
  code={`fn main() u8 {
    const letter: char = 'A';
    const lambda: char = 'λ';
    const ascii: u8 = 'B';
    if (@bitCast(u32, letter) != 65) return 1;
    if (@bitCast(u32, lambda) != 0x3BB) return 2;
    if (ascii != 66) return 3;
    return 42;
}`}
  exit={42}
/>

## Indexing is explicit

You cannot write `text[2]` on a `str`. The compiler does not know whether you
mean the third byte, the third character, or the third grapheme cluster, so it
refuses the index and names the three ways out.

<CompilerSays
  code={`fn main() u8 {
    const text: str = "hello";
    const n = text[2];
    return n;
}`}
  mark={3}
  error="A3059"
  message={`integer indexing of text is ambiguous; use \`asBytes()[i]\`, \`codepoints()\`, or \`graphemes()\``}
  help={`index bytes via \`text.asBytes()[i]\`, or iterate with \`codepoints()\` / \`graphemes()\``}
  at="main.ara:3:15"
/>

Pick the view you mean. Bytes are the fast, exact choice:

<Program
  file="bytes.ara"
  code={`fn main() u8 {
    const text: str = "hello";
    const byte = text.asBytes()[2];
    if (byte != 'l') return 1;
    return 42;
}`}
  exit={42}
/>

## Owned text: `String`

A `String` owns heap memory from an allocator you pass in. It is a resource, so
it has exactly one owner, and it frees its bytes when that owner's scope ends.
`String` is not a builtin. Import it from `std.text.string`.

Build one with `String.from`, which checks the UTF-8. Grow it with `append`.
`String.from` returns an error when the bytes are not valid UTF-8, and
`fromBytesLossy` replaces each bad byte with U+FFFD instead.

<Program
  file="owned.ara"
  code={`const alloc = @import("std.mem.alloc");
const text_string = @import("std.text.string");
const str = @import("std.text.str");

fn main() u8 {
    var smp = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &smp;
    var owned = text_string.String.from(allocator, "Ara") catch return 1;
    owned.append(" API") catch return 2;
    if (!str.eql(owned.asStr(), "Ara API")) return 3;

    var c_owned = text_string.CString.from(allocator, owned.asStr()) catch return 4;
    if (c_owned.asCStr().len != 7) return 5;
    return 42;
}`}
  command="araba --target=x86_64-linux-gnu owned.ara owned"
  note="On macOS this program does not build yet, because std.mem.alloc hits a known host issue. It compiles for Linux x86-64. Run it on that target to see exit status 42."
/>

`String` and `CString` free themselves at the end of their scope. The allocator
is borrowed, not owned, so it must outlive every string made from it.

<Compare>
  <CompareCard title="String" tone="violet" tag="owned UTF-8">
    `String.from`, `fromBytes` (rejects invalid UTF-8), `fromBytesLossy` (replaces bad bytes with U+FFFD). Grow with `reserve`, `append`, `appendChar`, `truncate`, `clear`. Turn a `StringBuilder` into one with `finish`.
  </CompareCard>
  <CompareCard title="CString" tone="rust" tag="owned, zero-ended">
    `CString.from(allocator, text)` fails with `error.InteriorNul` if the text contains a zero byte. Its bytes end in a zero, so it can go straight to C.
  </CompareCard>
</Compare>

:::tip[Builder]
Use `StringBuilder` when you add many pieces. Call `finish()` to get the
`String`. The builder then stays usable for the next value.
:::

## C strings: `CStr`

A `CStr` is a view of bytes that end in a zero, with no zero inside. It need not
be valid UTF-8. Use it when a C function must read a string.

A zero byte inside a `CStr` literal would cut the string short in C, so the
compiler rejects it:

<CompilerSays
  code={`fn main() u8 {
    const name: CStr = "a\\x00b";
    _ = name;
    return 0;
}`}
  mark={2}
  error="A3057"
  message={`CStr literal cannot contain an interior NUL; trailing storage NUL is added automatically`}
  help={`remove the interior \`\\0\` / NUL byte, or use a byte slice type instead of \`CStr\``}
  at="main.ara:2:24"
/>

The C boundary rules, including why a slice is not a C string, are in
[C interop](/docs/guide/c-interop#a-slice-is-not-a-c-string).

## Strings and concurrency

Borrowed text follows its owner. A `str` or `CStr` follows the rules for
its owner (or for static data) and for `Sync`. A `String` or `CString` can be transferred to
another task when it was made with an allocator that is safe to share between
threads.

## Standard library

The owned algorithms live in `std.text.string`. The byte algorithms live in
`std.text.str`, which works on `str` and `[]const u8` values.

| Module | You use it for |
| --- | --- |
| `std.text.str` | equality, search, trim, split, join, replace, case |
| `std.text.string` | `String`, `StringBuilder`, `CString` |
| `std.text.unicode` | validation, decoding, character count, display width |
| `std.text.strconv` | number and bool parsing and formatting |

Byte helpers that write into a buffer you pass in return the length written,
or `null` when the buffer is too small. The `*Alloc` variants allocate their
result.

<QuickCheck
  question={`A function takes a \`String\`, and you call it with "hello". What happens?`}
  options={[
    "The literal is copied into a new String automatically",
    "*Error A3058: a string literal cannot implicitly allocate a String",
    "It compiles, and the String owns the literal's bytes",
  ]}
  explain="A literal is a borrowed view that lives in static memory. Making a String needs an allocator, and Ara never allocates behind your back."
  hint={`Write \`try String.from(allocator, "hello")\` so the allocation is visible at the call site.`}
/>

<Recap>
- `str` is a borrowed, valid UTF-8 view. `String` owns its bytes. `CStr` is a zero-ended view for C.
- A `"..."` literal takes its type from context. With no context, it is a `str`. A literal never allocates.
- Indexing text is explicit: choose `asBytes()`, `codepoints()`, or `graphemes()`.
- `String` and `CString` take an allocator and free themselves at scope end.
</Recap>

<NextUp prev="Memory diagnostics" prevHref="/docs/guide/memory/diagnostics" next="Generics" nextHref="/docs/guide/generics-and-inheritance" />
