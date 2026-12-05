---
title: "runtime.async.thread"
description: "Generated API reference for runtime.async.thread."
sidebar:
  label: "runtime.async.thread"
---

# API Reference: `runtime.async.thread`

Source: `async/thread.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const ThreadRecord = struct`

**Fields:**

- `start`
- `arg`
- `cancel`
- `os_handle`
- `os_pthread`

### `const Spawner = struct`

How a thread is started: the seam `spawnWith` reaches the host through.

The field matches the host spawn signature
`[*c]void fn([*c]export(.c) fn([*c]void) [*c]void, [*c]void)`. Its
return is a **C** pointer, so `null` is a value `spawnWith`'s test can
actually see. The defect this replaces converted that C null into a
*checked* `*anyopaque` (emitted LLVM `nonnull`) and returned it as a
successful handle (OLA-1753).

Production code uses `hostThreads`. A test substitutes a spawner that
refuses, which is the only way to reach the spawn-failure path
deterministically — the alternative is to exhaust the machine's thread
limit, which is slow, host-dependent, and would make a gate unreliable.


**Fields:**

- `spawn`

## Functions

### `fn posixThreadEntry(`raw`)`

### `fn winThreadEntry(`raw`)`

### `fn storeCancel(`rec, value`)`

### `fn loadCancel(`rec`)`

### `fn copyBytes(`dst, src, len`)`

### `fn claimAnyopaque(`pointer`)`

Claim manufactured/FFI `*anyopaque` as checked.


### `fn hostSpawn(`start, arg`)`

Host-thread spawner wrapping `pthread_create` (POSIX) / `CreateThread`
(Windows). An `export(.c)` function matching `Spawner.spawn`.


### `fn hostThreads(``)`

The production spawner: the hosted C runtime shim.

A function, not a `const`, because a top-level initializer must be a
compile-time constant and a function's address is not one.


### `fn spawnWith(`spawner, start, arg`)`

Host-thread spawn/join and cooperative cancellation.

POSIX uses pthread; Windows uses `CreateThread` directly (`pthread_t` vs
`HANDLE` never leaks into Ara). This is the raw thread
primitive underneath `std.sync.concurrency.ThreadedIo`; application code
should normally use `process.io()` and `runtime.async` instead of this
module, because the executor tracks handles and routes joins through the
`Io` capability (so a test can substitute an inline executor).

## Context, cancellation, and known gaps

A thread entry must be `export(.c)`, so it never receives the hidden
`context` parameter. A thread entry that (transitively) reaches a helper
needing ambient capabilities is rejected at compile time with `A3051`;
keep thread bodies context-free and pass state through `arg`.
Prefer `Io.async` / `Io.concurrent` when a worker must use ambient
capabilities: those paths snapshot `App` at the spawn site and admit both
context-inheriting and context-free named functions.

## Ownership

`spawn` returns a borrowed opaque handle owned by the caller: every
successful spawn must be balanced with exactly one `join`, or the thread and
its handle leak. The `arg` pointer is passed through untouched and is *not*
owned by this module, so the caller must keep it alive until the thread has
consumed it and must free it after `join`. Threads started here are not
`Send`-checked yet: sharing non-thread-safe state is on you.

## Starting a thread, and what happens when the host says no

Three entry points, one job, and the difference is only in who sees a
refusal:

- `spawnChecked(start, arg)` — `SpawnError!*anyopaque`. The reportable
form; use it when a refused thread is recoverable.
- `spawnWith(spawner, start, arg)` — the same, through an injectable
`Spawner`. This is how the failure path is reachable from a test without
exhausting the host's thread limit.
- `spawn(start, arg)` — `*anyopaque`, and it **panics** on a refusal
instead of returning a handle. It kept this signature for the callers
that treat a refused thread as fatal; the property that matters is that
it can no longer report success for a thread that was never started.

A refusal means nothing was allocated that a caller owns: no thread, no
handle, and `arg` is still entirely the caller's.
///
## Complete example

```ara
const thread = @import("runtime.async.thread");

export(.c, name = "worker") fn worker(arg: *anyopaque) *anyopaque {
return arg;
}

fn main() u8 {
const arg: *anyopaque = trust { claimAnyopaque(@ptrFromInt(*anyopaque, 1)) };
const handle = thread.spawn(&worker, arg);
thread.join(handle);
return 0;
}
```

Spawns one thread, joins it, and exits with status `0`.
Start one thread through `spawner` and report a refusal.

Returns the borrowed opaque handle on success, or `error.SpawnFailed` when
the host refused. The failure is a **reported** one: the return type has no
non-optional form, so a caller cannot hold a "successful" handle that no
thread backs — which is what the old `spawn` returned, and why `join` on it
was a no-op while the caller went on to read a result slot nothing wrote.


### `fn spawnChecked(`start, arg`)`

Spawn one thread on the host, reporting a refusal as `error.SpawnFailed`.

This is the entry point to reach for when a refusal can be handled; see
`spawnWith` for the injectable form and `spawn` for the panicking one.


### `fn spawn(`start, arg`)`

Spawn one thread, or panic if the host refuses.

Prefer `spawnChecked` wherever a refusal is recoverable. This entry point
exists for callers that treat a refused thread as fatal, and its guarantee
is that it **never returns a handle for a thread that was not started**:
it used to `trust`-claim the shim's null as a checked `*anyopaque` and hand
back a non-null handle holding null, so every caller reported success for a
task that never ran (OLA-1753).


### `fn join(`handle`)`

Block until the thread identified by `handle` finishes, then release its
handle.

`handle` is a borrowed opaque handle from a successful `spawn` and is
invalid after the call; joining twice is a double-free. Returns nothing and
cannot fail. Blocks the calling thread; if the worker never returns, this
never returns (cancellation is cooperative — see `requestCancel`). Not
itself cancellation-aware.


### `fn requestCancel(`handle`)`

Cooperatively request cancellation of a thread from `spawn`.

`handle` is a borrowed opaque handle; the request is asynchronous and the
target observes it only at a `checkCancel` point. Returns nothing
and cannot fail. Idempotent. Not cancellation-aware itself, and a thread
that never calls `checkCancel` will not stop.


### `fn checkCancel(``)`

Whether the calling thread has a pending cancellation request.

Reads a thread-local pointer to the active `ThreadRecord`, so it reports the
state of the thread that calls it, not of any particular handle. Takes no
parameters and returns `false` when no request is pending. Cooperative:
`requestCancel` only sets the atomic flag, and this read does not clear it.
Cheap and non-blocking.


### `fn currentId(``)`

Host thread identity for the calling thread.

Returns an opaque `usize` stable for the lifetime of the thread: POSIX
`pthread_self` bits, Windows `GetCurrentThreadId`. Not a sequential index
and not comparable across processes. Used by
`std.mem.safe.SafeAllocator` / `SafeAllocatorShared` to attribute blocks
and violation reports to the allocating thread.


