---
title: "std.mem.bytes"
description: "Generated API reference for std.mem.bytes."
sidebar:
  label: "std.mem.bytes"
---

# API Reference: `std.mem.bytes`

Source: `mem/bytes.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Owned byte buffers and builders.

`BytesBuilder` is a growable `[]u8` that appends bytes, integers, floats,
and booleans, then hands the result to the caller as an owned slice.

## Model

A `BytesBuilder` **owns** its backing allocation, obtained from the
`*const dyn alloc.Allocator` captured at `new`. It does not own the bytes
being appended (those are borrowed for the duration of the call). Growth is
geometric and doubles the capacity. When the builder is no longer needed,
`deinit` frees the backing storage; `toOwnedSlice` transfers the bytes to
the caller (who must then free them with the same allocator) and resets the
builder. `OwnedBytes` is the same type with a `drop fn` that calls `deinit`
automatically.

Separate from `ArrayList` because a concrete `ArrayList<u8>` field or base
is not usable yet for composition/inheritance outside the generic itself.

## Threading

Not synchronized: do not share one builder across threads without external
locking.

## Example

A complete program that builds `"HTTP/1.1 200 OK"` into a
`BytesBuilder`, copies it out, and frees it. Exit code `0`.

```ara
const alloc = @import("std.mem.alloc");
const bytes = @import("std.mem.bytes");
const mem = @import("std.mem.mem");

fn main() u8 {
var gpa = alloc.SmpAllocator {};
const allocator = &gpa;

var builder = bytes.BytesBuilder.new(allocator);
defer builder.deinit();
builder.appendBytes("HTTP/1.1 ") catch return 1;
builder.appendU64(200) catch return 2;
builder.appendBytes(" OK") catch return 3;

const owned = builder.toOwnedSlice() catch return 4;
defer allocator.free(u8, owned);
if (!mem.eql(u8, owned, "HTTP/1.1 200 OK")) return 5;
return 0;
}
```

---

## Structs

### `const BytesBuilder = struct`

An open, growable byte buffer owning its allocation.

Fields are public for layout/`extend` purposes, but should be treated as
private: use the methods. `items` may be a dangling non-null sentinel while
`capacity == 0`; only `length` bytes are meaningful.


**Fields:**

- `items`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn new(...)`

  Create an empty builder that will allocate from `allocator`.

  Borrows `allocator`; it must outlive the builder. No allocation happens
  until the first append.

- `fn ensureCapacity(...)`

  Grow the backing allocation so at least `needed` bytes fit without
  further growth. Returns `error.OutOfMemory` if the allocator fails.
  Existing bytes are preserved.

- `fn appendBytes(...)`

  Append every byte of `bytes`. Grows as needed; borrows `bytes`.

- `fn appendU64(...)`

  Append `value` in base-10 (no sign, no padding).

- `fn appendBool(...)`

  Append `"true"` or `"false"`.

- `fn appendF64(...)`

  Append `value` using the same decimal formatting as `str.formatF64`.

- `fn appendByte(...)`

  Append a single byte.

- `fn appendNTimes(...)`

  Append `count` copies of `byte`.

- `fn appendRepeat(...)`

  Append `bytes` `count` times.

- `fn resize(...)`

  Set the length to `new_len`. Growing reserves capacity and zero-fills
  the new bytes; shrinking truncates (capacity is retained).

- `fn shrink(...)`

  Truncate to at most `new_len` bytes, keeping the allocation.

- `fn len(...)`

  Number of bytes currently held.

- `fn unusedCapacity(...)`

  Bytes of spare capacity before the next growth.

- `fn toOwnedSlice(...)`

  Hand the written bytes to the caller and reset the builder. When the
  buffer is exactly full its storage is transferred; otherwise the
  storage is reallocated (preserving the written prefix) to a
  right-sized allocation and the old storage is released. The caller
  owns the result and frees it with the same allocator; an empty result
  is still a real (zero-length) allocation, so freeing it is always
  safe.

- `fn clear(...)`

  Discard the live bytes, keeping the allocation for reuse.

- `fn isEmpty(...)`

  True when no bytes are currently held.

- `fn asSlice(...)`

  Borrow the written bytes. The slice is valid until the next mutation;
  it is not freed by the builder while it points here.

- `fn deinit(...)`

  Free the backing allocation and reset the builder to empty. Does not
  drop the bytes themselves (they are plain `u8`).


### `const OwnedBytes = struct`

`BytesBuilder` that runs `deinit` on drop.


**Methods:**

- `fn new(...)`

