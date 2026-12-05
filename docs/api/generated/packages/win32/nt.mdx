---
title: "win32.nt"
description: "Generated API reference for win32.nt."
sidebar:
  label: "win32.nt"
---

# API Reference: `win32.nt`

Source: `win32/src/nt.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

NT status codes (part of the `win32` package).

Import as `const nt = @import("win32.nt");`. PowerShell aside, the Win32
surface is a thin layer over NT: native calls return `NTSTATUS` (a 32-bit
value whose top two bits are the severity), and Win32 APIs report
`GetLastError` codes. This module provides the `NT_SUCCESS`/severity
predicates, `RtlNtStatusToDosError` (the bridge from an NT status to the
Win32 error mapping in `win32.mapLastError`), and `formatMessage` which
renders that Win32 code through `FormatMessageW`.

Platform scope: Windows. Off Windows `RtlNtStatusToDosError` returns its
argument unchanged (there is no NT to translate), and `formatMessage` fails
with `error.Failed`; the host fixture pins both.

C boundary: `RtlNtStatusToDosError` and FormatMessage go through
`win32_shim`. The predicates are pure Ara and own nothing.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const nt = @import("win32.nt");

fn main() u8 {
if (!nt.ntSuccess(nt.STATUS_SUCCESS)) {
return 1;
}
if (!nt.ntError(nt.STATUS_INVALID_PARAMETER)) {
return 2;
}
const win32_code = nt.rtlNtStatusToDosError(nt.STATUS_INVALID_PARAMETER);
if (win32_code != nt.win32CodeForTest(nt.STATUS_INVALID_PARAMETER)) {
return 3;
}
return 42;
}
```

---

## Functions

### `fn severity(`status`)`

The severity of `status`: the top two bits (`0`..`3`).


### `fn ntSuccess(`status`)`

`NT_SUCCESS`: `status` has success severity (`>= 0`).


### `fn ntInformation(`status`)`

`NT_INFORMATION`: `status` has information severity.


### `fn ntWarning(`status`)`

`NT_WARNING`: `status` has warning severity.


### `fn ntError(`status`)`

`NT_ERROR`: `status` has error severity.


### `fn win32CodeForTest(`status`)`

The off-Windows result of `rtlNtStatusToDosError`: the identity. Exposed so
a host fixture can document and check the fallback without hard-coding it.


### `fn rtlNtStatusToDosError(`status`)`

`RtlNtStatusToDosError`: translate the NT `status` into a Win32 error code
suitable for `win32.mapLastError`. On Windows this is the real ntdll call;
off Windows it returns `status` unchanged (the documented fallback). Never
fails — an untranslatable status maps to `ERROR_MR_MID_NOT_FOUND` on
Windows, which `mapLastError` classifies as `Failed`.


### `fn formatMessage(`status, out`)`

Render `status` as UTF-16 system text: `RtlNtStatusToDosError` then
`FormatMessageW` into `out`. Returns the code-unit count excluding NUL.
Fails with the mapped `Win32Error` (always `error.Failed` off Windows).
No `[*c]` is exposed.


