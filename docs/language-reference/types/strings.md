---
title: "Strings"
description: How a string literal gets its type, and how text, bytes, and C strings differ.
sidebar:
  label: Strings
---

<RefHeader kind="Type · Composite" status="language.native-strings" />

## Syntax

```ara
const text: str = "hello";                 // borrowed UTF-8 text
const bytes: []const u8 = "hello";         // arbitrary bytes
const nul: [:0]const u8 = "hello";         // bytes plus a trailing 0
const c_name: CStr = "hello";              // NUL-terminated C string
const word = "hello";                      // no expected type: str

"""multi
line"""
r"raw \ text"
f"hi {name}"
'A'  '\n'  '\u{3BB}'                       // char literals
```

## Rules

<Rules>
  <Rule n="R1">A `"..."` literal takes its type from the expected type: `str`, `[]const u8`, `[:0]const u8`, or `CStr`. With no expected type it is `str`. No `b` or `c` prefix is needed.</Rule>
  <Rule n="R2">`str` is a borrowed, immutable view of valid UTF-8. `[]const u8` is a view of arbitrary bytes. `String` is an owned, growable UTF-8 resource on a heap.</Rule>
  <Rule n="R3">A literal never allocates and is never implicitly a `String` or `CString`. Build those with an allocator.</Rule>
  <Rule n="R4">A literal's bytes live in read-only storage. A bare literal cannot be a writable `[]u8`. Copy it into an array (`var b: [12]u8 = "hello world";`) and slice that.</Rule>
  <Rule n="R5">A `[:0]const u8` or `CStr` literal stores a trailing NUL. The NUL is not counted in `.len`.</Rule>
  <Rule n="R6">A literal passed to a C parameter of type `[*c]const c_char` or `[*c]const u8` becomes a pointer to its first byte, followed by a NUL. So does a name bound by `const` to a literal (a module constant, another module's constant, or a local `const`), which stands for that literal. A `var` or a slice does not: its bytes are not known to end in a NUL.</Rule>
  <Rule n="R7">`==` compares the exact UTF-8 bytes of two `str` values.</Rule>
  <Rule n="R8">Integer indexing of a `str` is rejected. Choose a view: `s.asBytes()[i]`, `s.codepoints()`, or `s.graphemes()`.</Rule>
  <Rule n="R9">`'x'` is a `char`, one Unicode scalar. With an expected `u8` it accepts exactly one byte. A non-ASCII scalar never becomes a byte silently.</Rule>
  <Rule n="R10">There is no allocating `+` on text. `"a" + "b"` folds at compile time for constants only. Join at run time with `String` or `StringBuilder`.</Rule>
</Rules>

## Example: one spelling, several types

<Program
  file="strings.ara"
  code={`pub fn main() u8 {
    const text: str = "hi";
    const bytes: []const u8 = "hi";
    const terminated: [:0]const u8 = "hi";
    if (text.len != 2) return 1;              // R1
    if (bytes.len != 2) return 2;
    if (terminated.len != 2) return 3;        // R5
    if (terminated[2] != 0) return 4;         // R5
    if (text.asBytes()[1] != 'i') return 5;   // R8, R9

    var storage: [5]u8 = "hello";             // R4
    var word: []u8 = storage[0..5];
    word[0] = 'J';
    if (word[0] != 'J') return 6;

    if (text == "hi") {                       // R7
        return 0;
    }
    return 7;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3008`](/docs/language-reference/diagnostics) | Writing to a literal's bytes | Copy the literal into an array first |
| [`A3009`](/docs/language-reference/diagnostics) | A literal where a `String` or `CString` is expected | Build the owned value with an allocator |

<Related>
  <RelatedLink kind="Reference" href="/docs/language-reference/native-strings">Native strings</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/strings">Strings</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/slices">Slices</RelatedLink>
</Related>
