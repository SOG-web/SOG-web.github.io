---
title: Concurrency
description: The Send and Sync checks on values that cross a task boundary, structured tasks with futures and task groups, and the queue and mutex types for sharing work between tasks.
sidebar:
  label: Concurrency
---

<ChapterHeader part="Part IV · Advanced" minutes={14} status="runtime.concurrency" needs="Contracts & refinements" needsHref="/docs/guide/contracts" />

Concurrent code in Ara is checked before it runs. Before a value goes to
another task, the compiler asks whether the type is safe to send there. Work
is started through an `Io` value and joined through a future or a task group.
Shared state goes through a queue or a mutex. This page covers the checks first,
then the tools that use them.

<Objectives>
  <li>explain what `Send` and `Sync` promise</li>
  <li>read the error when a type cannot cross a task boundary</li>
  <li>start work as a future and join it, or use a task group</li>
  <li>choose between a queue and a mutex</li>
</Objectives>

## Send and Sync

`Send` means ownership of a value can move to another task. `Sync` means the
value can be read by several tasks at once through a `*const` pointer. The
compiler works out both for ordinary types. A struct is `Send` when all its
fields are. Raw pointers and C pointers are neither, because the compiler
cannot see what they point to.

A generic function states the requirement on its type parameter. The bound
`T: Send` says that any type passed as `T` must be `Send`:

<Program
  file="handoff.ara"
  code={`const Job = struct {
    id: u32,
    steps: u8,
};

fn handOff(value: T: Send) T {
    return value;
}

fn main() u8 {
    const job = Job { .id = 7, .steps = 35 };
    const moved = handOff(job);
    return moved.steps + 7;
}`}
  exit={42}
  note="Job has only plain fields, so it is Send and the bound is met. The same bound is what the task and queue functions check."
/>

## A type that must stay on one thread

Some types hold state that another thread must not touch, such as a window
handle or a lock guard. Opt the type out with `impl !Send`. The compiler then
refuses to move it:

<CompilerSays
  code={`const Window = struct {
    handle: u32,
};

impl !Send for Window {}

fn handOff(value: T: Send) T {
    return value;
}

fn main() u8 {
    const window = Window { .handle = 7 };
    const moved = handOff(window);
    return @truncate(u8, moved.handle);
}`}
  mark={12}
  error="A3053"
  message="type opts out of Send via `impl !Send`"
  help="move owned data, await/shorten the task, use `localAsync`, synchronize with `Mutex(T)`, mark a thread-affine type `impl !Send`, or document a `trust` assertion"
  at="main.ara:12:20"
/>

The error suggests `localAsync`. That runs the work on the same thread, so the
value never leaves it.

A type that really is safe, such as a handle wrapper whose library promises
thread safety, can be marked `trust impl Send` or `trust impl Sync`. The
`trust` keyword tells the compiler that the promise comes from you, not from
the type's fields. A plain `impl Send` with no `trust` is rejected, so the
claim always shows up in the source.

## Start work as a future

Tasks run on an `Io` value, which hosted programs usually receive already
configured. `io.async` starts a call and returns a future. `await` waits for
the result and moves it out. The argument and the result must be `Send`. A
future is a resource: if it goes out of scope before you await it, dropping it
cancels the task and waits for it to finish.

```ara
const alloc = @import("std.mem.alloc");
const concurrency = @import("std.sync.concurrency");

fn triple(value: i32) i32 {
    return value * 3;
}

fn main() u8 {
    const mi = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &mi;
    var threaded_io = concurrency.ThreadedIo { .allocator = allocator };
    const io: *const dyn concurrency.Io = &threaded_io;
    var future = io.async(i32, i32, triple, 14);
    var via_concurrent = io.concurrent(i32, i32, triple, 7) catch return 1;
    const a = future.await();
    const b = via_concurrent.await();
    return @truncate(u8, a + b);
}
```

`async` may run the call inline on the calling thread. `concurrent` never runs
inline. It either starts the call on another worker, or it returns
`error.ConcurrencyUnavailable` before anything starts.

## Task groups

A task group starts several tasks and does not return one result per task.
Use it when the tasks write their results somewhere themselves. Each member
must be `Send`, and `taskGroupDeinit` cancels what is still pending, waits for
every member, and frees the group. Call `taskGroupAwait` first when you want
to wait for all of them at a known point:

```ara
var group = concurrency.taskGroupInit(Work, io);
defer concurrency.taskGroupDeinit(Work, &group);
try concurrency.taskGroupAsync(Work, &group, process, first);
try concurrency.taskGroupConcurrent(Work, &group, process, second);
concurrency.taskGroupAwait(Work, &group);
```

The `defer` makes sure the group is freed on every path out of the scope.

## Queues

A `Queue(T)` passes values from producers to consumers. The element type must
be `Send`. The queue has a fixed capacity, and `send` waits while it is full.
If a send does not happen, for example because the queue is closed or the task
was cancelled, the value comes back in `retained` on the result, so nothing is
lost. A capacity of zero makes every send wait until a receiver takes the value.

```ara
const clock = @import("std.time.clock");
var system_clock = clock.SystemClock{};
const clock_ref: *const dyn clock.Clock = &system_clock;
var queue = try concurrency.queueInit(WorkItem, io, clock_ref, 8);
defer concurrency.queueDeinit(WorkItem, &queue);

const item: WorkItem = .{ .id = 7 };
const outcome = queue.send(move item);
if (outcome.kind != concurrency.SendResultKind.Sent) {
    // `outcome.retained` owns the unsent value on every failure.
}
```

`receive` waits for a value, and `select` waits for whichever of several
operations is ready first. `queueClose` closes the producer side. Once the
queue is closed and empty, blocked receivers get `error.Closed`.

## Sharing state with a mutex

A `Mutex(T)` wraps a value so that only one task at a time can change it. The
wrapper is `Send` and `Sync` when `T` is `Send`. A lock guard is tied to the
thread that took the lock, so it is never sent to another task.

For code that waits on other tasks, `AsyncMutex` waits without holding a
worker thread, and `WorkerPool` runs blocking work such as file reads away from
the tasks that need them.

## Scoped borrows

A task can read a value you lend it, and the borrow lasts until the task is
joined or its future is dropped. Returning or moving that value while the task
is still running is an error, just as with any other loan. You do not write
lifetime parameters for this:

<QuickCheck
  question="A struct holds a raw pointer. You pass it as the argument to io.async. What does the compiler say?"
  options={[
    "It compiles, because a raw pointer is always Send",
    "*The build fails with A3053: a raw pointer cannot cross a task boundary as is",
    "It compiles, and only Sync is checked",
  ]}
  explain="Raw and C pointers are neither Send nor Sync, because the compiler cannot see what they point to. Wrap the pointer in a type of your own. Only after you have audited that wrapper do you mark it trust impl Send."
  hint="Ask what the compiler knows about the memory a raw pointer refers to."
/>

<Recap>
- `Send` lets a value's ownership move to another task. `Sync` lets it be read by several tasks at once.
- A type can opt out with `impl !Send`. A positive claim needs `trust impl`.
- `io.async` and `io.concurrent` return futures. `await` joins one and moves its result out.
- A task group owns its members. A queue carries `Send` values between tasks.
- `localAsync` keeps work on one thread when a value cannot be sent.
</Recap>

<NextUp prev="Contracts & refinements" prevHref="/docs/guide/contracts" next="C interop" nextHref="/docs/guide/c-interop" />

## Reference

- [Concurrency safety](/docs/language-reference/concurrency-safety)
- [Std: sync](/docs/api/std/sync)
- [Runtime: async and concurrency](/docs/api/runtime/async)
- [Diagnostics](/docs/language-reference/diagnostics)
