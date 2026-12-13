---
title: Standard Library
description: A guided map of the Ara standard library, grouped by what you want to do, with how allocators, errors, and ownership work across it.
sidebar:
  label: Overview
  icon: library
  order: 1
---

The standard library is the set of modules that ship with Ara: lists and maps,
files and sockets, text, time, threads, hashing, and more. You import only the
parts you use.

This page is a map. Find the job you want below, follow the link to that module's
page, and use the [generated reference](/docs/api/generated) when you need every
declaration.

<Status id="std.core" />

## Find a module by job

### Data and collections

| Module | Use it for |
| --- | --- |
| [Collections](/docs/api/std/collections) | Growable lists, hash maps and sets, queues, heaps, bit sets, sorted sets, iterators, slice algorithms |
| [Memory and allocators](/docs/api/std/memory) | The allocator interface and its backends, byte buffers, the C bridge |
| [Tooling](/docs/api/std/tooling) | Object pools, Bloom filters, state machines, quadtrees (under `std.collections`) |

### Files and I/O

| Module | Use it for |
| --- | --- |
| [Filesystem](/docs/api/std/fs) | Read and write files, directories, atomic updates, append-only logs, paths |
| [I/O](/docs/api/std/io) | `Reader` and `Writer` interfaces, buffered adapters, formatted printing |
| [Printing](/docs/api/std/console) | `console.log`-style printing of any value, with no format string |
| [Logging](/docs/api/std/log) | Leveled and structured log lines, JSON and test sinks, syslog |

### Text

| Module | Use it for |
| --- | --- |
| [Text](/docs/api/std/text) | Byte strings, owned strings, number conversion, Unicode, regular expressions, templates |
| [Encoding](/docs/api/std/encoding) | Hex, base64, JSON, CSV, TOML, YAML, XML, CBOR, binary integers |

### Concurrency and time

| Module | Use it for |
| --- | --- |
| [Synchronization](/docs/api/std/sync) | Atomics, locks, tasks, futures, channels |
| [Time](/docs/api/std/time) | Durations, instants, calendar dates, clocks, timers |

### Networking

| Module | Use it for |
| --- | --- |
| [Networking](/docs/api/std/net) | Sockets, DNS, TLS, HTTP, WebSocket, and other protocols |

### Security and hashing

| Module | Use it for |
| --- | --- |
| [Cryptography](/docs/api/std/crypto) | SHA-2, HMAC, authenticated encryption, signatures, secure random numbers, UUIDs |
| [Hashes](/docs/api/std/hash) | Fast non-secure checksums and hashes (CRC, xxHash, Wyhash, SipHash) |

### Math

| Module | Use it for |
| --- | --- |
| [Math](/docs/api/std/math) | Scalar functions, vectors, complex numbers, fractions, big integers |

### The system around your program

| Module | Use it for |
| --- | --- |
| [Command line](/docs/api/std/cli) | Parse flags, positionals, and subcommands; generate help |
| [OS capabilities](/docs/api/std/os) | Environment variables, child processes, signals, terminals, dynamic libraries |
| [Platform detection](/docs/api/std/platform) | Facts about the target: operating system, architecture, endianness |

### Writing and shipping programs

| Module | Use it for |
| --- | --- |
| [Debug](/docs/api/std/debug) | Assertions, `todo`, stack capture and symbol names |
| [Meta and build](/docs/api/std/meta) | The `build.ara` graph, SemVer, tokenizer, enum construction |
| [Tooling](/docs/api/std/tooling) | Tests and benchmarks, compression and archives, random generators, event bus, line editor |
| [Terminal](/docs/api/std/term) | ANSI styling and progress reporting with non-TTY fallback |

## How the library is organized

Every module is a file, and a file is a container. You import the file you need by
its path:

```ara
const hash_map = @import("std.collections.hash_map");
const fs = @import("std.fs");
```

The path names a folder and a leaf: `std.collections` is the folder, `hash_map` is
the leaf. Folders such as `std.collections` also re-export their leaves, and
`@import("std")` is a root that re-exports every folder, but those are maps, not
the usual way in. Qualified access through the root (`std.math.max`) does not work
yet, so every example in these pages imports the specific leaf.

Each page has the same sections: what the module is for, when to use something
else, the import line, a first example, the main types in a table, common patterns,
pitfalls, status, and a link to the full generated reference.

## Allocators

An *allocator* is the object that hands out memory. Ara has no hidden global
allocator. Code that needs heap memory takes an allocator as a parameter, so you
always see who allocates and who frees.

```ara
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    var list = array_list.ArrayList(u32).new(allocator);
    defer list.deinit();
    list.append(7) catch return 1;
    return 0;
}
```

Library code should accept `allocator: *const dyn alloc.Allocator` and pass it on.
Hosted application code may read the process allocator with `process.allocator()`
from the `runtime.process.App` it receives in `fn main(app: *process.App)`. A
container keeps the allocator you gave it, so the allocator must outlive the
container. See [Memory in Àrà](/docs/guide/memory) for the ownership model behind
this.

## Errors

A function that can fail returns an *error union*: a value that is either a result
or an error. You write `!T` for it (`IoError!usize`). The caller handles it with
`try` (pass the error up), `catch` (handle it here), or `orelse` for optionals.

Each module defines a small, focused error set, so you can see what can go wrong:
`alloc.AllocError`, `fs.IoError`, `io.StreamError`, `crypto.CryptoError`,
`json.JsonError`. Running out of memory is always an error value, never a crash.
A missing result is an *optional* (`?T`), not an error: `get` on a map returns
`null` when the key is absent.

See [errors and cleanup](/docs/guide/errors-and-cleanup).

## Who owns what

Plain numbers copy. A value that owns a resource, such as heap memory or an open
file, moves instead of copying, and it is released exactly once. Every page says,
for each function, whether it allocates and who frees the result. The common cases:

| Family | Cleanup |
| --- | --- |
| `ArrayList(T)`, `HashMap(V)`, `HashMapKV(K, V)`, `ArrayHashMap(V)`, `StringHashSet`, `SortedSet`, `ByteQueue` | Call `deinit` yourself, usually with `defer` |
| `OwnedArrayList(T)`, `OwnedHashMap(V)`, `OwnedStringHashSet` | Free themselves at scope exit |
| `HashSet(T)`, `Deque(T)`, `RingBuffer(T)`, `LinkedList(T)`, `PriorityQueue(T)`, `BinaryHeap` | Free themselves at scope exit |
| `std.mem.bytes.OwnedBytes`, `std.text.string.String`, `std.text.string.CString` | Free themselves at scope exit |
| `std.fs.File`, `std.net.TcpStream`, `std.net.TcpListener`, `std.net.UdpSocket` | Call `close` |
| `std.fs.OwnedFile`, `std.os.dl.DlHandle` | Close themselves when dropped |
| A slice returned by `readAllAlloc`, `stringify`, `toOwnedSlice`, `*Alloc` functions | You free it with the allocator that made it |

`pop`, `remove`, `swapRemove`, and `orderedRemove` hand the removed element to you.
`clear` drops the elements and keeps the storage. `deinit` drops the elements and
releases the storage. Copying a live container that you must `deinit` gives two
owners of one block, so move it instead.
See [moves and drops](/docs/guide/memory/moves-and-drops).

Borrowed views (`asSlice`, `getPtr`, a field of a parsed JSON value) point into
their owner and become invalid when the owner changes or is freed.

## Capabilities

Rather than reaching for a global, std passes an *interface value* for each
outside service. A function that takes the interface works against the real thing
in a program and against a fake in a test.

| Capability | Interface | Hosted implementation | Ambient accessor |
| --- | --- | --- | --- |
| Memory | `std.mem.alloc_api.Allocator` | `std.mem.smp.SmpAllocator` | `process.allocator()` |
| Console | `std.io.Console` | `OsConsole` | `process.console()` |
| Clock | `std.time.clock.Clock` | `SystemClock` | `process.clock()` |
| Random | `std.crypto.random.Random` | OS-seeded `Xoshiro256` | `process.random()` |
| Environment | `std.os.environment.Environment` | `OsEnvironment` | `process.environment()` |
| Filesystem | `std.fs.Fs` | `OsFs` | `process.fs()` |
| Child spawning | `std.os.process_spawn.ProcessSpawner` | `OsProcessSpawner` | `process.spawner()` |
| Structured concurrency | `std.sync.concurrency.Io` | `ThreadedIo` | `process.io()` |
| Logger | `std.log.Logger` | logger over the ambient console | `process.logger()` |

The allocator doubles used in tests, including allocators that fail on purpose and
allocators that track leaks, are described in
[Memory and allocators](/docs/api/std/memory) and [Tooling](/docs/api/std/tooling).

## A complete program

This program imports several modules, allocates through `SmpAllocator`, hashes some
bytes, formats a duration, and writes a leveled log line. It exits with `0`. The log
line goes to standard error.

```ara
const alloc = @import("std.mem.alloc");
const bytes = @import("std.mem.bytes");
const hash = @import("std.crypto.hash");
const time = @import("std.time");
const io = @import("std.io");
const log = @import("std.log");

fn main() u8 {
    var smp = alloc.SmpAllocator {};
    const allocator = &smp;

    var builder = bytes.BytesBuilder.new(allocator);
    defer builder.deinit();
    builder.appendBytes("build ") catch return 1;
    builder.appendU64(hash.fnv1a64("id")) catch return 2;

    const message = builder.asSlice();
    if (message.len == 0) return 3;

    const budget = time.Duration.fromSecs(2).add(time.Duration.fromMillis(500));
    if (budget.asMillis() != 2500) return 4;

    const console = io.OsConsole {};
    var logger = log.Logger.new(&console, .Info);
    logger.info("ready");
    return 0;
}
```

## Status

<Status id="std.core" />

The status pill reads the capability registry. Individual pages may name narrower
limitations, such as native-text indexing or HTTP/2 and ZIP64 coverage.

## Full API

The [generated reference](/docs/api/generated) lists every public declaration of
every module, produced from the source. These pages carry the meaning, ownership,
and pitfalls that a declaration list cannot.
