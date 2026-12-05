---
title: "win32.dl"
description: "Generated API reference for win32.dl."
sidebar:
  label: "win32.dl"
---

# API Reference: `win32.dl`

Source: `win32/src/dl.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Dynamic library loading for Windows, part of the `win32` package.

Import as `const dl = @import("win32.dl");`. Shim-backed (`LoadLibraryA` /
`GetProcAddress` / `FreeLibrary`) so the package type-checks on Linux/macOS;
real behavior only on a Windows host (elsewhere `dlopen` reports
`error.OpenFailed`).

C boundary: `LoadLibraryA`, `GetProcAddress`, and `FreeLibrary` are reached
through the `win32_shim` C module. The `c_char` path pointer and the `c_void`
handles are built with `@ptrCast(...)`; `sym` returns `*anyopaque`,
never `[*c]`.

Ownership: `dlopen` returns a `DlHandle` that owns the module. `close()` is
idempotent and `drop fn` calls it; both use the `raw == null` sentinel. `sym`
borrows the handle and its `name` argument.

Complete runnable example (`araba main.ara out && ./out`; exits `42` on Windows
after loading `kernel32.dll`, and on other hosts by accepting the shim's
controlled `error.OpenFailed`):

```ara
const dl = @import("win32.dl");

fn main() u8 {
var handle = dl.dlopen("kernel32.dll") catch {
// Non-Windows hosts: the shim intentionally fails.
return 42;
};
const symbol = handle.sym("GetCurrentProcessId") catch {
handle.close();
return 1;
};
if (@intFromPtr(symbol) == 0) {
handle.close();
return 2;
}
handle.close();
return 42;
}
```

---

## Structs

### `const DlHandle = struct`

An opened DLL. Drop-managed: `close()` or scope-exit `drop` calls
`FreeLibrary`; both are idempotent via the `raw == null` sentinel.

`raw` is opaque private state (the module handle); it is `?*anyopaque`,
never a `[*c]`. Get symbols with `sym`.


**Fields:**

- `raw`

**Methods:**

- `fn close(...)`

  Close the module. Idempotent: a second call, or `drop` after an
  explicit close, is a no-op. Takes no arguments and never fails (a
  `FreeLibrary` error is discarded).

- `fn sym(...)`

  Resolve `name` in this module.

  - `name` (borrowed `[:0]const u8`, NUL-terminated): the exported symbol
  name; `name.ptr` is passed to C, so it must outlive the call.

  Returns the address as `*anyopaque` — cast with
  `@ptrCast(*const export(.c) fn(...) T, symbol)` at the call
  site. No `[*c]` is exposed. Fails with `error.Failed` when the handle
  is closed and `error.SymbolMissing` when the symbol is absent.


## Functions

### `fn dlopen(`path`)`

Load a DLL via `LoadLibraryA` (through the shim).

- `path` (borrowed optional `[:0]const u8`, NUL-terminated): the DLL path
or name, or `null` for the current module. On non-Windows hosts the shim
stub returns null, so this fails with `error.OpenFailed`.

Returns an owning, drop-managed `DlHandle`; no `[*c]` is exposed.


