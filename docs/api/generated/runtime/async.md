---
title: "runtime.async"
description: "Generated API reference for runtime.async."
sidebar:
  label: "runtime.async"
---

# API Reference: `runtime.async`

Source: `async/mod.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Structured async conveniences over the ambient `Io` executor.

Thin wrappers around `process.io()` (`std.sync.concurrency.Io`): `spawn` and
`concurrent` start work and return a `Future`, and `wait` joins one and
moves out its result. Prefer these in application code because they use the
executor installed by `App.startup`. Futures are resource types: `wait`
takes a pointer so `await` can move the result and free the task box, and an
un-awaited future is cancelled and joined by its `drop fn`.

The executor may run an `async` task inline when it cannot start a thread;
`concurrent` instead requires independent progress and returns
`error.ConcurrencyUnavailable` rather than running inline. Type arguments
are explicit because inference cannot see through the `fn(A) R` parameter.

## Complete example

```ara
const process = @import("runtime.process");
const async_mod = @import("runtime.async");

fn double(x: i32) i32 {
return x * 2;
}

fn main(app: *process.App) u8 {
_ = app;
var task = async_mod.spawn(i32, i32, double, 21);
if (async_mod.wait(i32, i32, &task) != 42) {
return 1;
}
return 0;
}
```

Runs `double(21)` on the ambient executor, joins it, and exits with
status `0`.

---

## Functions

### `fn spawn(`f, args`)`

Spawn `f(args)` on the ambient executor (`process.io()`).

`f` is a borrowed worker under the executor `TaskFn` ABI; named
context-inheriting and context-free functions both coerce in. `args` is
moved into the task. Pass the type arguments explicitly
(`spawn(i32, i32, f, args)`), matching `Io.async`, because they cannot be
inferred through the function-type parameter. Returns a
`concurrency.Future(A, R)` whose task box is owned by the executor's
allocator and freed when the future is awaited or dropped. Never fails:
when no worker is available the task may run inline. Await it with `wait`,
or drop it to cancel and join. Cancellation is cooperative and observed at
`check_cancel` points.


### `fn concurrent(`f, args`)`

Spawn `f(args)` requiring guaranteed independent progress.

Like `spawn`, but never runs `f` inline: if the executor cannot start
independent work it returns `error.ConcurrencyUnavailable` *without*
starting the task. `f` is a borrowed snapshot-taking worker and `args` is
moved into the task; on success the returned `concurrency.Future(A, R)` owns
the task box. Use this when the task must make progress while the caller
blocks. Await with `wait` or drop to cancel/join.


### `fn wait(`future`)`

Await a future to completion (cancel + join + move out the result).

`future` is a borrowed `*Future(A, R)` because `Future` is a resource type:
taking a pointer lets `await` move the result out and free the task box.
Pass the type arguments explicitly at the call site (`wait(i32, i32, &task)`)
because inference cannot see through the pointer parameter.
Returns the task's `R`; the future's handle is cleared and its box freed, so
the same future must not be awaited again.


## Submodules

- [`runtime.async.future`](/docs/api/generated/runtime/async/future)
- [`runtime.async.task_group`](/docs/api/generated/runtime/async/task_group)
- [`runtime.async.thread`](/docs/api/generated/runtime/async/thread)

