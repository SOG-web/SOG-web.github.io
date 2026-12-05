---
title: Runtime
description: The hosted runtime that starts your program and gives it a console, clock, heap, files, threads, and a way to report panics.
sidebar:
  label: Runtime
  icon: cpu
  order: 1
---

The `runtime` package is the layer between your `main` and the operating system: it starts the program, hands it the capabilities it needs, and cleans up when it ends.

<Status id="runtime.hosted" />

Reach for it in any program that runs on Linux or macOS. A *freestanding* program (no operating system underneath, such as firmware) skips the runtime and supplies its own entry point.

```ara
const process = @import("runtime.process");
```

You do not add `runtime` to `araba.aon`. Like `std`, the toolchain injects it into every package.

## How it differs from `std`

| | `std` | `runtime` |
| --- | --- | --- |
| What | portable building blocks: collections, text, math, files, sockets | the hosted start-up and shutdown boundary |
| Needed by | only what you import | every hosted program, structurally |
| Works without an OS | most of it | no |

## The shape of a hosted program

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    process.print("hello from the runtime\n");
    if (app.clock.monotonicNanos() <= 0) return 1;
    return 0;
}
```

Prints one line and exits `0`. The compiler wraps your `main` in the C entry point, builds an `App`, calls your `main`, then runs shutdown. There are two entry shapes:

- `fn main() u8` is called directly. No `App` is started, so do not use hosted accessors.
- `fn main(app: *process.App) u8` gets the full start-up: argument list published, `App.startup` called, your `main`, then `App.shutdown`, and the returned `u8` becomes the exit code.

[Process & App](/docs/api/runtime/process) explains `App`, exit codes, arguments, and the environment in detail.

## Pages

| Module | What it is for | Page |
| --- | --- | --- |
| `runtime.process` | `App`, console, arguments, environment, exit codes, child processes, shutdown hooks | [Process & App](/docs/api/runtime/process) |
| `runtime.async` | run work on other threads and wait for the result | [Async & concurrency](/docs/api/runtime/async) |
| `runtime.streams` | stdin/stdout/stderr as `Reader` and `Writer`, and `readLine` | [Streams](/docs/api/runtime/streams) |
| `runtime.paths` | where config, cache, and data directories live; where the executable is | [Paths](/docs/api/runtime/paths) |
| `runtime.metrics` | counters and gauges in a registry you own | [Metrics](/docs/api/runtime/metrics) |
| `runtime.lifecycle` | react to Ctrl+C, SIGTERM, and reload signals in a service | [Lifecycle](/docs/api/runtime/lifecycle) |
| `runtime.panic` | what happens when the program must stop: message, backtrace, abort | [Panic & diagnostics](/docs/api/runtime/panic) |

The `runtime` root re-exports `process`, `panic`, `async`, `lifecycle`, `metrics`, `streams`, and `paths`. Import the leaf you need (`@import("runtime.process")`) so the declaration you read is the one you call.

## Ownership at a glance

- Functions that return copies take an explicit allocator and hand back storage you must free: `argsAlloc`, `envMap`, `cwdAlloc`, `envOwned`, `expandEnv`, metrics snapshots, command output.
- Lookups that return a view (`env`, `arg`, `homeDir`, `tempDir`, `programName`) borrow memory owned by the process. Never free those.
- `readStdin`, `writeStdout`, and `writeStderr` never allocate.

## Pitfalls

- Start-up is not available in freestanding builds. Anything that reads `context` needs a hosted `main` with an `App`.
- Target status differs: Linux x86_64 and macOS arm64 are the supported hosted targets, and macOS x86_64 is in preview. The hosted Windows runtime is not validated on a native Windows machine. The [capability registry](/docs/status) is authoritative.

## Full API

[runtime](/docs/api/generated/runtime) lists every declaration with its signature.
