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

`Mutex`/`RwMutex`/`RwLock` wrap pthread (or Win32) primitives; `init`
constructs and `lock`/`unlock` (and `rLock`/`rUnlock` for the rw variants)
operate in place. `Once` runs an initializer once, and `WaitGroup` joins a
set of workers. These provide mutual exclusion. Compiler-known `Send`/`Sync`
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


### `const RwMutex = struct`

Reader-writer lock backed directly by `pthread_rwlock_t`.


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


### `const RwLock = struct`

**Fields:**

- `inner`

**Methods:**

- `fn init(...)`

  Create an unlocked reader/writer lock (same type of lock as `RwMutex`, spelled with the `lock`/`rLock` names).

- `fn lock(...)`

  Take the lock for writing (exclusive); blocks until free.

- `fn unlock(...)`

  Release a write lock.

- `fn rLock(...)`

  Take the lock for reading (shared with other readers).

- `fn rUnlock(...)`

  Release a read lock.

- `fn tryLock(...)`

  Take the write lock if free right now (`true` on success).

- `fn tryRLock(...)`

  Take a read lock if no writer holds the lock right now (`true` on success).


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


### `fn mutexInit(``)`

Function-style spelling of `Mutex.init()`.


### `fn mutexLock(`mutex`)`

Function-style spelling of `Mutex.lock`.


### `fn mutexTryLock(`mutex`)`

Function-style spelling of `Mutex.tryLock`.


### `fn mutexUnlock(`mutex`)`

Function-style spelling of `Mutex.unlock`.


### `fn rwLockInit(``)`

Function-style spelling of `RwLock.init()`.


### `fn rwLockShared(`lock`)`

Take `lock` for reading (`RwLock.rLock`).


### `fn rwLockExclusive(`lock`)`

Take `lock` for writing (`RwLock.lock`).


### `fn rwLockTryShared(`lock`)`

Try to take `lock` for reading without blocking (`RwLock.tryRLock`).


### `fn rwLockTryExclusive(`lock`)`

Try to take `lock` for writing without blocking (`RwLock.tryLock`).


### `fn rwLockUnlockShared(`lock`)`

Release a read lock (`RwLock.rUnlock`).


### `fn rwLockUnlockExclusive(`lock`)`

Release a write lock (`RwLock.unlock`).


### `fn onceInit(``)`

Function-style spelling of `Once.init()`.


### `fn callOnce(`once, f`)`

Function-style spelling of `once.do(f)`.


### `fn waitGroupInit(``)`

Function-style spelling of `WaitGroup.init()`.


### `fn waitGroupAdd(`group, delta`)`

Function-style spelling of `WaitGroup.add`.


### `fn waitGroupDone(`group`)`

Function-style spelling of `WaitGroup.done`.


### `fn waitGroupWait(`group`)`

Function-style spelling of `WaitGroup.wait`.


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

