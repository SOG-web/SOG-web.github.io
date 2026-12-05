---
title: "win32.sync"
description: "Generated API reference for win32.sync."
sidebar:
  label: "win32.sync"
---

# API Reference: `win32.sync`

Source: `win32/src/sync.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 synchronization kernel objects (part of the `win32` package).

Import as `const sync = @import("win32.sync");`. Provides
`WaitForSingleObject` and the event, mutex, and semaphore kernel objects as
drop-managed resources. Portable code should prefer `std.sync` (which owns
the in-process `CRITICAL_SECTION`/`SRWLock` concern); reach for this for
cross-process or waitable kernel objects.

Platform scope: Windows. Off Windows every constructor fails with
`error.Failed` and `waitForSingleObject` reports `.failed`; the fixture
pins those fallbacks. Ownership: each object owns a kernel handle and
releases it through `close()`/`drop fn`; `wait`/`set`/`reset`/`release`
borrow it.

C boundary: every call goes through `win32_shim`; the public surface exposes
`Handle`, `WaitResult`, `bool`, `u32`, and `Win32Error`, never a `[*c]`.

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: off Windows creation fails, which the example accepts):

```ara
const sync = @import("win32.sync");

fn main() u8 {
var event = sync.Event.create(false, false) catch {
return 42;
};
event.set() catch {
event.close();
return 1;
};
if (event.wait(0) != .object0) {
event.close();
return 2;
}
event.close();
return 42;
}
```

---

## Structs

### `const Event = struct`

A waitable event (`CreateEventW`). Drop-managed: `close()` and scope-exit
`drop` release the kernel handle idempotently.


**Fields:**

- `handle`

**Methods:**

- `fn create(...)`

  Create an event. `manual_reset` selects manual- vs auto-reset;
  `initial` starts it signaled. Fails with the mapped `Win32Error` (always
  `error.Failed` off Windows).

- `fn set(...)`

  Signal the event (`SetEvent`). Fails with the mapped `Win32Error`.

- `fn reset(...)`

  Return the event to the non-signaled state (`ResetEvent`). Fails with
  the mapped `Win32Error`.

- `fn wait(...)`

  Wait on the event for up to `ms` milliseconds (`INFINITE()` blocks).

- `fn isValid(...)`

  `true` while the kernel handle is open.

- `fn close(...)`

  Release the kernel handle. Idempotent; never fails.


### `const Mutex = struct`

A named-or-anonymous mutex (`CreateMutexW`). Owned and drop-managed like
`Event`. A mutex is recursive for its owning thread and must be released by
that thread.


**Fields:**

- `handle`

**Methods:**

- `fn create(...)`

  Create a mutex; `initial_owner` makes the calling thread the first
  owner. Fails with the mapped `Win32Error` (always `error.Failed` off
  Windows).

- `fn wait(...)`

  Acquire the mutex, waiting up to `ms` milliseconds.

- `fn release(...)`

  Release the mutex from the owning thread (`ReleaseMutex`). Fails with
  the mapped `Win32Error`.

- `fn isValid(...)`

  `true` while the kernel handle is open.

- `fn close(...)`

  Release the kernel handle. Idempotent; never fails.


### `const Semaphore = struct`

A counting semaphore (`CreateSemaphoreW`). Owned and drop-managed like
`Event`.


**Fields:**

- `handle`

**Methods:**

- `fn create(...)`

  Create a semaphore with `initial` available and a `max` ceiling. Fails
  with the mapped `Win32Error` (always `error.Failed` off Windows).

- `fn wait(...)`

  Acquire one count, waiting up to `ms` milliseconds.

- `fn release(...)`

  Release `count` counts (`ReleaseSemaphore`). Returns the previous count.
  Fails with the mapped `Win32Error`.

- `fn isValid(...)`

  `true` while the kernel handle is open.

- `fn close(...)`

  Release the kernel handle. Idempotent; never fails.


## Functions

### `fn INFINITE(``)`

The wait bound that blocks until the object is signaled (`INFINITE`).


### `fn WAIT_OBJECT_0(``)`

`WAIT_OBJECT_0`'s numeric value (`0`), for callers comparing raw statuses.


### `fn WAIT_TIMEOUT(``)`

`WAIT_TIMEOUT`'s numeric value (`258`).


### `fn classifyWait(`status`)`

### `fn waitForSingleObject(`handle, ms`)`

`WaitForSingleObject`: block on `handle` for up to `ms` milliseconds
(`INFINITE()` blocks forever). Returns the classified `WaitResult`; on the
non-Windows fallback it reports `.failed`. Uses `...`; no `[*c]`
is exposed.


## Enums

### `const WaitResult = enum`

- `.object0`
- `.abandoned`
- `.timeout`
- `.failed`

