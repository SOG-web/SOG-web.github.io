---
title: "std.mem"
description: "Generated API reference for std.mem."
sidebar:
  label: "std.mem"
---

# API Reference: `std.mem`

Source: `mem.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Generic slice, buffer, and byte-reinterpretation helpers.

`mem` is the zero-allocation core the rest of `std` builds on: ordering and
equality, searching, trimming, prefix/suffix cuts, replacement, min/max,
join/concat, alignment, POD reinterpretation, and the split/tokenize
iterator families.

## Model

Every function is a free generic over a compile-time element type `T` and
**borrows** its arguments: no ownership transfer, no hidden allocation, no
global state, no interior mutability. Declarations that return owned memory
take an explicit `*const dyn alloc.Allocator` and spell `Owned` in the name
(`replaceOwned`, `join`, `joinZ`, `concat`, and the `*Alloc` collectors).

Slices returned by borrowing helpers point into the caller's buffer and stay
valid only while that buffer does; they are not freed. The in-place
transforms (`replaceScalar`, `collapseRepeats`, `rotate`, `copyForwards`,
`copyBackwards`) mutate the caller's storage and never allocate.

The `u8` entry points (`trim`, `splitScalar`, `join`, ...) are re-exported by
`text.str` with `[]const u8` signatures; `mem.bytes` covers owned buffers
and `mem.cstr` bridges to C pointers.

## Threading

Nothing here shares state between calls, so all functions are safe to call
from multiple threads on distinct buffers. Compiler-known `Send`/`Sync` and
scoped task borrows reject unproven cross-task transfers and conflicting
checked views; they do not prove arbitrary happens-before relationships.
Synchronize access through raw pointers or `trust` and use TSan for those
paths.

## Example

A complete program that splits a line, checks that every field is
non-empty, and trims whitespace. Exit code `0`.

```ara
const mem = @import("std.mem");

fn main() u8 {
const line: []const u8 = "alpha,beta,gamma";
var it = mem.splitScalar(u8, line, ',');
var fields: usize = 0;
while (it.next()) |field| {
if (field.len == 0) return 1;
fields = fields + 1;
}
if (fields != 3) return 2;
if (!mem.eql(u8, mem.trim("  hi  "), "hi")) return 3;
return 0;
}
```
Zero-allocation generic slice and buffer algorithms.

---

## Structs

### `const DefaultMem = struct`

The default `Mem` implementation: plain byte copy and length-then-byte
equality. Zero-sized, no allocation, stateless — safe to share across
threads.


### `const Cut = struct`

The two halves produced by `cutLast`.


**Fields:**

- `before`
- `after`

### `const MinMax = struct`

Smaller and larger element of a slice.


**Fields:**

- `min`
- `max`

### `const SplitIterator = struct`

Forward split iterator: preserves empty fields between adjacent delimiters.
`next()` returns `null` when iteration completes.

An empty `sequence` delimiter matches nothing (the whole buffer is one
field and `next()` then returns `null`), so it can never loop forever.


**Fields:**

- `buffer`
- `delimiter`
- `scalar`
- `kind`
- `index`

**Methods:**

- `fn sequenceAt(...)`
- `fn anyAt(...)`
- `fn delimiterAt(...)`
- `fn delimiterRun(...)`
- `fn matchAtOrAfter(...)`
- `fn next(...)`

  Next field, or `null` when splitting is complete.

- `fn peek(...)`

  Next field without advancing the iterator.

- `fn rest(...)`

  Unconsumed remainder. Does not advance the iterator.

- `fn reset(...)`

  Restart from the first field.


### `const SplitBackwardsIterator = struct`

Backward split iterator: fields are produced right-to-left, preserving
empty fields. `next()` returns `null` when iteration completes.


**Fields:**

- `buffer`
- `delimiter`
- `scalar`
- `kind`
- `index`

**Methods:**

- `fn sequenceAt(...)`
- `fn anyAt(...)`
- `fn delimiterAt(...)`
- `fn delimiterRun(...)`
- `fn lastMatchBefore(...)`

  Start index of the last delimiter that lies entirely before `end`.

- `fn next(...)`

  Next field from the end, or `null` when splitting is complete.

- `fn rest(...)`

  Unconsumed remainder (still-forward prefix). Does not advance.

- `fn reset(...)`

  Restart from the last field.


### `const TokenIterator = struct`

Forward token iterator: skips delimiters and the empty fields between
them, so `next()` never yields an empty slice.


**Fields:**

- `buffer`
- `delimiter`
- `scalar`
- `kind`
- `index`

**Methods:**

- `fn sequenceAt(...)`
- `fn anyAt(...)`
- `fn delimiterAt(...)`
- `fn delimiterRun(...)`
- `fn next(...)`

  Next non-empty token, or `null` when tokenization completes.

- `fn peek(...)`

  Next token without advancing the iterator.

- `fn rest(...)`

  Unconsumed remainder with leading delimiters skipped.

- `fn reset(...)`

  Restart from the first token.


## Traits & Interfaces

### `const Mem = interface`

## Functions

### `fn view(`data`)`

Reinterpret `data` as a `*const T` without copying.

`T` must be a POD type (`T: Pod`). Returns `null` when `data` is shorter
than `@sizeOf(T)` or when `data.ptr` is not naturally aligned for `T`; this
alignment check is what makes the reinterpretation sound. The returned
pointer borrows `data` and must not outlive it. Never allocates.


### `fn view_mut(`data`)`

Mutable counterpart of `view`. Same length and alignment requirements; the
returned `*T` borrows `data` mutably, so no other access to that storage may
live for the duration of the borrow.


### `fn view_slice(`data`)`

Reinterpret `data` as a `[]const T` without copying.

`data.len` must be a non-zero multiple of `@sizeOf(T)` (requests for zero
elements are rejected) and `data.ptr` must be naturally aligned for `T`;
otherwise returns `null`. The slice borrows `data` and is not freed.


### `fn view_slice_mut(`data`)`

Mutable counterpart of `view_slice`. The returned `[]T` borrows `data`
mutably with the same divisibility and alignment requirements.


### `fn bytes(`value`)`

View a single value's storage as a byte slice (no copy).

`T` must be POD. The returned slice is exactly `@sizeOf(T)` bytes long and
borrows `value`; it is never freed. Padding bytes, if any, are included and
have unspecified values.


### `fn order(`lhs, rhs`)`

Lexicographic comparison of two slices. Shorter slice orders first when it
is a prefix of the longer one.


### `fn orderZ(`lhs, rhs`)`

Lexicographic comparison of two sentinel-terminated pointers (the sentinel
is not part of the comparison).


### `fn lessThan(`lhs, rhs`)`

True when `lhs` orders before `rhs`.


### `fn lessThanZ(`lhs, rhs`)`

True when the sentinel-terminated `lhs` orders before `rhs`.


### `fn eql(`a, b`)`

True when `a` and `b` have equal length and equal elements.


### `fn allEqual(`slice, scalar`)`

True when every element of `slice` equals `scalar`. Empty slices qualify.


### `fn findDiff(`a, b`)`

Index of the first element that differs between `a` and `b`, or `null`
when they are equal (or one is a prefix of the other with equal length).
When the lengths differ but the common prefix matches, returns the shorter
length.


### `fn containsScalar(`values, needle`)`

True when `needle` occurs in `values` as a single element.


### `fn find(`haystack, needle`)`

First index of `needle` in `haystack`, or `null`. An empty needle yields
`0`; a needle longer than the haystack yields `null`.


### `fn indexOf(`haystack, needle`)`

Alias of `find` (first substring occurrence).


### `fn findPos(`haystack, start_index, needle`)`

First index of `needle` at or after `start_index`, or `null`.


### `fn findLast(`haystack, needle`)`

Last index of `needle` in `haystack`, or `null`. An empty needle yields
`haystack.len`.


### `fn lastIndexOf(`haystack, needle`)`

Alias of `findLast` (last substring occurrence).


### `fn findScalar(`slice, value`)`

First index of `value` in `slice`, or `null`.


### `fn findScalarPos(`slice, start_index, value`)`

First index of `value` at or after `start_index`, or `null`.


### `fn findLastScalar(`slice, value`)`

Last index of `value` in `slice`, or `null`.


### `fn findScalarLast(`slice, value`)`

Alias of `findLastScalar` (upstream spelling).


### `fn findAny(`slice, values`)`

First index whose element occurs anywhere in `values`, or `null`.
An empty `values` set matches nothing.


### `fn findAnyPos(`slice, start_index, values`)`

First index at or after `start_index` whose element occurs in `values`.


### `fn findLastAny(`slice, values`)`

Last index whose element occurs in `values`, or `null`.


### `fn findNone(`slice, values`)`

First index whose element does **not** occur in `values`, or `null`.
An empty `values` set matches every position.


### `fn findNonePos(`slice, start_index, values`)`

First index at or after `start_index` whose element is not in `values`.


### `fn span(`ptr`)`

Walk a sentinel-terminated many-pointer to the sentinel and return a
sentinel-terminated slice. The sentinel is excluded from `.len`.


### `fn spanBack(`ptr`)`

Same scan as `span`, returned as a plain slice (sentinel type erased).


### `fn sliceTo(`slice, end`)`

Slice of `slice` up to (excluding) the first occurrence of `end`.
When `end` is absent the whole slice is returned.


### `fn isSpaceByte(`c`)`

ASCII whitespace: space, tab, newline, carriage return, vertical tab,
form feed.


### `fn byteInCutset(`c, cutset`)`

### `fn trimLeft(`s`)`

Drop leading ASCII whitespace.


### `fn trimRight(`s`)`

Drop trailing ASCII whitespace.


### `fn trim(`s`)`

Drop leading and trailing ASCII whitespace.


### `fn trimWith(`s, cutset`)`

Drop leading and trailing bytes that appear in `cutset`.


### `fn startsWith(`haystack, prefix`)`

True when `haystack` starts with `prefix`.


### `fn endsWith(`haystack, suffix`)`

True when `haystack` ends with `suffix`.


### `fn cutPrefix(`slice, prefix`)`

Remainder after `prefix`, or `null` when `slice` does not start with it.


### `fn cutSuffix(`slice, suffix`)`

Prefix before `suffix`, or `null` when `slice` does not end with it.


### `fn cutLast(`haystack, needle`)`

Split around the last occurrence of `needle`, or `null` when absent.
An empty `needle` yields the whole slice in `before` and an empty `after`.


### `fn replacementSize(`input, needle, replacement`)`

Number of bytes `replace` writes for `input`, or the input length when
`needle` is empty. Use to size an output buffer.


### `fn replace(`input, needle, replacement, output`)`

Replace every non-overlapping `needle` with `replacement`, writing into
`output`. Returns the number of replacements, or `null` when `output` is
shorter than `replacementSize(...)`. An empty `needle` performs no
replacements and copies the input through.


### `fn replaceOwned(`allocator, input, needle, replacement`)`

Allocating `replace`. Caller owns the returned buffer; free with
`allocator.free(T, result)`.


### `fn replaceScalar(`slice, match, replacement`)`

Replace every element equal to `match` with `replacement`, in place.


### `fn collapseRepeats(`slice, elem`)`

Collapse runs of consecutive `elem` values into one, in place. Returns the
shortened live slice (which still points into `slice`).


### `fn reverseRange(`items, start, end`)`

### `fn rotate(`items, amount`)`

Rotate `items` left by `amount` positions, in place. `amount` is taken
modulo the length, so any value is accepted.


### `fn min(`slice`)`

Smallest element, or `null` for an empty slice.


### `fn max(`slice`)`

Largest element, or `null` for an empty slice.


### `fn minMax(`slice`)`

Smallest and largest element, or `null` for an empty slice.


### `fn findMin(`slice`)`

Index of the smallest element, or `null` for an empty slice. Ties keep the
earliest index.


### `fn findMax(`slice`)`

Index of the largest element, or `null` for an empty slice. Ties keep the
earliest index.


### `fn join(`allocator, separator, parts`)`

Allocating join of `parts` with `separator` between each pair. Caller owns
the result; free with `allocator.free(u8, result)`.


### `fn joinZ(`allocator, separator, parts`)`

Like `join`, with a trailing NUL (`[:0]u8`) suitable for C APIs.


### `fn joinSize(`separator, parts`)`

### `fn joinBuf(`dest, parts, separator`)`

Buffer form of `join`, consistent with `text.str.join`: writes into `dest`
and returns the byte count, or `null` when `dest` is too small.


### `fn concat(`allocator, parts`)`

Allocating concatenation of `parts` (no separator).


### `fn concatBuf(`dest, parts`)`

Buffer form of `concat`: writes every `parts` element into `dest` and
returns the element count, or `null` when `dest` is too small.


### `fn asBytes(`value`)`

View a single value's storage as bytes. Alias of `bytes` with the name used
by conversion-style call sites.


### `fn toBytes(`value, out`)`

Copy a value's bytes into `out`. Returns the byte count, or `null` when
`out` is smaller than `@sizeOf(T)`.


### `fn bytesAsValue(`data`)`

Reinterpret `data` as a `T` pointer. Requires enough bytes and natural
alignment; `null` otherwise. Wraps `view` so callers keep a non-trust API.


### `fn bytesAsSlice(`data`)`

Reinterpret `data` as a `[]const T`. Requires a whole number of aligned
elements; `null` otherwise.


### `fn sliceAsBytes(`items`)`

View the storage of a POD slice as a byte slice (no copy, no alignment
change). Zero-sized elements yield an empty slice.


### `fn alignForward(`addr, alignment`)`

Round `addr` up to the next multiple of `alignment` (or keep it when
already aligned). `alignment == 0` returns `addr` unchanged; any positive
alignment is accepted, not just powers of two.


### `fn alignBackward(`addr, alignment`)`

Round `addr` down to the previous multiple of `alignment` (or keep it when
already aligned). `alignment == 0` returns `addr` unchanged.


### `fn isAligned(`addr, alignment`)`

True when `addr` is a multiple of `alignment`. Zero alignment is never
aligned.


### `fn alignInBytes(`bytes, alignment`)`

Largest sub-slice of `bytes` that starts on an `alignment` boundary, or
`null` when no byte in `bytes` is aligned. `alignment == 0` returns all of
`bytes`.


### `fn alignInSlice(`items, alignment`)`

Largest sub-slice of `items` whose first element starts on an `alignment`
boundary, or `null` when none does. The result may be shorter than `items`
so that a whole number of elements fits.


### `fn zeroes(``)`

Zero value of `T`: all bytes set to zero (integer `0`, `false`, `+0.0`,
null pointer, zero-initialized POD struct).


### `fn zeroInit(`value`)`

Explicit zero-initialization marker. Value copies in this language do not
expose padding bytes, so this returns `value` unchanged; use `zeroes(T)`
for a fully zeroed value.


### `fn copyForwards(`dest, source`)`

Copy `source` into `dest` front-to-back, stopping at the shorter length.
Safe when `dest` starts before `source` in memory.


### `fn copyBackwards(`dest, source`)`

Copy `source` into `dest` back-to-front, stopping at the shorter length.
Safe when `source` starts before `dest` in memory (overlapping move right).


### `fn splitSequence(`buffer, delimiter`)`

Split on a multi-element separator (empty fields kept).


### `fn splitAny(`buffer, delimiters`)`

Split on any element of `delimiters` (empty fields kept).


### `fn splitScalar(`buffer, delimiter`)`

Split on a single delimiter element (empty fields kept).


### `fn splitBackwardsSequence(`buffer, delimiter`)`

Split on a multi-element separator, right-to-left.


### `fn splitBackwardsAny(`buffer, delimiters`)`

Split on any element of `delimiters`, right-to-left.


### `fn splitBackwardsScalar(`buffer, delimiter`)`

Split on a single delimiter element, right-to-left.


### `fn tokenizeSequence(`buffer, delimiter`)`

Tokenize on a multi-element separator (empty tokens skipped).


### `fn tokenizeAny(`buffer, delimiters`)`

Tokenize on any element of `delimiters` (empty tokens skipped).


### `fn tokenizeScalar(`buffer, delimiter`)`

Tokenize on a single delimiter element (empty tokens skipped).


### `fn splitSequenceAlloc(`allocator, buffer, delimiter`)`

Collect `splitSequence` fields into a freshly allocated view array. Each
returned slice points into `buffer`; free the outer array with
`allocator.free([]const u8, result)`.


### `fn splitAnyAlloc(`allocator, buffer, delimiters`)`

Collect `splitAny` fields into a freshly allocated view array.


### `fn splitScalarAlloc(`allocator, buffer, delimiter`)`

Collect `splitScalar` fields into a freshly allocated view array.


### `fn tokenizeSequenceAlloc(`allocator, buffer, delimiter`)`

Collect `tokenizeSequence` tokens into a freshly allocated view array.


### `fn tokenizeAnyAlloc(`allocator, buffer, delimiters`)`

Collect `tokenizeAny` tokens into a freshly allocated view array.


### `fn tokenizeScalarAlloc(`allocator, buffer, delimiter`)`

Collect `tokenizeScalar` tokens into a freshly allocated view array.


## Enums

### `const Order = enum`

- `.lt`
- `.eq`
- `.gt`

### `const DelimiterKind = enum`

- `.sequence`
- `.any`
- `.scalar`

## Submodules

- [`std.mem.alloc`](/docs/api/generated/std/mem/alloc)
- [`std.mem.alloc_api`](/docs/api/generated/std/mem/alloc_api)
- [`std.mem.arena`](/docs/api/generated/std/mem/arena)
- [`std.mem.brk`](/docs/api/generated/std/mem/brk)
- [`std.mem.buffer_first`](/docs/api/generated/std/mem/buffer_first)
- [`std.mem.bytes`](/docs/api/generated/std/mem/bytes)
- [`std.mem.c`](/docs/api/generated/std/mem/c)
- [`std.mem.c_allocator`](/docs/api/generated/std/mem/c_allocator)
- [`std.mem.counting`](/docs/api/generated/std/mem/counting)
- [`std.mem.cstr`](/docs/api/generated/std/mem/cstr)
- [`std.mem.endian`](/docs/api/generated/std/mem/endian)
- [`std.mem.handle_pool`](/docs/api/generated/std/mem/handle_pool)
- [`std.mem.heap`](/docs/api/generated/std/mem/heap)
- [`std.mem.large_cache`](/docs/api/generated/std/mem/large_cache)
- [`std.mem.page`](/docs/api/generated/std/mem/page)
- [`std.mem.page_posix`](/docs/api/generated/std/mem/page_posix)
- [`std.mem.page_static`](/docs/api/generated/std/mem/page_static)
- [`std.mem.page_win32`](/docs/api/generated/std/mem/page_win32)
- [`std.mem.pool`](/docs/api/generated/std/mem/pool)
- [`std.mem.safe`](/docs/api/generated/std/mem/safe)
- [`std.mem.slab`](/docs/api/generated/std/mem/slab)
- [`std.mem.smp`](/docs/api/generated/std/mem/smp)
- [`std.mem.trace`](/docs/api/generated/std/mem/trace)

