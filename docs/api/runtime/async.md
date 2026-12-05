---
title: Async & concurrency
description: Run work on other threads and wait for the result with futures, spawn and wait, raw host threads, and task groups.
sidebar:
  label: Async & concurrency
  icon: git-branch
  order: 3
---

`runtime.async` lets a program do several things at once: start a function on another thread, keep working, then collect its result.

<Status id="runtime.concurrency" />

Reach for it when work is independent and slow enough to matter (hashing files, fetching several URLs). For a task of a few microseconds, a plain function call is faster.

```ara
const async_mod = @import("runtime.async");
```

## Words you need

- A *thread* is an independent line of execution inside one program. Threads share memory, which is what makes them fast and what makes them dangerous.
- A *future* is a handle to work that has been started and may not be finished. *Awaiting* it waits for the work and gives you its result.
- An *executor* decides where a task runs. The one installed by `App.startup` is reachable as `process.io()`.
- *Cancellation* is a polite request to stop. It is cooperative: a task only notices at a check point.

## A first example

```ara
const process = @import("runtime.process");
const async_mod = @import("runtime.async");

fn double(x: i32) i32 {
    return x * 2;
}

pub fn main(app: *process.App) u8 {
    _ = app;
    var task = async_mod.spawn(i32, i32, double, 21);
    if (async_mod.wait(i32, i32, &task) != 42) {
        return 1;
    }
    return 0;
}
```

Runs `double(21)` on the ambient executor, joins it, and exits `0`. The two `i32` arguments tell the compiler the argument and result types of the task. `wait` hands back the `42`, releases the task, and must be called once per future.

## The functions

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `spawn(A, R, f, args)` | start `f(args)` on the ambient executor; may run inline when no worker is free | no | boxes the task; the `Future` owns the box |
| `concurrent(A, R, f, args)` | like `spawn` but never runs inline | `ConcurrencyUnavailable` | same |
| `wait(A, R, &future)` | wait and return the result | no | frees the box |
| `future.async(A, R, allocator, f, args)` | start a task with an explicit allocator and its own executor | panics on allocation failure | executor and box, from `allocator` |
| `future.tryAsync(...)` | same, but reports failure | `OutOfMemory` | same |
| `thread.spawn(start, arg)` | start a raw host thread; returns a handle | panics on failure | the handle; balance with `thread.join` |
| `thread.spawnChecked(start, arg)` | same, with an error value | `SpawnError` | same |
| `thread.join(handle)` | wait for the thread and release it | no | releases the handle |
| `thread.requestCancel(handle)` / `checkCancel()` | ask a thread to stop / test from inside it | no | no |
| `task_group.init`, `spawn`, `awaitAll`, `deinit` | allocator-only group of raw threads (older surface) | `OutOfMemory` on `spawn` | per-task boxes |

## Futures are resources

A `Future(A, R)` owns its task box. `await` moves the result out and frees the box. If you drop a future without awaiting it, its `drop fn` requests cancellation and joins the worker, so work never outlives its handle by accident. A second `await` on the same future traps.

Because `wait` takes a pointer and the compiler cannot see through the function-type parameter, pass the type arguments explicitly: `wait(i32, i32, &task)`.

:::warning[Raw thread entries have no context]
A direct `thread.spawn` entry is an `export(.c) fn(*anyopaque) *anyopaque`. It cannot receive the hidden `context`, so anything it calls that needs an ambient capability (`process.print`, `process.allocator()`) is rejected with `A3051`. Pass what the thread needs through the opaque argument. `spawn` and `concurrent` use a different worker entry that does take a snapshot of the context, so prefer them when a worker needs `process`.
:::

## Host threads

`thread.spawn(start, arg)` is the primitive underneath everything else. Use it only when you need a real thread and nothing more.

```ara
const thread = @import("runtime.async.thread");

trust fn claimOpaque(pointer: raw *anyopaque) *anyopaque {
    return pointer;
}

export(.c, name = "worker") fn worker(arg: *anyopaque) *anyopaque {
    return arg;
}

pub fn main() u8 {
    const arg: *anyopaque = trust { claimOpaque(@ptrFromInt(*anyopaque, 1)) };
    const handle = thread.spawn(&worker, arg);
    thread.join(handle);
    return 0;
}
```

Spawns one thread, joins it, and exits `0`. Every successful spawn needs exactly one `join`. A worker that never calls `checkCancel()` ignores `requestCancel`.

## Allocator-explicit futures

`future.async` builds its own `ThreadedIo` from an allocator you give it. It exists for code that has an allocator but no ambient executor. The allocator is borrowed and must outlive the future.

```ara
const future = @import("runtime.async.future");
const alloc = @import("std.mem.alloc");

fn double(x: i32) i32 {
    return x * 2;
}

pub fn main() u8 {
    const heap = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &heap;
    var task = future.async(i32, i32, allocator, double, 21);
    if (task.await() != 42) {
        return 1;
    }
    return 0;
}
```

Runs `double(21)` on a worker thread and exits `0`. Both argument and result types must be `Send`, meaning safe to hand to another thread.

## Task groups

A *task group* starts several tasks and waits for all of them. For new code, prefer `std.sync.concurrency.taskGroupInit` with `process.io()`: it uses the executor's cancellation, takes context-snapshot workers, and can be swapped for `InlineIo` in tests. The older `runtime.async.task_group` starts one raw thread per task and joins them in reverse order:

```ara
const alloc = @import("std.mem.alloc");
const task_group = @import("runtime.async.task_group");

var seen: u32 = 0;

fn bump(value: u32) void {
    seen = seen + value;
}

pub fn main() u8 {
    var heap = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &heap;
    var tasks = task_group.init(u32, allocator);
    task_group.spawn(u32, &tasks, bump, 1) catch return 1;
    task_group.spawn(u32, &tasks, bump, 2) catch return 2;
    task_group.deinit(u32, &tasks);
    return if (seen == 3) 0 else 3;
}
```

`deinit` awaits every task and frees the member list. That example updates a plain global from two threads, which is only safe because the additions are tiny and the order is fixed by `deinit`; real code should use `std.sync.atomic` or a lock.

## Common patterns

- Start several futures, then wait for each: they run side by side.
- Give workers everything they need as arguments instead of sharing globals.
- Use `spawn` for CPU work, and `concurrent` when you must know it truly runs in parallel.

## Pitfalls

- Awaiting a future twice traps.
- Unsynchronized writes to shared memory from two threads are a data race. Use `std.sync`.
- A task blocked in a read or sleep cannot see cancellation until that call returns.
- On Windows, thread and cancellation behavior is not validated on a native runner.

## Full API

[runtime.async](/docs/api/generated/runtime/async), [runtime.async.future](/docs/api/generated/runtime/async/future), [runtime.async.thread](/docs/api/generated/runtime/async/thread), [runtime.async.task_group](/docs/api/generated/runtime/async/task_group).

Related: [Concurrency guide](/docs/guide/concurrency), [std.sync](/docs/api/std/sync).
