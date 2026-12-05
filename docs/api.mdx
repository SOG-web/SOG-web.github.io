---
title: Std library
description: Orientation to std, runtime, and packages, how a program starts, and where allocators come from.
sidebar:
  label: Std library
  icon: code
  order: 1
---

Ara ships three libraries, plus a generated index of every declaration. This page says what each is for, shows how a program starts, and points you to the right place.

## std, runtime, packages

- **`std`** is the standard library: collections, text, math, files, networking, time, and more. Most of it is portable code you pick from; each module is imported by path, such as `@import("std.mem.bytes")`.
- **`runtime`** is the layer that starts a hosted program and gives it a console, clock, heap, and threads. The toolchain injects it, like `std`. Freestanding programs skip it.
- **Packages** are optional libraries for the operating system (`posix`, `linux`, `macos`, `win32`) and for databases (`sqlite`, `pg`, `redis`). You list them in `araba.aon`.

## How a program starts

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    process.print("hello\n");
    return 0;
}
```

The compiler wraps `main`: it builds a `process.App` (your heap, console, clock, files, and so on), calls `main`, then runs shutdown hooks. The `u8` you return becomes the process *exit code*: `0` means success, anything else means failure. Write `fn main() u8` instead and you get no `App`; that suits freestanding code. [Process & App](/docs/api/runtime/process) explains all of this from zero.

## Where allocators come from

An *allocator* is the value that hands out heap memory. Ara never allocates behind your back: a function that needs memory takes an allocator as a parameter, and you free what you get.

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    const buffer = app.allocator.alloc(u8, 16) catch return 1;
    defer app.allocator.free(u8, buffer);
    buffer[0] = 7;
    return buffer[0];
}
```

Exits `7`. `app.allocator` (also `process.allocator()` anywhere in the program) is the default heap. Other allocators, such as arenas and fixed buffers, live in `std.mem`; see [Memory & allocators](/docs/api/std/memory).

## Map

<CardGroup cols={2}>
  <Card title="Standard library" href="/docs/api/std" icon="library">
    Memory, collections, text, I/O, files, networking, time, crypto, sync, CLI, math, logging.
  </Card>
  <Card title="Runtime" href="/docs/api/runtime" icon="cpu">
    Process and App, async, streams, paths, metrics, lifecycle, panic.
  </Card>
  <Card title="Packages" href="/docs/api/packages" icon="package">
    Platform wrappers and the sqlite, pg, and redis database clients.
  </Card>
  <Card title="Generated reference" href="/docs/api/generated" icon="file-code">
    Every declaration and signature, produced from the source by `araba doc`.
  </Card>
</CardGroup>

| I want to... | Go to |
| --- | --- |
| print, read arguments, set an exit code | [Process & App](/docs/api/runtime/process) |
| allocate memory | [Memory & allocators](/docs/api/std/memory) |
| read and write files | [Filesystem](/docs/api/std/fs) |
| run work on threads | [Async & concurrency](/docs/api/runtime/async) |
| store data in SQL | [Databases](/docs/api/packages/databases) |
| look up an exact signature | [Generated reference](/docs/api/generated) |

## How to read these pages

Each curated page gives a one-sentence purpose, a first example, the key functions with whether they can fail and who owns the memory, then patterns and pitfalls. A status pill comes from the capability registry; see [Status](/docs/status). The generated pages are complete but terse; the curated pages explain.

New to the language? The [guide](/docs/guide/standard-library) has a narrative tour of the standard library.
