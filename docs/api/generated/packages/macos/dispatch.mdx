---
title: "macos.dispatch"
description: "Generated API reference for macos.dispatch."
sidebar:
  label: "macos.dispatch"
---

# API Reference: `macos.dispatch`

Source: `macos/src/dispatch.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Grand Central Dispatch basics over `<dispatch/dispatch.h>` (part of the
`macos` package).

Import as `const dispatch = @import("macos.dispatch");`. This is the "bits"
the hosted runtime needs: queue lookup/creation, semaphores with a bounded
wait, and the block-free submission path (`Queue.asyncF`/`Queue.syncF` over
`dispatch_async_f`/`dispatch_sync_f`). The block-taking forms need a C
block ABI the bootstrap does not yet lower; the `_f` forms carry
the same work as a plain `export(.c)` function pointer plus a context
pointer, so no block is needed.

C boundary: `Queue`/`Semaphore` are opaque `?*anyopaque` handles; retain
and release go through `macos_shim` because the C entry points take a union
by value. No `[*c]` is exposed. Work callbacks are typed
`*const export(.c) fn(*anyopaque) void` entries cast at the boundary with
`...`, mirroring `runtime.async.thread.spawn`.

Ownership: `globalQueue`/`mainQueue` return **borrowed** handles that must
not be released (they live for the process); `queueCreate` and
`semaphoreCreate` return **owned** handles released with `release`/
`Semaphore.release`.

Runnable example (exit code `42`):

```ara
const dispatch = @import("macos.dispatch");

fn main() u8 {
const q = dispatch.globalQueue(dispatch.priorityDefault());
if (q.isNull()) {
return 1;
}
var sem = dispatch.semaphoreCreate(0) orelse return 2;
if (sem.signal() != 0) {
return 3;
}
if (sem.wait(dispatch.timeForever()) != 0) {
return 4;
}
sem.release();
return 42;
}
```

---

## Structs

### `const Queue = struct`

A dispatch queue handle. `raw == null` means the handle is empty (a failed
creation); check it with `isNull`.


**Fields:**

- `raw`

**Methods:**

- `fn isNull(...)`

  Whether the handle is empty. A borrowed global/main queue is never
  empty.

- `fn retain(...)`

  `dispatch_retain`: add a reference to an owned queue.

- `fn release(...)`

  `dispatch_release`: drop this reference. Only call it on a queue returned
  by `queueCreate`; global and main queues are borrowed and must not be
  released.

- `fn asyncF(...)`

  `dispatch_async_f`: enqueue `work(context)` on this queue and return
  immediately.

  `work` must be an `export(.c)` entry (no ambient capabilities reach
  it) and must outlive the queue's reference to it; `context` is passed
  through untouched, so the caller must keep it alive until `work` has
  run (for a bounded handoff, signal a `Semaphore` or set a flag the
  waiter polls through `dispatch_group`/`wait`). Submitting to an empty
  (`isNull`) handle does nothing.

- `fn syncF(...)`

  `dispatch_sync_f`: run `work(context)` on this queue and block until
  it returns.

  Same callback constraints as `asyncF`, but the call returns only after
  `work` has finished, so `context` may be a stack address in the
  caller. Deadlocks on a serial queue if called from that same queue
  (mirrors C). Calling on an empty (`isNull`) handle does nothing.


### `const Semaphore = struct`

A dispatch semaphore handle. Create with `semaphoreCreate`; release the
owned handle with `release` after the final wait.


**Fields:**

- `raw`

**Methods:**

- `fn isNull(...)`

  Whether the handle is empty (a failed creation).

- `fn signal(...)`

  `dispatch_semaphore_signal`: wake one waiter (or bump the count).
  Returns the raw `long` result (`0` on success).

- `fn wait(...)`

  `dispatch_semaphore_wait`: wait up to `timeout_ns` (`timeNow()` to poll,
  `timeForever()` to block). Returns `0` when the semaphore was decremented
  and nonzero on timeout.

- `fn release(...)`

  `dispatch_release`: drop the reference to a semaphore from
  `semaphoreCreate`.


## Functions

### `fn priorityHigh(``)`

`DISPATCH_QUEUE_PRIORITY_HIGH`.


### `fn priorityDefault(``)`

`DISPATCH_QUEUE_PRIORITY_DEFAULT`.


### `fn priorityLow(``)`

`DISPATCH_QUEUE_PRIORITY_LOW`.


### `fn priorityBackground(``)`

`DISPATCH_QUEUE_PRIORITY_BACKGROUND`.


### `fn timeNow(``)`

`DISPATCH_TIME_NOW`: a zero timeout, i.e. do not wait.


### `fn timeForever(``)`

`DISPATCH_TIME_FOREVER`: wait without bound.


### `fn globalQueue(`priority`)`

`dispatch_get_global_queue`: a borrowed system-managed queue.


### `fn mainQueue(``)`

`dispatch_get_main_queue`: the borrowed main queue.


### `fn queueCreate(`label`)`

`dispatch_queue_create`: an owned serial queue with the given label
(`label` is NUL-terminated and must outlive the call). Returns `null` when
the queue cannot be created.


### `fn semaphoreCreate(`value`)`

`dispatch_semaphore_create`: an owned counting semaphore with `value`
initial permits. Returns `null` on failure.


