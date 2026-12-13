---
title: Synchronization
description: std.sync — atomics, mutexes, read/write locks, condition variables, once, wait groups, semaphores, cells, tasks, futures, channels, and boxed closures.
sidebar:
  label: Synchronization
  icon: shield
  order: 11
---

`std.sync` is for programs that do more than one thing at a time. A *thread* is a
separate line of execution inside your program. When two threads touch the same data
and at least one of them writes, you need a rule that keeps them from stepping on each
other. This module provides those rules (locks and atomics) and the tools to start
work on other threads and pass results back (tasks, futures, channels).

The compiler helps. It derives which types may move to another task (`Send`) and
which may be shared between tasks (`Sync`), and it checks scoped task borrows, so
checked code cannot hand a non-shareable value to another task. These checks do not
prove that your program is free of logical races or deadlocks, nor that code inside
`trust` or foreign calls is correct. Use the primitives here for shared mutable state.

## When to reach for it

| You need | Use |
| --- | --- |
| One shared counter, flag, enum, or pointer updated across threads | `atomic.Value(T)` (`load`, `store`, `swap`, `cmpxchgStrong`, `cmpxchgWeak`, `fetch*`) |
| A value that only one thread may touch at a time | `DataMutex(T)` |
| Protect a block of code or several variables | `Mutex` |
| Many readers or one writer | `RwLock` |
| Wait until a condition becomes true | `CondVar` with a `Mutex` |
| Run an initializer exactly once | `Once` |
| Wait for a set of workers to finish | `WaitGroup` |
| Limit how many tasks use a resource | `Semaphore` |
| Run a function on another thread and get its result | `Io.async` and `Future` |
| Send values between tasks | `Queue(T)` |
| Mutate through a shared reference on one thread | `Cell(T)`, `RefCell(T)` |
| Store a function and its captured data on the heap | `closure.Box`, `BoxFn` |
| Thread-safe containers | the plain collections in [`std.collections`](/docs/api/std/collections), guarded by a lock from here |

## Import

```ara
const sync = @import("std.sync");
const atomic = @import("std.atomic");          // or @import("std.sync.atomic")
const concurrency = @import("std.sync.concurrency");
const cell = @import("std.sync.cell");
const closure = @import("std.sync.closure");
```

## A first example

This program updates shared state under a mutex and an atomic cell. A *mutex* (mutual
exclusion lock) lets one thread at a time run the code between `lock` and `unlock`. An
*atomic* operation is a single indivisible step on a number, so it needs no lock. It
exits with `0` when every check holds.

```ara
const sync = @import("std.sync");
const atomic = @import("std.sync.atomic");

var counter: u64 = 0;

fn main() u8 {
    var mutex = sync.Mutex.init();
    mutex.lock();
    counter = counter + 1;
    mutex.unlock();

    var cell: u64 = 0;
    atomic.storeU64(&cell, 1, .seq_cst);
    if (atomic.loadU64(&cell, .acquire) != 1) return 1;

    var expected: u64 = 1;
    if (!atomic.compareExchangeU64(&cell, &expected, 2, .seq_cst, .seq_cst)) return 2;
    return 0;
}
```

`compareExchangeU64(ptr, expected, desired, success, failure)` sets `*ptr` to
`desired` only if it still equals `*expected`, and tells you whether it did. On
failure it writes the value it found into `*expected`.

The `MemoryOrder` argument says how much ordering with other memory operations you
rely on. The cases are `relaxed` (none), `acquire` (for reads that take a lock-like
role), `release` (for writes that publish data), `acq_rel`, and `seq_cst` (the
strongest, and the safe default when unsure).

## Key types and functions

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `atomic.Value(T).init(v)` | Typed lock-free atomic cell (`load`, `store`, `swap`, `cmpxchgStrong`, `cmpxchgWeak`, integer `fetchAdd`/`Sub`/`And`/`Or`/`Xor`/`Max`/`Min`); `Send`/`Sync` | no | no (inline cell; `private raw: T`) |
| `atomic.loadU8` ... `loadU64`, `loadI8` ... `loadI64`, `loadUsize`, `loadIsize` | Read an integer atomically | no | no |
| `atomic.storeX`, `atomic.compareExchangeX` | Write; conditional write returning `bool` | no | no |
| `atomic.fetchAdd`, `fetchSub`, `fetchAnd`, `fetchOr`, `fetchXor`, `exchange` | Update and return the old value | no | no |
| `atomic.fence(order)` | A standalone ordering barrier | no | no |
| `sync.Mutex.init()` | OS mutex; `lock`, `tryLock`, `unlock` | no (panics if the OS cannot create it) | drop-managed |
| `sync.DataMutex(T).init(value)` | Mutex that owns its data; `lock()` returns a guard | no | the guard unlocks on drop |
| `sync.RwLock.init()` | `lock`, `unlock` (exclusive); `rLock`, `rUnlock` (shared); `tryLock`, `tryRLock` | no | drop-managed |
| `sync.CondVar.init()` | `wait(&mutex)`, `timedWaitNanos(&mutex, ns)`, `signal`, `broadcast` | no | drop-managed |
| `sync.Once.init()` | `do(action)` runs `action` once across all threads | no | no |
| `sync.WaitGroup.init()` | `add(n)`, `done()`, `wait()` | no | drop-managed |
| `sync.Semaphore.init(permits)` | `acquire`, `tryAcquire`, `release` | no | drop-managed |
| `sync.Barrier.init(parties)` | Cyclic rendezvous: `wait()` blocks until all parties arrive; one leader per generation returns `true` | no | drop-managed |
| `sync.Latch.init(count)` | One-shot countdown: `countDown()`, `wait()`, `remaining()` | no | drop-managed |
| `sync.ResetEvent.init()` | Manual-reset event: `set()`, `reset()`, `wait()`, `isSet()` | no | drop-managed |
| `sync.OnceLock(T)` | Lazy value: `getOrInit(fn)`, `set(v)` (first wins), `get()`, `isInitialized()` | no | drop-managed |
| `sync.ThreadLocal(T).init(default)` | Per-thread value: `get()` creates this thread's copy from the default; `clear()` drops it | no (panics if the OS cannot create the key) | drop-managed key; per-thread copies freed by `clear()` |
| `sync.Arc(T).init(allocator, value)` | Shared ownership: `clone()`, `get()`, `strongCount()`; last drop frees and drops the value | `AllocError` | the allocator owns the control block until the last drop |
| `cell.Cell(T)` | `get`, `set`, `replace`, `swap`; one thread only | no | no |
| `cell.RefCell(T)` | Checked borrows: `borrowShared`, `borrowExclusive`, `tryBorrowShared`, `tryBorrowExclusive`; one thread only | `BorrowError.AlreadyBorrowed` | guards release on drop |
| `cell.SyncRefCell(T)` | The same, guarded by a lock, usable across threads | `BorrowError` | guards release on drop |
| `concurrency.ThreadedIo`, `InlineIo`, `EventedIo` | Executors that implement `Io` | `ConcurrencyError` | you own the executor |
| `io.async(A, R, f, args)`, `io.concurrent(A, R, f, args)` | Start `f` and return a `Future(A, R)` | `concurrent`: `ConcurrencyUnavailable` | the future owns its task box |
| `future.await()` | Wait for and take the result; only once | no | frees the task box |
| `concurrency.queueInit(T, io, clock, capacity)` | A bounded channel; capacity `0` is a rendezvous | `AllocError` | you call `queueDeinit` |
| `queueSend`, `queueReceive`, `queueTrySend`, `queueTryReceive`, `queueSendUntil`, `queueReceiveUntil`, `queueClose` | Send and receive; the `Until` forms take a monotonic deadline | `QueueError`: `Closed`, `Timeout`, `Canceled`, `Full`, `Empty` | the queue owns buffered values |
| `taskGroupInit(A, io)`, `taskGroupAsync`, `taskGroupConcurrent`, `taskGroupAwait`, `taskGroupDeinit` | Run many `fn(A)` tasks and join them | `AllocError`, `ConcurrencyError` | you call `taskGroupDeinit` |
| `AsyncMutex`, `WorkerPool`, `workerPoolSubmit` | A cooperative mutex and a fixed pool of worker threads | `lock`: `CancelError` | drop-managed |
| `closure.box`, `closure.Box(C)`, `closure.BoxFn(Args, R)`, `closure.erase` | Move a closure to the heap and call it through a fixed type | `AllocError` | drop-managed |

## Common patterns

### Guard data with `DataMutex`

`Mutex` protects code and leaves the data unguarded: nothing stops you from touching
the value without locking. `DataMutex(T)` puts the data inside the lock. `lock()`
returns a *guard*; `guard.get()` is a pointer to the data; and the lock is released
when the guard goes out of scope. `guard.unlock()` releases it earlier, and calling it
twice is safe because the guard never unlocks twice. `tryLock()` returns `null`
instead of waiting.

```ara
const sync = @import("std.sync");

fn main() u8 {
    var total = sync.DataMutex(u32).init(1);

    var guard = total.lock();
    guard.get().* = guard.get().* + 4;
    guard.unlock();

    var again = total.tryLock() orelse return 1;
    if (again.get().* != 5) return 2;
    return 0;
}
```

### Run work on another thread

An *executor* decides where a task runs. It is a value that implements the `Io`
interface, and you pass it around as `*const dyn Io`.

| Executor | Behavior |
| --- | --- |
| `ThreadedIo` | Each task runs on an OS thread. Blocking calls are fine. |
| `EventedIo` | Queues `async` work on a native event backend (`epoll`, `kqueue`, `IOCP`, or `poll`; `backendName()` reports which) and can use a dedicated thread for `concurrent`. |
| `InlineIo` | Runs tasks right away on the calling thread. Use it in tests for repeatable results. Its `concurrent` always fails with `ConcurrencyUnavailable`. |

```ara
const alloc = @import("std.mem.alloc");
const concurrency = @import("std.sync.concurrency");

fn addOne(x: i32) i32 {
    return x + 1;
}

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &gpa;
    var threaded = concurrency.ThreadedIo { .allocator = allocator };
    const io: *const dyn concurrency.Io = &threaded;

    var future = io.async(i32, i32, addOne, 41);
    if (future.await() != 42) return 1;
    return 0;
}
```

`async` never reports a start error: if the executor cannot start the task it may run
it inline. `concurrent` promises independent progress and returns
`ConcurrencyUnavailable` when it cannot. The argument and result types must be
`Send`, and the compiler checks that at the call.

A future created this way *borrows* the executor. Keep the executor alive until the
future is awaited or dropped. A future can be awaited only once; a second `await`
traps. Dropping an unawaited future asks the task to cancel, joins the worker, and
frees the task box.

`futureInitOwnedAsync` and `runtime.async.future.async` instead allocate their own
`ThreadedIo` from the allocator you pass. The future then owns both the executor and
the task box, and the allocator must outlive the future. `tryAsync` reports
`error.OutOfMemory` without returning a partial future, while `async` panics.

### Channels and task groups

A `Queue(T)` is a bounded channel with many senders and many receivers. A send moves
the value into the queue, so the element type must be `Send`.

```ara
const alloc = @import("std.mem.alloc");
const clock = @import("std.time.clock");
const concurrency = @import("std.sync.concurrency");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &gpa;
    var threaded = concurrency.ThreadedIo { .allocator = allocator };
    const io: *const dyn concurrency.Io = &threaded;
    var system_clock = clock.SystemClock {};
    const clock_ref: *const dyn clock.Clock = &system_clock;

    var q = concurrency.queueInit(i32, io, clock_ref, 2) catch return 1;
    defer concurrency.queueDeinit(i32, &q);

    const first: i32 = 10;
    concurrency.queueSendDrop(i32, &q, move first) catch return 2;
    const second: i32 = 20;
    concurrency.queueSendDrop(i32, &q, move second) catch return 3;

    const a = concurrency.queueReceive(i32, &q) catch return 4;
    const b = concurrency.queueReceive(i32, &q) catch return 5;
    if (a != 10 or b != 20) return 6;
    return 0;
}
```

`queueClose` ends the channel: pending values can still be received, then `receive`
returns `error.Closed`. The method forms `q.send`, `q.receive`, `q.poll`, and
`q.offer` are the same operations; `send` returns the unsent value on failure so
nothing is lost.

A *task group* starts many tasks of the same shape and waits for all of them:
`taskGroupInit(A, io)`, then `taskGroupAsync` or `taskGroupConcurrent` for each task,
then `taskGroupAwait` and `taskGroupDeinit`. The group remembers the executor and
context at spawn time and joins through that same executor.

### Wait for a condition

A *condition variable* lets a thread sleep until another thread says the data changed.
It always works together with a mutex. Wait in a loop that re-checks the condition,
because a wake-up can be spurious (it can happen with nothing changed).

```text
   lock mutex
   while (!ready) cond.wait(&mutex)   // releases the lock while asleep
   ... use the data ...
   unlock mutex
```

`WaitGroup` is the common special case: call `add(n)` before starting `n` workers,
each worker calls `done()`, and `wait()` returns when the count reaches zero.

### Cells for one thread

`Cell(T)` holds a plain value you may replace through a shared reference. `RefCell(T)`
adds checked borrows: `borrowShared` gives a read guard, `borrowExclusive` a write
guard, and a conflicting borrow panics (or, with the `try` forms, returns
`error.AlreadyBorrowed`). Both are for a single thread and the compiler will not let
them be shared across threads. `SyncRefCell(T)` is the thread-safe version, built on a
lock.

### Boxed closures

`closure.box(allocator, c)` moves a closure to the heap and returns a `Box` that frees
it. `closure.erase(...)` goes one step further and hides the closure's type behind
`BoxFn(Args, R)`, so you can store callbacks of different shapes in one collection and
call each with `.call(args)`. The older `BoxFn0`, `BoxFn1`, and `BoxFn2` spellings are
deprecated.

## Pitfalls

- **`Mutex` is not reentrant.** Locking a mutex the same thread already holds
  deadlocks. Prefer `DataMutex(T)`, whose guard releases on scope exit.
- **`CondVar.wait` can wake spuriously.** Always wait in a loop:
  `while (!ready) cond.wait(&mutex);`.
- **`CondVar.timedWaitNanos` uses the wall clock.** A system clock change can
  lengthen or shorten the wait. For a timeout that must not jump, wait in short slices
  against a monotonic `Instant`.
- **`Once.do` runs its action under a mutex.** The action must not call `do` on the
  same `Once`.
- **`WaitGroup.add` clamps at zero.** A `done` with no matching `add` is silently
  absorbed, unlike Go, which panics. Call `add(n)` before starting the workers.
- **Locks pin a thread.** Blocking on a lock holds an OS thread, and cancellation does
  not unwind a held lock. Finish the critical section, then check for cancellation.
- **The executor must outlive its futures.** `io.async` and `io.concurrent` futures
  borrow `io`.
- **Futures await once.** A second `await` traps.
- **Use `InlineIo` in tests.** Real threads make failures hard to repeat.
- **A raw `runtime.async.thread` entry cannot receive ambient context.** It is an
  `export(.c)` function, and a worker that uses context is rejected with `A3051`. Use
  `Io.async` or `Io.concurrent` for workers that need ambient capabilities.
- **The compiler does not prove freedom from races or deadlocks.** It rejects unproven
  transfers and sharing only.

## Status

<Status id="std.core" /> and <Status id="runtime.concurrency" />

## Full API

[std.sync](/docs/api/generated/std/sync), with the leaves
[sync](/docs/api/generated/std/sync/sync),
[atomic](/docs/api/generated/std/sync/atomic),
[concurrency](/docs/api/generated/std/sync/concurrency),
[cell](/docs/api/generated/std/sync/cell), and
[closure](/docs/api/generated/std/sync/closure).
