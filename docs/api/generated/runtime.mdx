---
title: "runtime"
description: "Generated API reference for runtime."
sidebar:
  label: "runtime"
---

# API Reference: `runtime`

Source: `lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

The Ara hosted runtime package.

`runtime` is bundled with `araba` and auto-injected as a dependency into
every package, exactly like `std` (`compiler/package/loader.zig` adds both
aliases before module resolution). It is deliberately *not* general-purpose
library code: `std` holds portable, pick-and-choose modules, while `runtime`
holds the hosted-execution boundary that a running program depends on
structurally. A freestanding or embedded program can ignore `runtime`
entirely and choose only the `std` modules it wants.

## The ambient `process.App` and `context`

The compiler synthesizes a C-ABI `main` for every hosted program
(`compiler/mir`'s `buildHostedMain`). Before calling user code it allocates
one `process.App`, calls `App.startup()` to install the default
capabilities, and — when the user declares `fn main(app: *process.App) u8` —
passes that `App` in. The `App` fields are the only mutable capability
authority in the process.

Every ordinary Ara function additionally receives a hidden, read-only
`context: *const process.App` that is threaded automatically through direct,
virtual, and `dyn` calls and through resource `drop`. `process.allocator()`,
`process.console()`, `process.clock()`, and the other accessors simply read
`context`; you never spell the parameter in a signature and cannot use it to
mutate the root `App`. After user `main` returns, the trampoline calls
`App.shutdown()`, which runs LIFO shutdown hooks registered with
`process.registerShutdown`, and publishes the argument vector that
`process.argc()` / `process.argPtr()` read.

## Capabilities at a glance

| Accessor                | Interface                             | Purpose                        |
| ----------------------- | ------------------------------------- | ------------------------------ |
| `process.allocator()`   | `std.mem.alloc.Allocator`             | process-wide native heap       |
| `process.console()`     | `std.io.io.Console`                   | stdout/stderr text             |
| `process.clock()`       | `std.time.clock.Clock`                | wall + monotonic time, sleep   |
| `process.random()`      | `std.crypto.random.Random`            | OS-entropy-seeded PRNG         |
| `process.environment()` | `std.os.environment.Environment`      | env vars, cwd, chdir           |
| `process.fs()`          | `std.fs.fs.Fs`                        | OS filesystem access           |
| `process.spawner()`     | `std.os.process_spawn.ProcessSpawner` | child processes                |
| `process.io()`          | `std.sync.concurrency.Io`             | structured async executor      |
| `process.logger()`      | `std.log.log.Logger`                  | leveled stderr logging         |

## Ownership and runtime rules

- Functions allocate only when handed an explicit
`*const dyn Allocator`, or when they read the ambient allocator from
`context`. There is no hidden global mutable state here beyond `App`
itself and the panic hook.
- `--freestanding` compiles skip the trampoline, the `App`, and the argument
globals entirely. Freestanding programs supply their own C ABI entry point
and cannot use ambient capabilities.
- The hosted runtime is POSIX-first. Windows/musl differences are confined
to the `araba_runtime` C module (thread spawn, process spawn, entropy
seeding, the unwinder); everything else imports system headers directly.

## Complete example

```ara
const process = @import("runtime.process");

fn main(app: *process.App) u8 {
process.print("hello from the runtime\n");
return 0;
}
```

Prints `hello from the runtime` to stdout and exits with status `0`.

## Submodules

These are re-exported root containers, so `@import("runtime")` exposes them
by name:

- `process` — `App`, capability accessors, args/env, `Command`, shutdown hooks.
- `panic` — structured panic reporting, hooks, and best-effort backtraces.
- `async` — futures and task groups over the ambient `Io` executor.
- `lifecycle` — flag-only SIGINT/SIGTERM/SIGHUP service helpers.
- `metrics` — allocator-explicit counters and gauges.
- `streams` — `io.Reader`/`io.Writer` over fds 0/1/2.
- `paths` — XDG/OS config, cache, data, and executable paths.

---

## Submodules

- [`runtime.async`](/docs/api/generated/runtime/async)
- [`runtime.lifecycle`](/docs/api/generated/runtime/lifecycle)
- [`runtime.metrics`](/docs/api/generated/runtime/metrics)
- [`runtime.panic`](/docs/api/generated/runtime/panic)
- [`runtime.paths`](/docs/api/generated/runtime/paths)
- [`runtime.process`](/docs/api/generated/runtime/process)
- [`runtime.streams`](/docs/api/generated/runtime/streams)

