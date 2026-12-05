---
title: "std.text.glob"
description: "Generated API reference for std.text.glob."
sidebar:
  label: "std.text.glob"
---

# API Reference: `std.text.glob`

Source: `text/glob.ara`

Reference generated from typed HIR by `araba doc`.

---

Glob-style pattern matching on byte strings.

This is the matching language used by `KEYS`, `SCAN MATCH`, and pub/sub
`PSUBSCRIBE` in Redis, and by shells for file names. It works on raw bytes
(no allocation, no Unicode awareness), so it is safe on arbitrary binary
keys.

| Pattern | Matches |
| --- | --- |
| `?` | exactly one byte |
| `*` | any run of bytes, including none |
| `[abc]` | one of `a`, `b`, `c` |
| `[a-z]` | one byte in the range (ranges may be written backwards, `[z-a]`) |
| `[^abc]` | one byte that is *not* `a`, `b`, or `c` |
| `\x` | the literal byte `x` (use `\*`, `\?`, `\[`, `\\`); also works inside `[...]` |

Any other byte matches itself. An unterminated `[` class runs to the end of
the pattern. Matching never backtracks exponentially: a pattern with many
stars still runs in at most `pattern.len * text.len` steps.

```ara
const glob = @import("std.text.glob");

fn main() u8 {
if (!glob.match("user:*", "user:42")) return 1;
if (!glob.match("h[ae]llo", "hello")) return 2;
if (glob.match("h[^e]llo", "hello")) return 3;
if (!glob.matchNoCase("HELLO", "hello")) return 4;
return 0;
}
```

---

## Structs

### `const ClassResult = struct`

Result of testing one byte against a `[...]` class.


| Field | Type |
| --- | --- |
| `matched` | `bool` |
| `next` | `usize` |

## Functions

### `fn lower(c: u8) u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Glob-style pattern matching on byte strings.

This is the matching language used by `KEYS`, `SCAN MATCH`, and pub/sub
`PSUBSCRIBE` in Redis, and by shells for file names. It works on raw bytes
(no allocation, no Unicode awareness), so it is safe on arbitrary binary
keys.

| Pattern | Matches |
| --- | --- |
| `?` | exactly one byte |
| `*` | any run of bytes, including none |
| `[abc]` | one of `a`, `b`, `c` |
| `[a-z]` | one byte in the range (ranges may be written backwards, `[z-a]`) |
| `[^abc]` | one byte that is *not* `a`, `b`, or `c` |
| `\x` | the literal byte `x` (use `\*`, `\?`, `\[`, `\\`); also works inside `[...]` |

Any other byte matches itself. An unterminated `[` class runs to the end of
the pattern. Matching never backtracks exponentially: a pattern with many
stars still runs in at most `pattern.len * text.len` steps.

```ara
const glob = @import("std.text.glob");

fn main() u8 {
if (!glob.match("user:*", "user:42")) return 1;
if (!glob.match("h[ae]llo", "hello")) return 2;
if (glob.match("h[^e]llo", "hello")) return 3;
if (!glob.matchNoCase("HELLO", "hello")) return 4;
return 0;
}
```


### `fn same(a: u8, b: u8, nocase: bool) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn matchClass(pattern: []const u8, start: usize, ch: u8, nocase: bool) ClassResult`

**Declared effects:** unannotated

**Inferred effects:** `pure`

`start` is the index of the opening `[`.


### `fn matchImpl(pattern: []const u8, text: []const u8, nocase: bool) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn match(pattern: []const u8, text: []const u8) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

True when `text` matches the whole `pattern` (case-sensitive).


### `fn matchNoCase(pattern: []const u8, text: []const u8) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Like `match`, ignoring ASCII letter case.


### `fn isLiteral(pattern: []const u8) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

True when `pattern` contains no wildcard, class, or escape, so a match is
the same as plain equality. Lets callers turn `KEYS foo` into a single
lookup instead of a scan.


