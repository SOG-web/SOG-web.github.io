---
title: "std.mem.c"
description: "Generated API reference for std.mem.c."
sidebar:
  label: "std.mem.c"
---

# API Reference: `std.mem.c`

Source: `mem/c.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

C Interoperability and Error-Bridging Helpers.

Seamlessly lifts C return codes, null pointers, and `errno` statuses into
native Ara error unions and safe non-null types.

## Model

The helpers read the calling thread's `errno`, so they are thread-local by
construction and safe to call from any thread. They own nothing and
allocate nothing; they only translate. `nonnull` is the owning-free way to
turn a possibly-null C pointer into a checked `*T`, while `check`/
`checkSize` turn POSIX `-1`-on-failure returns into `CError!...`.

## Example

A complete program that maps a failing POSIX return code to
`error.NotFound`. Exit code `0`.

```ara
const c = @import("std.mem.c");

fn main() u8 {
c.setErrno(2); // ENOENT
var caught = false;
c.check(-1) catch |e| {
switch (e) {
error.NotFound => {
caught = true;
}
_ => {
return 1;
}
}
};
if (!caught) return 2;
return 0;
}
```

---

## Functions

### `fn errno(``)`

Reads the calling thread's current `errno`.


### `fn setErrno(`value`)`

Sets the calling thread's current `errno` (useful for testing and shims).


### `fn errnoError(``)`

Maps the current thread's `errno` to an idiomatic Ara `CError`.


### `fn check(`rc`)`

Lifts standard POSIX return codes (`rc < 0` indicates failure) to `CError!c_int`.
Inspects `errno` automatically on failure.


### `fn checkSize(`rc`)`

Lifts standard POSIX return codes with 64-bit sizes (e.g. `read`, `write`) to `CError!usize`.


### `fn nonnull(`ptr`)`

Verifies that a pointer returned by a C function is non-null.
If `ptr == null`, returns `error.OutOfMemory` (or `errnoError()` if `errno != 0`).


### `fn checkStatus(`status, expected_ok`)`

Validates a C status code (e.g. SQLite `SQLITE_OK`, zlib `Z_OK`) against an expected success code.


