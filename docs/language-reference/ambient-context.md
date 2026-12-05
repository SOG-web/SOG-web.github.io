---
title: Ambient Context (`context`)
description: How hosted programs implicitly propagate read-only `process.App` capabilities (`context.allocator`, `context.console`, `context.clock`, `context.io`, and friends) without manual parameter threading.
sidebar:
  label: Ambient Context
  icon: layers
---

# Ambient Context (`context`)

Ara has no hidden global allocator or hidden global runtime state. Instead,
hosted programs that load `runtime.process` receive an **ambient `context`**
(`*const process.App`) that is automatically threaded by the compiler to any
function that reads `context` or transitively calls one that does.

<Status id="runtime.hosted" />

## How `context` enters scope

<Rules>
  <Rule n="R1">Whenever `runtime.process` (`App`) is present in the program's module graph, the compiler binds an immutable `context: *const process.App` in every function (including `drop fn`) that references `context`, contains a `select` statement, or transitively calls a function that needs `context`.</Rule>
  <Rule n="R2">If `main` takes `app: *process.App`, `main` receives the mutable startup bundle directly and `context` is also bound in `main`'s scope pointing at `app`. If `fn main()` takes no parameters and uses `context` (directly or transitively), the hosted entry trampoline still initializes `App` (`App.startup`), passes the hidden `context`, and runs `App.shutdown` on exit.</Rule>
  <Rule n="R3">Programs that never load `runtime.process` (including `--freestanding` builds) have no `App` and no `context` binding.</Rule>
  <Rule n="R4">Because `context` is `*const App`, ordinary callees can read capabilities (`context.allocator`, `context.clock`, ...) but cannot reassign `App` fields. Only `main(app: *process.App)` holds a mutable `*App` to swap implementations (such as installing a test console or allocator) before calling downstream code.</Rule>
</Rules>

## Available `context` fields

`context` points to [`runtime.process.App`](/docs/api/runtime/process#what-app-is), exposing these capability fields (and matching `process.<accessor>()` helpers in `runtime.process`):

| Field | Interface / Type | Role |
| --- | --- | --- |
| `context.allocator` | `*const dyn Allocator` | Hosted heap allocator (`SlabAllocatorShared` / `SmpAllocator` by default) |
| `context.console` | `*const dyn Console` | Standard output and error streams (`OsConsole`) |
| `context.clock` | `*const dyn Clock` | Wall-clock time, monotonic clock, and sleeping (`SystemClock`) |
| `context.random` | `*dyn Random` | OS-seeded PRNG (`Xoshiro256`, mutable handle) |
| `context.environment` | `*const dyn Environment` | Environment variables and working directory (`OsEnvironment`) |
| `context.fs` | `*const dyn Fs` | Filesystem operations (`OsFs`) |
| `context.spawner` | `*const dyn ProcessSpawner` | Child-process spawning (`OsProcessSpawner`) |
| `context.io` | `*const dyn Io` | Structured-concurrency executor (`ThreadedIo`) |
| `context.logger` | `*const Logger` | Leveled logger writing through `context.console` |
| `context.shutdown` | `?*ShutdownState` | Heap-allocated LIFO shutdown hook table (up to 16 hooks) |

## Propagation, concurrency, and C/comptime boundaries

<Rules>
  <Rule n="R5">**Transitive closure & interfaces:** Context propagation is computed by call-graph closure over function identities (`compiler/sema/context_abi.zig`). If one implementation of an `interface` method requires `context`, all `dyn` witnesses of that interface adopt the hidden `context` ABI parameter so dynamic dispatch stays uniform.</Rule>
  <Rule n="R6">**Default parameters:** A function parameter may default to a capability such as `allocator: *const dyn Allocator = context.allocator`. Because default expressions are evaluated at the call site, callers using that default must themselves have `context` available in scope.</Rule>
  <Rule n="R7">**Structured concurrency (`Io.async` / `Io.concurrent`):** Spawned tasks snapshot the executor from `App` at spawn time, whereas raw OS threads or `export(.c)` entries cannot receive a hidden `context` parameter.</Rule>
  <Rule n="R8">**C ABI boundary (`A3051`):** Functions marked `export(.c)` (and C-callconv function pointers) cannot inherit `context`. Any `export(.c)` function that reads `context` or transitively calls a `context`-requiring callee is rejected with **A3051**; pass required capabilities explicitly through an argument struct instead.</Rule>
  <Rule n="R9">**Compile-time evaluation (`A3040`):** `comptime` blocks and compile-time function calls cannot observe ambient runtime state.</Rule>
</Rules>

:::note[Passing `context.allocator` to generic interface methods]
Pass `context.allocator` into container constructors (such as `ArrayList(i32).new(context.allocator)`) or into helper functions taking `allocator: *const dyn alloc.Allocator`. Calling generic interface methods directly on the field expression (`context.allocator.alloc(u8, 4)`) can fail type-argument inference through `dyn` (**A3012**).
:::

## Example: reading `context` directly and as a default parameter

```ara
const process = @import("runtime.process");
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");

fn greet() void {
    context.console.print("hello from ambient context\n");
}

fn fillList(allocator: *const dyn alloc.Allocator = context.allocator) alloc.AllocError!usize {
    var list = array_list.ArrayList(i32).new(allocator);
    defer list.deinit();
    try list.append(42);
    return list.len();
}

pub fn main() u8 {
    const count = fillList() catch return 1;
    if (count != 1) return 2;
    const t = context.clock.monotonicNanos();
    if (t < 0) return 3;
    greet();
    return 0;
}
```

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3051`](/docs/language-reference/diagnostics) | `export(.c)` or C-callconv function transitively requires hosted `context` | Pass needed capabilities explicitly in an argument struct, or spawn via `Io.async` / `Io.concurrent` |
| [`A3006`](/docs/language-reference/diagnostics) | `context` referenced when `runtime.process` is not loaded (or at an unavailable call site) | Import `runtime.process` or pass capabilities explicitly |
| [`A3040`](/docs/language-reference/diagnostics) | Forbidden ambient access during `comptime` evaluation | Compute the value at runtime instead |

## Related

- [`runtime.process`](/docs/api/runtime/process)
- [Runtime lifecycle](/docs/api/runtime/lifecycle)
- [Language Surface](/docs/language-reference/surface#ambient-context)
- [Effects and Capabilities](/docs/language-reference/effects)
