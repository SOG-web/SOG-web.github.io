---
title: "std.sync"
description: "Generated API reference for std.sync."
sidebar:
  label: "std.sync"
---

# API Reference: `std.sync`

Source: `sync.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

OS-backed mutexes, read/write locks, once, and wait groups.

`Mutex`/`RwLock` wrap pthread (or Win32) primitives; `init`
constructs and `lock`/`unlock` (and `rLock`/`rUnlock` for the rwlock)
operate in place. `Once` runs an initializer once, `WaitGroup` joins a
set of workers, and `Barrier`/`Latch`/`ResetEvent`/`Semaphore` coordinate
without ownership. `OnceLock(T)`, `ThreadLocal(T)`, and `Arc(T)` add
thread-safe lazy initialization, per-thread values, and atomic
reference-counted sharing. These provide mutual exclusion. Compiler-known `Send`/`Sync`
and scoped task borrows reject unproven cross-task transfer/sharing, but do
not prove logical-race or deadlock freedom inside `trust`/FFI.

Blocking on a lock pins an OS thread. Cancellation does not unwind a held
lock; finish the critical section, then poll `io.check_cancel()`.

Every pthread-backed type here keeps its handle in an **optional**
`?*anyopaque` and allocates it through `allocPthread`, for the two reasons
documented on those two declarations: a null test on a value that has
already been converted to a checked (LLVM `nonnull`) pointer is a test the
optimizer is entitled to delete, and "already dropped" must be
representable rather than smuggled in as a null inside a non-null field.

---

## Structs

### `const Mutex = struct`

Mutual exclusion primitive backed directly by `pthread_mutex_t`.


**Fields:**

- `raw`

**Methods:**

- `fn init(...)`

  Create an unlocked mutex. Allocates the underlying `pthread_mutex_t`; it is destroyed and freed when the value is dropped. Panics if the OS cannot create it.

- `fn lock(...)`

  Block until this thread owns the mutex. **Not reentrant**: locking a mutex the thread already holds deadlocks. Pair every `lock` with one `unlock` (use `DataMutex` to make that automatic).

- `fn tryLock(...)`

  Take the mutex if it is free right now; returns `true` if this thread now owns it, `false` if another thread holds it. Never blocks.

- `fn unlock(...)`

  Release the mutex. Only the thread that locked it may unlock it.


### `const RwLock = struct`

Reader-writer lock backed directly by `pthread_rwlock_t`. The single
rwlock type: `lock`/`unlock` take it exclusively, `rLock`/`rUnlock` take
it shared.


**Fields:**

- `raw`

**Methods:**

- `fn init(...)`

  Create an unlocked reader/writer lock.

- `fn lock(...)`

  Take the lock for **writing** (exclusive): blocks until no reader or writer holds it.

- `fn unlock(...)`

  Release a write lock taken with `lock`.

- `fn rLock(...)`

  Take the lock for **reading** (shared): many threads may hold it at once, but not while a writer does.

- `fn rUnlock(...)`

  Release a read lock taken with `rLock`.

- `fn tryLock(...)`

  Take the write lock if it is free right now (`true` on success). Never blocks.

- `fn tryRLock(...)`

  Take a read lock if no writer holds the lock right now (`true` on success). Never blocks.


### `const CondVar = struct`

Condition variable backed directly by `pthread_cond_t`.


**Fields:**

- `raw`

**Methods:**

- `fn init(...)`

  Create a condition variable. A `CondVar` is always used together with a `Mutex` that protects the condition being waited for.

- `fn wait(...)`

  Atomically release `mutex` and sleep until another thread calls `signal` or `broadcast`, then re-take `mutex` before returning. **Wakeups can be spurious**, so always call it in a loop that re-checks the condition: `while (!ready) cond.wait(&mutex);`. `mutex` must be locked by the caller.

- `fn timedWaitNanos(...)`

  Like `wait`, but gives up after about `timeout_nanos` nanoseconds. Returns `true` if woken, `false` on timeout. The deadline is measured on the **wall clock** (`CLOCK_REALTIME`), so a system clock change can lengthen or shorten the wait; for a timeout that must not jump, wait in short slices against a monotonic `Instant`.

- `fn signal(...)`

  Wake one thread waiting on this condition (if any).

- `fn broadcast(...)`

  Wake every thread waiting on this condition.


### `const Once = struct`

One-time initialization. Safe to call from many threads; `action` runs once.


**Fields:**

- `state`
- `mutex`

**Methods:**

- `fn init(...)`

  Create a `Once` whose action has not run yet.

- `fn do(...)`

  Run `action` exactly once across all threads; later and concurrent callers wait for the first run to finish, then return without running it. `action` runs while an internal mutex is held, so it must not call `do` on the same `Once` (deadlock).


### `const OnceLock = struct`

Thread-safe lazy-initialized value: the first `set` or `getOrInit` wins,
and the stored value is never replaced or cleared afterwards, so pointers
handed out by `get`/`getOrInit` stay valid for the lock's lifetime.
Initialization runs under the internal mutex: concurrent callers block
until it completes, and the initializer must not re-enter this lock
(deadlock). `None` until initialized. Requires `T: Send` (the value is
published to other threads).


**Fields:**

- `mutex`
- `value`
- `ready`

**Methods:**

- `fn init(...)`

  Create an uninitialized lock.

- `fn get(...)`

  The stored value, or `null` when nothing has been stored yet.
  Blocks only inside the lock briefly; never runs user code.

- `fn set(...)`

  Store `value` if the lock is still empty. Returns `true` when
  this call stored it, `false` when a value was already present
  (the passed value is then dropped unused).

- `fn getOrInit(...)`

  Return the stored value, computing it with `init_fn` first when
  the lock is empty. `init_fn` runs exactly once across all
  threads (under the lock); racing callers block and then observe
  the same stored value.

- `fn isInitialized(...)`

  Whether a value has been stored yet.


### `const WaitGroup = struct`

Counter-based worker join synchronization built in pure Ara on Mutex + CondVar.


**Fields:**

- `mutex`
- `cond`
- `count`

**Methods:**

- `fn init(...)`

  Create a wait group with a count of zero.

- `fn add(...)`

  Add `delta` to the number of outstanding tasks. Call `add(n)` *before* starting `n` workers. If the count reaches zero or below it is clamped to zero and waiters are woken (a `done` without a matching `add` is silently absorbed, unlike Go, which panics).

- `fn done(...)`

  Mark one task finished (`add(-1)`).

- `fn wait(...)`

  Block until the count is zero, i.e. every added task has called `done`.


### `const Semaphore = struct`

Counting semaphore built on Mutex + CondVar.


**Fields:**

- `mutex`
- `cond`
- `count`

**Methods:**

- `fn init(...)`

  Create a counting semaphore holding `initial` permits.

- `fn acquire(...)`

  Take one permit, blocking while none is available.

- `fn tryAcquire(...)`

  Take a permit if one is available right now (`true` on success). Never blocks.

- `fn release(...)`

  Return one permit, waking one blocked `acquire`.


### `const Barrier = struct`

Cyclic rendezvous for a fixed party count, built on Mutex + CondVar.
Each generation, `wait` blocks until all `parties` threads have arrived;
the last arrival is the leader (returns `true`), releases everyone, and
the barrier rearms for the next generation (the arrived count resets
before the leader returns, so generations never bleed into each other).


**Fields:**

- `mutex`
- `cond`
- `parties`
- `arrived`
- `generation`

**Methods:**

- `fn init(...)`

  Create a barrier for `parties` threads per generation. Panics when
  `parties` is zero.

- `fn wait(...)`

  Arrive and block until every party has arrived, then proceed together.
  Returns `true` for exactly one thread per generation (the last to
  arrive), `false` for the rest. Reusable immediately after returning.


### `const Latch = struct`

One-shot countdown gate, built on Mutex + CondVar. `wait` blocks until
the countdown reaches zero; unlike `Barrier` it never rearms.


**Fields:**

- `mutex`
- `cond`
- `count`

**Methods:**

- `fn init(...)`

  Create a latch that opens after `count` calls to `countDown`.

- `fn countDown(...)`

  Decrement the countdown (clamped at zero: extra calls are absorbed,
  and reaching zero wakes every waiter). Wakes waiters only on the
  transition to zero.

- `fn wait(...)`

  Block until the countdown has reached zero. Returns immediately when
  the latch is already open.

- `fn remaining(...)`

  The current countdown value (0 when open).


### `const ResetEvent = struct`

Manual-reset event, built on Mutex + CondVar: `wait` blocks until `set`
is called; `reset` closes it again so later waits block. Unlike `Latch`
the event can be reopened and closed repeatedly.


**Fields:**

- `mutex`
- `cond`
- `is_set`

**Methods:**

- `fn init(...)`

  Create an unset event (`wait` blocks).

- `fn set(...)`

  Open the event and wake every waiter. Stays open until `reset`.

- `fn reset(...)`

  Close the event again; subsequent `wait` calls block until the next
  `set`. Closing an unset event is a no-op.

- `fn wait(...)`

  Block until the event is set. Returns immediately when already set.

- `fn isSet(...)`

  Whether the event is currently set (never blocks).


### `const ThreadLocal = struct`

Per-thread value storage backed by a `pthread_key_t`. Each thread sees
its own copy, created from the `init` default on first `get` in that
thread; `clear` drops and frees the calling thread's copy so the next
`get` recreates the default. Values in threads that exit without
`clear` are **not** reclaimed (the key is created without a destructor):
call `clear` before a thread exits, exactly as Zig's `ThreadLocal`
requires a per-thread deinit. `T` should be plain copyable data: the
default is copied per thread, so resource-owning `T` would duplicate
ownership across threads.


**Fields:**

- `raw`
- `default_value`

**Methods:**

- `fn init(...)`

  Create the key every thread will use, with `default_value` as the
  per-thread starting value. Panics when the OS cannot create it.

- `fn keyOf(...)`
- `fn get(...)`

  This thread's value, creating it from the default on first use in
  this thread. The returned pointer stays valid until `clear` in
  this thread (or thread exit).

- `fn clear(...)`

  Drop and free this thread's copy, if it has one. The next `get`
  in this thread recreates the default. Call before thread exit to
  avoid leaking the copy.


### `const ArcInner = struct`

**Fields:**

- `count`
- `value`

### `const Arc = struct`

**Fields:**

- `inner`
- `allocator`

**Methods:**

- `fn init(...)`

  Allocate the control block holding `value` with one strong
  reference.

- `fn clone(...)`

  New handle to the same value (atomic increment). Cloning after
  every other handle dropped is impossible: `self` keeps the
  count at least 1 while it lives.

- `fn get(...)`

  Shared borrow of the value. Valid while this handle lives.

- `fn strongCount(...)`

  Current strong reference count (racy by nature, like Zig's).


### `const DataMutex = struct`

Data-owning mutex. `Mutex(T)` is `Send` when `T: Send` and `Sync`
when `T: Send`. The guard is thread-owning (`!Send`) unless a backend
explicitly permits cross-thread unlock.


**Fields:**

- `lock`
- `value`

**Methods:**

- `fn init(...)`
- `fn lock(...)`

  Lock the mutex and return a guard. Reach the data with `guard.get()`;
  the mutex is released when the guard goes out of scope (or earlier,
  with `guard.unlock()`).

- `fn tryLock(...)`

  Like `lock`, but returns `null` immediately if another thread holds
  the mutex.


### `const MutexGuard = struct`

Proof that the `DataMutex` is locked by this thread. Dropping the guard (or
calling `unlock`) releases the mutex exactly once.


**Fields:**

- `mutex`
- `released`

**Methods:**

- `fn get(...)`

  A pointer to the protected value. Valid only while the guard is
  alive and not yet unlocked.

- `fn unlock(...)`

  Release the mutex now instead of at the end of the scope. Idempotent.


## Functions

### `fn allocPthread(`bytes, what`)`

`malloc` one block for a pthread object, or panic with `what`.

`bytes` is the host C library's own `sizeof`, written
`@sizeOf(c_pthread.pthread_mutex_t)` and so on: the C frontend exports every
typedef, so the same spelling names Darwin's tagged
`_opaque_pthread_mutex_t` and glibc's anonymous union (OLA-1911).

The null test is on the **C pointer** `malloc` returns — an optional
`*anyopaque` — *before* it is converted to the checked `*anyopaque` that
every `pthread_*` call takes. A checked pointer is emitted `nonnull`, so a
test applied to the converted value may be folded to `false` at `-O2`,
deleting the out-of-memory branch and leaving `pthread_mutex_init(NULL, …)`
to crash without the intended message (OLA-1751). `bytes` is
`malloc`'s argument; `malloc` returns memory aligned for any object of
fundamental alignment, which every pthread type is, so no separate
`@alignOf` round-up is needed.


### `fn arcFetchAdd(`ptr`)`

### `fn arcFetchSub(`ptr`)`

### `fn MutexOwned(``)`

Alias matching the surface spelling `Mutex(T)` for the data-owning
form. The OS mutex remains `std.sync.sync.Mutex` (no type argument).


## Submodules

- [`std.sync.atomic`](/docs/api/generated/std/sync/atomic)
- [`std.sync.cell`](/docs/api/generated/std/sync/cell)
- [`std.sync.closure`](/docs/api/generated/std/sync/closure)
- [`std.sync.concurrency`](/docs/api/generated/std/sync/concurrency)
- [`std.sync.epoch`](/docs/api/generated/std/sync/epoch)
- [`std.sync.hazard`](/docs/api/generated/std/sync/hazard)

