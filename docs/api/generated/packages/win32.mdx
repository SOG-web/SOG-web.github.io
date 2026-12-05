---
title: "win32"
description: "Generated API reference for win32."
sidebar:
  label: "win32"
---

# API Reference: `win32`

Source: `win32/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 / NT platform package.

Import as `const win32 = @import("win32");`. Prefer portable `std` for apps;
reach for `win32` only when you need raw Windows APIs. The root module holds
the error mapping, the `HRESULT` predicates, the BMP UTF-8/UTF-16 helpers,
the file-access constants, and the owning `Handle` with `createFileW`/
`closeHandle`; the rest of the MVP surface lives in submodules:

- `win32.file` — `ReadFile`/`WriteFile`, seek, size, flush, delete/move, and
the borrowed standard handles.
- `win32.process` — current process/thread ids, process handles, exit codes.
- `win32.sync` — `WaitForSingleObject` and the event/mutex/semaphore kernel
objects as drop-managed resources.
- `win32.mem` — `VirtualAlloc`/`VirtualFree`/`VirtualProtect` and the
process heap.
- `win32.time` — tick count, the performance counter, system time, sleep.
- `win32.registry` — `RegOpenKeyExW`/`RegQueryValueExW`/`RegEnumValueW`/
`RegEnumKeyExW`/`RegQueryInfoKey`/`RegCloseKey`.
- `win32.environment` — the registry-free configuration path (environment
variables, current directory, module file name).
- `win32.socket` — the Winsock2 socket surface plus `getaddrinfo`/
`inet_ntop` name resolution.
- `win32.nt` — `NTSTATUS` predicates, `RtlNtStatusToDosError`, and
FormatMessage-backed NT status text.
- `win32.dl` — `LoadLibraryA`/`GetProcAddress`/`FreeLibrary`.

Diagnostics: `formatMessageW` / `formatLastErrorMessage` expose
`FormatMessageW` text for a Win32 code or the thread's last error.

## Platform scope and host fallback

Windows. The package also imports `win32_shim` — the kept Windows kernel32 /
advapi32 / ws2_32 / ntdll boundary. On Windows it forwards to the
real APIs; everywhere else it returns a deterministic failure (and sets the
shared last-error slot to `1`). That keeps the whole surface type-checked
and linkable on Linux/macOS: pure helpers run for real, kernel calls return
`error.Failed`, `?null`, or `0`. The fallbacks are part of the contract,
not an accident; every wrapper documents its off-Windows result and the
host fixture pins it. New Win32 surface grows inside this
shim; portable `std` never gains raw Windows types. `c/stubs` headers are
type-check aids only.

A real Windows *target* is not yet advertised for platform packages, so
the Windows execution path is compile-checked here and executed only where
a Windows runner is available.

## C boundary

Constants come from the `win32_sdk` C module (the bundled SDK-shaped
fallbacks under `c/stubs`, `include_next` on Windows) and calls go through
the `win32_shim` C module. Every pointer crossing uses `...`, and
no public signature exposes a raw `[*c]`.

## Ownership

`createFileW` and the submodule constructors return owning, drop-managed
resources idempotently closed by `close()`/`drop fn`. The UTF-8/UTF-16
helpers and the error mapping own nothing.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const win32 = @import("win32");

fn main() u8 {
if (!win32.succeeded(0) or !win32.failed(-1)) {
return 1;
}
if (win32.GENERIC_READ() != 0x80000000) {
return 2;
}
const mapped: win32.Win32Error!u8 = win32.mapLastError(2);
const ok = mapped catch |err| switch (err) {
error.NotFound => 0,
else => 3,
};
if (ok != 0) {
return ok;
}

var wide: [16]u16 = [0];
const written = win32.utf8ToUtf16("Hi", wide[0..]) orelse return 4;
if (written != 2 or wide[0] != 72 or wide[1] != 105) {
return 5;
}
return 42;
}
```

---

## Structs

### `const Handle = struct`

Opaque kernel object handle (`HANDLE`).

`raw` is opaque private state (`?*anyopaque`), never a `[*c]` for callers
to dereference. `owning` records whether `close()` should release the kernel
object: handles from `createFileW`/the sync-object constructors own it;
borrowed handles such as `win32.file.stdout()` must not be closed. It is a
drop-managed resource, so a `Handle` left in scope runs `drop fn` at scope
exit, and because the type is `@(resource)` an ignored constructor result is
a compile error rather than a leak. `closeHandle` is the explicit escape
hatch.


**Fields:**

- `raw`
- `owning`

**Methods:**

- `fn close(...)`

  Close the kernel object through the shim when owned. Idempotent: a
  second call, or a scope-exit `drop` after an explicit close, is a
  no-op. Never fails (a `CloseHandle` error is discarded). A borrowed
  handle is not closed.

- `fn isValid(...)`

  `true` while the handle still refers to an open object.

- `fn rawHandle(...)`

  The raw opaque handle, borrowed for a C call. Returns `null` once
  closed. Never a `[*c]`.


## Functions

### `fn succeeded(`hr`)`

`true` when `hr` is a non-negative HRESULT (`SUCCEEDED`). `hr` by value;
never fails.


### `fn failed(`hr`)`

`true` when `hr` is a negative HRESULT (`FAILED`). `hr` by value; never
fails.


### `fn dwordBits(``)`

Width of a Win32 `DWORD` in bits (`32`). Takes no arguments; used by
layout/bit-width checks.


### `fn mapLastError(`code`)`

Map a `GetLastError`-style code into a coarse `Win32Error` value.

`code` by value. Returns a bare error value (not an error union), so bind
it to `Win32Error!T` before `catch`. Known codes map to
their variant; `0` and everything unrecognized map to `Failed`.


### `fn lastError(``)`

Map the thread's current `GetLastError` value through `mapLastError`.
Returns a bare error value.


### `fn lastErrorCode(``)`

The thread's current `GetLastError` code as an integer, without the
`Win32Error` classification. Zero means the last call succeeded. Mirrors
POSIX `errno` for callers that need the raw code; on the bundled
non-Windows fallbacks the shim reports
`1` after a failed call.


### `fn setLastErrorForTest(`code`)`

Test helper: set the thread's `GetLastError` value, for exercising
`lastError`/`mapLastError` off Windows. Not for application code.


### `fn formatMessageW(`code, out`)`

`FormatMessageW` for a Win32 error `code`: write the system message into
`out` as UTF-16 (NUL-terminated) and return the code-unit count excluding
the trailing NUL. A trailing CRLF from the OS is stripped. Fails with the
mapped `Win32Error` when the buffer is too small or the message is
unavailable; off Windows always fails with `error.Failed`. No `[*c]` is
exposed.


### `fn formatLastErrorMessage(`out`)`

`FormatMessageW` for the thread's current `GetLastError` code. Same
contract as `formatMessageW`; off Windows always fails with
`error.Failed`.


### `fn utf8ToUtf16(`src, dest`)`

Encode UTF-8 `src` into UTF-16LE `dest` (NUL-terminated).

- `src` (borrowed `[]const u8`): the UTF-8 input.
- `dest` (borrowed `[]u16`, mutable): the output buffer; it receives a
trailing `0`.

Returns the code-unit count excluding the NUL, or `null` when `dest` is too
small or the input is malformed/unsupported. MVP: BMP only (no surrogate
pairs) — sufficient for Win32 path helpers. Owns nothing; both buffers are
caller-owned.


### `fn utf16ToUtf8(`src, dest`)`

Decode UTF-16LE `src` into UTF-8 `dest`.

- `src` (borrowed `[]const u16`): the UTF-16 input; stops at the first NUL
or `src.len`.
- `dest` (borrowed `[]u8`, mutable): the output buffer.

Returns the byte count written, or `null` when `dest` is too small or a
surrogate (non-BMP) code unit is seen. MVP: BMP only. Owns nothing.


### `fn GENERIC_READ(``)`

`CreateFileW`/`OpenProcess` desired-access flags from the SDK. Combine with
bitwise-or.

Read access.


### `fn GENERIC_WRITE(``)`

Write access.


### `fn GENERIC_EXECUTE(``)`

Execute access.


### `fn GENERIC_ALL(``)`

All access.


### `fn FILE_SHARE_READ(``)`

`CreateFileW` share modes. Combine with bitwise-or.

Permit concurrent readers (default for shared files).


### `fn FILE_SHARE_WRITE(``)`

Permit concurrent writers.


### `fn FILE_SHARE_DELETE(``)`

Permit concurrent delete/rename.


### `fn CREATE_NEW(``)`

`CreateFileW` creation disposition.

Create a new file; fail if it already exists.


### `fn CREATE_ALWAYS(``)`

Create the file if missing, or truncate an existing one.


### `fn OPEN_EXISTING(``)`

Open only if the file already exists.


### `fn OPEN_ALWAYS(``)`

Create the file if missing, else open it.


### `fn TRUNCATE_EXISTING(``)`

Open and truncate; fail if the file does not exist.


### `fn FILE_ATTRIBUTE_NORMAL(``)`

`CreateFileW` flags and attributes.

No special attributes (the usual choice for regular files).


### `fn FILE_ATTRIBUTE_READONLY(``)`

Read-only file attribute.


### `fn FILE_ATTRIBUTE_HIDDEN(``)`

Hidden file attribute.


### `fn FILE_ATTRIBUTE_SYSTEM(``)`

System file attribute.


### `fn FILE_FLAG_OVERLAPPED(``)`

Open for overlapped (asynchronous) I/O.


### `fn FILE_BEGIN(``)`

`SetFilePointerEx` seek origins (through `win32.file`).

From the start of the file.


### `fn FILE_CURRENT(``)`

From the current position.


### `fn FILE_END(``)`

From the end of the file.


### `fn STD_INPUT_HANDLE(``)`

`GetStdHandle` selectors (through `win32.file`). The headers spell these as
`((DWORD)-10..-12)`, which the C macro evaluator does not export, so the
32-bit patterns are written here.

The standard input stream.


### `fn STD_OUTPUT_HANDLE(``)`

The standard output stream.


### `fn STD_ERROR_HANDLE(``)`

The standard error stream.


### `fn HEAP_NO_SERIALIZE(``)`

`HeapAlloc` flags (through `win32.mem`).

Skip heap locking for a private heap.


### `fn HEAP_ZERO_MEMORY(``)`

Zero the allocated block.


### `fn createFileW(`path_utf16, access, creation`)`

Create or open a file via `CreateFileW` (through the shim).

- `path_utf16` (borrowed `[]const u16`): the NUL-terminated UTF-16 path;
its `.ptr` is cast to `[*c]c_ushort` under `...`, so the
binding must outlive the call.
- `access` (by value): `GENERIC_READ()`/`GENERIC_WRITE()` or their or.
- `creation` (by value): `OPEN_EXISTING()`/`CREATE_ALWAYS()`.

Returns an owning `Handle`. It is a drop-managed resource with an
idempotent `close()`/`drop fn`, so releasing it is automatic at scope exit;
`closeHandle` is the explicit escape hatch. Because `Handle` is
`@(resource)`, discarding the result without binding it is a compile error.
On failure returns the mapped `Win32Error`; off Windows the shim always
fails with `error.Failed`. No `[*c]` is exposed.


### `fn closeHandle(`handle`)`

Explicitly close a `Handle` returned by `createFileW` or a submodule
constructor (`CloseHandle` through the shim). Identical to
`handle.close()`: it borrows the handle, sets the `raw == null` sentinel,
and is idempotent, so a second call or a later scope-exit `drop` is a
no-op. Prefer `Handle.close`; this free function is the escape hatch for
callers that hold a `*Handle`. Never fails.


## Submodules

- [`win32.dl`](/docs/api/generated/packages/win32/dl)
- [`win32.environment`](/docs/api/generated/packages/win32/environment)
- [`win32.file`](/docs/api/generated/packages/win32/file)
- [`win32.mem`](/docs/api/generated/packages/win32/mem)
- [`win32.nt`](/docs/api/generated/packages/win32/nt)
- [`win32.process`](/docs/api/generated/packages/win32/process)
- [`win32.registry`](/docs/api/generated/packages/win32/registry)
- [`win32.socket`](/docs/api/generated/packages/win32/socket)
- [`win32.sync`](/docs/api/generated/packages/win32/sync)
- [`win32.time`](/docs/api/generated/packages/win32/time)

