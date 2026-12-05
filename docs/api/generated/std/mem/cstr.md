---
title: "std.mem.cstr"
description: "Generated API reference for std.mem.cstr."
sidebar:
  label: "std.mem.cstr"
---

# API Reference: `std.mem.cstr`

Source: `mem/cstr.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Shared C-interop pointer helpers: turning an Ara slice/string into the raw
C pointer types `libc`/`araba_runtime` calls expect, and reading a
NUL-terminated length back out.

Every capability module that crosses the FFI boundary (`fs`,
`process_spawn`, `net`, `environment`, `process`, `io`, `testing`) used to
reimplement this `trust { ptr.to_int/from_int }` boilerplate on its own;
centralized here so it doesn't keep getting re-copied as the std lib grows.

## Model

All conversions are zero-copy: they hand back the caller's existing storage
reinterpreted, and never allocate, copy, or take ownership. The result is
valid only while the source slice/pointer lives. `buildCStringArray` is the
one allocating helper — it allocates with the caller's `Allocator` and the
caller must free the returned array (and keep every element string alive)
itself.

## Example

A complete program that converts a NUL-terminated slice to a C pointer and
back. Exit code `0`.

```ara
const cstr = @import("std.mem.cstr");

fn main() u8 {
const name: [:0]const u8 = "araba";
const raw = cstr.stringPtr(name);
if (raw == null) return 1;
if (cstr.fromNullTerminated(raw).len != 5) return 2;
return 0;
}
```

---

## Functions

### `fn stringPtr(`text`)`

A NUL-terminated slice's data pointer as a C string.

`[:0]const u8` (an ordinary string literal, or anything the compiler has
proven ends in a NUL byte) is what makes the `trust` here sound. Borrows
`text`; no copy, no ownership change.


### `fn stringPtrUnchecked(`bytes`)`

Same job as `stringPtr`, for a plain `[]const u8` whose *storage* the
caller knows carries a trailing NUL even though the type doesn't track
it — e.g. an ordinary `"..."` literal (storage keeps a trailing NUL for
libc, per `docs/guide/01-basics.mdx`). Prefer `stringPtr` when the
value is already `[:0]const u8`.


### `fn stringPtrOrNull(`value`)`

`null` when `value` is `null`, otherwise `stringPtr(value)`.


### `fn bufPtr(`buffer`)`

A mutable buffer's data pointer as an untyped C buffer (`void*`
parameters — `read`/`fread`-shaped calls that fill `buffer`).


### `fn constBufPtr(`buffer`)`

A read-only buffer's data pointer as an untyped C buffer (`const
void*` parameters — `write`/`fwrite`-shaped calls).


### `fn bufCharPtr(`buffer`)`

A mutable buffer's data pointer as a C `char*` (calls that fill a
caller buffer with text, e.g. `inet_ntop`/`getcwd`-shaped calls).


### `fn cStrLen(`buffer`)`

The length of a NUL-terminated string a C call wrote into `buffer`.
Only safe when the callee is guaranteed to have NUL-terminated within
`buffer.len` (checked at each call site).


### `fn rawStrLen(`c`)`

The length of a NUL-terminated string behind a raw C pointer with no
buffer/slice around it (walking POSIX `environ`/`argv` entries).


### `fn fromNullTerminated(`c`)`

Converts a raw null-terminated C string pointer into an Araba string slice.

OLA-1747 follow-through: this only ever *reads* `c`, and C's own
`strlen` takes `const char *`. Declaring the parameter `[*c]c_char` was a
soundness gap in the other direction — it made a genuinely read-only C
string (a `const char *` out-parameter, a string literal, a `const` struct
member) impossible to pass without a cast, and it claimed a mutability the
body never uses. A mutable pointee still coerces to a const one implicitly,
so every existing call site is unaffected.


### `fn buildCStringArray(`allocator, strings`)`

Builds a NUL-terminated array of C string pointers from `strings`
(each already NUL-terminated) — the shape `execve`/`posix_spawn`-style
calls want for `argv`/`envp`. Free with `allocator.free<[*c]c_char>`.


### `fn cStringArrayPtr(`array`)`

`array`'s data pointer as the raw `char**` an `execve`-shaped call wants.


