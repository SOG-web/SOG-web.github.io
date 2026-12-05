---
title: Shared mutable state
description: "When the compile-time view rules are too strict: Cell, RefCell and Mutex move the 'one writer or many readers' check to run time, while moves and drops stay checked at compile time."
sidebar:
  label: Shared mutable state
---

<ChapterHeader part="Part II · Memory" minutes={11} status="runtime.concurrency" needs="Heap memory" needsHref="/docs/guide/memory/heap" />

The view rules say: while someone is reading a value, nobody may write it, and
while someone is writing it, nobody else may touch it. The compiler checks
that by looking at your code. Sometimes the code cannot show it, for example
when two parts of a program both hold a pointer to the same counter, or when
several threads share one value. For those cases Ara has containers that do
the same check **while the program runs**.

<Objectives>
  <li>pick between `Cell`, `RefCell`, `SyncRefCell` and `Mutex`</li>
  <li>borrow from a `RefCell` and release the borrow</li>
  <li>say which mistakes become run-time checks and which stay compile errors</li>
  <li>avoid holding a guard longer than needed</li>
</Objectives>

## Which container

| Container | Module | Holds | Threads | Overlap check |
| --- | --- | --- | --- | --- |
| `Cell(T)` | `std.sync.cell` | plain copyable values | one | none needed: you only `get` a copy or `set` a new value |
| `RefCell(T)` | `std.sync.cell` | any value | one | borrow counter; a conflicting `borrow…` panics, `tryBorrow…` returns `error.AlreadyBorrowed` |
| `SyncRefCell(T)` | `std.sync.cell` | `Send` values | many | a lock: a conflicting borrow waits |
| `Mutex(T)` | `std.sync.concurrency` | `Send` values | many | `lock()` waits; `tryLock()` returns `null` if held |

Start with `Cell` for numbers and flags. Use `RefCell` when you need a pointer
into the value. Reach for `SyncRefCell` or `Mutex` only when threads share it.

## Cell: copy in, copy out

`Cell` never hands out a pointer, so there is nothing to conflict with:

<Program
  file="cell.ara"
  code={`const cell = @import("std.sync.cell");

fn main() u8 {
    var hits = cell.Cell(u64).init(1);
    hits.set(41);
    const old = hits.replace(42);   // returns the previous value
    if (old != 41) return 1;
    if (hits.get() != 42) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## RefCell: borrows checked at run time

`borrowShared()` returns a `Ref` guard, `borrowExclusive()` a `RefMut` guard.
Each guard has a `get()` that gives you the pointer, and releases its borrow
when you call `release()` or when it is dropped.

<Trace
  title="RefCell borrow counter"
  file="refcell.ara"
  code={`const cell = @import("std.sync.cell");

fn main() u8 {
    var counter = cell.RefCell(u64).init(0);
    var w = counter.borrowExclusive();
    w.get().* = 21;
    w.release();
    var a = counter.borrowShared();
    var b = counter.borrowShared();
    const sum = a.get().* + b.get().*;
    a.release();
    b.release();
    if (sum != 42) return 1;
    return 0;
}`}
  lanes={[
    { id: "counter", label: "counter", note: "RefCell(u64)" },
    { id: "w", label: "w", note: "RefMut guard" },
    { id: "a", label: "a", note: "Ref guard" },
    { id: "b", label: "b", note: "Ref guard" },
  ]}
  steps={[
    { line: 4, title: "A RefCell holding 0", note: "Its borrow counter starts at 0: nobody is borrowing." },
    { line: 5, title: "Exclusive borrow", note: "The counter becomes -1. Any other borrow now would panic.", tone: "rust" },
    { line: 6, title: "Write through the guard", note: "w.get() is a *u64 into the cell." },
    { line: 7, title: "Release", note: "Counter back to 0. Forgetting this is not a leak: the guard's drop fn releases it at scope end." },
    { line: 9, title: "Two shared borrows", note: "Shared borrows may overlap. The counter is now 2.", tone: "teal" },
    { line: 10, title: "Read through both", note: "21 + 21." },
    { line: 12, title: "Both released", note: "Counter 0 again. An exclusive borrow would succeed now." },
  ]}
  segments={[
    { lane: "counter", from: 0, to: 6, kind: "cell" },
    { lane: "w", from: 1, to: 3, kind: "mut" },
    { lane: "a", from: 4, to: 6, kind: "shared" },
    { lane: "b", from: 4, to: 6, kind: "shared" },
  ]}
  links={[
    { from: "w", to: "counter", at: 1, kind: "mut", label: "-1" },
    { from: "a", to: "counter", at: 4, kind: "borrow", label: "+1" },
    { from: "b", to: "counter", at: 4, kind: "borrow", label: "+2" },
  ]}
  marks={[
    { lane: "counter", at: 0, kind: "start" },
    { lane: "w", at: 3, kind: "end", label: "release" },
    { lane: "a", at: 6, kind: "end", label: "release" },
    { lane: "b", at: 6, kind: "end", label: "release" },
    { lane: "counter", at: 6, kind: "check", label: "42" },
  ]}
/>

<Rules>
  <Rule n="R1">A `RefCell` allows many shared borrows **or** one exclusive borrow at a time, decided at run time.</Rule>
  <Rule n="R2">`borrowShared` / `borrowExclusive` panic on a conflict. `tryBorrowShared` / `tryBorrowExclusive` return `error.AlreadyBorrowed` instead.</Rule>
  <Rule n="R3">A guard releases its borrow on `release()` or when it is dropped, whichever comes first. Releasing twice is harmless.</Rule>
  <Rule n="R4">A live guard is an ordinary checked view of its container. Moving, dropping or reallocating the container while a guard is live is still a **compile** error (A3031, A3032, A3037).</Rule>
</Rules>

R4 is the important one: the run-time check covers only *overlapping
borrows*. Use-after-free stays impossible, checked at compile time like every
other view:

<CompilerSays
  file="refcell_move.ara"
  code={`const cell = @import("std.sync.cell");

fn main() u8 {
    var counter = cell.RefCell(u64).init(0);
    var g = counter.borrowExclusive();
    const moved = move counter;
    _ = g.get().*;
    _ = moved.value;
    return 0;
}`}
  mark={6}
  error="A3031"
  message="cannot move `counter` while `g` still points into it"
  help="end the view before moving the owner, or avoid taking the address of address-sensitive storage"
  at="refcell_move.ara:6:19"
/>

To avoid a panic when you are not sure, ask first:

```ara
var g = counter.tryBorrowExclusive() catch {
    return 1;   // someone else is using it; try again later
};
defer g.release();
g.get().* = 0;
```

## Across threads

`RefCell` keeps a plain counter, which two threads could corrupt, so it is
single-threaded only. `SyncRefCell` has the same API but uses a lock: a
conflicting borrow *waits* instead of panicking. `Mutex(T)` is the classic
form: `lock()` returns a guard, `guard.get()` gives a `*T`, and the lock is
released by `guard.unlock()` or when the guard drops.

```ara
const concurrency = @import("std.sync.concurrency");

fn add(total: *concurrency.Mutex(u64), n: u64) void {
    var guard = total.lock();
    defer guard.unlock();
    guard.get().* = guard.get().* + n;
}
```

Keep the guarded region short. Holding a lock (or a `RefCell` borrow) while
calling unknown code is how deadlocks and surprise panics happen.

See [Concurrency](/docs/guide/concurrency) for spawning threads and the
`Send`/`Sync` rules that decide what may cross a thread boundary.

<ComingFrom
  rust="The same trio as `Cell`, `RefCell` and `Mutex`. The difference: Ara's guards are checked views, so moving the `RefCell` while a guard lives is a compile error rather than impossible-by-lifetime."
  zig="Zig leaves this to discipline. Ara gives you a runtime borrow counter (`RefCell`) or a lock (`Mutex`) that enforce one-writer-or-many-readers, and keeps use-after-free checked at compile time."
  c="A struct plus a reader/writer counter (or a `pthread_mutex_t`) that the library checks for you, and that releases itself on every exit path."
  cpp="`std::mutex` + `std::lock_guard`, and a borrow-counting wrapper that throws (here: panics) on a conflicting access instead of allowing a data race."
/>

<QuickCheck
  question="You hold `var a = c.borrowShared();` and then call `c.borrowExclusive()` before releasing `a`. What happens?"
  options={[
    "A compile error, A3033",
    "*A run-time panic: the RefCell is already borrowed shared",
    "It succeeds and a sees the new value",
  ]}
  explain="Overlapping borrows of a RefCell are checked when the program runs. Use tryBorrowExclusive to get error.AlreadyBorrowed instead of a panic."
  hint="RefCell moves the overlap check from compile time to run time."
/>

<Recap>
- `Cell` for copyable values: `get`, `set`, `replace`.
- `RefCell` for one thread: shared or exclusive borrows checked at run time, `try…` variants return `error.AlreadyBorrowed`.
- `SyncRefCell` and `Mutex` for threads: conflicts wait instead of panicking.
- Guards release on `release()`/`unlock()` or on drop.
- Moving, dropping or growing the container while a guard is live is still a compile error.
</Recap>

<NextUp prev="Heap memory" prevHref="/docs/guide/memory/heap" next="trust and raw pointers" nextHref="/docs/guide/memory/trust-and-raw" />
