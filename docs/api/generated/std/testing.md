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

### `fn outstanding(`self`)`

### `fn expectNoLeak(`self, loc`)`

Fails the test process unless every `rawAlloc` has a matching `rawFree`
(realloc counts as one free and one alloc).


## Submodules

- [`std.testing.bench`](/docs/api/generated/std/testing/bench)

