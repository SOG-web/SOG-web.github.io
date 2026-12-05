---
title: "win32.process"
description: "Generated API reference for win32.process."
sidebar:
  label: "win32.process"
---

# API Reference: `win32.process`

Source: `win32/src/process.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 process and thread access (part of the `win32` package).

Import as `const process = @import("win32.process");`. Provides the current
process/thread ids and pseudo-handles, `OpenProcess`, `TerminateProcess`,
`GetExitCodeProcess`, and `ExitProcess`.

Platform scope: Windows. Off Windows the ids are `0`, the pseudo-handles are
`null`, and the calls fail with `error.Failed`; `exitProcess` is a no-op so
the host fixture never terminates the test runner. Portable code should
prefer `std.process`/the hosted runtime.

C boundary: every kernel call goes through `win32_shim`; the public surface
exposes `Handle`, `u32`, and `Win32Error`, never a `[*c]`. Ownership:
`openProcess` returns an owning handle (closed by `close`/`drop`);
`currentProcess`/`currentThread` return borrowed pseudo-handles that must
not be closed.

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: off Windows the open fails, which the example accepts):

```ara
const process = @import("win32.process");

fn main() u8 {
if (process.currentProcessId() != 0 and process.currentProcess() == null) {
return 1;
}
var opened = process.openProcess(process.PROCESS_QUERY_LIMITED_INFORMATION(), 0) catch {
return 42;
};
opened.close();
return 42;
}
```

---

## Functions

### `fn PROCESS_TERMINATE(``)`

Process access rights for `openProcess`; combine with bitwise-or.

Permission to terminate the process.


### `fn PROCESS_QUERY_LIMITED_INFORMATION(``)`

Permission to read basic information (Vista+).


### `fn SYNCHRONIZE(``)`

Permission to wait on the process handle.


### `fn currentProcessId(``)`

The current process id (`GetCurrentProcessId`), or `0` off Windows.


### `fn currentThreadId(``)`

The current thread id (`GetCurrentThreadId`), or `0` off Windows.


### `fn currentProcess(``)`

A borrowed pseudo-handle for the current process (`GetCurrentProcess`), or
`null` off Windows. Its `close()`/`drop` does not terminate or close
anything.


### `fn currentThread(``)`

A borrowed pseudo-handle for the current thread (`GetCurrentThread`), or
`null` off Windows. Its `close()`/`drop` does not close anything.


### `fn processId(`handle`)`

The process id behind a process `handle` (`GetProcessId`), or `0` when the
handle is closed or off Windows.


### `fn openProcess(`access, pid`)`

`OpenProcess`: open the process `pid` with `access`
(`PROCESS_TERMINATE()`, `PROCESS_QUERY_LIMITED_INFORMATION()`,
`SYNCHRONIZE()`, or their or). Returns an owning `Handle`; fails with the
mapped `Win32Error` (always `error.Failed` off Windows). Uses
`...`; no `[*c]` is exposed.


### `fn terminateProcess(`handle, code`)`

`TerminateProcess`: forcibly terminate `handle`'s process with exit code
`code`. Fails with the mapped `Win32Error` (always `error.Failed` off
Windows). Uses `...`.


### `fn exitCode(`handle`)`

`GetExitCodeProcess`: the exit code of `handle`'s process, or `259`
(`STILL_ACTIVE`) while it runs. Fails with the mapped `Win32Error` (always
`error.Failed` off Windows). Uses `...`.


### `fn exitProcess(`code`)`

`ExitProcess`: terminate the current process immediately with `code`. The
non-Windows shim is deliberately a no-op (so a host fixture cannot kill the
test runner); only call it on Windows.


