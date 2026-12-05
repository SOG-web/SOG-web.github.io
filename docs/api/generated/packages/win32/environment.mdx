---
title: "win32.environment"
description: "Generated API reference for win32.environment."
sidebar:
  label: "win32.environment"
---

# API Reference: `win32.environment`

Source: `win32/src/environment.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 registry-free configuration (part of the `win32` package).

Import as `const environment = @import("win32.environment");`. This is the
registry-free configuration path: environment variables,
the current directory, and the module (executable) path, so an application
can be configured and locate itself without reading `HKEY_*`. The registry
surface still exists in `win32.registry` for settings another component
already wrote.

Platform scope: Windows. Off Windows every call fails with `error.Failed`
(or `error.NotFound` for a missing variable); the host fixture pins that.
Portable code should prefer `std.environment`.

C boundary: every call goes through `win32_shim` under `...` where
a pointer crosses; names/values are NUL-terminated UTF-16 and must outlive
the call. The public surface exposes `[]u16`, `usize`, and `Win32Error` —
never a `[*c]`. Ownership: nothing to release; the caller owns the buffers.

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: off Windows the reads fail, which the example accepts):

```ara
const environment = @import("win32.environment");

fn main() u8 {
var dir: [260]u16 = [0];
_ = environment.currentDirectory(dir[0..]) catch {
return 42;
};
return 42;
}
```

---

## Functions

### `fn getVariable(`name_utf16, out`)`

`GetEnvironmentVariableW`: read the NUL-terminated UTF-16 variable
`name_utf16` into `out`, returning the code-unit count excluding the
trailing NUL. Fails with `error.NotFound` when the variable is absent,
`error.InsufficientBuffer` when `out` is too small (the required size
includes the NUL), and the mapped `Win32Error` otherwise (always
`error.Failed` off Windows). Uses `...`; no `[*c]` is exposed.


### `fn setVariable(`name_utf16, value_utf16`)`

`SetEnvironmentVariableW`: store `value_utf16` (NUL-terminated) under
`name_utf16`. To delete the variable, use `removeVariable`. Fails with the
mapped `Win32Error` (always `error.Failed` off Windows).


### `fn removeVariable(`name_utf16`)`

`SetEnvironmentVariableW(name, NULL)`: remove the variable `name_utf16`.
Fails with the mapped `Win32Error` (always `error.Failed` off Windows).


### `fn currentDirectory(`out`)`

`GetCurrentDirectoryW`: write the process's current directory into `out`,
returning the code-unit count excluding the NUL. Fails with the mapped
`Win32Error` (always `error.Failed` off Windows); a too-small buffer
truncates, so the returned count equal to `out.len` means truncated.


### `fn moduleFileName(`module, out`)`

`GetModuleFileNameW`: write the path of `module` (or the main executable
when `module` is `null`) into `out`, returning the code-unit count
excluding the NUL. Fails with the mapped `Win32Error` (always
`error.Failed` off Windows); a returned count equal to `out.len` means the
path was truncated.


### `fn selfModuleFileName(`out`)`

`GetModuleFileNameW(NULL, ...)`: the main executable's path, the
registry-free way an application locates itself.


