---
title: "macos"
description: "Generated API reference for macos."
sidebar:
  label: "macos"
---

# API Reference: `macos`

Source: `macos/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

macOS / Darwin platform package — Darwin services over `posix`.

Import as `const macos = @import("macos");`. This root module provides the
kernel event queue surface (`kqueue`/`kevent` from `sys/event.h`) and the
process/filesystem probes from `libproc.h`; the finer services live in
submodules:

- `macos.mach` — Mach time (`mach_absolute_time`, timebase conversion).
- `macos.sysctl` — typed `sysctl(3)` reads.
- `macos.notify` — the Darwin notification center client.
- `macos.lock` — `os_unfair_lock`.
- `macos.pthread` — the pthread mutex subset and `pthread_self`.
- `macos.dispatch` — Dispatch queues and semaphores.

Platform scope: macOS / Darwin. The package also imports `posix`, so code
that uses it still needs the Unix layer.

C boundary: the constants and calls come from `darwin_uapi` (the C module
declared in `araba.aon`, whose headers resolve to the SDK on Darwin and to
the bundled cross-host fallbacks elsewhere); a few union/link edges go
through `macos_shim`. Every pointer crossing uses `...`, and no
public signature exposes a raw `[*c]`.

Ownership: the module is stateless. `kqueue()` returns an fd the caller owns
and releases with `posix.close`; `procPidPath`/`procName` write into a
caller buffer.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const posix = @import("posix");
const macos = @import("macos");

fn main() u8 {
if (macos.EV_ADD() != 1 or macos.EV_DELETE() != 2) {
return 1;
}
if (macos.EVFILT_READ() != -1 or macos.EVFILT_WRITE() != -2) {
return 2;
}
if (macos.keventSize() == 0 or !macos.keventLayoutMatches()) {
return 3;
}
const queue = macos.kqueue();
if (queue < 0) {
return 4;
}
if (posix.close(queue) != 0) {
return 5;
}
return 42;
}
```

---

## Structs

### `const Kevent = struct`

An Ara-native mirror of the C `struct kevent` used by `keventWait`. Its
layout matches the kernel record on every supported target (checked by
`keventLayoutMatches`), so the wrapper can pass slices of it directly.


**Fields:**

- `ident`
- `filter`
- `flags`
- `fflags`
- `data`
- `udata`

## Functions

### `fn errnoValue(``)`

Shared errno peek, forwarded from `posix` (also available as
`posix.errnoValue`). Returns the thread's current `errno` integer.


### `fn EV_ADD(``)`

`kevent` flags from `sys/event.h`. Combine with bitwise-or in
`Kevent.flags`.

Add an event to the queue.


### `fn EV_DELETE(``)`

Delete an event from the queue.


### `fn EV_ENABLE(``)`

Re-enable a disabled event.


### `fn EV_DISABLE(``)`

Disable an event without deleting it.


### `fn EV_ONESHOT(``)`

Deliver the event at most once.


### `fn EV_CLEAR(``)`

Clear the state after the event is reported (edge-triggered).


### `fn EV_RECEIPT(``)`

Return the event as a receipt in the output array instead of acting.


### `fn EV_DISPATCH(``)`

Re-arm the event only when `kevent` is called again.


### `fn EV_EOF(``)`

Report EOF on the next read rather than deleting the event.


### `fn EV_ERROR(``)`

The event carries an error in `data`.


### `fn EVFILT_READ(``)`

`kevent` filter types from `sys/event.h`.

Data available to read.


### `fn EVFILT_WRITE(``)`

Writing is possible.


### `fn EVFILT_TIMER(``)`

Periodic timer.


### `fn EVFILT_SIGNAL(``)`

Process signal.


### `fn EVFILT_PROC(``)`

Process state change.


### `fn EVFILT_FS(``)`

Filesystem change (mount/unmount).


### `fn EVFILT_USER(``)`

User event, triggered with `NOTE_TRIGGER`.


### `fn EVFILT_VNODE(``)`

vnode (file) state change.


### `fn NOTE_DELETE(``)`

`NOTE_*` filter flags for `EVFILT_VNODE`/`EVFILT_PROC`.

The vnode was deleted.


### `fn NOTE_WRITE(``)`

The vnode was written.


### `fn NOTE_EXTEND(``)`

The vnode was extended.


### `fn NOTE_ATTRIB(``)`

The vnode's attributes changed.


### `fn NOTE_LINK(``)`

The vnode's link count changed.


### `fn NOTE_RENAME(``)`

The vnode was renamed.


### `fn NOTE_REVOKE(``)`

The vnode's backing filesystem was revoked.


### `fn NOTE_TRIGGER(``)`

Trigger a user event on the next `kevent` call.


### `fn keventSize(``)`

Size in bytes of the translated C `kevent` struct. A layout smoke test for
the C frontend; takes no arguments and returns no error.


### `fn keventLayoutMatches(``)`

Whether the Ara-native `Kevent` mirror has the same size as the C
`struct kevent`. Takes no arguments; used to guard the slice cast in
`keventWait`. (The C record is declared under `#pragma pack(4)` on Darwin,
so only the size — the element stride — must agree; an Ara `Kevent` array
is more strictly aligned, which the C side accepts.)


### `fn kqueue(``)`

Create a new kernel event queue via `kqueue(2)`. Takes no arguments;
returns a caller-owned descriptor or `-1` with `errno` set. Release with
`posix.close`.


### `fn keventWait(`kq, changes, events, timeout_ms`)`

Register `changes` and collect up to `events.len` ready events via
`kevent(2)`.

- `kq` (by value): a queue from `kqueue()`.
- `changes` (borrowed `[]const Kevent`): filters to submit; may be empty.
- `events` (borrowed `[]Kevent`): receives the ready events.
- `timeout_ms` (by value): wait bound in milliseconds; `0` polls and a
negative value blocks until an event arrives.

Returns the number of events written to `events`.

On failure maps the current `errno` into `posix.Errno`; read
`posix.errnoValue` immediately after if the exact code matters. Uses
`...` at the C boundary and exposes no `[*c]`. The `Kevent` slice
cast is guarded by `keventLayoutMatches`.


### `fn procPidPath(`pid, out`)`

Fill `out` with the executable path of process `pid` via `proc_pidpath(3)`.

`pid`/`out` by value (the buffer is borrowed and must outlive the call).
Returns the number of bytes written (NUL-terminated, excluding the NUL), or
`posix.Errno` on failure. Uses `...`; exposes no `[*c]`.


### `fn procName(`pid, out`)`

Fill `out` with the short name of process `pid` via `proc_name(3)`.

Same shape as `procPidPath`; returns the byte count or `posix.Errno`.


### `fn executablePath(`out`)`

The current executable's path via `_NSGetExecutablePath` (through
`macos_shim`, which the header translator does not surface directly).

Writes a NUL-terminated path into `out` and returns its length excluding
the NUL, or `null` when the buffer is too small or the call is unavailable
(off Darwin).


## Submodules

- [`macos.cf`](/docs/api/generated/packages/macos/cf)
- [`macos.dispatch`](/docs/api/generated/packages/macos/dispatch)
- [`macos.lock`](/docs/api/generated/packages/macos/lock)
- [`macos.mach`](/docs/api/generated/packages/macos/mach)
- [`macos.notify`](/docs/api/generated/packages/macos/notify)
- [`macos.pthread`](/docs/api/generated/packages/macos/pthread)
- [`macos.sysctl`](/docs/api/generated/packages/macos/sysctl)

