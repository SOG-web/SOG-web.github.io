---
title: "The Core Language: One Model from Files to Compile Time"
description: "Ara builds abstraction, control flow, failure, effects, concurrency, and metaprogramming from one small model: every file is a container, named types are values, generics are functions, sums are tagged unions checked by one exhaustive switch, and a type-erased callable is one type at every arity. What a function may do is an inferred effect set the compiler enforces, tasks are scoped values on an inline, threaded, or evented executor, and compile-time execution is ordinary code run under purity — with reflection intrinsics built to fold and adopted across the library."
date: 2026-09-17
type: blog
authors: ["The Ara Team"]
---

Most languages give each concern its own syntax. Modules get a declaration, abstraction gets a keyword, generics get angle brackets, failure gets an exception, concurrency gets a second function dialect, behavior gets a comment, and metaprogramming gets a macro language. Ara makes a different bet: a container is a value, a generic type is a function, a sum is a tagged union checked by one exhaustive `switch`, what a function may do is an inferred effect set the compiler enforces, a task is a scoped value, and compile-time code is the same code you already wrote, run early under a purity contract. This dispatch walks the whole core surface as one model.

## A file is a root container

There is no module declaration at the top of the file. The file *is* the module. Its public members are its interface:

```ara
// geometry.ara
pub const Point = struct {
    x: f64,
    y: f64,
};

pub fn distance(a: Point, b: Point) f64 {
    const dx = a.x - b.x;
    const dy = a.y - b.y;
    return @sqrt(dx * dx + dy * dy);
}
```

`@This()` names the current root container when you need it. Named types are `const` bindings to type-valued expressions: `struct`, `enum`, `union(enum)`, `trait`, `interface`. There is no second namespace of “class names” and no implicit `Self` at file scope — concrete containers bind `const Self = @This();` when they want one.

Struct static calls can use an expected type: `const store: Store =
.new(allocator);` selects `Store.new(allocator)` through the compiler's existing
member identity. Return types provide the same context. Receiver methods still
need a value, and the shorthand preserves visibility, argument and return-type
checks. With no expected type, spell the container explicitly.

## Import is a literal binding

Imports are literal-only and resolve through the package/workspace module map:

```ara
const geometry = @import("geometry");
const math = @import("math.h");
```

A non-`.h` name binds another Ara file's root container. A `.h` name invokes the C frontend. There is no `import name;` statement, no macro-expanded path, and no runtime lookup — the target is fixed at compile time and participates in the build graph. To expose another module through your own, bind it publicly; re-export is just `pub const`:

```ara
pub const geometry = @import("geometry");
```

Callers import your module and reach `yourmodule.geometry.Point`. The module graph is a graph of containers, and the public surface is what is `pub`. Because resolution is over a graph rather than textual inclusion, the order of files on disk is irrelevant, and a cycle is diagnosed as a cycle of definitions rather than a mysterious missing name. The compiler resolves by identity — `ContainerId`/`DefId` — not by read order, which is also what lets the incremental engine invalidate only the modules a change actually affects.

Two import classes, both literal, cover the two things a systems program actually consumes: other Ara code and C. Every extra mechanism — conditional imports, computed paths, ambient search — is a place where the build becomes hard to reproduce and the language server cannot answer without running code. Imports stay boring on purpose: if you can see the source, you can see exactly what it depends on.

## Named types are values, generics are functions

Abstraction falls out of ordinary values and functions. A container is a value; a generic type is a function that returns a type; a constraint is a value you can name and reuse.

```ara
const std = @import("std");

pub const Buffer = struct {
    const Self = @This();

    items: []u8,
    len: usize,

    pub fn slice(self: *const Self) []const u8 {
        return self.items[0..self.len];
    }
};
```

A generic type is just a function from compile-time parameters to a type:

```ara
pub fn Vec(comptime T: type) type {
    return struct {
        const Self = @This();
        items: []T,
        len: usize,
        // ...
    };
}

const Bytes = Vec(u8);
```

No angle brackets, no `template`, no separate instantiation syntax: the same call syntax used everywhere else.

## Constraints are values, and dispatch is explicit

Static generic functions introduce inferred type parameters inline, with bounds written at the binding:

```ara
fn maximum(a: T: Ordered, b: T) T {
    return if (a.compare(b) == .gt) a else b;
}
```

Multiple bounds combine with `+`, and reusable bound sets are ordinary values:

```ara
const Renderable = type<Drawable, Split>;

fn render(value: T: Renderable) void { ... }
```

Runtime erasure is always explicit — a constraint value never implies dynamic dispatch. When you want a fat pointer, you say so with `dyn`:

```ara
fn log(writer: *const dyn Writer, msg: []const u8) !void {
    try writer.write(msg);
}
```

That separation is the point: static abstraction is free and inferred, dynamic abstraction is opt-in and visible, and neither leaks into data layout.

### Composition is flat; dispatch costs a witness table

Multiple inheritance earned its bad reputation by combining two separate features: reusing data layout and enabling dynamic dispatch. Ara keeps the first and makes the second explicit. An `open struct` can be embedded into another struct, and the layout is flat — base fields inline, offsets computed at compile time:

```ara
pub const Position = open struct {
    x: f64,
    y: f64,
};

pub const Velocity = open struct {
    dx: f64,
    dy: f64,
};

pub const Player = struct(Position, Velocity) {
    id: u64,
    health: u32,
};
```

A `*Player` upcasts to `*Position` or `*Velocity` by pointer arithmetic, with no vtable, no indirection, and no runtime cost. Inherited structs are C-ABI compatible, so the layout is exactly what the target says it is.

When you need polymorphism across unrelated types, use an interface. Calling through an interface goes through a fat pointer — a data pointer plus a witness table — and requires writing `dyn`:

```ara
pub const Writer = interface {
    fn write(self: *Self, data: []const u8) !usize;
};

fn log(writer: *const dyn Writer, msg: []const u8) !void {
    _ = try writer.write(msg);
}
```

An ordinary struct carries no hidden vtable pointer. Values stay compact and cache-friendly, and dispatch only exists where you asked for it. A `dyn` value is one type with one ABI, which is also what lets the compiler check that all implementors agree on the calling convention — including hidden context, if the method needs it. Traits express shared behavior without data, and are set to grow associated types, generic methods, and default methods, with specialization where a concrete instantiation can take a faster path — all while the non-virtual ABI stays stable and the dispatch rules stay explicit.

### One erased callable, and the packs it takes

Type-erased callables used to need a wrapper per arity: `BoxFn0`, `BoxFn1`,
`BoxFn2`, each duplicating the same erase-and-invoke machinery, because the
language had no way to write "a tuple of argument types" as a generic parameter
and a function-pointer parameter did not fully drive inference. Both gaps are
closed, and the fix is a regular type rather than a special case somewhere else
in the language.

An argument *pack* is a tuple type: `()` for none, `(T,)` for one — the trailing
comma is what distinguishes it from grouping — and `(T, U, …)` for more. Packs
expand only in the positions where expansion is meaningful: tuple construction
and destructuring, parameter lists, calls, and callable signatures. That spelling
stays deliberately separate from `type<A, B>` constraint values above; a pack is
data, a constraint value is a bound.

One erased callable type then covers every arity:

```ara
var boxed = closure.erase(
    Inc,
    (i32,),
    i32,
    &allocator,
    move Inc {},
    invoke_inc,
    drop_noop,
) catch { return 1; };
if (boxed.call((10,)) != 11) return 2;
```

`BoxFn(Args, R)` carries `invoke: fn(*void, Args) R` plus an explicit `drop_env`
trampoline, so a closure that captured resources drops each of them exactly once
before the environment allocation is freed — the accounting a per-arity wrapper
kept getting wrong in slightly different ways. Concrete closures remain
allocation-free anonymous structs with a static `call`; erasure is still the
opt-in path, and switching a minimal arity-1 callable to the packed form cost
about 172 bytes of text on the bootstrap host, under 0.2%.

The invoke and drop trampolines are still written by hand at the call site,
shared vtable dispatch beyond `BoxFn` is still ahead of us, and the old per-arity
wrappers survive only as deprecated aliases.

## Control flow is one model

The same “no special syntax” principle applies to control flow. One exhaustive `switch` replaces any pattern-matching keyword, and loops have capture binders:

```ara
switch (status) {
    .connected => |ip| log("connected {}\n", .{ip}),
    .disconnected => log("offline\n", .{}),
    .reconnecting(n) if n > 3 => log("giving up\n", .{n}),
    .reconnecting => |n| log("retry {}\n", .{n}),
}

for (items) |item| {
    total += item;
}
```

Value blocks are labeled and can produce results, so an early exit with a value is an expression rather than a rewritten function.

The same model decides whether a function returns at all. A function whose result is not `void` must return a value on every path, and a reachable end is `error[A3068]` rather than undefined behavior. The analysis follows the control flow you wrote: a `while (true)` with no `break` that leaves it diverges, a `break` out of an inner loop does not count, and only the kept arm of a `comptime if` is considered. Building that check found a real miscompile: a braceless `if (c) break;` inside `while (true)` was treated as never exiting, so the code after the loop was compiled as unreachable. Both are fixed.

## Failure and optionality are values

Two of the most common sources of crashes in systems code are a missing null check and an unhandled failure. Ara removes both from the ordinary surface by making “this might be absent or failed” a first-class value the compiler can check.

There is no null pointer to forget. “Maybe a value” is a distinct type, and the compiler checks that you handled the absent case before you use the present one:

```ara
fn firstByte(data: []const u8) ?u8 {
    if (data.len == 0) return null;
    return data[0];
}
```

The value cannot be dereferenced without unwrapping, so the check is structural rather than remembered.

Errors are values, not control-flow unwinding. A function returns either a success or a typed error, and `try` propagates the error while keeping the success path explicit:

```ara
fn parsePort(text: []const u8) ParseError!u16 {
    const n = try parseUnsigned(text); // early-returns on error
    if (n > 65535) return error.OutOfRange;
    return @intCast(n);
}
```

Error sets are ordinary types: they can be named, combined as bases (`error(Base, ...) { Extra }`), and accepted as subsets, so a function can widen or narrow what it is willing to propagate without an exception hierarchy.

When a value carries different data per case, `union(enum)` gives each variant its own payload, and `switch` destructures it:

```ara
pub const NetworkStatus = union(enum) {
    connected: u32,
    disconnected: void,
    reconnecting: u8,
};

fn report(status: NetworkStatus) void {
    switch (status) {
        .connected => |ip| log("connected {}\n", .{ip}),
        .disconnected => log("offline\n", .{}),
        .reconnecting(n) if n > 3 => log("giving up\n", .{n}),
        .reconnecting => |n| log("retry {}\n", .{n}),
    }
}
```

The `switch` is **exhaustive**: miss a variant and it does not compile. Guards, ranges, alternatives, and struct/tuple patterns are all available, and the whole construct is an expression, so it composes.

Exhaustiveness is a correctness property. Adding a new variant to a union produces compile errors at every site that must now decide what to do — exactly where you want the compiler, instead of a default arm that silently does the wrong thing. And because failures are values, there is no hidden unwinding path: cleanup still runs deterministically, and a function’s failure surface is visible in its signature.

### Lean by construction

The safety story is only worth it if the representation is honest, so `union(enum)` uses compact storage: **one discriminant plus one payload area sized and aligned to the largest case**, with the cases overlapping that area. It is not one inline field per case.

```ara
const Value = union(enum) {
    small: u8,
    big: u64,
    none,
};

// A one-byte tag, padding to the payload's alignment, then the 8-byte
// payload — 16 bytes, not the 24 a sum-of-fields layout would need.
```

A few shapes, before and after:

| Shape | Sum-of-fields | Compact |
| --- | --- | --- |
| `u8 \| u64 \| none` | 24 B | 16 B |
| `u128 \| u8` | 48 B | 32 B |
| `[3]u16 \| u32` | 16 B | 12 B |

The discriminant is the smallest integer that names every case — 8 bits up to 256 cases, 16 bits up to 65 536, 32 beyond that — and a union whose cases are all unit-only collapses to a bare discriminant. `@sizeOf` and `@alignOf` report exactly what is emitted, because sema reflection and the backend read the same target-derived layout; the constructive write and the `switch` capture both project the active case from the shared slot at the computed offset. Move and drop are untouched: cleanup selects the active case by tag and drops its payload exactly once.

Two boundaries are worth stating plainly. Ordinary Ara aggregate storage — including this one — is **compiler-private**: target-dependent but deterministic for a compiler version, and not a stable ABI unless a type asks for one (`extern struct`, `packed struct`, a C raw union). And the compact layout is a max-payload baseline: `?*T` still carries a discriminant rather than hiding it in a pointer niche. The goal is sum types you never pay for unless you use them.

### The entry point reduces to an exit code

Because failure and optionality are ordinary values, they can flow out of `main` too. The hosted entry no longer has to return `u8` and swallow its own errors with a `catch` block. The compiler already synthesizes the real C `main` as a separate trampoline — your `main` is an internal Ara call — so that trampoline now normalizes a bounded set of return shapes to the process exit code:

| `main` returns | Exit code |
| --- | --- |
| an integer (`u8`, `i32`, `usize`, …) | the value, cast to `i32` |
| `void` | `0` |
| `noreturn` | the body diverges; no fallthrough |
| `E!T` | success normalizes `T`; error prints `error: <name>` to stderr and exits `1` |
| `?T` | present normalizes `T`; `null` exits `1` |
| a type implementing `std.process.ExitStatus` | its `toExitCode` witness |

A fallible program propagates with `try` and lets the trampoline report the failure:

```ara
fn main() anyerror!void {
    try run();
}
```

On error this prints `error: <name>` (or `error: unknown error (tag <n>)` for `anyerror`, whose set declares no case names) and exits `1`; on success it exits `0`. The `App` form composes the same way: `fn main(app: *process.App) anyerror!void` still gets startup and shutdown around the body.

The one extension point is a contract, not a special case. `std.process.ExitStatus` is an interface with a single `fn toExitCode(self: *const Self) i32`, resolved by module identity rather than by name, and `std.process.ExitCode` is the ordinary carrier:

```ara
const process = @import("std.process");

fn main() process.ExitCode {
    return process.ExitCode.failure(2);
}
```

Any struct implementing `ExitStatus` qualifies — the trampoline calls its `toExitCode` witness and then runs the type's `drop` if it has one. Anything outside the ladder is still `error[A3001]`; a process needs an integer exit status, so an arbitrary declared type cannot become one by accident. This is shipped for hosted builds; freestanding builds skip the trampoline entirely and are unaffected.

## Checked effects: behavior the compiler can enforce

Memory safety answers *“is this access valid?”* It does not answer *“is it safe to call this here, at all?”* A signal handler that allocates, an event-loop callback that blocks, or a library function that aborts the caller are all perfectly memory-safe — and all bugs. In most systems languages those rules live in documentation and code review. Ara makes them compiler-checked.

Every function gets an **inferred** effect set. You can also *assert* the absence of an effect where it matters:

```ara
@effects(pure) // denies every effect
fn checksum(data: []const u8) u32 { ... }

@effects(no_alloc, no_io, no_panic, no_block, no_nondet)
fn isrTick(now: u64, state: *DeviceState) void { ... }

// May allocate and do I/O; promises never to panic.
@effects(no_panic)
fn readConfig(path: []const u8) ConfigError!Config { ... }

// Exported to C: unwinding across the boundary is undefined behavior.
@effects(no_alloc, no_panic)
export(.c) fn classify(input: [*c]const u8) c_int { ... }
```

The effect kinds are `alloc`, `free`, `io`, `panic`, `async`, `block`, `atomic`, `unsafe`, and `nondet`; `pure` denies all of them. Effects are never required — ordinary code writes none, gains no diagnostic, and is not a degraded mode.

The `@effects(...)` attribute parses on functions in every member context — free functions, methods, contract methods, `impl`/`extend`, and enum/union methods — and malformed declarations are errors in their own right: an unknown effect (`A4012`), a repeated or contradictory entry such as `pure` next to `io` (`A4013`), or the attribute on a non-function (`A4014`). Inference runs on every body after typed HIR and closes transitively over the call graph: `unreachable` infers `panic`; a `trust` expression (or `trust fn`) infers `unsafe`; the atomic intrinsic infers `atomic`; inline assembly is conservative; foreign C calls are classified by a curated libc table (`malloc` → `alloc`, `read` → `io`, `getenv` → `nondet`, `pthread_mutex_lock` → `block`, `abort` → `panic`, …) and otherwise conservatively perform every effect. A body that exceeds a declared ceiling, or breaks a `no_*` guarantee, is `A4010`, reported at the offending call with the declared ceiling as a secondary location — and unannotated code is untouched. `fn` types formed from an annotated declaration record their row, so an indirect call through such a function value is checked against it instead of being assumed effectful. Hover and `araba doc` show the declared `@effects(...)`, and the inferred row is attached to every HIR function for the optimizer.

### Why this is real safety, not bookkeeping

**It is transitively enforced.** A `no_alloc` function cannot call anything that allocates — including unannotated callees, whose inferred effects are checked. The guarantee follows the call graph automatically, so the boundary holds even when the code you call was written by someone who never thought about effects.

**It catches the hazards memory safety misses.**

| `@effects(...)` | Hazard prevented at compile time |
| --- | --- |
| `pure` | side effects **and** `trust`/raw — a pure function cannot allocate, do I/O, panic, block, touch shared state, be nondeterministic, or use unsafe |
| `no_alloc` | OOM, allocator locks, page-fault latency; calling `malloc` from a signal handler |
| `no_io` | hidden filesystem/network access; irreproducibility; exfiltration |
| `no_panic` | process abort/unwind where a caller — or C — expects a value |
| `no_block` | deadlocks and event-loop starvation |
| `no_nondet` | time/entropy leakage; irreproducible behavior |
| `atomic` | shared-memory access must be declared, so races are visible |

**It is behavioral safety the type system cannot express.** Rust guarantees memory safety and data-race freedom, but “this callback never allocates” is not a checkable property there. Ara checks it — and a `pure` function cannot use the `unsafe` escape at all, which shrinks the region of the program where anything goes.

### The same facts make the optimizer faster

An unannotated call is an optimization barrier, because the compiler cannot know whether it writes memory, allocates, blocks, or panics. Effect facts remove that uncertainty: proven-pure calls can be hoisted, CSE'd, reordered, and vectorized; `no_alloc` keeps escape analysis and allocation elision sound; `no_panic` removes unwind edges and simplifies the control-flow graph. Effects are therefore not just a safety feature — every proof is a fact the backend can spend.

### Honest limits

Effects prove **absence**, not **correctness**: `@effects(no_alloc)` says “no allocation,” not “this is right.” `dyn`/virtual dispatch and calls to unknown foreign functions are conservatively assumed effectful — safe, but occasionally restrictive. An indirect call through a function value whose type came from an annotated declaration is precise, but effect rows are advisory metadata rather than part of function-type identity, so “a call site that requires fewer effects may not receive a function with more” is not yet a type-compatibility rule. And because the annotation is optional, the guarantee applies where a ceiling is declared or inferred at a trusted boundary.

Memory safety says the access is valid. Effects say the behavior is permissible here. Together they let Ara make claims most languages leave to documentation — no hidden allocation, no hidden I/O, no panics, no blocking, no nondeterminism, no ambient authority — and check them across the entire call graph.

## Concurrency without coloring every function

The hardest part of concurrency is rarely the scheduler. It is the way a runtime decision — “this might suspend” — leaks into the type system and splits your code into an async world and a sync world that cannot call each other without ceremony. Ara keeps execution an explicit capability and keeps the coloring out of ordinary functions.

### Tasks are values with scopes

Work is submitted through an I/O capability, and the handle it returns is owned like any other resource. Independent progress is guaranteed or creation fails; a task cannot be silently detached and forgotten.

```ara
fn main(app: *process.App) !u8 {
    var task = try app.io.concurrent(processJob, move job);
    const digest = task.await();
    return @truncate(u8, digest);
}
```

Because the task is a value with a deterministic lifetime, a future cannot outlive the scope that owns it, and joining or dropping it ends any borrow it captured.

### Send and Sync are derived, not annotated

Thread-transfer safety follows from the value. Ordinary safe types are `Send` and `Sync` when their fields are; thread-affine types opt out. You do not write `unsafe impl Send` to assert something the compiler cannot see — you either have a safe value or you have a type whose design says otherwise.

```ara
fn submit(value: T: Send, operation: fn (T) void) !Task {
    return try io.concurrent(operation, move value);
}
```

Scoped task borrows are inferred: a task that borrows a value is constrained to the value’s scope, so the borrow ends when the task is joined. No lifetime parameter appears in the signature.

### No coloring, one call graph

The same function can run inline, on a worker, or through an evented backend without becoming a different kind of function:

```ara
fn readConfig(io: *const dyn Io, path: Path) !Config {
    return try fs.readConfig(io, move path);
}

var configTask = try app.io.async(readConfig, app.io, move configPath);
```

There is no ambient executor and no separate `async fn` dialect. I/O is a parameter — an explicit capability — rather than a global. That keeps the call graph whole and makes cancellation and ownership rules uniform across backends.

### Cancellation and structured teardown

Structured concurrency means a scope cannot exit while work it owns is still running: it joins or cancels, deterministically. Cancellation is cooperative and cancellation-safe points are part of the I/O contract, so a cancelled operation releases what it acquired. Combined with deterministic drop and scoped borrows, that removes the “orphaned task holding a borrowed value” class of bug by construction.

### Spawning a worker that uses the ambient capabilities

A worker that reads ambient context — the hosted `App`, and through it I/O,
allocation, logging — could not be passed to `concurrent`. Function-type
equality counts `inherits_context` as part of the type, so a context-inheriting
`fn(A) R` did not unify with the executor's `fn(A) R`, and the attempt failed as
a generic `A3009` type mismatch. Context-free workers compiled, which is why the
gap stayed visible only in real programs.

That was the wrong contract: spawning is precisely where the ambient
capabilities should be captured and handed over. `TaskBox` and the `Io.async`,
`Io.concurrent`, and `Io.localAsync` default methods now take workers as
`fn(*const anyopaque, A) R`, and the spawn site stores the current context
pointer beside the arguments. The trampoline that actually enters the new task
calls `box.f(box.context, box.args)` and stays `export(.c)`, so it never needs
ambient context of its own. Named functions coerce into that ABI without a
thunk:

- A context-inheriting function already has a hidden context pointer in its
  calling convention, so semantic analysis reinterprets it as the explicit
  snapshot argument — a type-level bitcast.
- A context-free function gets a compiler-generated entry that ignores the
  snapshot and forwards the rest.

A bare annotation that *lies* about the requirement still fails, and now says so
usefully: `const f: fn() u8 = usesContext` reports that the function cannot
coerce to a context-free type and names the alternatives — spawn it through
`Io.async`/`Io.concurrent`, or take the capability as a parameter — instead of
pointing at a type mismatch. Raw thread entry points remain context-free and keep
rejecting transitive context use with `A3051`.

```ara
fn usesContext(x: u8) u8 {
    _ = context;
    return x;
}

var fut = io.concurrent(u8, u8, usesContext, 1) catch {
    return 1;
};
if (fut.await() != 1) {
    return 2;
}
```

### Evented backends, suspending locks, and queues that return what you sent

A network service needs thousands of idle sockets without thousands of OS
threads. The capability model above already made that expressible; what landed
is the runtime that makes it scale, with no change to the calling convention:

- `EventedIo` drives the host's own notification backend — `epoll` on Linux,
  `kqueue` on macOS and BSD, IOCP on Windows, a portable `poll` fallback
  elsewhere. The cooperative runqueue still owns task progress; registering a
  descriptor and pumping the loop waits for readiness without dedicating a
  worker, and `std.net.evented` binds sockets to that loop.
- Blocking-by-nature work — DNS, file reads, process waits — goes through a
  `WorkerPool`, so the evented lane stays responsive instead of pretending a
  syscall is a coroutine.
- `AsyncMutex` is executor-aware: a contended `lock` can pump a bound
  `EventedIo` rather than pin a thread on an OS mutex. Fairness is FIFO-ish,
  there is no poisoning, and guards stay lane-local unless a backend explicitly
  permits a cross-thread unlock. Blocking OS locks remain separately named.
- `Queue(T: type<Send>)` consumes `move value`, and every unsuccessful primary
  send hands ownership back in `SendResult(T)` rather than swallowing the
  element. Close and `deinit` run a typed drop trampoline, so unread resource
  elements are destroyed exactly once.

Because all three executors — inline, threaded, evented — implement the same
`Io` capability, one conformance script runs the same async, queue, and task-group
program across all of them, and a backend that diverges fails there rather than in
production.

### What effects add here

The concurrency discipline is reinforced by the effect system above. A function can require `no_block` so it cannot stall an event loop; `no_async` keeps a callback on one lane; `atomic` marks shared-memory access explicitly. The compiler then rejects a blocking call from an async path, the same way it rejects an allocation from a real-time region — at compile time, not in production.

The model is explicit about *what* runs where, without making every function declare *how*.

## Compile-time execution is hermetic by construction

Compile-time evaluation is where metaprogramming stops being a separate language. Ara runs ordinary functions during compilation, but under constraints that make the results trustworthy: pure, bounded, and deterministic.

The most important compile-time operation is producing types. A generic container is an ordinary function from compile-time values to a type:

```ara
pub fn Ring(comptime T: type, comptime capacity: usize) type {
    return struct {
        items: [capacity]T,
        head: usize,
        len: usize,
        // ...
    };
}
```

There is no macro processor and no template syntax to learn. The same functions, the same errors, and the same tooling apply.

`comptime` bodies are `@effects(pure)`: no I/O, no environment, no time, no entropy, no ambient authority. That is not a restriction for its own sake — it is what makes compile-time results *defensible*, and it is where the effect system stops being decorative. A constant that depends on the clock is not a constant, and a build that reads the network is not reproducible. The result can also feed the optimizer: a value the compiler can compute is a value it can fold into the program.

### The interpreter, classified and bounded

The evaluator makes its guarantees explicit rather than incidental. Every typed-MIR instruction has a compile-time classification — deterministically supported, supported only for compile-time-owned places, forbidden ambient effect, or a not-yet-implemented deterministic operation — and the compiler refuses to build if a new instruction is added without a classification. The distinctions surface as distinct diagnostics: `A3040` for a forbidden effect (I/O, C calls, runtime addresses, atomics), `A3042` for a value that is not known, `A3052` for a deterministic operation that is not implemented yet, and `A3041` for an exhausted budget.

Budgets are cumulative and specific: instructions, live call frames, total calls, allocated bytes, and allocated objects. Cumulative accounting is the point — a loop that allocates and discards temporaries still has to end. Exceeding a budget is a clean diagnostic, not a hang, and the error can show the evaluation trace rather than a stack dump. The same evaluator handles aggregates, arrays, optionals, error unions, tagged unions, comptime-backed slices, floats, checked casts, and bit intrinsics, and a pointer argument or return into a caller’s storage keeps resolving while the callee runs, without ever becoming a host address.

Text and types participate too, which is what lets reflection-driven code work on real programs rather than on integers. `str`, `char`, and owned `bytes` evaluate and take part in result caching: a string literal lowers to synthetic read-only data and the interpreter materializes it onto the comptime stack, so slicing a compile-time string needs no host address that could escape into a runtime `String`. A structural `type` value produced by a type factory is encoded under a versioned cache schema and re-interned on the way out, so the round trip yields *the same* canonical type identity rather than a structurally equal duplicate — the difference between one cached instantiation and two generic bodies.

The refusals are as explicit as the support list. Bulk memory intrinsics, dynamic and virtual dispatch, and C bit-field forms are a named `A3052` ("not implemented yet") rather than a silently divergent result, because an evaluator that quietly returns the wrong thing is worse than one that says it cannot.

### Cache-safe, and actually cached

Because a pure query depends only on its semantic inputs, its result is content-addressable, and the interpreter’s hermetic cache keys are the hash of the function identity, canonical argument values, target, profile, resource limits, declared input digests, and compiler schema. A changed target, budget, or compiler version *misses* rather than silently reusing a stale value, and a same-key recursive query is reported as a cycle instead of looping. Results that contain a frame-relative place or an opaque type handle are refused rather than approximated, and entries written by an older interpreter schema are never reinterpreted. `pure` is what makes the cache sound.

Things that genuinely need external inputs are explicit. Embedded files and declared build inputs are named, participate in cache identity, and are the only way compile-time code sees data it did not construct:

```ara
const schema = @embedFile("schema/protocol.json");
const Table = buildParserTable(schema); // evaluated once, cached
```

No hidden glob, no undeclared file read. If a compile-time computation depends on a file, that file is an input the build can account for.

Caching like this is only worth having if a real compile reaches it. The session
owns one hermetic cache, feeds the target, the profile, and the digests of every
declared and embedded input into each query, and records a hit at the comptime
call site rather than only inside the evaluator — so a second `@embedFile`-driven
table in the same build is computed once. Speculative analysis in the language
server deliberately leaves that cache unset: an editor re-running a query against
an unsaved buffer must not publish a result the command-line build would produce,
and warm reuse is reported by cache statistics rather than assumed.

Declarations that compile-time code *creates* stay traceable. A
`comptime generate { … }` block injects bindings into the enclosing scope, and
those bindings carry the source span of the generate site, so hover, goto, and
documentation map a generated declaration back to where it was asked for instead
of inventing a second address space for it.

### Reflection intrinsics that fold

Type-directed code needs to ask a type what it is and have the answer *at compile time*. A set of reflection intrinsics makes that possible, and each one is built to fold so generic code prunes the wrong arms before resolution rather than at run time.

`reflect.kind(T)` returns a string (`"integer"`, `"struct"`, `"enum"`, …), and `comptime if` folds equality and inequality over two compile-time byte strings — so a kind test is a compile-time branch, pruned before name and type resolution:

```ara
fn describe(comptime T: type) u8 {
    comptime if (reflect.kind(T) == "struct") return 1;
    comptime if (reflect.kind(T) == "enum") return 2;
    return 0;
}
```

The same fold covers a `comptime const` bound from a query, so a fact can be named once and reused.

`@TypeOf(expr)` yields an expression’s type as a compile-time value, usable as an explicit generic type argument and in a `comptime const` binding inside a `comptime for` — which is what lets a reflection walk ask a field for its own type:

```ara
fn fieldKinds(value: V: type) usize {
    var total: usize = 0;
    comptime for (reflect.fields(V)) |field| {
        comptime const FT = @TypeOf(@field(value, field.name));
        comptime if (reflect.kind(FT) == "integer") total = total + 1;
    }
    return total;
}
```

A `@field` whose name is written statically also infers directly, so `render(@field(value, "x"))` binds the callee's type parameter.

For enums and tagged unions, `@activeTag`, `@tagName`, and `@payload` read the active case of a generic value:

```ara
const Shape = union(enum) { circle: f64, square: i32, empty };

fn label(s: Shape) []const u8 { return @tagName(s); }         // "circle"
fn tag(s: Shape) usize { return @activeTag(s); }              // 0
fn square(s: Shape) i32 { return @payload(s, "square"); }     // the i32
```

`@activeTag` also answers for `?T` (`null` is `0`) and `E!T` (success is `0`), and `@tagName` folds a comptime-known enum value to its case name. `@payload` is a checked precondition: the caller establishes the active case with `@activeTag`; a different active case traps rather than reading the wrong storage.

`reflect.signed(T)` is a foldable `bool` — which matters because `i64` and `u64` have the same kind and name length, so an integer renderer that only had the bit pattern had to guess from the sign bit, and rendered a `u64` above `2^63` as negative. With the query, dispatch is exact:

```ara
comptime if (reflect.signed(T)) {
    return renderSigned(sink, value as i128);
}
comptime if (!reflect.signed(T)) {
    return renderU128(sink, value as u128);
}
```

`reflect.byte_slice(T)` answers the analogous question for slices, so the renderer stops guessing a byte slice from its two-word size. And a `comptime` string is iterable: `comptime for (tpl)` — over a string literal, a `comptime` string parameter, or a `comptime const` — walks the bytes, and `comptime for (tpl[a..b])` walks a range. That is the primitive a compile-time template check needs.

### What the standard library does with them

`std.text.render` dispatches on `reflect.kind`, `reflect.signed`, and `reflect.byte_slice`, names enums with `@tagName`, tagged unions with `@activeTag` plus `@payload`, and structs field by field with `@TypeOf`:

```ara
_ = render.renderBuf(buf[0..], Point { .x = 1, .y = 2 });
// "Point { x: 1, y: 2 }"
_ = render.renderBuf(buf[0..], Shape { .circle = 1.5 });
// "circle: 1.5"
```

The reflection walk recurses: a `comptime for` over a concrete reflection descriptor slice is expanded before generic inference, so the dynamically named `@field(value, field.name)` becomes the static `@field(value, "x")` the inference path handles, and the render call recurses through a nested struct, enum, or tagged union. A depth marker bounds self-reference.

The template engine has the checked entry point too:

```ara
const Request = struct { method: []const u8, status: u64 };
template.validate("{method} {status}", Request);   // compiles
template.validate("{nope} {status}", Request);     // A3043, span on `nope`
```

The compiler parses the template and checks it against the argument struct, so an unknown field, a positional placeholder out of range, an unused field, a malformed brace, or a spec/type mismatch is a compile error whose primary span is the placeholder and whose secondary span is the argument. Automatic rendering and checked templates are the same small set of ideas as the rest of the language: a query is a value, a branch that folds is a branch that disappears, and a check the compiler can run is a check you cannot forget.

### Adopted across the library

A reflection engine is only as good as the code that stops hand-rolling what it
can answer. Applying these intrinsics across the standard library, the platform
packages, and the runtime removed three families of mechanical code:

- **Wire text is a `Format` override, not a printer per type.** Types whose
  useful rendering is not the structural default — UUID, URL, query maps,
  IPv4/IPv6, socket addresses, flattened TOML tables — implement
  `text.render.Format`, and `{}`, record rendering, and every sink discover the
  override through `reflect.implements`. The same canonical bytes come out of
  `format` into a buffer as come out of the template engine.
- **Case names come from `@tagName`.** Where the user-facing spelling *is* the
  case name, `.normal => "normal"` switches are gone: build dependency kinds,
  HTTP/2 error codes, host kinds, metric kinds, lifecycle reasons, SQLite column
  and step names, Redis reply tags, POSIX errno names, and Linux syscall ABI
  labels all derive. Labels that deliberately differ from the case name — `"INFO"`,
  `"GET"`, month names, SOCKS phrases — stay explicit on purpose, because the
  mismatch is the API.
- **Serialization is structural.** `json.stringifyTyped` and `cbor.encodeTyped`
  walk aggregates with the same queries the renderer uses: structs become objects
  in source field order, enums become `@tagName` strings, optionals become `null`
  or the payload, tagged unions become a `{"tag", "payload"}` pair. The decode
  side of an enum works the same way — `@enumFromInt(tag)` builds a value from its
  discriminant, and `std.meta.enums.enumFromName`/`enumFromInt` walk
  `reflect.enum_cases` to return a checked `?E` from wire text.

The testing layer eats the same dogfood: a failing `expectEqual`,
`expectEqualSlices`, or `expectErr` prints a structural rendering of both sides
rather than a type name, and the legacy `Formatter`-slice constructors left the
public surface in favor of `text.template.Arg` and the destination entry points.

Two limits are honest. A bare tagged union cannot yet carry `impl Format`
directly — the compiler's interface witnesses are struct-only — so an address
type wraps its tag in a one-field struct and attaches the implementation there.
And full structural `parseTyped` for aggregates is still ahead of the encode
side; what landed is the construction path enums need, which is stable.



## Why one model holds together

Uniformity is a feature you feel over time. When types, constraints, and generic types are all values, tooling has one model to understand — hover, completion, go-to-definition, and documentation all work the same way. Identities are stable (`ContainerId`, `DefId`, `TypeId`, `InstantiationId`), so an incremental compiler and language server can key on identity rather than on spelling. Sums are checked to exhaustion instead of defaulting, what a function may do is inferred and enforced transitively, tasks are scoped values in the same call graph as everything else, and compile-time results are pure enough to cache safely. And there is exactly one way to write a container, which means reading unfamiliar Ara does not require guessing which of five abstraction mechanisms the author chose.

## Further reading

- 📖 [Generics and Inheritance](/docs/guide/generics-and-inheritance) · [Interfaces](/docs/guide/interfaces) · [Pattern Matching](/docs/guide/pattern-matching) · [Errors and Cleanup](/docs/guide/errors-and-cleanup) · [C Interop](/docs/guide/c-interop) · [Standard Library](/docs/guide/standard-library)
- ⚙️ [Language Reference — Effects](/docs/language-reference/effects) · [Concurrency Safety](/docs/language-reference/concurrency-safety)
- 🖨 [Formatting and Structured Logging](/blog/tooling-and-docs)
- 💻 [Contribute on GitHub](https://github.com/SOG-web/araba)
