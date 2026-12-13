---
title: Tooling
description: Testing assertions and allocator doubles, benchmarks, heaps and other data structures, compression and archives, object pools, random numbers, the event bus, and the line editor.
sidebar:
  label: Tooling
  icon: wrench
  order: 15
---

The modules on this page help you write, test, and ship Ara programs rather than hold
application data. They have little in common except that each is small and
self-contained: testing and benchmarks, a few extra data structures, compression,
an object pool, pseudo-random numbers, a publish and subscribe bus, and an
interactive line editor.

Build graphs, versions, and flag parsing are on the [Meta & build](/docs/api/std/meta)
page.

## When to reach for it

| You need | Use |
| --- | --- |
| Assertions inside a `test "name" { }` block | `std.testing.testing` |
| Make an allocation fail, or check that nothing leaked | `FailingAllocator`, `TrackingAllocator`, `FailAfterAllocator` |
| Prove every OOM path cleans up | `checkAllAllocationFailures` (fail the 1st, 2nd, ... allocation until the body succeeds) |
| Feed bytes to code under test without files | `MockReader`, `MockWriter` (in-memory `io.Reader`/`Writer` doubles) |
| Time a function over many runs | `std.testing.bench` |
| A priority heap, bloom filter, ordered string set, state machine, or 2-D index | `std.datatypes` |
| Shrink bytes with zlib, gzip, zstd, brotli, or lzma | `std.compress.compress` |
| Pack one file into a tar or zip in memory | `std.compress.archive` |
| Reuse many same-sized objects without allocating each time | `std.pool` |
| Reproducible random numbers for simulations and tests | `std.rand` |
| Let one part of a program announce events to others | `std.eventbus` |
| Read a typed line with editing and history | `std.readline` |
| Random bytes for keys, tokens, or passwords | [`std.crypto`](/docs/api/std/crypto), not `std.rand` |
| The general-purpose containers | [`std.collections`](/docs/api/std/collections) |

## Import

```ara
const testing = @import("std.testing");
const bench = @import("std.testing.bench");
const heap = @import("std.collections.priority_queue");
const compress = @import("std.compress");
const archive = @import("std.compress.archive");
const pool = @import("std.collections.pool");
const rand = @import("std.rand");
const eventbus = @import("std.eventbus");
const readline = @import("std.readline");
```

## A first example

This program asserts with `std.testing`, compresses and decompresses a buffer, and
pushes and pops a min-heap. It exits with `0` when every step works.

```ara
const testing = @import("std.testing");
const compress = @import("std.compress");
const heap_mod = @import("std.collections.priority_queue");
const alloc = @import("std.mem.alloc");
const str = @import("std.text.str");

fn main() u8 {
    testing.expect(1 + 1 == 2);

    const data: []const u8 = "hello hello hello";
    var compressed: [64]u8 = [0];
    const packed_len = compress.compress(compressed[0..], data) catch return 3;

    var restored: [64]u8 = [0];
    const restored_len = compress.uncompress(restored[0..], compressed[0..packed_len]) catch return 4;
    if (!str.eql(restored[0..restored_len], data)) return 5;

    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;
    var queue = heap_mod.MinHeapI64.new(allocator);
    defer queue.deinit();
    queue.push(3) catch return 6;
    queue.push(1) catch return 7;
    if ((queue.pop() orelse 0) != 1) return 8;
    return 0;
}
```

`compress` and `uncompress` work in fixed buffers you supply: the output must be big
enough, or they return an error.

## Key types and functions

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `testing.expect(ok)` | Stop the test unless `ok` | exits the process with status 1 | no |
| `testing.expectEqual(T, expected, actual)`, `expectEqualSlices(T, a, b)`, `expectErr(E, T, value)` | Compare values, slices, or confirm an error | same | no |
| `testing.must(value)`, `mustSome(value)` | Unwrap an error union or an optional, or fail with the call site | same | no |
| `testing.FailingAllocator {}` | An allocator whose every request returns `OutOfMemory` | no | no |
| `testing.FailAfterAllocator` / `failingAfterAllocator(parent, n)` | Fails the (n+1)-th allocation request; counts requests so harness runs can assert no leaks | no | no |
| `testing.checkAllAllocationFailures(parent, body)` | Runs `body` at every fail point until it succeeds; fails on leaks or non-OOM errors | no (fails the test process) | no |
| `testing.MockReader` / `mockReader(data)` | Serves bytes then EOF; `fail_on_call` injects `error.Failed`; `remaining()`, `reset()` | `StreamError.Failed` when injected | no |
| `testing.MockWriter` / `mockWriter(storage)` | Appends to caller storage; `max_per_write` forces short writes; overflow fails loudly | `StreamError.Failed` on overflow/injection | no |
| `testing.expectGolden(golden, actual)` | Byte-exact text comparison reporting the first differing offset | no (fails the test process) | no |
| `testing.trackingAllocator(parent)` | Wrap an allocator and count live allocations | no | the parent is borrowed |
| `testing.outstanding(&t)`, `expectNoLeak(&t)` | Count, or fail if any allocation is unfreed | `expectNoLeak` exits with 1 | no |
| `bench.measure(clock, name, warmup, iters, body)` | Run `body` after warmup runs and time the batch | no | no; returns a `Result` |
| `bench.stats(result)`, `sampleStats(clock, warmup, iters, body)` | Mean from a batch; or min, max, median, p90, p99, and spread from per-run samples (at most 1024) | no | no |
| `bench.nsPerOp`, `opsPerSec`, `formatResult`, `formatStats` | Rates and text reports into your buffer | `null` if the buffer is small | no |
| `bench.measureAllocations(parent, name, body)`, `bench.formatAllocations(dest, stats)` | Allocations/frees/bytes/peak for one run through a `TrackingAllocator`, formatted into your buffer | `null` if the buffer is small | no |
| `heap.Heap(T).new(allocator, compare)` | Binary heap: `push`, `pop`, `peek`, `count`, `clear`, `deinit` | `push`: `AllocError` | call `deinit` |
| `heap.MinHeapI64`, `MaxHeapI64`, `MinHeapString`, `MaxHeapString` | Ready-made heaps | same | call `deinit` |
| `bloom_filter.BloomFilter.init(allocator, bits, hashes)` | Set membership with possible false positives: `add`, `contains`, `estimatedCount` | `BloomError` | call `deinit` |
| `bstree.BstSet.new(allocator)` | Ordered set of strings: `insert`, `contains`, `remove`, `min`, `max`, `iterator` | `insert`: `AllocError` | call `deinit` |
| `fsm.StateMachine.new(allocator, initial)` | Integer state machine: `addTransition`, `fire`, `current`, `reset` | `addTransition`: `AllocError` | call `deinit` |
| `quadtree.Quadtree` | 2-D point index: `insert`, `queryRect`, `queryCount`, `queryAlloc` | `insert`: `AllocError` | call `deinit` |
| `compress.compress`, `uncompress`, `gzipCompress`, `gzipUncompress`, `zstdCompress`, `zstdDecompress`, `brotliCompress`, `brotliDecompress`, `lzmaCompress`, `lzmaDecompress` | One-shot codecs into a fixed buffer, with `*Bound` helpers for the worst-case output size | `CompressError` | no |
| `compress.deflateRaw`, `inflateRaw`, `Deflater`, `Inflater` | Raw DEFLATE, in one call or as a stream | `CompressError`, `CodecError` | streams own heap state; call `deinit` |
| `compress.GzipWriter`, `compress.GzipReader` | Streaming gzip over any `io.Writer`/`io.Reader` (single-member) | `CodecError` at init, `StreamError` mid-stream | caller scratch buffers |
| `compress.ZstdWriter`, `compress.ZstdReader` | Streaming zstd frames (C stream contexts) over any writer/reader | `CodecError` at init, `StreamError` mid-stream | caller scratch buffers |
| `compress.BrotliWriter`, `compress.BrotliReader` | Streaming brotli over any writer/reader | `CodecError` at init, `StreamError` mid-stream | caller scratch buffers |
| `tar.StreamWriter`, `tar.StreamIterator` | Streaming tar out/in over `io.Writer`/`io.Reader`; entry data read through the iterator, unread data skipped by `next()` | `StreamError` / `tar.Error` | bounded internal buffers |
| `zip.StreamWriter`, `zip.StreamReader` | Streaming zip: local headers + data descriptors out, sequential local-header iteration in (Store/Deflate, CRC verified at entry end) | `StreamError` / `zip.Error` | metadata retained in your allocator until `finish` |
| `archive.writeTar`, `readTarFirst`, `writeZip`, `readZipFirst` | One-file tar or zip in memory | `null`, or `archive.Error` | no |
| `Pool(T).new(allocator, capacity, create_fn)` | Fixed-capacity pool: `acquire`, `acquireInit`, `release`, `count`, `freeCount`, `isFull` | `new`: `AllocError`; `acquire`: `null` when full | one block; drop-managed |
| `SplitMix64`, `Pcg64`, `Pcg32`, `Sfc64`, `Sfc32`, `ChaCha8`, `ChaCha12`, `ChaCha20`, `xoshiro.Xoshiro256` | Seedable generators: `init(seed)`, `next()`, `fork()` | no | no |
| `rand.uintLessThan`, `uintAtMost`, `intRange`, `float01`, `floatRange`, `boolWeighted`, `weightedIndex`, `shuffle` | Sampling helpers over any generator | no | no |
| `EventBus.new(allocator)` | `subscribe`, `unsubscribe`, `publish`, `hasSubscriber`, `subscriberCount`, `clear` | `subscribe`: `AllocError` | call `deinit` |
| `readline.readLine(allocator, prompt, dest, history_size)` | Read one edited line from a terminal, or a plain line from a pipe | `ReadError` | no; the editor allocates internally |
| `readline.Editor` | The line-editing state machine behind it, fed byte by byte | `OutOfMemory` | call `deinit` |

## Common patterns

### Tests and leak checks

A *test* is a block named in a source file and run with `araba test <file.ara>`. A
failing `expect` prints the message with its file, line, and column, then ends the
process with status 1; the runner blames the test that was running.

`testing.must(value)` unwraps an error union and `testing.mustSome(value)` unwraps an
optional, so a test reads `const n = testing.must(parse("42"));` instead of a nested
`catch`. `FailingAllocator` makes every allocation fail so you can exercise your
out-of-memory path. `TrackingAllocator` counts allocations and frees; checking is
opt-in, so wrap the allocator you pass to the code under test and call `expectNoLeak`
before the test returns.

```ara
const testing = @import("std.testing");
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");

test "a list frees what it allocates" {
    var gpa = alloc.SmpAllocator {};
    var tracked = testing.trackingAllocator(&gpa);
    const allocator: *const dyn alloc.Allocator = &tracked;

    var list = array_list.ArrayList(i32).new(allocator);
    list.append(1) catch {
        testing.expect(false);
        return;
    };
    list.deinit();
    testing.expectNoLeak(&tracked);
}
```

The tracker borrows its parent: the parent must outlive the tracker and every
allocation freed through it. Use `alloc.defaultAllocator()` for a process-lived parent.

### Benchmarks

`measure` runs the body a number of warmup times, discarded, then times the batch with
the monotonic clock, so a change to the system clock cannot skew it. The body is a
function pointer with no arguments.

```ara
const bench = @import("std.testing.bench");
const clocks = @import("std.time.clock");

var accumulator: u64 = 0;

fn work() void {
    var i: u64 = 0;
    while (i < 100) {
        accumulator = accumulator + i;
        i = i + 1;
    }
}

fn main() u8 {
    var wall = clocks.SystemClock {};
    const clock: *const dyn clocks.Clock = &wall;
    const body: *const fn() void = &work;

    const result = bench.measure(clock, "work", 2, 50, body);
    if (result.iterations != 50) return 1;
    if (result.nanos < 0) return 2;
    return 0;
}
```

`araba bench <file.ara>` runs the benchmarks declared in a file. A `Result` keeps only
the batch total, so `stats(result)` reports the mean in every field; use `sampleStats`
when the spread between runs matters.

### Compression and archives

`std.compress.compress` has one-shot functions for zlib (`compress` and `uncompress`),
gzip, zstd, brotli, and lzma. Each takes an output slice and an input slice and
returns how many bytes it wrote. The `*Bound` helpers (for example `compressBound`)
give the largest possible output for a given input size, so you can size the buffer.
`CompressError` distinguishes an output buffer that is too small, corrupt input, and a
native codec that is unavailable; the generated reference lists the exact cases.

`Deflater` and `Inflater` handle streams. They own heap memory, so call `deinit` even
after `finish`. On top of them (and the zstd/brotli C streams) sit streaming
`io.Writer`/`io.Reader` adapters — `GzipWriter`/`GzipReader`, `ZstdWriter`/`ZstdReader`,
`BrotliWriter`/`BrotliReader` — and streaming archive support: `tar.StreamWriter`/
`tar.StreamIterator` and `zip.StreamWriter`/`zip.StreamReader` move bounded memory
no matter the archive size, unlike the buffer-only forms.

`std.compress.archive` is a small in-memory wrapper over vendored libarchive:

| API | Contract |
| --- | --- |
| `Error` | `Invalid`, `BufferTooSmall`, `Unsupported` |
| `Entry` | Borrowed `{ name, data }` pointing into your output buffers |
| `writeTar(dest, name, data)` | `?usize`: a one-file ustar archive, or `null` when `dest` is too small |
| `readTarFirst(archive, name_out, data_out)` | `Error!Entry`: the first regular file and its bytes |
| `writeZip(dest, name, data)` | `?usize`: a one-entry store zip |
| `readZipFirst(archive, name_out, data_out)` | `Error!Entry`: the first store entry |

The returned `Entry` borrows `name_out` and `data_out`. It allocates nothing and owns
nothing. `archive.tar` and `archive.zip` re-export the lower-level store-only helpers.
This is not a multi-entry streaming archive writer.

### Data structures

`std.datatypes` has structures beyond the core collections. Each takes an allocator
and is released with `deinit`.

- **Heap.** `Heap(T).new(allocator, compare)` orders by a `compare(*const T, *const T)
  bool` function that says whether the first argument comes out first. `MinHeapI64`
  and its siblings fix the type and order.
- **Bloom filter.** `add` and `contains` over byte keys, using a fixed number of bits.
  `contains` can say yes for a key that was never added (a *false positive*), but never
  says no for one that was.
- **Ordered string set.** `BstSet` keeps strings in sorted order and iterates them
  smallest first.
- **State machine.** `StateMachine` maps a current integer state and an event to the
  next state. `fire(event)` returns the new state, or `null` when no transition is
  defined.
- **Quadtree.** A 2-D point index for "which points lie inside this rectangle".

### Random numbers

Every generator is seedable: the same seed gives the same sequence on every run and
platform, which suits simulations, sampling, shuffling, and tests. `fork()` copies the
current state so the copy continues the same stream independently.

```ara
const rand = @import("std.rand");

fn main() u8 {
    var rng = rand.SplitMix64.init(42);
    const first = rng.next();
    const second = rng.next();
    if (first == second) return 1;
    var forked = rng.fork();
    _ = forked.next();
    return 0;
}
```

The helpers (`uintLessThan`, `intRange`, `float01`, `shuffle`, and the rest) take a
`*dyn Rng`, which every generator implements. `uintLessThan` is unbiased: it rejects
draws that would favor small values.

:::warning[Not for secrets]
These generators are predictable. Never use them for keys, passwords, tokens, or
initialization vectors. Use [`std.crypto`](/docs/api/std/crypto), which draws from the
operating system's entropy. The one exception is `ChaCha20.initKey`: given a secret key
and a nonce it is the ChaCha20 stream cipher and is cryptographically strong. The
plain `init(seed)` form treats the seed as public.
:::

### Object pool

`Pool(T)` reserves room for a fixed number of values in one allocation. `acquire`
hands out a pointer to a free slot, and `release` returns it. This avoids a separate
allocation per object. Slots are zero-filled when the pool is created; use
`acquireInit(value)` to place a value in a slot, and run any cleanup a value needs
before you `release` it, because `release` does not drop the value.

`release` checks its handle: a pointer from another pool, a pointer into the middle of
a slot, or a second release of the same handle stops the program with a clear message.
`deinit` stops it too if any handle is still checked out.

### Event bus

`EventBus.subscribe(topic, handler)` registers a plain `fn([]const u8) void` and returns
a `Token`. `publish(topic, payload)` calls every matching handler, in the order they
subscribed, on the publishing thread, before it returns. `unsubscribe(token)` removes
one. The bus owns its subscriber table, allocated from the allocator you give `new`;
call `deinit` when you are done.

```ara
const alloc = @import("std.mem.alloc");
const eventbus = @import("std.eventbus");

var seen: usize = 0;

fn onPing(payload: []const u8) void {
    seen = seen + payload.len;
}

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    var bus = eventbus.EventBus.new(&gpa);
    defer bus.deinit();

    const token = bus.subscribe("ping", onPing) catch return 1;
    bus.publish("ping", "abc");
    if (seen != 3) return 2;

    if (!bus.unsubscribe(token)) return 3;
    bus.publish("ping", "abc");
    if (seen != 3) return 4;
    return 0;
}
```

### Line editing

`readline.readLine(allocator, prompt, dest, history_size)` reads one line into `dest`.
On a terminal it turns off the terminal's own line handling, supports arrow keys,
Home, End, Ctrl-A, Ctrl-E, Ctrl-U, Ctrl-W, Ctrl-K, and history, and restores the
terminal on every exit path. When input is not a terminal (a pipe or a file) it reads
a plain line, so the same program works in scripts. It returns `?usize`, with `null`
at end of input, and `ReadError.TooLong` if the line does not fit `dest`.

`Editor` is the state machine underneath. It never touches a terminal: you feed it
bytes with `feedByte` or `feed` and render its buffer yourself, which makes it easy to
test.

## Pitfalls

- **A failed `expect` ends the process.** It prints the location and exits with status
  1. Do not call it from code that must keep running.
- **Leak checking is opt-in.** `araba test` does not instrument allocations for you. Wrap
  the allocator and call `expectNoLeak`.
- **`std.rand` is not secret.** See the warning above.
- **`Pool.release` does not drop the value.** Release resources held by `T` first. Keep
  `T` plain data where you can.
- **The event bus stores your topic text, not a copy.** Keep the topic string alive
  while it is subscribed. A handler may subscribe or unsubscribe during a publish. A
  new subscriber is not called by the delivery already in progress, and an
  unsubscribed handler is skipped at once.
- **Nothing here is thread-safe.** `EventBus`, `Pool`, the data structures, and the
  generators perform no locking. Guard shared use with [`std.sync`](/docs/api/std/sync),
  or give each thread its own.
- **Size compression buffers.** A buffer that is too small is an error, not a
  truncated result. Use the `*Bound` helpers.
- **Bloom filters answer "maybe".** A `true` from `contains` is not proof.

## Status

<Status id="std.core" />

## Full API

The generated reference has one page per module:
[testing](/docs/api/generated/std/testing),
[datatypes](/docs/api/generated/std/datatypes),
[compress](/docs/api/generated/std/compress),
[pool](/docs/api/generated/std/pool),
[rand](/docs/api/generated/std/rand),
[eventbus](/docs/api/generated/std/eventbus), and
[readline](/docs/api/generated/std/readline).
