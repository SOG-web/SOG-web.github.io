---
title: "std.sync.concurrency"
description: "Generated API reference for std.sync.concurrency."
sidebar:
  label: "std.sync.concurrency"
---

# API Reference: `std.sync.concurrency`

Source: `sync/concurrency.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Tasks, futures, and channels over an `Io` capability.

`Io` abstracts the executor (`ThreadedIo`, `InlineIo`, `EventedIo`);
`Future` is an awaitable producer; `Queue` is a bounded multi-producer
channel; `TaskGroup` coordinates a set of `fn(A)` tasks. Futures and queues
are resource values owned by their creator.

---

## Structs

### `const TaskBox = struct`

Executor worker ABI: first parameter is the hosted `App` snapshot
(`*const anyopaque` so this module does not import `runtime.process`).
Context-inheriting named functions coerce here by reinterpreting the hidden
context parameter as an explicit one; context-free named functions get a
compiler-generated thunk that ignores the snapshot. The `export(.c)`
trampoline calls through this ABI so it never inherits ambient `context`
itself (A3051). Spelled inline as `fn(*const anyopaque, A) R`
(type factories cannot currently return bare function types).


**Fields:**

- `f`
- `context`
- `args`
- `result`
- `done`

### `const Future = struct`

Result of `Io.async` / `Io.concurrent`. Join goes through the spawning
`Io` (not a hardcoded thread API), so other executors can swap the backend.

A future created by `Io.async` / `Io.concurrent` borrows its executor from
the caller. `initOwnedAsync` instead allocates a `ThreadedIo` owned by the
future, so the compatibility `runtime.async.future` surface can return a
future without retaining a pointer to a stack local. Both forms release the
task box on await/drop; the owned form also releases its executor. A future
can be awaited only once; a second `await` traps before touching the released
task box, and dropping an already-awaited future is a no-op.


**Fields:**

- `io`
- `allocator`
- `box`
- `handle`
- `owned_executor`
- `owned_executor_alignment`
- `active`

**Methods:**

- `fn releaseOwnedExecutor(...)`
- `fn isComplete(...)`
- `fn selectPollWait(...)`

  One `select` poll slice, taken when no arm was ready. `select` reaches
  for this on whichever waiting arm comes first, so `Future` carries it
  alongside `Queue`. False means the task was cancelled and `select`
  should stop waiting — the same cancellation point `await` observes.

- `fn await(...)`

### `const LocalFuture = struct`

Same-thread future returned by `Io.localAsync`. Never transferable
(`impl !Send` / `impl !Sync`). Retains capture ownership until await/drop.


**Fields:**

- `io`
- `allocator`
- `box`

**Methods:**

- `fn isComplete(...)`
- `fn await(...)`

### `const ThreadedIo = struct`

Thread-backed executor: every spawn uses `runtime.thread`.


**Fields:**

- `allocator`
- `spawner`

### `const InlineIo = struct`

Deterministic / simulated executor: never provides independent
progress — `concurrent` always returns `ConcurrencyUnavailable`; `async`
runs inline via the `Io` default-method fallback. Optional `cancel_flag`
makes `check_cancel` return true so queue/future cancel paths are testable
without threads. Tests and docs also call this the simulated backend (`SimIo`).


**Fields:**

- `allocator`
- `cancel_flag`

### `const EventedIo = struct`

Cooperative single-threaded executor. `async` queues work
on a native epoll/kqueue/IOCP (or poll) runqueue; `joinRaw` runs queued tasks
and pumps the event backend until the target completes. No OS thread is
spawned per `async` task. `concurrent` runs the task on a dedicated OS thread
with the same task record, so `joinRaw` observes genuinely overlapping progress.
Cancellation is per-task (same cooperative `error.Canceled` model).


**Fields:**

- `allocator`
- `raw`

**Methods:**

- `fn backendName(...)`

  Host backend name: `"epoll"`, `"poll"`, or `"iocp"`.

- `fn checkCancel(...)`
- `fn wakeup(...)`
- `fn addFd(...)`

  Register `fd` for readiness. `events` is a mask of `EV_READ`/`EV_WRITE`.

- `fn delFd(...)`
- `fn pollOnce(...)`

  Pump the native event backend once (`timeout_ms`: <0 block, 0 poll).

- `fn sleepUntil(...)`

  Sleep until `deadline` while pumping the runqueue (cancellation-aware).


### `const GroupTaskBox = struct`

**Fields:**

- `f`
- `context`
- `args`
- `done`

### `const GroupMember = struct`

**Fields:**

- `handle`
- `box`

### `const TaskGroup = struct`

Unordered task group — members spawned through the same `Io`
capability as `Future`, so drop/join/cancel follow one executor backend.


**Fields:**

- `io`
- `allocator`
- `members`

### `const TransferHole = struct`

Shell used to `@forget` leftover bits after a successful queue byte-move.
Empty `drop fn` makes the shell a resource so `@forget` is legal for POD and
resource payloads alike; forgetting the shell suppresses the payload drop.


**Fields:**

- `value`

### `const SendResult = struct`

Every non-successful send returns ownership of the unsent value.
`retained` is `null` on `.Sent` (ownership already lives in the queue buffer)
and `some` on every failure so scope exit runs the element drop once.


**Fields:**

- `kind`
- `retained`

### `const Queue = struct`

Bounded multi-producer/multi-consumer channel. Capacity `0` is a
rendezvous. Send/receive are cancellation points via `io.check_cancel` between
timed waits. Internal wait/notify uses the hosted pthread queue (not a public
`std.sync` mutex). Element type must be `Send`.


**Fields:**

- `raw`
- `io`
- `clock`

**Methods:**

- `fn receive(...)`

  Blocking receive — the operation a `select` `queue.receive()` arm spells.
  Standalone it yields `QueueError!T`; inside a `select` the arm is probed
  with `poll` instead, so its capture binds the element itself.

- `fn send(...)`

  Blocking send — consumes `move value` and returns ownership on every
  non-success. Prefer `sendDrop` when failure should
  consume the value.

- `fn sendDrop(...)`

  Convenience send that consumes/drops the value on failure.

- `fn poll(...)`

  Non-blocking receive: the element, or `null` when nothing can be taken
  right now. A closed-and-drained queue also polls `null`, which is what a
  readiness probe wants — the arm simply never becomes ready, matching how
  `selectReceive2` ignores `Closed` on a losing arm.

- `fn offer(...)`

  Non-blocking send: false when the queue is full or closed. Readiness
  probe for a `select` `send` arm. Consumes `move value` on success;
  on failure ownership stays with the caller only if they used `send`.

- `fn isClosed(...)`

  True while a producer could still make this queue readable.

- `fn selectPollWait(...)`

  One `select` poll slice, taken when no arm was ready. Sleeping here
  rather than spinning keeps a waiting `select` off the queue lock. False
  means the task was cancelled and `select` should stop waiting — the same
  cancellation point `receive` and `send` observe.


### `const SelectRecv2 = struct`

**Fields:**

- `arm`
- `value`

### `const Mutex = struct`

Data-owning mutex (`Mutex(T)`). Struct-returning type factory.


**Fields:**

- `lock`
- `value`

**Methods:**

- `fn init(...)`
- `fn lock(...)`
- `fn tryLock(...)`

### `const MutexGuard = struct`

Thread-owning lock guard for `Mutex(T)` (`!Send` / `!Sync` via stdSpecial).


**Fields:**

- `mutex`
- `released`

**Methods:**

- `fn get(...)`
- `fn unlock(...)`

  Release the mutex now. Idempotent.


### `const AsyncMutex = struct`

Executor-aware mutex. Contended `lock` parks by pumping an optional
EventedIo loop (no worker pinned on a blocking OS lock). No poisoning;
waiter handoff is FIFO-ish. Guards stay on the locking lane (`!Send`).


**Fields:**

- `raw`
- `evented_loop`

**Methods:**

- `fn init(...)`
- `fn bindEvented(...)`

  Binds this mutex to `io` for evented operations; callers must ensure
  `io` outlives every evented wait on `self`.

- `fn tryLock(...)`
- `fn lock(...)`
- `fn lockUntil(...)`
- `fn unlock(...)`

### `const WorkerPool = struct`

Bounded worker pool for blocking OS APIs (DNS/file/process wait).


**Fields:**

- `raw`

**Methods:**

- `fn init(...)`

### `const WorkerJob = struct`

Joinable worker-pool task. Distinct from `Future` so the pool
handle is not confused with an `Io` vtable pointer.


**Fields:**

- `pool`
- `allocator`
- `box`
- `handle`

**Methods:**

- `fn join(...)`

### `const RawMutex = struct`

**Fields:**

- `raw`

### `const RawCondVar = struct`

**Fields:**

- `raw`

### `const RawQueue = struct`

**Fields:**

- `mu`
- `not_empty`
- `not_full`
- `buf`
- `handoff`
- `capacity`
- `elem_size`
- `head`
- `len`
- `closed`
- `handoff_ready`
- `waiting_recv`
- `waiting_send`
- `drop_fn`

### `const EventedTask = struct`

**Fields:**

- `start`
- `arg`
- `done`
- `cancel`
- `concurrent`
- `thread_handle`
- `owner`
- `next`
- `all_next`

### `const RawEventedLoop = struct`

**Fields:**

- `mu`
- `head`
- `tail`
- `current`
- `all_tasks`
- `epfd`
- `notify_r`
- `notify_w`
- `iocp`
- `poll_fds`
- `poll_len`
- `poll_cap`

### `const AsyncWaiter = struct`

**Fields:**

- `ready`
- `next`

### `const RawAsyncMutex = struct`

**Fields:**

- `mu`
- `locked`
- `waiters`

### `const PoolTask = struct`

**Fields:**

- `start`
- `arg`
- `done`
- `next`

### `const RawWorkerPool = struct`

**Fields:**

- `mu`
- `cv`
- `head`
- `tail`
- `workers`
- `stop`
- `threads`

## Traits & Interfaces

### `const Io = interface`

## Functions

### `fn taskTrampoline(`raw`)`

### `fn futureInitAsync(`io, allocator, f, args`)`

Start a task through a caller-owned executor. Allocation failure is reported
before any task exists; spawn refusal runs the task inline, matching
`Io.async`. This module-level form keeps generic construction explicit at
cross-module call sites.


### `fn futureInitOwnedAsync(`allocator, f, args, spawner`)`

Start work on a fresh allocator-owned `ThreadedIo`. The executor is allocated
first and transferred to the returned future only after task-box allocation
succeeds. If that second allocation fails, the executor is released before
the error is returned.

`spawner` is an optional deterministic test seam. Null selects the production
host spawner; a refusing spawner exercises the same inline fallback as
`Io.async` without exhausting host thread limits.


### `fn claimAnyopaque(`pointer`)`

Claim an unproved `*anyopaque` (manufacture / FFI handle) as checked.


### `fn freeTaskBox(`allocator, box`)`

Release a task box that no thread will ever write to.

Only the allocation is released. `result` is `undefined` because the task
never ran, so it must not be dropped; the argument is the caller's copy in
box storage, matching the `rawFree`-without-`drop` convention the `Future`
teardown paths use.


### `fn allocThreadedIo(`allocator, spawner`)`

Allocate the executor storage transferred to an owned future. The pointer
comes from allocator-owned storage, never from a stack-local `ThreadedIo`.


### `fn freeThreadedIo(`allocator, executor`)`

### `fn threadedSpawnRaw(`spawner, start, arg`)`

Spawn one thread through `spawner` and report a host refusal as
`error.ConcurrencyUnavailable`.

This is the whole of `ThreadedIo.spawnRaw`, with the spawner as a
parameter; keeping it a separate function is what makes the refusal path
reachable from a test — the only other way to reach it is to exhaust the
host's thread limit. A refusal is a *reported* failure, so `Io.concurrent`
returns `error.ConcurrencyUnavailable` instead of a `Future` whose result
slot nothing ever writes (OLA-1753).


### `fn eventedInit(`allocator`)`

### `fn groupTaskTrampoline(`raw`)`

### `fn taskGroupInit(`io`)`

Create a group bound to `io` (snapshot: later `App` io swaps do not affect
an already-created group because it stores the `*const dyn Io` used at init).


### `fn taskGroupAsync(`group, f, args`)`

### `fn taskGroupConcurrent(`group, f, args`)`

### `fn taskGroupAwait(`group`)`

### `fn taskGroupDeinit(`group`)`

Cancel-request + join every pending member, then free the member list.


### `fn queueElemPtr(`slot`)`

Opaque address of `slot` for the C queue ABI. Passing the address through
this helper keeps `&slot` out of a named binding: a `const elem = &slot`
alias would keep an exclusivity loan live across a later `move slot`, and the
C entry points only need the address for the duration of the call.


### `fn queueElemDrop(`elem, ctx`)`

Drop trampoline for unread queue elements on destroy.


### `fn queueInit(`io, clock, capacity`)`

### `fn queueClose(`queue`)`

### `fn queueDeinit(`queue`)`

### `fn queueMapRc(`rc`)`

### `fn queuePollSliceNs(``)`

### `fn queuePthreadSliceDeadline(``)`

Absolute CLOCK_MONOTONIC deadline for a short pthread wait slice.
Always derived from the real host clock — never from a `FakeClock` —
so simulated clocks only affect Ara-level deadline checks.


### `fn queueSend(`queue, value`)`

Blocking send that drops the value on failure. Prefer `queue.send` when the
caller needs ownership of the unsent value back (`SendResult`).


### `fn queueSendDrop(`queue, value`)`

Blocking send that drops the value on failure (convenience).


### `fn queueSendUntil(`queue, value, deadline`)`

Send that fails with `Timeout` after `deadline` (monotonic Instant).
Drops `value` on every non-successful outcome; use `queue.send` for
ownership return.


### `fn queueTrySend(`queue, value`)`

### `fn queueReceive(`queue`)`

### `fn queueReceiveUntil(`queue, deadline`)`

### `fn queueTryReceive(`queue`)`

### `fn selectReceive2(`left, right, deadline`)`

Wait until `left` or `right` can receive, or until optional `deadline`.
Losing arms are left alone (RFC: cancel losers only when explicitly requested).


### `fn queueTrySendDrop(`queue, value`)`

### `fn queueSendUntilDrop(`queue, value, deadline`)`

### `fn workerPoolSubmit(`pool, allocator, f, args`)`

Submit `Send` work to a worker pool (same transfer checks as `Io.concurrent`).


### `fn allocZeroed(`bytes`)`

### `fn atomicLoadI32(`ptr`)`

### `fn atomicStoreI32(`ptr, v`)`

### `fn copyRawBytes(`dst, src, len`)`

### `fn ptrOffset(`base, offset_bytes`)`

### `fn rawMutexInit(``)`

### `fn rawMutexLock(`mu`)`

### `fn rawMutexUnlock(`mu`)`

### `fn rawMutexDestroy(`mu`)`

### `fn rawCondInit(``)`

### `fn rawCondWaitUntilMono(`cv, mu, deadline_mono_ns`)`

### `fn rawCondSignal(`cv`)`

### `fn rawCondBroadcast(`cv`)`

### `fn rawCondDestroy(`cv`)`

### `fn rawQueueCreate(`capacity, elem_size, drop_fn`)`

### `fn rawQueueDestroy(`raw`)`

### `fn rawQueueClose(`raw`)`

### `fn rawQueueIsClosed(`raw`)`

### `fn rawQueueTimedOut(`timed_out, deadline_mono_ns`)`

### `fn rawQueueSendBuffered(`q, elem, deadline_mono_ns`)`

### `fn rawQueueRecvBuffered(`q, elem_out, deadline_mono_ns`)`

### `fn rawQueueSendRendezvous(`q, elem, deadline_mono_ns`)`

### `fn rawQueueRecvRendezvous(`q, elem_out, deadline_mono_ns`)`

### `fn rawQueueSend(`raw, elem, deadline_mono_ns`)`

### `fn rawQueueRecv(`raw, elem_out, deadline_mono_ns`)`

### `fn rawQueueTrySend(`raw, elem`)`

### `fn rawQueueTryRecv(`raw, elem_out`)`

### `fn rawEventedCreate(``)`

### `fn rawEventedPollAddEntry(`ev_loop, fd, events`)`

### `fn rawEventedPollDelEntry(`ev_loop, fd`)`

### `fn rawEventedDestroy(`raw`)`

### `fn rawEventedWakeup(`raw`)`

### `fn rawEventedDrainNotify(`ev_loop`)`

### `fn rawEventedAdd(`raw, fd, events`)`

### `fn rawEventedDel(`raw, fd`)`

### `fn rawEventedPoll(`raw, timeout_ms`)`

### `fn rawEventedAllocTask(`ev_loop, start_c, arg, concurrent`)`

### `fn rawEventedSpawn(`raw, start_c, arg`)`

### `fn rawEventedConcurrentMain(`raw_task`)`

### `fn rawEventedSpawnConcurrent(`raw, start_c, arg`)`

### `fn rawEventedRunOne(`ev_loop`)`

### `fn rawEventedJoin(`raw, handle`)`

### `fn rawEventedRequestCancel(`handle`)`

### `fn rawEventedCheckCancel(`raw`)`

### `fn rawEventedSleepUntil(`raw, deadline_mono_ns`)`

### `fn rawAsyncMutexCreate(``)`

### `fn rawAsyncMutexDestroy(`raw`)`

### `fn rawAsyncMutexTryLock(`raw`)`

### `fn asyncWaiterReady(`addr`)`

### `fn rawAsyncMutexLock(`raw, evented_loop, deadline_mono_ns`)`

### `fn rawAsyncMutexUnlock(`raw`)`

### `fn rawWorkerPoolMain(`raw_pool`)`

### `fn rawWorkerPoolCreate(`n_in`)`

### `fn rawWorkerPoolDestroy(`raw`)`

### `fn rawWorkerPoolSubmit(`raw, start_c, arg`)`

### `fn rawWorkerPoolJoin(`raw, handle`)`

## Enums

### `const SendResultKind = enum`

- `.Sent`
- `.Full`
- `.Closed`
- `.Timeout`
- `.Canceled`

