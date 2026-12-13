---
title: "std.testing"
description: "Generated API reference for std.testing."
sidebar:
  label: "std.testing"
---

# API Reference: `std.testing`

Source: `testing.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Test assertions, allocator doubles, and leak checks.

`expect`, `expectEqual`, `expectEqualSlices`, and `expectErr` abort the test
on failure using a `SourceLocation` defaulted from `@src()`.
`FailingAllocator` always fails (so OOM paths can be exercised) and
`TrackingAllocator` counts outstanding allocations so `expectNoLeak` can
assert balance.

---

## Structs

### `const SourceLocation = struct`

Minimal assertion helpers for `test "…" { }` blocks.

A failed expect prints its message (including call-site `@src()` location)
to stderr and exits the test process with status 1; the runner attributes
the failure to the test that was still running.
Compile-time source location produced by `@src()`.


**Fields:**

- `file`
- `line`
- `column`

### `const FailingAllocator = struct`

Allocator whose every allocation request returns `error.OutOfMemory`.
Hand it to code under test to exercise OOM paths.


### `const TrackingAllocator = struct`

Wraps a parent allocator and counts outstanding allocations.
Interior-mutable so it can be used as `*const dyn Allocator`. Leak checking
is **opt-in**: wrap the allocator under test and call `expectNoLeak` (or
inspect `outstanding`) before the test returns. `araba test` does not
auto-instrument every allocation.

`parent` is borrowed, not owned. It must outlive the tracker and every
allocation released through it. Use `alloc.defaultAllocator()` for a
process-lived parent; otherwise keep the parent handle and tracker in the
same owner storage, free all tracked allocations, and only then release that
owner storage.


**Fields:**

- `parent`
- `allocs`
- `frees`
- `bytes_in_use`
- `bytes_allocated`
- `peak_bytes`

### `const FailAfterAllocator = struct`

Allocator wrapper that delegates to `parent` but fails the allocation
request after `fail_at` successful requests (allocations and reallocs
both count as requests). `fail_at == 0` fails the very first request.
Successful requests and frees are counted so leaks at any fail point
are visible via `outstanding`.


**Fields:**

- `parent`
- `fail_at`
- `requests`
- `allocs`
- `frees`

### `const MockReader = struct`

In-memory `io.Reader` double: serves `data` then EOF. `fail_on_call`
(1-based, 0 = never) makes that `read` call return `error.Failed`;
`calls` counts every `read` attempt so tests can assert the exact
number of reads a parser performed.


**Fields:**

- `data`
- `pos`
- `fail_on_call`
- `calls`

**Methods:**

- `fn remaining(...)`

  Bytes not yet read.

- `fn reset(...)`

  Rewind to the start (also clears the call counter, not `fail_on_call`).


### `const MockWriter = struct`

In-memory `io.Writer` double over caller storage. `max_per_write`
(0 = unlimited) caps bytes accepted per `write`, exercising short-write
loops; overflowing the storage returns `error.Failed` (loud in tests,
unlike a silent truncation). `fail_on_call` (1-based, 0 = never) makes
that `write` return `error.Failed`.


**Fields:**

- `storage`
- `len`
- `max_per_write`
- `fail_on_call`
- `calls`

**Methods:**

- `fn written(...)`

  Bytes written so far.

- `fn reset(...)`

  Forget everything written (storage contents are left in place).


## Functions

### `fn stderrWrite(`message`)`

### `fn failAt(`message, loc`)`

### `fn writeU32(`value`)`

### `fn expect(`ok, loc`)`

Fails unless `ok` is true. `loc` defaults to the call site via `@src()`.


### `fn expectEqual(`expected, actual, loc`)`

Fails unless `expected` and `actual` compare equal (`!=` must be valid
for `T` — integers, floats, bools, enums, pointers). On mismatch the
reflection renderer prints both values.

`render.renderBuf` is called with the function's own `T` parameters —
nested helpers that introduce a fresh `V: type` fail to infer under the
bundled `araba test` path (A3009).


### `fn expectEqualSlices(`expected, actual, loc`)`

Fails unless both slices have the same length and equal elements.
Element mismatches reuse `expectEqual` (same `T`) so values still render
structurally without a nested `V: type` helper (A3009).


### `fn must(`value, loc`)`

Unwrap an error union in a test: returns the success value, or fails the
test (printing the error name and the call-site location) if it is an error.

This replaces the `catch { testing.expect(false); return; }` stanza:
write `const n = testing.must(parse("42"));` and carry on.


### `fn mustFailed(`name, loc`)`

### `fn mustSome(`value, loc`)`

Unwrap an optional in a test: returns the payload, or fails the test (with
the call-site location) if it is `null`.


### `fn expectErr(`value, loc`)`

Fails unless `value` is an error (any case). The error set and payload
are inferred from the argument; use `switch`/`catch` at the
call site to assert a specific error case.

A void payload (`E!void`) is supported. The success-path render
arm is comptime-pruned for `void` so monomorphization never passes a
void value into `renderBuf`.


### `fn mutTracking(`self`)`

### `fn trackingAllocator(`parent`)`

### `fn trackingHeaderSize(`alignment`)`

### `fn trackingWriteSize(`user, size`)`

### `fn trackingReadSize(`user`)`

### `fn trackingNoteUse(`inner`)`

### `fn outstanding(`self`)`

### `fn expectNoLeak(`self, loc`)`

Fails the test process unless every `rawAlloc` has a matching `rawFree`
(realloc counts as one free and one alloc).


### `fn claimTrackingBlock(`pointer`)`

### `fn failingAfterAllocator(`parent, fail_at`)`

Wrap `parent` so the (`fail_at` + 1)-th allocation request fails.


### `fn failAfterOutstanding(`self`)`

Outstanding (successful allocs minus frees) through a `FailAfterAllocator`.
Saturates at 0 when frees somehow exceed allocs, mirroring
`TrackingAllocator`'s `outstanding`.


### `fn mutFailAfter(`self`)`

### `fn checkAllAllocationFailures(`parent, body, loc`)`

Exhaustive OOM-path harness (Zig `checkAllAllocationFailures`): run
`body` with a `FailAfterAllocator` over `parent`, failing the 1st, then
the 2nd, then the 3rd, ... allocation request, until `body` succeeds.
Every run must clean up after itself: a nonzero outstanding count at
any fail point fails the test, as does any error other than
`OutOfMemory`. `body` must propagate allocation failure as
`error.OutOfMemory` (not panic, not swallow it and continue with null
storage) for the sweep to mean anything. Fails the test process when
`body` still has not succeeded after 100000 fail points.


### `fn mockReader(`data`)`

Create a `MockReader` over `data` (borrowed).


### `fn mockWriter(`storage`)`

Create a `MockWriter` appending into `storage` (borrowed).


### `fn expectGolden(`golden, actual, loc`)`

Golden-text comparison: fails unless `actual` equals `golden` byte for
byte. On mismatch the report names the first differing offset and both
lengths, which is the useful part when diffing formatted output.


## Submodules

- [`std.testing.bench`](/docs/api/generated/std/testing/bench)

