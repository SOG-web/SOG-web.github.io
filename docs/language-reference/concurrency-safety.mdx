---
title: Concurrency Safety — Send, Sync, and localAsync
description: Compiler-known auto traits Send and Sync, negative and trusted implementations, scoped task borrows, and same-thread localAsync.
sidebar:
  label: Concurrency safety
  icon: activity
  order: 4
---

# Concurrency Safety — Send, Sync, and localAsync

Ara defines the accepted transfer and share contract for concurrent code. The
compiler derives **`Send`** and
**`Sync`** for ordinary safe types; thread-affine types opt out; unproven
positive assertions require `trust`.

## Auto traits

| Property | Meaning |
| --- | --- |
| `T: Send` | Ownership of `T` may cross a thread-capable task boundary (`async`, `concurrent`, queues, groups). |
| `T: Sync` | Shared access through `*const T` may occur from concurrent tasks; equivalently, `*const T` is `Send` only when `T: Sync`. |

Both derive structurally: primitives and enums are always both; aggregates are
both when every field/base/case is; `*T` is `Send` when `T: Send` and never
`Sync`; `*const T` is `Send`/`Sync` when `T: Sync`. Raw/C/unbounded pointers are
neither by default. A bare `dyn` witness carries only its declared properties:
use `*const dyn (Logger + Sync)` or a named interface inheriting `Logger, Sync`.
Reusable static combinations use values such as `const Transferable = type<Send, Sync>;`.

## Opt-out and trust

```ara
impl !Send for Window {}
impl !Sync for Window {}

/// TRUST: owning wrapper may move with one worker.
trust impl Send for ForeignHandle {}
trust impl Sync for ForeignHandle {}
```

Plain `impl Send` / `impl Sync` is rejected (`error[A3055]`). Opt-out uses
`impl !Send` / `impl !Sync` with an empty body. Positive assertions require
`trust impl` (or a local `trust { ... }` at a one-off crossing).

## Spawn and queue boundaries

`Io.async` / `Io.concurrent` require `A: Send` and `R: Send`
(`error[A3053]`). Shared concurrent access that needs `Sync` reports
`error[A3054]`. Diagnostics name the boundary and the first actionable cause
(field, opt-out, raw pointer, dyn missing bound, or std special).

`Queue(T)` constrains the element as `T: type<Send>`. `queue.send` consumes
`move value` and returns `SendResult(T)` whose `retained: ?T` is `null` on
success and holds the unsent value on every failure; `sendDrop` / free-function
wrappers drop on failure for ergonomics. Unread elements are dropped exactly
once on `queueDeinit` through a typed C trampoline.

`Mutex(T)` is `Send`/`Sync` when `T: Send`. Lock guards are thread-owning
(`!Send` / `!Sync`). `AsyncMutex` parks through an optional bound `EventedIo`
instead of pinning a worker on a blocking OS lock.

## Evented backends

`EventedIo` uses a native host backend — Linux `epoll`, macOS/BSD `kqueue`,
Windows IOCP, with a portable `poll` fallback — plus a cooperative runqueue so
network waits do not require one OS thread per task. Blocking DNS/file/process
work offloads through `WorkerPool`. `std.net.evented` registers FDs and pumps
the loop until readable/writable or a deadline/cancel fires.

Cross-backend coverage lives in `tests/bootstrap/evented_conformance/`
(InlineIo, ThreadedIo, EventedIo, AsyncMutex, WorkerPool) and
`tests/bootstrap/queue_resource_drop/` (resource element drop accounting).

Same-thread asynchronous work accepts non-`Send` captures, never calls
`spawnRaw`, and returns `LocalFuture` (`!Send`). Transferring a `LocalFuture`
across `concurrent` fails with `A3053`.

```ara
var window = Window { .handle = 7 };
var local = io.localAsync(*Window, u8, render, &window);
const code = local.await();
```

## Scoped task borrows

The provenance model already loans task-payload roots to the joining
`Future` / `LocalFuture` / `TaskGroup`. Joining or dropping the handle ends the
borrow; escaping or conflicting with the owner while the task is live is
rejected without user-written lifetime parameters.

## Related

- [Memory behavior (scoped tasks)](/docs/guide/memory)
- Diagnostics `A3053`, `A3054`, `A3055`
