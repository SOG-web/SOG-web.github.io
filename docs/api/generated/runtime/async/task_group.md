---
title: "runtime.async.task_group"
description: "Generated API reference for runtime.async.task_group."
sidebar:
  label: "runtime.async.task_group"
---

# API Reference: `runtime.async.task_group`

Source: `async/task_group.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Allocator-only task groups over raw host threads (legacy).

`TaskGroup(A)` spawns `fn(A) void` tasks (borrowing `spawn`) or
`fn(move A) void` tasks (owning `spawnMove`) on `runtime.async.thread` and
joins them all at `awaitAll`/`deinit`. Prefer
`std.sync.concurrency.taskGroupInit` with the ambient `Io` capability
(`process.io()`): it routes spawn/join/cancel through the executor so a test
can substitute an inline backend, and it participates in cooperative
cancellation. This module is kept for callers that have only an allocator;
its tasks are not cancellation-aware.

## Ownership and errors

`init` stores a borrowed allocator; `spawn` allocates one box per task from
it, and the box is freed by `awaitAll` after that task is joined. `awaitAll`
drains the group, so a `TaskGroup` must be `deinit`ed (which calls
`awaitAll`) or leaked. `spawn` fails with `error.OutOfMemory` when the box or
the member-list growth cannot be allocated.

The box is written with `@init` (freshly allocated, holds no live value), so
a resource `A` is `A3022` at `spawn` rather than having its `drop` run on
the allocator's bytes before the task ever sees it. `spawn`'s task signature
is `fn(A) void`, so `A` must be copyable there; `spawnMove` takes
`fn(move A) void` and `move A`, so a drop-carrying value is transferred into
the task and dropped on the task's own thread.

## Status

The module is cancellation-free but works: `tests/bootstrap/task_group.ara`
instantiates `init`/`spawn`/`awaitAll`/`deinit` and checks that every task
ran. For cancellation-aware work, prefer
`std.sync.concurrency.taskGroupInit` with a `*const dyn Io` (see
`process.io()`), which is exercised by `tests/bootstrap/app_io_async.ara`.

The usage shape is:
`var tasks = init(A, allocator);` then
`spawn(A, &tasks, f, args);` for each task, then `deinit(A, &tasks);`.

---

## Structs

### `const GroupTaskBox = struct`

**Fields:**

- `f`
- `args`

### `const GroupMoveTaskBox = struct`

The ownership-transferring box: `f` takes its argument by `move`, so the
task owns the value the moment it is called.


**Fields:**

- `f`
- `args`

### `const Member = struct`

One spawned task in a `TaskGroup`.

`handle` is the borrowed opaque thread handle from `thread.spawn` and `box`
is the owned argument/function box that `awaitAll` joins and frees. Treat
both as private to the group; the fields are exposed only so `TaskGroup`'s
generic methods can name them.


**Fields:**

- `handle`
- `box`

### `const TaskGroup = struct`

Allocator-only task group (legacy).

Prefer `std.sync.concurrency.taskGroupInit` with a `*const dyn Io` so
join/cancel route through the executor capability. `TaskGroup(A)` is a
handle to a spawned-task list; `A` is the argument type every task takes.
The struct holds a borrowed allocator and an owned member list; call
`deinit` to join every task and release the list.


**Fields:**

- `allocator`
- `members`

## Functions

### `fn claimAnyopaque(`pointer`)`

Claim manufactured/FFI `*anyopaque` as checked.


### `fn claimTaskBox(`pointer`)`

Claim the manufactured task-box address as a checked pointer.

The box address comes back from `thread.spawn` as an opaque handle, so it
has to be re-adopted before its fields can be named: field access on a
`raw *T` is `A3009` ("method receiver must be a struct, union, enum, or
pointer to one") because a raw pointer has no receiver to check against.


### `fn claimMoveTaskBox(`pointer`)`

Claim the manufactured move-box address as a checked pointer.


### `fn groupTaskTrampoline(`raw`)`

### `fn groupMoveTaskTrampoline(`raw`)`

### `fn init(`allocator`)`

Create an empty allocator-only task group.

`allocator` is a borrowed `*const dyn Allocator` that must outlive the group
and owns every task box and the member list. Returns a `TaskGroup(A)` by
value with no tasks and no allocation yet. Never fails. Because `init` has no
value from which to infer `A`, callers must bind it explicitly as the first
argument-position value: `init(i32, allocator)`.


### `fn spawn(`group, f, args`)`

Spawn `f(args)` on a new host thread and record it in `group`.

`group` is a mutable borrowed `*TaskGroup(A)`; `f` is a borrowed
`fn(A) void`; `args` is copied into a per-task box allocated from the group's
allocator. Returns `void` or `error.OutOfMemory` when the box or the member
list cannot grow. The task runs without cancellation support: join it with
`awaitAll`/`deinit`. Call `spawn` with explicit type arguments
(`spawn(i32, &tasks, f, args)`) when `A` cannot be inferred.

## `A` must be copyable for `spawn`

The box write is an `@init` (see the module notes), so a drop-carrying `A`
is `A3022` here rather than a silent drop of the allocator's bytes. Use
`spawnMove` for a drop-carrying `A`: it transfers ownership into the task
through a `fn(move A) void` handle (OLA-1900).


### `fn spawnMove(`group, f, args`)`

Spawn `f(move args)` on a new host thread: the task **owns** `args`.

`group` is a mutable borrowed `*TaskGroup(A)`; `f` is a borrowed
`fn(move A) void`; `args` is moved into a per-task box allocated from the
group's allocator and moved out again by the task, which drops it on its own
thread when its parameter scope ends. Returns `void` or
`error.OutOfMemory` when the box or the member list cannot grow. Join with
`awaitAll`/`deinit`, exactly like `spawn`.

This is the owning counterpart of `spawn`: `A` may carry a `drop fn`, and
the caller must `move` the value at the `spawnMove` call site. The box is
released with `rawFree` after the join, never a drop, because the task
already moved the value out.


### `fn awaitAll(`group`)`

Join every task in `group`, then free its box.

`group` is a mutable borrowed `*TaskGroup(A)`. Tasks are joined in reverse
spawn order (the member list is a stack) and each task's box is released
with the group allocator. Returns nothing and cannot fail; blocks until all
currently pending tasks finish. Leaves the group empty, so it is safe to
call `deinit` afterward.


### `fn deinit(`group`)`

Join and release an entire task group.

`group` is a mutable borrowed `*TaskGroup(A)`. Calls `awaitAll` to join
every pending task and free its box, then frees the member list. Returns
nothing and cannot fail; the group is invalid afterward. Prefer this over a
bare `awaitAll` unless the group is reused for another wave of tasks.


