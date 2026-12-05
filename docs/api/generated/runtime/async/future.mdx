---
title: "runtime.async.future"
description: "Generated API reference for runtime.async.future."
sidebar:
  label: "runtime.async.future"
---

# API Reference: `runtime.async.future`

Source: `async/future.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Functions

### `fn async(`allocator, f, args`)`

Allocator-explicit front end for `Io.async`.

Start `f(args)` as structured asynchronous work on a fresh
`std.sync.concurrency.ThreadedIo` built from `allocator`, and return the
`Future(A, R)` describing it. The future owns both the executor allocation
and the task box until `await` or drop; `allocator` is a borrowed
`*const dyn std.mem.alloc.Allocator` that must outlive the future. `f` is
the borrowed work function `fn(A) R`; `args` is moved into the task.

This is a compatibility shim for call sites that already have an allocator
but no `Io`. It creates its own executor for each call, so prefer
`process.io().async(...)` (or `runtime.async.spawn`) in application code,
where the ambient executor is shared. Unlike `Io.concurrent`, this never
fails with `ConcurrencyUnavailable`: `Io.async` may run the task inline if
the backend cannot start a thread.

`async` keeps the historical panicking allocation contract. Use `tryAsync`
when allocation failure must be reported: it releases a partially created
executor before returning `error.OutOfMemory`. Await transfers the result
and releases both allocations. Each future may be awaited only once; a second
`await` traps before touching the released task box. Drop requests cooperative
cancellation when a worker exists, joins it, drops an inline or completed
result, and releases both allocations. `A: Send` and `R: Send` are still
required at the task boundary.

## Complete example

```ara
const future = @import("runtime.async.future");
const alloc = @import("std.mem.alloc");

fn double(x: i32) i32 {
return x * 2;
}

fn main() u8 {
const mi = alloc.SmpAllocator {};
const allocator: *const dyn alloc.Allocator = &mi;
var task = future.async(i32, i32, allocator, double, 21);
if (task.await() != 42) {
return 1;
}
return 0;
}
```

Runs `double(21)` on a worker thread, joins it, and exits with status `0`.


### `fn tryAsync(`allocator, f, args`)`

Fallible form of `async` with identical executor and task ownership.

Allocation failure never returns a partial future. In particular, failure
to allocate the task box after the executor allocation succeeds frees that
executor before reporting `error.OutOfMemory`.


