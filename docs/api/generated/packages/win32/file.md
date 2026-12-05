---
title: "win32.file"
description: "Generated API reference for win32.file."
sidebar:
  label: "win32.file"
---

# API Reference: `win32.file`

Source: `win32/src/file.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 file I/O (part of the `win32` package).

Import as `const file = @import("win32.file");`. Provides the byte-level
`ReadFile`/`WriteFile` calls, `SetFilePointerEx`, `GetFileSizeEx`,
`FlushFileBuffers`, `DeleteFileW`/`MoveFileW`, and the borrowed standard
handles. The owning `createFileW` and `Handle` live on the package root
(`win32`); portable code should prefer `std.fs`.

Platform scope: Windows. Off Windows every kernel call fails with
`error.Failed` and the standard handles are `null`; the wrappers still
type-check and link, which the host fixture pins.

C boundary: every call goes through `win32_shim` under `...` where
a pointer crosses; the public surface exposes `Handle`, `usize`, `u64`, and
`Win32Error` — never a `[*c]`. Ownership: the functions borrow the `Handle`;
only `createFileW` (root) produces an owning handle, released by
`close`/`drop`.

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: the open fails off Windows, which the example accepts):

```ara
const win32 = @import("win32");
const file = @import("win32.file");

fn main() u8 {
if (file.STD_OUTPUT_HANDLE() == 0) {
return 1;
}
var scratch: [32]u16 = [0];
const n = win32.utf8ToUtf16("araba_file.tmp", scratch[0..]) orelse return 2;
var handle = win32.createFileW(scratch[0..n + 1], win32.GENERIC_WRITE(), win32.CREATE_ALWAYS()) catch {
return 42;
};
file.writeFile(&handle, "hi") catch {
handle.close();
return 42;
};
handle.close();
return 42;
}
```

---

## Functions

### `fn STD_INPUT_HANDLE(``)`

`GetStdHandle` selectors (also available as `win32.STD_*`). The headers
spell these as `((DWORD)-10..-12)`, which the C macro evaluator does not
export, so the 32-bit patterns are written here.

The standard input stream.


### `fn STD_OUTPUT_HANDLE(``)`

The standard output stream.


### `fn STD_ERROR_HANDLE(``)`

The standard error stream.


### `fn rawOf(`handle`)`

### `fn readFile(`handle, buffer`)`

`ReadFile`: read up to `buffer.len` bytes from `handle` (opened with
`GENERIC_READ`). Returns the byte count read; `0` means end of file or a
zero-length request. Blocks for a synchronous handle. Fails with the mapped
`Win32Error` (always `error.Failed` off Windows). Uses `...`; no
`[*c]` is exposed.


### `fn writeFile(`handle, buffer`)`

`WriteFile`: write `buffer` to `handle` (opened with `GENERIC_WRITE`).
Returns the byte count written (a short write is possible). Fails with the
mapped `Win32Error` (always `error.Failed` off Windows). Uses
`...`; no `[*c]` is exposed.


### `fn setFilePointer(`handle, distance, method`)`

`SetFilePointerEx`: move `handle`'s file position to `distance` bytes
relative to `method` (`win32.FILE_BEGIN`/`FILE_CURRENT`/`FILE_END`).
Returns the new absolute position. Fails with the mapped `Win32Error`
(always `error.Failed` off Windows). Uses `...`.


### `fn getFileSize(`handle`)`

`GetFileSizeEx`: the size of `handle`'s file in bytes. Fails with the
mapped `Win32Error` (always `error.Failed` off Windows). Uses
`...`.


### `fn flush(`handle`)`

`FlushFileBuffers`: force buffered writes through to the device. Fails with
the mapped `Win32Error` (always `error.Failed` off Windows). Uses
`...`.


### `fn deleteFileW(`path_utf16`)`

`DeleteFileW`: remove the file at the NUL-terminated UTF-16 `path_utf16`.
The path pointer is passed under `...` and must outlive the call.
Fails with the mapped `Win32Error` (always `error.Failed` off Windows).


### `fn moveFileW(`from_utf16, to_utf16`)`

`MoveFileW`: rename/move the file at `from_utf16` to `to_utf16` (both
NUL-terminated UTF-16). The path pointers are passed under
`...` and must outlive the call. Fails with the mapped
`Win32Error` (always `error.Failed` off Windows).


### `fn stdHandle(`which`)`

`GetStdHandle`: a borrowed handle for `which` (`STD_INPUT_HANDLE()`,
`STD_OUTPUT_HANDLE()`, or `STD_ERROR_HANDLE()`), or `null` when absent
(always `null` off Windows). A borrowed handle's `close()`/`drop` does not
close the std stream. No `[*c]` is exposed.


### `fn stdout(``)`

The standard output stream as a borrowed `Handle`, or `null`.


### `fn stdin(``)`

The standard input stream as a borrowed `Handle`, or `null`.


### `fn stderr(``)`

The standard error stream as a borrowed `Handle`, or `null`.


