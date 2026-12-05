---
title: "std.text.str"
description: "Generated API reference for std.text.str."
sidebar:
  label: "std.text.str"
---

# API Reference: `std.text.str`

Source: `text/str.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Byte-oriented string helpers.

These operate on UTF-8 **bytes** without validating Unicode. Prefer them for
ASCII paths, protocol tokens, and binary-safe buffers. For validation and
codepoint iteration see `text.unicode`. Use native `str` for borrowed text;
`Str` only serves APIs that still require a sentinel byte slice.

Split/tokenize iteration is implemented once in `mem.mem`; this module
re-exports it with byte-string signatures so callers can stay in `text.str`.

---

## Structs

### `const Str = struct`

Validated UTF-8 helper over a borrowed sentinel byte slice.

New text APIs use native `str`. `Str` neither owns storage nor replaces the
native borrowed-text type; it only supports APIs still on sentinel slices.


**Fields:**

- `bytes`

**Methods:**

- `fn from(...)`

  Validate `s` as UTF-8 and wrap it.

- `fn assumeValid(...)`

  Assume that `s` is already well-formed UTF-8.

- `fn asStr(...)`

  Borrow this validated string as a native `str` view.

- `fn asSlice(...)`

  Borrow this validated string's NUL-terminated bytes.

- `fn len(...)`

  Length in bytes (the sentinel is not counted).

- `fn isEmpty(...)`

  True when the string holds no bytes.


### `const Cut = struct`

Result of `cut` / `splitOnce`.


**Fields:**

- `before`
- `after`
- `found`

## Functions

### `fn isEmpty(`s`)`

True when `s` has zero bytes.


### `fn eql(`a, b`)`

True when `a` and `b` have equal length and equal bytes.


### `fn startsWith(`s, prefix`)`

True when `s` begins with `prefix` (an empty prefix always matches).


### `fn endsWith(`s, suffix`)`

True when `s` ends with `suffix` (an empty suffix always matches).


### `fn indexOf(`haystack, needle`)`

First index of `needle`, or `null` if missing. Empty needle yields `0`.


### `fn contains(`haystack, needle`)`

True when `needle` occurs anywhere in `haystack`; an empty needle always matches.


### `fn copy(`dest, src`)`

Copy `src` into `dest`, stopping at the shorter length. Buffers must not
overlap. A source longer than `dest` is truncated rather than overrunning
the destination: the loop is bounded by both lengths, which is what the
documented contract promises and what the previous `i < src.len`-only loop
violated.


### `fn asCPtr(`s`)`

Pointer suitable for C APIs that expect a trailing NUL past `.len`.
Prefer `[:0]const u8` (string literals default to that). Returns a
sentinel many-pointer; cast to `[*c]c_char` at FFI boundaries if needed.


### `fn fromCstr(`p`)`

View a NUL-terminated C string as `[:0]const u8` (no allocation).
The sentinel at `.len` is the terminating NUL; bytes stay owned by `p`.


### `fn parseU64(`s`)`

Parse an unsigned decimal integer from ASCII digits in `s`.


### `fn formatU64(`dest, value`)`

Write `value` as decimal ASCII into `dest`. Returns bytes written, or null if
`dest` is too small (needs at most 20 bytes for any `u64`).


### `fn concat(`dest, a, b`)`

Write `a` then `b` into `dest`. Returns total bytes written, or `null` if
`dest` is too small. No allocation.


### `fn digitF64(`c`)`

Map ASCII digit byte `48..57` to `0.0..9.0`.


### `fn parseF64(`s`)`

Parse a decimal floating-point literal into `f64`.

Accepts an optional sign, integer digits, optional fraction, and optional
decimal exponent (`e` / `E`). Hex floats, NaN, and Inf spellings are not
supported.


### `fn leadingDigit(`v`)`

### `fn digitAmount(`d`)`

### `fn formatF64(`dest, value`)`

Format `value` as decimal ASCII with up to 6 fractional digits into `dest`.
Returns bytes written, or `null` if `dest` is too small.


### `fn isAsciiSpace(`c`)`

### `fn inCutset(`c, cutset`)`

### `fn trimStart(`s`)`

Drop leading ASCII whitespace.


### `fn trimEnd(`s`)`

Drop trailing ASCII whitespace.


### `fn trim(`s`)`

Drop leading and trailing ASCII whitespace.


### `fn trimStartCutset(`s, cutset`)`

Drop leading bytes that appear in `cutset`.


### `fn trimEndCutset(`s, cutset`)`

Drop trailing bytes that appear in `cutset`.


### `fn trimCutset(`s, cutset`)`

Drop leading and trailing bytes that appear in `cutset`.


### `fn cut(`s, sep`)`

Split on the first occurrence of `sep`. If missing, `before` is all of `s`
and `found` is false.


### `fn splitOnce(`s, sep`)`

Split at the first occurrence of `sep`, returning `Cut { before, after }`. When `sep` is absent, `before` is the whole input and `after` is empty.


### `fn fields(`s, out`)`

Write whitespace-separated fields into `out`. Returns the count written.


### `fn splitN(`s, sep, out`)`

Split on every `sep` into `out`. Empty `sep` yields a single field.


### `fn join(`dest, parts, sep`)`

Join `parts` with `sep` into `dest`. Returns bytes written, or `null` if
`dest` is too small.


### `fn replaceAll(`dest, s, old, new`)`

Replace every non-overlapping `old` with `new` into `dest`. Returns bytes
written, or `null` if `dest` is too small. Empty `old` is not expanded.


### `fn toLowerAscii(`dest, s`)`

ASCII lowercase into `dest` (non-letters copied). Returns length, or `null`
if `dest` is too small.


### `fn toUpperAscii(`dest, s`)`

ASCII uppercase into `dest`.


### `fn repeat(`dest, s, n`)`

Repeat `s` `n` times into `dest`. Returns bytes written, or `null` if
`dest` is too small.


### `fn split(`buffer, sep`)`

Split on the separator sequence `sep`, keeping empty fields. An empty `sep`
yields the whole buffer as a single field.


### `fn splitAny(`buffer, delimiters`)`

Split on any byte of `delimiters`, keeping empty fields.


### `fn splitScalar(`buffer, delimiter`)`

Split on the single byte `delimiter`, keeping empty fields.


### `fn splitSequence(`buffer, delimiter`)`

Split on the separator sequence `delimiter`, keeping empty fields.


### `fn tokenizeSequence(`buffer, delimiter`)`

Tokenize on the separator sequence `delimiter`; empty tokens are skipped.


### `fn tokenizeAny(`buffer, delimiters`)`

Tokenize on any byte of `delimiters`; empty tokens are skipped.


### `fn tokenizeScalar(`buffer, delimiter`)`

Tokenize on the single byte `delimiter`; empty tokens are skipped.


### `fn lines(`buffer`)`

Split into lines at `\n`. Fields keep a trailing `\r` when the input uses
CRLF; a trailing newline produces a final empty field (split semantics).


### `fn indexOfAny(`haystack, needles`)`

First index whose byte occurs in `needles`, or `null` when no byte matches.
An empty `needles` set matches nothing.


### `fn indexOfPos(`haystack, start, needle`)`

First index of `needle` at or after `start`, or `null`.


### `fn lastIndexOf(`haystack, needle`)`

Last index of `needle`, or `null`. An empty needle yields `haystack.len`.


### `fn count(`haystack, needle`)`

Number of non-overlapping occurrences of `needle`; `0` for an empty needle.


### `fn order(`a, b`)`

Lexicographic byte order: a shorter prefix sorts before the longer slice
that extends it.


### `fn lessThan(`a, b`)`

True when `a` sorts before `b`.


### `fn trimLeft(`s`)`

Alias of `trimStart`: drop leading ASCII whitespace.


### `fn trimRight(`s`)`

Alias of `trimEnd`: drop trailing ASCII whitespace.


### `fn replaceSize(`s, old, new`)`

Output length of `replaceAll(s, old, new)`; used to size the owned buffer.


### `fn replaceOwned(`allocator, s, old, new`)`

Allocating `replaceAll`: every non-overlapping `old` becomes `new`. Caller
owns the result; free it with `allocator.free(u8, result)` (explicit type
arguments are required for allocator calls).


### `fn digitValueInBase(`c, base`)`

### `fn parseUnsignedMax(`s, base, max`)`

Parse an unsigned value in `base` (2..36) bounded by `max`. A leading `+`
is accepted; anything above `max` reports `error.Overflow`.


### `fn parseSignedRange(`s, base, min_magnitude, max_positive`)`

Parse a signed value in `base` bounded by `min_magnitude` (magnitude of the
most negative value) and `max_positive`.


### `fn parseU8(`s`)`

Parse a unsigned base-10 `u8`.


### `fn parseU8Base(`s, base`)`

Parse a unsigned `u8` in `base` (2–36).


### `fn parseU16(`s`)`

Parse a unsigned base-10 `u16`.


### `fn parseU16Base(`s, base`)`

Parse a unsigned `u16` in `base` (2–36).


### `fn parseU32(`s`)`

Parse a unsigned base-10 `u32`.


### `fn parseU32Base(`s, base`)`

Parse a unsigned `u32` in `base` (2–36).


### `fn parseU64Base(`s, base`)`

Parse a unsigned `u64` in `base` (2–36).


### `fn parseUsize(`s`)`

Parse a unsigned base-10 `usize`.


### `fn parseUsizeBase(`s, base`)`

Parse a unsigned `usize` in `base` (2–36).


### `fn parseI8(`s`)`

Parse a signed base-10 `i8`.


### `fn parseI8Base(`s, base`)`

Parse a signed `i8` in `base` (2–36).


### `fn parseI16(`s`)`

Parse a signed base-10 `i16`.


### `fn parseI16Base(`s, base`)`

Parse a signed `i16` in `base` (2–36).


### `fn parseI32(`s`)`

Parse a signed base-10 `i32`.


### `fn parseI32Base(`s, base`)`

Parse a signed `i32` in `base` (2–36).


### `fn parseI64(`s`)`

Parse a signed base-10 `i64`.


### `fn parseI64Base(`s, base`)`

Parse a signed `i64` in `base` (2–36).


### `fn parseIsize(`s`)`

Parse a signed base-10 `isize`.


### `fn parseIsizeBase(`s, base`)`

Parse a signed `isize` in `base` (2–36).


