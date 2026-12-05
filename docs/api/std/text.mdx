---
title: Text
description: std.text — byte strings, number conversion, owned UTF-8 strings, regular expressions, glob patterns, and formatting.
sidebar:
  label: Text
  icon: type
  order: 4
---

`std.text` is for working with text: searching, splitting, and trimming byte strings, converting between text and numbers, owning UTF-8 strings on the heap, and matching patterns.

## When to reach for it

Àrà strings are byte slices. A string literal has type `[:0]const u8`, which coerces to `[]const u8`: a pointer and a length, plus a zero byte after the end. The text modules work on bytes by default. UTF-8 validation and display width are opt-in.

| You want to | Use | Instead of |
| --- | --- | --- |
| Compare, search, trim, split, or join text you already have | `std.text.str` | Hand-written loops |
| Turn `"8080"` into a number, or a number into text | `std.text.strconv` | Parsing by hand |
| Build text that must own its memory | `std.text.string` (`String`, `StringBuilder`) | A raw `[]u8` you must size and free yourself |
| Assemble raw bytes (protocol frames) | `BytesBuilder` in [Memory & Allocators](/docs/api/std/memory) | `String`, which promises valid UTF-8 |
| Match `user:*` style wildcards | `std.text.glob` | A regular expression |
| Match a real pattern (digits, groups, alternatives) | `std.text.regexp` | `glob` |
| Check or measure UTF-8 | `std.text.unicode` | Byte length |
| Format values into text | `std.text.template` | String concatenation |

## Import

```ara
const str = @import("std.text.str");
const strconv = @import("std.text.strconv");
```

`std.str` is an aggregate that re-exports `str`, `strconv`, `unicode`, `mime`, and `regexp`. Import the leaf you use.

## A first example

Parse one `key = value` line: split, trim, compare, convert.

```ara
const str = @import("std.text.str");
const strconv = @import("std.text.strconv");

fn main() u8 {
    const line: []const u8 = "  port = 8080  ";

    // Split at '=', trim each side, compare, convert.
    var parts = str.splitScalar(line, '=');
    const key = str.trim(parts.next() orelse return 1);
    const value = str.trim(parts.next() orelse return 2);
    if (!str.eql(key, "port")) return 3;

    const port = strconv.parseU64(value) catch return 4;
    if (port != 8080) return 5;
    return 0;
}
```

Nothing here allocates. `trim` and `splitScalar` return views into `line`, so they stay valid only while `line` does. `next()` returns an optional (`?[]const u8`), so `orelse` handles "no more fields". `parseU64` returns an error union, so `catch` handles bad input.

## Key modules

| Module | Purpose | Can fail | Allocates / who owns the result |
| --- | --- | --- | --- |
| `std.text.str` | Equality, search, trim, split, tokenize, join, replace, case, parsing helpers | Buffer helpers return `null` when the destination is too small | Borrowed views. `*Alloc` variants allocate; you free. |
| `std.text.string` | Owning UTF-8 `String`, `StringBuilder`, and `CString` | `error.OutOfMemory`; `error.InvalidUtf8`; `error.InteriorNul` | Yes. The value frees itself at scope exit. The allocator is borrowed. |
| `std.text.strconv` | Parse and format integers (bases 2 to 36), bools, floats | `parse*` returns a `ParseError`; `format*` returns `null` if the buffer is too small | No. `format*` writes into your buffer. |
| `std.text.unicode` | UTF-8 validate, decode, encode, count, display width, case folding | Validation returns a result; decode can reject | No |
| `std.text.mime` | Media-type parsing and extension lookup | `null` when unknown | No |
| `std.text.regexp` | Vendored PCRE2 10.45 8-bit patterns | `CompileError` (`TooComplex`, `Empty`) | `Pattern` frees itself; `findAll`, `captures`, `replaceAll` return owned results |
| `std.text.glob` | `?`, `*`, `[a-z]`, `[^x]`, `\x` wildcards over raw bytes | no | No |
| `std.text.fmt` | Low-level format-spec engine and `Sink` | Returns `null` on a full buffer | Depends on the sink |
| `std.text.render` | Deterministic, address-free rendering of any value; escaping helpers | | `renderAlloc` allocates; `renderBuf` writes to your buffer |
| `std.text.template` | Named and positional fields with full format specs | `formatBuf` returns `null` if too small | `formatAlloc` allocates |
| `std.text.secret` | Wrapper that redacts a value in logs and panics | no | Depends on contents |

## Common patterns

### Own text on the heap

The language's `str`, `CStr`, and `char` are borrowed/value types. Use
`std.text.string` when the text must own heap storage.

| Type | Construction and access | Mutation/lifetime |
| --- | --- | --- |
| `String` | `init`, `withCapacity`, `from`, `fromBytes`, `fromBytesLossy`; `asStr`, `asBytes`, `lenBytes`, `capacityOf`, `isEmpty` | `reserve`, `append`, `appendBytes`, `appendChar`, `truncate`, `clear`, `clone`, `deinit`; drop-managed |
| `StringBuilder` | `init`, `append`, `appendBytes`, `appendChar`, `finish() AllocError!String` | `deinit` before `finish`; `finish` transfers the inner `String` and leaves the builder reusable |
| `CString` | `from(allocator, str) CStringError!CString`; `asCStr`, `asBytes`, `deinit` | rejects interior NUL with `error.InteriorNul`; drop-managed |

`String.from`/`fromBytes` reject invalid UTF-8 with `error.InvalidUtf8`.
`fromBytesLossy` substitutes U+FFFD one bad byte at a time. `appendBytes` is
byte-oriented and does not validate UTF-8; append complete `str` values or
`char` when the `String` invariant must be preserved at the public boundary.

```ara
const alloc = @import("std.mem.alloc");
const text_string = @import("std.text.string");
const str = @import("std.text.str");

fn main() u8 {
    var smp = alloc.SmpAllocator {};
    const allocator = &smp;
    var owned = text_string.String.from(allocator, "Ara") catch return 1;
    owned.append(" API") catch return 2;
    if (!str.eql(owned.asStr(), "Ara API")) return 3;

    var c_owned = text_string.CString.from(allocator, owned.asStr()) catch return 4;
    if (c_owned.asCStr().len != 7) return 5;
    return 0;
}
```

The `String` and `CString` values free themselves at scope exit. The allocator
is borrowed and must outlive them.

---

### PCRE2 regular expressions

`std.text.regexp` binds vendored PCRE2 10.45 directly. It is not a tiny ASCII
matcher and supports PCRE2 syntax (subject to the vendored build).

| Declaration | Contract |
| --- | --- |
| `Pattern.init()` / `Pattern.new(src) CompileError!Pattern` | empty state or compiled program |
| `compile(pattern, src) CompileError!void` | replace any previous compiled program |
| `Pattern.isMatch(text) bool` | true only when PCRE2 matches the **entire** subject |
| `Pattern.find(text) ?MatchSpan` | first match's byte `{ start, end }` |
| `Pattern.findAll(allocator, text) AllocError![]MatchSpan` | owned non-overlapping scan; empty matches advance safely |
| `Pattern.captures(allocator, text) AllocError!?Captures` | owned offset array; group slices borrow `text` |
| `Pattern.replaceAll(allocator, text, replacement) AllocError![]const u8` | owned result; replacement is literal, with no `$1` expansion |
| `Captures.get(index)`, `Captures.named(name)` | borrowed group views or `null` |
| `deinit(pattern)` / method `deinit` | frees the compiled PCRE2 program; `Pattern` is drop-managed |

`CompileError` is `TooComplex` or `Empty`; this wrapper does not expose a
PCRE2 diagnostic offset. A `Captures` value borrows both the `Pattern` and the
subject passed to `captures`; its `deinit` only releases its offset storage.

```ara
const regexp = @import("std.text.regexp");

fn main() u8 {
    var pattern = regexp.Pattern.new("[0-9]+") catch return 1;
    if (!pattern.isMatch("2048")) return 2;
    if (pattern.isMatch("v2048")) return 3;
    const span = pattern.find("v2048x") orelse return 4;
    if (span.start != 1 or span.end != 5) return 5;
    return 0;
}
```


### Glob patterns

`std.text.glob` matches wildcard patterns against raw bytes: no allocation, no
Unicode assumptions, safe for binary keys. It is the language of Redis `KEYS`
and `SCAN MATCH`, and of shell file names.

| Pattern | Matches |
| --- | --- |
| `?` | exactly one byte |
| `*` | any run of bytes, including none |
| `[abc]`, `[a-z]` | one of the listed bytes / one in the range |
| `[^abc]` | one byte that is **not** listed |
| `\x` | the literal byte `x` (`\*`, `\?`, `\[`, `\\`); also inside `[...]` |

`match(pattern, text)` is case-sensitive and `matchNoCase` ignores ASCII case.
Matching never backtracks exponentially, so a hostile pattern such as
`*a*a*a*a*b` cannot hang a server. `isLiteral(pattern)` tells you a pattern has
no wildcards, so `KEYS foo` can be one lookup instead of a scan.

```ara
const glob = @import("std.text.glob");

fn main() u8 {
    if (!glob.match("user:*", "user:42")) return 1;
    if (!glob.match("h[ae]llo", "hello")) return 2;
    if (glob.match("h[^e]llo", "hello")) return 3;
    if (!glob.match("h\\*llo", "h*llo")) return 4;
    if (!glob.matchNoCase("HELLO", "hello")) return 5;
    if (!glob.isLiteral("user:42")) return 6;
    return 0;
}
```


### Converting numbers

`std.text.strconv` parses and formats integers (unsigned and signed, any base
2–36), bools, and floats. `format*` writes into a caller buffer and returns the
length; `parse*` returns `ParseError!T`.

```ara
const str = @import("std.text.str");
const strconv = @import("std.text.strconv");

fn main() u8 {
    const n = strconv.parseI64("-42") catch return 1;
    if (n != -42) return 2;

    const hex = strconv.parseU64Base("ff", 16) catch return 3;
    if (hex != 255) return 4;

    var buf: [16]u8 = [0];
    const written = strconv.formatU64Base(buf[0..], hex, 16) orelse return 5;
    if (!str.eql(buf[0..written], "ff")) return 6;

    if (!(strconv.parseBool("true") catch return 7)) return 8;
    return 0;
}
```

Exit code `0`.


### UTF-8 and formatting

`std.text.unicode.validate` checks well-formed UTF-8; `codepointCount`,
`encode`/`decodeAt`, `displayWidth`, and `caseFold` operate on validated text.

`std.text.template` (also `std.fmt.template`) is the template engine: one
template whose destination entry point selects the sink
(`formatWriter`, `formatAlloc`, `formatBuf`) with named and positional fields
and the full spec grammar (fill, alignment, sign, `#`, zero padding, width,
precision, dynamic `*`, and the type bytes `b c d e E f g o p s x X`). `{{` and
`}}` are literal braces.

```ara
const template = @import("std.text.template");

fn main() u8 {
    var args: [1]template.Arg = [template.named("x", template.uint(200))];
    var buf: [32]u8 = [0];
    _ = template.formatBuf(buf[0..], "x = {x:>4}", args[0..]) orelse return 1;
    return 0;
}
```

`std.text.render` (`std.fmt.render`) renders a value with its deterministic,
address-free default (`renderBuf`/`renderAlloc`/`renderWriter`) and provides
the escaping helpers shared by the log sinks. The original
`std.text.fmt.formatPattern`/`formatPatternBuf` spec engine is retained as the
low-level layer the template engine builds on. See
[Logging](/docs/api/std/log) for the sinks that consume these helpers.

:::note[No language-level interpolation]
`print("{}", x)` is not implemented. Use `std.text.template` and friends.
:::

## Pitfalls

- **Returned views dangle.** `trim`, `splitScalar`, `Captures.get`, and similar results point into the original text. They are valid only while that text is.
- **`isMatch` matches the whole subject.** `Pattern.isMatch("v2048")` is false for `[0-9]+`. Use `find` for "contains".
- **`replaceAll` replacements are literal.** There is no `$1` expansion.
- **`String` promises UTF-8, `appendBytes` does not check.** Append whole `str` values or `char`s when validity matters.
- **A literal is not freshly allocated.** Never `free` a string literal or a slice you only borrowed.
- **Buffer helpers return `null`, not an error.** `join`, `formatU64Base`, and `formatBuf` return `null` when the destination is too small. Use `orelse`.
- **`glob` is not regexp.** It is the wildcard language of shells and Redis `KEYS`: bytes only, no groups.
- **No language-level interpolation.** `print("{}", x)` is not implemented. Use `std.text.template`.

## Status

<Status id="std.core" />

## Full API

Generated reference: [`std.text`](/docs/api/generated/std/text), including [`str`](/docs/api/generated/std/text/str), [`string`](/docs/api/generated/std/text/string), [`strconv`](/docs/api/generated/std/text/strconv), [`regexp`](/docs/api/generated/std/text/regexp), [`glob`](/docs/api/generated/std/text/glob), and [`template`](/docs/api/generated/std/text/template). Related: [Logging](/docs/api/std/log) uses the `render` escaping helpers.
