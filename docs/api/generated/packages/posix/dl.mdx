---
title: "posix.dl"
description: "Generated API reference for posix.dl."
sidebar:
  label: "posix.dl"
---

# API Reference: `posix.dl`

Source: `posix/src/dl.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Dynamic library loading for POSIX, part of the `posix`
package.

Import as `const dl = @import("posix.dl");`. Substrate-compliant: the dlfcn
system headers come in through a direct C import, and the Ara façade supplies
an owning, drop-managed `DlHandle` and a closed error set. For Windows use the
`win32` package's `dl` module (`LoadLibraryA`).

Platform scope: Linux and macOS/BSD (`dlfcn.h`).

C boundary: `dlopen`, `dlsym`, and `dlclose` run through `...`; a
resolved symbol is returned as `*anyopaque`, never `[*c]`. Cast it to the
concrete C function type at the call site with
`@ptrCast(*const export(.c) fn(...) T, symbol)`.

Ownership: `dlopen` returns a `DlHandle` that owns the library. `close()` is
idempotent and `drop fn` calls it; both use the `raw == null` sentinel, so a
double close is a no-op. `sym` borrows the handle and its `name` argument.

`dlopen(null, ...)` opens the main program with the host's `RTLD_GLOBAL`
flag, so `sym` searches the process-global symbol scope (the C
`RTLD_DEFAULT` behavior) and resolves libc and dependency symbols on both
Linux and macOS. The mode flags come from the host `dlfcn.h` rather than
hard-coded values, because the numeric values differ between platforms
(notably `RTLD_GLOBAL` is `0x8` on macOS but `0x100` on glibc, where the
macOS value `0x100` means `RTLD_FIRST` and restricts lookup to the image).

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const dl = @import("posix.dl");

fn main() u8 {
var lib = dl.dlopen(null, false) catch {
return 2;
};
const c = lib.sym("getpid") catch {
lib.close();
return 30;
};
const getpid_fn: *const export(.c) fn() i32 = @ptrCast(*const export(.c) fn() i32, c);
const pid = getpid_fn();
lib.close();
if (pid <= 0) {
return 32;
}
return 42;
}
```

---

## Structs

### `const DlHandle = struct`

An opened shared object. Drop-managed: `close()` or scope-exit `drop`
calls `dlclose`; both are idempotent via the `raw == null` sentinel.

`raw` is opaque private state (the C `void *`); it is `?*anyopaque` and is
never a `[*c]` for callers to dereference. Get symbols with `sym`.


**Fields:**

- `raw`

**Methods:**

- `fn close(...)`

  Close the library. Idempotent: a second call, or `drop` after an
  explicit close, is a no-op. Takes no arguments and never fails (a
  `dlclose` error is discarded).

- `fn sym(...)`

  Resolve `name` in this library.

  - `name` (borrowed `[:0]const u8`, NUL-terminated): the unmangled C
  symbol name; `name.ptr` is passed to C, so it must outlive the call.

  Returns the raw symbol address as `*anyopaque` — cast with
  `@ptrCast(*const export(.c) fn(...) T, symbol)` to the
  concrete C function type at the call site. No `[*c]` is exposed. Fails
  with `error.Failed` when the handle is closed and
  `error.SymbolMissing` when the symbol is absent.


## Functions

### `fn dlopen(`path, lazy`)`

Open a shared object.

- `path` (borrowed optional `[:0]const u8`, NUL-terminated): the library
path or soname, or `null` for the main program. `path.ptr` is passed to
C, so the binding must outlive the call. A `null` path opens the process
image with `RTLD_GLOBAL`, so `sym` searches the global scope and resolves
libc/dependency symbols on every supported host (the `RTLD_DEFAULT`
behavior).
- `lazy` (by value): `true` selects the host `RTLD_LAZY`, `false` selects
`RTLD_NOW`. The host `RTLD_GLOBAL` is always added so chained
dependencies resolve. The numeric values are read from `dlfcn.h` because
they differ between platforms.

Returns an owning, drop-managed `DlHandle`; no `[*c]` is exposed. Fails
with `error.OpenFailed` when the loader returns the null sentinel. Uses
`...` at the C boundary.


