---
title: Standard library tour
description: A friendly map of Ara's standard library - memory, text, collections, files and streams, encodings, compression, hashing, and concurrency - with the direct-import rule and links to the API reference.
sidebar:
  label: Standard library
---

<ChapterHeader part="Part V · Systems" minutes={18} status="std.core" needs="Calling C" needsHref="/docs/guide/c-interop" />

The standard library is the code that ships with the compiler: allocators, strings,
lists, files, JSON, and so on. It is written in Ara. Each piece is a **module**, and you
import only the ones you use. This chapter is a tour. It shows one small program per
area and tells you where the exact signatures live. The
[API reference](/docs/api/std) is the authority on names and types. This chapter is the
map.

<Objectives>
  <li>import standard-library modules directly, by their leaf name</li>
  <li>pass an allocator to code that needs heap memory</li>
  <li>use owned text, lists, and maps, and release them</li>
  <li>read a file, parse JSON, and print for debugging</li>
  <li>find the right module for a job</li>
</Objectives>

The library's status is **preview**: <Status id="std.core" /> is gated by `zig build test-native`.
This chapter covers modules that have landed implementations, not every planned direction.

## Import leaves, not the root

Import the exact module you need:

```ara
const alloc = @import("std.mem.alloc");
const text = @import("std.text.string");
const list = @import("std.collections.array_list");
```

Do not write `const std = @import("std");` and then reach through `std.mem` or
`std.text`. Aggregate roots such as `std.mem` do re-export their domains, but a direct
leaf import keeps the dependency graph small and the diagnostics precise. Headers
(`@import("x.h")`) are a separate C path; see [Calling C](/docs/guide/c-interop).

## Memory: allocators

Heap memory needs an **allocator**: a value that hands out and takes back blocks of
memory. Library code takes one as a parameter instead of reaching for a global, so you
can swap it in tests. `SmpAllocator` is the general-purpose heap. It is not a facade over
C's `malloc`. A hosted `App` installs one as the process default, but testable library
code should still accept an allocator argument.

<Program
  file="main.ara"
  code={`const alloc = @import("std.mem.alloc");

fn main() u8 {
    const allocator = alloc.SmpAllocator{};
    const source: []const u8 = "Ara";
    const owned = allocator.dupe(u8, source) catch {
        return 1;
    };
    defer allocator.free(u8, owned);

    if (owned.len != 3 or owned[0] != 'A') {
        return 2;
    }
    return 42;
}`}
  exit={42}
  note="dupe copies the bytes onto the heap. defer frees them on every exit."
/>

The typed layer works in elements, not bytes: `allocator.alloc(u8, 16)`,
`allocator.free(u8, bytes)`, `allocator.dupe(u8, source)`, `allocator.remap(slice, new_len)`,
and `allocator.resize(slice, new_len)`. Reallocation keeps the shorter prefix, and a
failed `remap` leaves the original block valid. The `Raw*` methods are the low-level ABI,
not the day-to-day API.

| Module | What it gives you |
| --- | --- |
| `std.mem.alloc` | `Allocator`, `SmpAllocator`, `FixedBufferAllocator`, `ArenaAllocator`, `U64Pool` |
| `std.mem.alloc_api` | the allocator interface with no C dependency, for freestanding code |
| `std.mem` | compare, search, and split helpers; checked byte views of plain data |
| `std.mem.bytes` | `BytesBuilder`, `OwnedBytes` |
| `std.mem.cstr` | bridges to C buffers and strings |
| `std.mem.safe` | a checking allocator for debugging: canaries, leak reports, optional guard pages |
| `std.mem.endian` | byte-order loads and stores, and `Cursor` |

`SafeAllocator` is a debugging wrapper, not a second production allocator. Details are
in [Memory](/docs/api/std/memory). For `undefined`, raw claims, and cleanup, see
[Pointers and Memory](/docs/guide/memory/heap).

## Text

Ara separates four ideas:

- `char` is one Unicode scalar value.
- `str` is a borrowed UTF-8 view. `.len` counts bytes, and integer indexing is rejected on purpose.
- `String` is owned, heap-allocated, move-only UTF-8 text.
- `CStr` is a borrowed NUL-terminated C view. `CString` owns NUL-terminated text with no interior NUL.

A `"..."` literal is a `str` by default. It never allocates a `String` for you.

<Program
  file="main.ara"
  code={`const alloc = @import("std.mem.alloc");
const string = @import("std.text.string");
const unicode = @import("std.text.unicode");

fn main() u8 {
    const borrowed: str = "Ara 🌍";
    unicode.validate(borrowed.asBytes()) catch {
        return 1;
    };
    const codepoints = unicode.codepointCount(borrowed.asBytes()) catch {
        return 2;
    };

    const allocator = alloc.SmpAllocator{};
    var owned = string.String.from(&allocator, borrowed) catch {
        return 3;
    };
    defer owned.deinit();
    owned.append("!") catch {
        return 4;
    };

    if (owned.asStr() != "Ara 🌍!" or codepoints != 5) {
        return 5;
    }
    return 42;
}`}
  exit={42}
  note="The text has five code points but more than five bytes. String.from copies it into owned storage."
/>

| Module | What it gives you |
| --- | --- |
| `std.text.string` | `String`, `CString`, `StringBuilder` |
| `std.text.str` | ASCII helpers, parsing, C-string views |
| `std.text.unicode` | UTF-8 validate/decode/encode, display width, normalization, UAX #29 grapheme clusters |
| `std.text.strconv` | integer and base conversion |
| `std.text.fmt`, `std.text.render` | the format engine and reflection-based rendering |
| `std.text.template` | compile-time-checked templates |
| `std.text.regexp` | a small ASCII pattern subset |
| `std.text.mime`, `std.text.secret` | media types, and redaction of secrets when formatting |

Use `asBytes()` only when the algorithm really works on bytes. Run `unicode.validate`
before you treat arbitrary bytes as text. `unicode.graphemeClusters` implements the
Unicode 16.0 default grapheme algorithm and is pinned by the official conformance vectors.
`std.text.fmt` is the low-level engine. For checked templates use `std.text.template`, and for
printing a value use `std.text.render`. See [Text](/docs/api/std/text) and the
[Strings](/docs/guide/strings) chapter.

## Collections

<Program
  file="main.ara"
  code={`const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");
const hash_map = @import("std.collections.hash_map");

fn main() u8 {
    const allocator = alloc.SmpAllocator{};

    var values = array_list.ArrayList(u32).new(&allocator);
    defer values.deinit();
    values.append(20) catch return 1;
    values.append(22) catch return 2;
    const total = values.asSlice()[0] + values.asSlice()[1];

    var names = hash_map.HashMap(u8).new(&allocator);
    defer names.deinit();
    names.put("answer", 42) catch return 3;

    if (total != 42 or (names.get("answer") orelse 0) != 42) {
        return 4;
    }
    return 42;
}`}
  exit={42}
  note="Both containers allocate, so both are released with deinit. get returns an optional, and orelse gives a fallback."
/>

| Module | What it gives you |
| --- | --- |
| `std.collections.array_list` | `ArrayList(T)`, `OwnedArrayList(T)` |
| `std.collections.hash_map` | `HashMap(V)` with owned string keys, `HashMapKV(K, V)` for plain-data keys, string sets |
| `std.collections.hash_set` | `HashSet(T)` for plain-data elements |
| `std.collections.array_hash_map` | an insertion-ordered map |
| `std.collections.deque`, `ring_buffer`, `priority_queue`, `linked_list` | queues, a fixed-size overwriting buffer, a heap-ordered queue, a list |
| `std.collections.slice` | equality, search, sort, and copy, with no allocation |
| `std.collections.iter` | `Iterator`, `IntoIterator`, and lazy adapters |
| `std.collections.option`, `std.collections.cmp` | optional and ordering vocabulary |

`ArrayList` and `HashMap` need an explicit `deinit`. The `Owned*` variants call it from a
`drop fn`. `pop` and `remove` hand the element to the caller, and `appendMove` moves an
element in. A slice from `asSlice` becomes invalid when a later change can reallocate the
list. Use `asSliceMut` to write through a `*ArrayList(T)`, and `getPtr` or `getPtrMut` for
a single element. The iterator adapters take function values: a capturing closure does not
silently turn into a `fn(T) U`. See [Collections](/docs/api/std/collections) and
[Loops and iterators](/docs/guide/iterators-and-loops).

### Keys in `HashMapKV` and `HashSet`

These hash and compare a key from its declared value, never from the raw bytes of the
object that holds it. A struct such as `{ tag: u8, id: u32 }` has padding bytes with
undefined contents, so comparing bytes would insert duplicates and then miss them.

| Key kind | Rule |
| --- | --- |
| integer, `bool`, `enum` | the value's own bytes |
| `f32`, `f64` | canonicalized: `-0.0` and `+0.0` are one key, and every NaN is one key |
| struct, tagged union, array, optional | rejected at compile time |
| pointer, slice, `str`, `cstr`, function, `raw` | rejected at compile time (they would key on address) |

A rejected key is an `@compileError` that names the alternative. For byte-string keys, use
the owned-string `HashMap(V)` or `StringHashSet`. For a struct or digest, fold it into an
integer such as a `u64` and key on that. Struct and union keys are rejected rather than
walked because a correct walk needs a recursive generic helper, which the compiler cannot
yet resolve inside another generic type's method.

### Containers that own resources

A list or map may hold a value that has a `drop fn`. The container owns it, and the
compiler enforces two rules:

- A by-value accessor cannot produce an owned `V` for a resource type. `HashMap(V).get`,
  `HashMapKV.get`, and `ArrayHashMap.get` return `?V`, so for a resource `V` they are
  error `A3022`. Borrow with `getPtr` or `getPtrMut`. Take ownership with `remove`,
  `fetchRemove`, `swapRemove`, or `orderedRemove`. Move one in with `putMove`.
- Copying entry points (`append`, `push`, `insert`, `clone`) reject a resource element
  with `A3022`. The matching `*Move` entry points (`appendMove`, `pushMove`,
  `pushBackMove`, and so on) transfer ownership. A `*Move` call consumes its argument even
  when the insert is refused, so check `isFull()` first if the value must survive.

`ArrayList.replaceRange` reserves capacity before it drops the replaced range, so an
`OutOfMemory` error leaves the list unchanged. `std.collections.pool.Pool(T)` hands out checked
slots: releasing a pointer that is not a slot of the pool, is not on a slot boundary, or
was already released aborts with a stable message instead of corrupting the heap.
`acquireInit` places a value with `@init`, because a fresh slot holds no live value.

## Files, streams, and printing

`runtime.process.App` is the startup authority. It carries the allocator, console, clock,
random source, environment, and `Io` capability for your program. Console output goes
through `app.console.print`, not a free `std.io.print` function. Files are explicit
resources: call `close` unless the type owns its cleanup.

<Program
  file="main.ara"
  code={`const fs = @import("std.fs");

fn main() u8 {
    fs.writeFile("guide.tmp", "Ara\\n") catch {
        return 1;
    };
    var file = fs.File.openRead("guide.tmp") catch {
        return 2;
    };
    defer file.close();

    var buffer: [4]u8 = undefined;
    const count = file.read(buffer[0..]);
    if (count != 4 or buffer[0] != 'A') {
        return 3;
    }
    return 42;
}`}
  exit={42}
  note="The program writes four bytes, reads them back, and removes nothing. It leaves guide.tmp in the working directory."
/>

To print while you work, import `std.console` and call `console.log(value)`,
`console.log((a, b, c))`, or `console.log(.{ .count = count })`. There is no format string,
and strings, numbers, enums, optionals, and structs all print. See
[Printing](/docs/api/std/console).

| Module | What it gives you |
| --- | --- |
| `runtime.process` | `App`, arguments, environment, shutdown hooks ([API](/docs/api/runtime/process)) |
| `runtime.streams` | fd-backed readers and writers, `readLine` ([API](/docs/api/runtime/streams)) |
| `runtime.paths`, `runtime.metrics`, `runtime.lifecycle` | host paths, metrics, signals ([paths](/docs/api/runtime/paths), [metrics](/docs/api/runtime/metrics), [lifecycle](/docs/api/runtime/lifecycle)) |
| `runtime.panic` | panic messages, backtrace hook, arithmetic and bounds traps ([API](/docs/api/runtime/panic)) |
| `std.io`, `std.io.bufio` | `Reader`, `Writer`, `Console`, and buffered adapters ([API](/docs/api/std/io)) |
| `std.fs`, `std.fs.path` | `File`, `Dir`, and path manipulation ([API](/docs/api/std/fs)) |
| `std.time.*` | clocks, durations, instants, dates ([API](/docs/api/std/time)) |
| `std.net.*`, `std.os.poller` | sockets, DNS, HTTP/1.1, TLS, evented I/O ([net](/docs/api/std/net), [OS](/docs/api/std/os)) |

`std.time.Instant` is monotonic and fit for deadlines. `DateTime` is UTC wall time for
display and storage. `OffsetDateTime` carries a fixed offset, and RFC 3339 and
strftime-style patterns parse and format with offsets. `std.time.tzdata` adds real
zones: it parses TZif files (system zoneinfo via `load`, or `parse` over bytes),
resolves DST transitions, and evaluates the POSIX footer rule past the last recorded
transition. `std.time.ratelimit.RateLimiter` is a token bucket over an injectable
`Clock` for throttling retries and outbound calls. For servers, `std.os.poller` waits on many
sockets at once, and `std.net.socket` has non-blocking `tryAccept`, `readSome`, and
`writeSome`. The HTTP client can reuse keep-alive sockets through
`std.net.http.ConnectionPool` (`requestPooled`), and `std.net.multipart` /
`std.net.sse` cover form uploads and server-sent events.

## Encodings

Each encoding is an independent module with no catch-all facade.

| Module | What it gives you |
| --- | --- |
| `std.encoding.hex`, `base64`, `base32`, `base58` | codecs that write into a buffer you supply |
| `std.encoding.binary`, `leb128` | compact binary primitives |
| `std.encoding.json` | a strict RFC 8259 parser, DOM, streaming parser, and typed writer |
| `std.encoding.yaml`, `toml`, `cbor`, `xml` | format-specific readers and writers |
| `std.encoding.csv`, `html` | RFC 4180-style CSV, HTML escaping |

The JSON DOM keeps `i64` integers and larger integer tokens exactly, validates UTF-8 and
escapes, rejects duplicate keys, and reports errors with a path and offset.
`Value.deinit(allocator)` releases the whole tree. Child values borrow from the root.

<Program
  file="main.ara"
  code={`const alloc = @import("std.mem.alloc");
const json = @import("std.encoding.json");

fn main() u8 {
    const allocator = alloc.SmpAllocator{};
    const source: []const u8 = "{\\"answer\\":42,\\"ok\\":true}";
    var root = json.parse(&allocator, source) catch {
        return 1;
    };
    defer root.deinit(&allocator);

    const answer = root.get("answer") orelse return 2;
    const ok = root.get("ok") orelse return 3;
    if ((answer.asInt() orelse 0) != 42 or (ok.asBool() orelse false) != true) {
        return 4;
    }
    return 42;
}`}
  exit={42}
  note="get returns an optional because a key can be missing. asInt and asBool are optional because the value can have another type."
/>

`json.validate` checks syntax and UTF-8 without building a DOM. `stringify` returns a
caller-owned byte slice, so free it with the same allocator. `hex` and `base64` never
allocate: `encode` and `decode` return `null` for a too-small destination or bad input.
See [Encoding](/docs/api/std/encoding).

## Compression and archives

`std.compress.compress` has one-shot zlib, gzip, zstd, brotli, and xz helpers, plus
streaming `Deflater` and `Inflater`. `compressBound` sizes a destination buffer, and the
one-shot calls do not allocate on their own. The codecs call audited vendored C libraries,
and the Ara API owns the buffer boundaries and errors. `std.compress.zip`, `tar`, and
`archive` are separate modules. ZIP64 and HTTP/2 framing are still experimental in the
capability registry, so do not infer them from the basic one-shot API.

<Program
  file="main.ara"
  code={`const compress = @import("std.compress");

fn main() u8 {
    const source: []const u8 = "Ara compression round trip";
    var packed_buffer: [256]u8 = undefined;
    const packed_len = compress.compress(packed_buffer[0..], source) catch {
        return 1;
    };

    var unpacked: [64]u8 = undefined;
    const unpacked_len = compress.uncompress(unpacked[0..], packed_buffer[0..packed_len]) catch {
        return 2;
    };
    if (unpacked_len != source.len) {
        return 3;
    }
    return 42;
}`}
  exit={42}
  note="Both buffers are on the stack, so nothing is allocated or freed."
/>

## Hashing, randomness, and cryptography

| Module | What it gives you |
| --- | --- |
| `std.hash.fnv`, `xxhash`, `wyhash`, `murmur`, `siphash`, `crc`, `adler32` | non-cryptographic hashes ([API](/docs/api/std/hash)) |
| `std.crypto.crypto` | SHA-2, SHA-3, BLAKE2, HMAC, HKDF, AEAD and stream ciphers, curve primitives ([API](/docs/api/std/crypto)) |
| `std.crypto.random` | operating-system entropy for keys and UUIDs |
| `std.crypto.uuid` | UUID and ULID generation and formatting |
| `std.rand.xoshiro` | a deterministic PRNG |

Use the cryptographically secure source for keys, tokens, UUIDs, and session IDs. Never
use the process PRNG for those. `crypto.random.intRange` draws with rejection sampling, so
a "uniform" draw is uniform. Each algorithm's claim is tied to a named vector or native
gate in the API reference and the capability registry, so the table does not promise
algorithms whose work is still open.

## Concurrency and synchronization

`std.sync.concurrency` provides structured concurrency through an `Io` capability: `Io`,
`ThreadedIo`, `EventedIo`, `InlineIo`, `Future`, `TaskGroup`, `Queue`, `select`,
cancellation, an async mutex, and a worker pool. `std.sync.cell` has `Cell`, `RefCell`, and
`SyncRefCell`. `std.sync.sync` and `std.sync.atomic` have mutexes, read-write locks,
`once`, and atomics. This is <Status id="runtime.concurrency" /> and covered by the
concurrency, native, and sanitizer test matrix. A `Queue(T)` requires `T: Send`, and a
mutex somewhere does not make a bare mutable pointer `Sync`. See the
[Concurrency](/docs/guide/concurrency) chapter and [Sync](/docs/api/std/sync).

Starting a thread can fail, and the failure is reported. `thread.spawnChecked` returns
`SpawnError!*anyopaque`. `thread.spawnWith` does the same through an injectable `Spawner`,
which is how a test reaches the failure path. `thread.spawn` panics on refusal. `ThreadedIo`
turns a refusal into `error.ConcurrencyUnavailable` and releases the task box it had
allocated.

## Math, metadata, and test support

- `std.math` holds numeric helpers: `math.max(i32, 1, 2)`. See [Math](/docs/api/std/math).
- `std.meta.enums`, `lex`, `semver`, and `flag` cover enum names, lexing, SemVer, and CLI flags ([Meta](/docs/api/std/meta), [CLI](/docs/api/std/cli)).
- `std.testing` and `std.testing.bench` support tests and benchmarks. They are not a hidden runner.
- `std.debug` has assertions and traps ([Debug](/docs/api/std/debug)). `std.log` has leveled records with explicit sinks ([Log](/docs/api/std/log)).
- `std.platform` and `@import("builtin")` give target facts ([Platform](/docs/api/std/platform)).
- Database and platform packages live outside `std`: see [Packages](/docs/api/packages).

## Choosing a module

| You need to... | Start with |
| --- | --- |
| allocate and free a buffer | `std.mem.alloc` |
| copy or search bytes | `std.mem` or `std.text.str` |
| own UTF-8 text | `std.text.string` |
| grow a list or map | `std.collections.array_list`, `hash_map` |
| run tasks | `std.sync.concurrency`, through an `Io` capability |
| read files, handle paths | `std.fs`, `std.fs.path` |
| parse JSON, TOML, YAML, XML | `std.encoding.*` |
| compress data | `std.compress` |
| define a build or parse flags | `std.meta.build`, `std.meta.flag` |
| branch on the target | `std.platform` |

## Details

### Contracts that report instead of assume

Several routines used to assume something and act on it. They now report, and
`zig build test-std-guards` keeps them honest.

- A length that cannot cross into a C type is rejected, never truncated. `std.mem.page_static.reserve` tests `length > remaining` rather than a wrap-around check, advances its cursor with a compare-exchange loop, and a refused reservation consumes nothing.
- `process.expandEnv` works for any name length. A `$` that does not begin a valid reference is copied through unchanged, so `$$` is a literal `$`, `${}` stays `${}`, and an unterminated `${NAME` keeps its brace. Its only error is a real allocation failure.
- `process.registerShutdown` takes one fixed 16-slot table under a lock, so the capacity test and the write are one step. `runShutdownHooks` releases the lock while it runs each hook, so a hook may register another.
- The `std.sync` mutex, rwlock, and condvar keep their pthread object in an optional handle. Use after drop is reported, and `NULL` is never passed to pthread.

<Recap>
- Import leaf modules such as `std.mem.alloc`, not the `std` root.
- Code that allocates takes an allocator parameter, and every owned value is released with `defer`.
- `String`, `ArrayList`, and `HashMap` own heap memory. `str` and slices borrow.
- A container that owns resources uses `*Move` entry points and borrows with `getPtr`. By-value accessors on resource elements are `A3022`.
- The API reference is the authority for signatures. Status comes from the capability registry.
</Recap>

<QuickCheck
  question="You need a `HashMapKV` keyed by a small struct. What works?"
  options={[
    "Use the struct directly as the key",
    "*Fold it into an integer such as a u64 and key on that",
    "Use a pointer to the struct as the key",
  ]}
  explain="Struct, pointer, slice, and str keys are rejected at compile time. A struct has padding bytes, and a pointer would key on address, not value."
  hint="The table of key kinds says which kinds the map can hash from their own value."
/>

<NextUp prev="Calling C" prevHref="/docs/guide/c-interop" next="Developer tools" nextHref="/docs/guide/developer-tools" />
