---
title: Stdlib Internals & Raw-Pointer Idioms
description: Implementation patterns behind the standard library's raw pointers and trust claims — why empty collections point at address 1 and other low-level idioms.
sidebar:
  label: Stdlib Internals
  icon: package
  order: 19
---

<Badge variant="success">Implemented</Badge>

:::note[Committed Ara 1.0 syntax]
The low-level invariants on this page describe implemented bootstrap behavior,
and the Ara snippets use the committed final 1.0 syntax. `std/src/**` and the
stage-0 compiler have migrated to that spelling.
:::

`std.*` is ordinary Ara code — it uses the same raw-pointer and `trust` boundaries any package does. This note collects the recurring patterns so a reader hitting `@ptrFromInt([*]T, 1)` in `std/src/collections/array_list.ara:67` doesn't have to reverse-engineer them from scratch.

The guide covers _how to use_ `ArrayList`/`HashMap` in [Chapter 03](/docs/guide/memory/views) and [Chapter 13](/docs/guide/standard-library). This page covers _how stdlib itself is written_ (`289` `trust` sites across `36` modules; `fs/fs.ara:63`, `sync/sync.ara:37`, `sync/concurrency.ara:16` are the hottest — after OLA-932 most of them guard C calls and `trust fn` claims, not pointer casts).

---

## 1. Empty collections point at `1` — the dangling sentinel

### The plain idea

`ArrayList(T)` stores its elements somewhere else on the heap:

```ara
pub fn ArrayList(comptime T: type) type {
    return open struct {
        items: [*]T,      // pointer to backing buffer
        length: usize,    // how many are initialized
        capacity: usize,  // how many fit before growing
        allocator: *const dyn alloc.Allocator,

        pub fn new(allocator: *const dyn alloc.Allocator) ArrayList(T) {
            return ArrayList(T) {
                .items = @ptrFromInt([*]T, 1),
                .length = 0,
                .capacity = 0,
                .allocator = allocator,
            };
        }
    };
}
```

When the list is empty, there is no backing buffer — `capacity == 0` and nothing has been allocated. But the struct still has to put _something_ in `items`. It can't be left empty.

### Why not `0` (null)?

`0` means `null` — "no pointer". If `items` were `null` when empty, every `append`, `get`, `pop`, and `asSlice` would need an `if (items == null)` branch. That adds code and makes empty lists a special case everywhere.

`1` is a _fake_ address: non-null, never backed by real memory, and the code promises to never read or write through it. As soon as you `append` the first element, `ensureCapacity` allocates real memory and overwrites `1` with a real address. All existing code already checks `length`/`capacity` before dereferencing, so the fake value is never touched:

The `new` method above installs the sentinel (`std/src/collections/array_list.ara:67`). Later operations never dereference it while the capacity is zero:

```ara
// std/src/collections/array_list.ara:118 — ensureCapacity, never derefs when capacity==0
if (needed <= self.capacity) return;

// std/src/collections/array_list.ara:251-255 — restores sentinel after free
if (self.capacity != 0) {
    const raw: [*]void = @ptrCast([*]void, self.items);
    allocator.rawFree(raw, @alignOf(T));
}
self.items = @ptrFromInt([*]T, 1);
```

The same sentinel appears for every parallel buffer in `std/src/collections/hash_map.ara` (`HashMap:82-84` keys/values/states, `HashMapKV:656-657`), in `deque.ara:26`, `ring_buffer.ara:28`, `priority_queue.ara:121`, and `array_hash_map.ara`, and the `BytesBuilder` in `std/src/mem/bytes.ara:71`; every `deinit` writes `1` back so a freed container does not dangle at a freed address.

This is the same trick as Rust's `NonNull::dangling()` and Zig's `aligned(1)` dangling pointer — a cheap, non-null placeholder that keeps empty values zero-cost (no allocation until first use).

### Why no `trust { }` around the sentinel?

Pointer manufacture is no longer a trust operation. `@ptrFromInt([*]T, 1)` yields an **unproved** pointer value, and the container's field is `items: [*]T` — a `[*]T`, `[*c]T`, or `raw *T` is exactly where an unproved value is allowed to live, so `new` needs no `trust` and no claim. What the type system enforces instead ([Pointers & Memory](/docs/guide/memory/trust-and-raw)):

- **Checked pointers** (`*T`, `*const T`, `[]T`, `?*T`) carry a provenance promise; **raw** values (`raw *T`, `raw []T`) and the inherently-unproved surfaces (`[*]T`, `[*c]T`) do not.
- Assigning an unproved value where a checked pointer is expected is rejected with `A3036`. Binding it to a `raw *T` local, storing it in a `[*]T` field, or writing it through it is all legal with no `trust` — that is how `append` computes a slot (`std/src/collections/array_list.ara:86-88`):

  ```ara
  const address = @intFromPtr(self.items);
  const slot: raw *T = @ptrFromInt(*T, address + self.length * @sizeOf(T));
  slot.* = value;
  ```

- The only raw→checked adoption edge is a `trust fn` claim — a function that takes `raw *T` and returns `*T`, like `bstree.ara`'s `claimNode` — and calling one still costs a `trust` at the call site. That is what `rootNode` uses when it hands out a checked `*Node`.
- Wrapping manufacture or a cast in `trust { }` is itself rejected with `A3028`: the raw type *is* the marker, so `trust { @ptrFromInt(...) }` and `trust { @ptrCast(...) }` are retired forms. Guarded by `tests/compile_fail/trust_retired_ptr_op.ara`, `trust_required_ptr_op.ara`, `trust_required_index.ara`, `ptr_cast_const_cast_requires_trust.ara` (constness-only casts are ordinary), and `raw_to_checked.ara`.
- Method and field access through a `raw *T` is `A3009`; claim it first.

### Summary

| Question             | Answer                                                                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Why a value at all?  | `items: [*]T` is non-optional; the struct must hold something even when empty.                                                                     |
| Why `1` not `0`?     | `0` is `null` and would force null-checks everywhere. `1` is non-null and clearly not a valid allocation, but never dereferenced.                  |
| When is it replaced? | First `ensureCapacity` / `grow` allocates and overwrites it. `deinit` frees and writes `1` back so a freed list doesn't dangle at a freed address. |
| When is it safe?     | Only while `capacity == 0` / `length == 0`. Every deref is guarded by a length/capacity check.                                                     |

---

## 2. Pointer roundtrips and manual arithmetic

`[*]T` has no `ptr + len` — stdlib does `ptr -> usize -> add -> ptr` by hand. None of it is a trust operation any more (`@intFromPtr`, `@ptrFromInt` into a `raw *T`/`[*]T`, and `[*]T` indexing all became ordinary with OLA-932):

```ara
// std/src/collections/array_list.ara:86-88 — compute address of slot `length`
const address = @intFromPtr(self.items);
const slot: raw *T = @ptrFromInt(*T, address + self.length * @sizeOf(T));
slot.* = value;
```

The same two-step appears in every `getPtr`/`append`/`grow`/`clear` loop, and for every `HashMap` helper (`keyAt`, `setValue`, `stateAt`). `@ptrAdd` is the shorthand for `[*]T` stepping (`std/src/text/str.ara`); it yields a `[*]T`, so it stays inside the unproved surface.

`@ptrCast` retypes `[*]void` from the allocator to `[*]T`, and `@ptrSlice` packages it as `[]T`, neither requiring `trust`:

```ara
// std/src/mem/alloc_api.ara:73-76 — Allocator.alignedAlloc(T, alignment, count)
const raw = try self.rawAlloc(bytes, alignment);
const items: [*]T = @ptrCast([*]T, raw);
return @ptrSlice(items, count);
```

`@ptrSlice(items, len)` builds `[]T` from a `[*]T` plus a length and inherits that pointer's provenance (`std/src/collections/array_list.ara:239` returns `@ptrSlice(self.items, self.length)`); the returned slice is checked only if `items` was. The invariant is always the same: arithmetic stays inside `[base, base + capacity * @sizeOf(T))` and `capacity` guards the deref.

**When to copy it:** only when you manage a raw `[*]T` buffer yourself. Prefer `[]T` + `Allocator.alloc` otherwise — those need no `trust` and no raw types at all.

---

## 3. Interior mutability for allocators

`Allocator` methods take `*const Self` so a `*const dyn Allocator` can be shared freely. `ArenaAllocator` and `FixedBufferAllocator` still need to bump a cursor — they cast away `const`:

```ara
// std/src/mem/arena.ara:206
fn mutArena(self: *const ArenaAllocator) *ArenaAllocator {
    return @ptrCast(*ArenaAllocator, self);
}
// std/src/mem/alloc.ara:212
fn mutFba(self: *const FixedBufferAllocator) *FixedBufferAllocator {
    return @ptrCast(*FixedBufferAllocator, self);
}
```

A constness-only `@ptrCast` is an ordinary operation after OLA-932 — the cast itself is not the `trust` boundary (`tests/compile_fail/ptr_cast_const_cast_requires_trust.ara` now guards only the retired `trust { @ptrCast(...) }` spelling). Sound because the types are documented single-threaded and the mutation is only the bump pointer / linked-list head, never aliasing a live `[]T`.

---

## 4. The Steal API (`trust { forget(value) }`)

Suppressing `drop` is `trust`-only — you are telling the compiler "I will free this another way". `std` uses it only at ownership handoff boundaries. See [Memory Behavior](/docs/guide/memory/trust-and-raw#skipping-cleanup-with-forget) for the full contract. Example shape:

```ara
fn into_raw(buf: move OwnedBuf) [*]u8 {
    const p = buf.ptr;
    trust { forget(buf) }; // Steal: Ara will not auto-drop `buf`
    return p;
}
```

If you need to hand a pointer derived from a resource to C or store it past the owner's scope, you must `forget` the owner — otherwise `A3029` rejects the escape.

---

## 5. C-string and buffer bridge (`std/src/mem/cstr.ara`)

Every FFI call used to reimplement the same `@ptrCast` boilerplate. `std/src/mem/cstr.ara:43-124` centralizes `11` helpers — use them instead of writing a new one-off:

| Helper                                                         | When to use                                                                                        | What makes it sound                       |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `stringPtr(text: [:0]const u8) -> [*c]c_char` `:43`            | String literal or `[:0]` value going to C                                                          | Type proves trailing NUL                  |
| `stringPtrUnchecked(bytes: []const u8)` `:52`                  | Plain `[]const u8` you _know_ has a hidden NUL (literal storage does — `docs/guide/01-basics.mdx`) | Caller guarantee                          |
| `stringPtrOrNull(?[:0]const u8)` `:57`                         | Nullable C string                                                                                  | Forwards `null`                           |
| `bufPtr([]u8) -> [*c]void` `:70` / `constBufPtr` `:76`         | `read`/`write`-shaped C calls filling a buffer                                                     | Caller owns buffer, length is separate    |
| `bufCharPtr([]u8) -> [*c]c_char` `:82`                         | C calls that fill a `char*` buffer (`getcwd`, `readdir`)                                           | Same                                      |
| `cStrLen([]u8) -> usize` `:89` / `rawStrLen([*c]c_char)` `:95` | Reading back NUL-terminated length after a C call                                                  | Callee guarantees NUL within `buffer.len` |
| `fromNullTerminated([*c]c_char) -> [:0]const u8` `:100`        | Bringing a C string back in as an Ara slice                                                        | Length from `strlen`, slice borrows C     |
| `buildCStringArray` `:110` / `cStringArrayPtr` `:122`          | `argv`/`envp` for `execve`/`posix_spawn`                                                           | Each `[:0]` + explicit `null` terminator  |

```ara
// std/src/fs/fs.ara:410 — typical call site
const handle = trust { c_stdio.fopen(cstr.stringPtrUnchecked(path), cstr.stringPtr(mode_chars)) };
```

Note where the `trust` sits: it wraps the C call (`fopen`), not the pointer plumbing. The `cstr` helpers are ordinary functions over `[*c]T`, which is already an unproved surface, so they need no `trust` of their own.

The double-pointer case (`cStringArrayPtr:122-124`) is a plain roundtrip into `[*c][*c]c_char`:

```ara
const address = @intFromPtr(array.ptr);
return @ptrFromInt([*c][*c]c_char, address);
```

---

## 6. Opaque handles (`?*anyopaque`)

Values a C library hands you only to pass back — `FILE*`, `DIR*`, a TLS session, an `xxHash` state — are never dereferenced on the Ara side. They are typed `?*anyopaque` (nullable) so the compiler rejects `*anyopaque.*` and `@ptrAdd` on them (see [Opaque Handles](/docs/language-reference/types/void)).

Each lifecycle is the same: a C call returns `[*c]void` → stored as `?*anyopaque` behind a claim → converted back with a plain roundtrip on use → `null` means closed:

```ara
// std/src/fs/fs.ara:31 — the only place raw becomes checked
trust fn claimAnyopaque(pointer: raw *anyopaque) *anyopaque {
    return pointer;
}

// std/src/fs/fs.ara:415-416 — open
const address = @intFromPtr(handle);
return File { .handle = trust { claimAnyopaque(@ptrFromInt(*anyopaque, address)) } };

// std/src/fs/fs.ara:169-173 — use (no trust: [*c]void is an unproved surface)
fn rawHandle(handle: ?*anyopaque) ?[*c]void {
    const opaque_handle = handle orelse return null;
    const address = @intFromPtr(opaque_handle);
    return @ptrFromInt([*c]void, address);
}

// std/src/fs/fs.ara:670-675 — close (trust wraps the C call, not the cast)
const handle: [*c]void = @ptrFromInt([*c]void, @intFromPtr(opaque_handle));
_ = trust { c_stdio.fclose(handle) };
self.handle = null;
```

The store direction needs the claim because `?*anyopaque` is checked and `@ptrFromInt(*anyopaque, …)` is unproved (`A3036` without it); the read direction does not, because `[*c]void` is inherently unproved. `File`/`Dir` (`std/src/fs/fs.ara`), `TlsStream` (`std/src/net/tls.ara`), the libuv loop (`std/src/net/uv.ara:84,148,212`), `Mutex`/`RwLock`/`CondVar` (`std/src/sync/sync.ara:33,86,196`), `XxHash64` (`std/src/hash/xxhash.ara`), and the JSON node types (`std/src/encoding/json.ara`) all follow this. `drop fn` on `Mutex:60` (and `RwLock`/`CondVar`/`EventedIo`) checks `@intFromPtr(self.raw) != 0` before `pthread_mutex_destroy`, then resets with `self.raw = trust { claimAnyopaque(@ptrFromInt(*anyopaque, 0)) }` so a double close is a no-op.

**When to copy:** any new C handle you own. Store as `?*anyopaque`, claim it once at the boundary, convert back with a plain `@intFromPtr`/`@ptrFromInt([*c]T, …)` roundtrip, null it on close, destroy in `drop`.

---

## 7. Pod views — reinterpreting bytes (`std/mem.ara`)

`extern struct`/`packed struct` values with no pointers/destructors are structurally `Pod` — no attribute needed. `std/src/mem/mem.ara:96-190` reinterprets byte slices as `T` with runtime size/alignment guards. `view` is itself a `trust fn`, which is what lets it hand back a *checked* `*const T` it manufactured from an address:

```ara
// std/src/mem/mem.ara:103-113
pub trust fn view(data: []const u8) ?*const T: Pod {
    const size = @sizeOf(T);
    if (data.len < size) return null;
    const address = @intFromPtr(data.ptr);
    if (address & @alignOf(T) - 1 != 0) return null;
    return @ptrFromInt(*const T, address);   // unproved
}

// std/src/mem/mem.ara:186-190 — no claim needed: stays inside [*]u8
pub fn bytes(value: *const T: Pod) []const u8 {
    const address = @intFromPtr(value);
    const raw: [*]u8 = @ptrFromInt([*]u8, address);
    return @ptrSlice(raw, @sizeOf(T));
}
```

That split is the whole pattern: a checked result requires the `trust fn` boundary (and the caller then writes `trust { view(T, data) }`, as `view_slice:135` does), while a `[*]T`/`[*c]T` result needs nothing but the spelled type. `bytesAsValue:1050` wraps `view` so callers keep a non-`trust` API. `view_slice(T, ...)` adds a divisibility check and rebuilds the buffer with `@ptrSlice(many, count)`; `bytes(T, ...)` above does the reverse `*T → []u8`. `HashMapKV`'s `keysEqual:719-725` hashes/compares POD keys as raw bytes with a plain `@ptrCast([*]u8, &left)`.

**When to copy:** parsing binary protocols. Always guard with both size _and_ alignment checks first, then return a checked pointer from a `trust fn` (or stay raw).

---

## 8. HashMap internals (`std/src/collections/hash_map.ara`)

String-keyed `HashMap(V)` and generic `HashMapKV(K, V)` share one open-addressing design:

- **Power-of-two `capacity`**, index = `hash & (cap-1)` (`findSlot:143`) — fast modulo, requires doubling in `grow:180`.
- **State array** (`SlotState:19` — `empty / filled / tombstone`) parallel to `keys`/`values`, read and written through `raw *SlotState` slots (`stateAt:99`, `setState:105`). Tombstones are reclaimed by `findSlot` (first tombstone wins on insert, probe continues on lookup).
- **Load factor 75%** — `if ((self.length + 1) * 4 >= self.capacity * 3) grow()` (`put:261`, `putMove:293`). Keeps probes short.
- **Owned byte keys** — `put:257` copies the key, `remove:392` frees it, `deinit:435` frees every `filled` key and then the three backing arrays, and finally writes `1` back into all three.
- **`grow`** allocates three new raw buffers, initializes `states` to `.empty`, re-inserts every `filled` entry via `findSlot`, then frees the old buffers.
- **`HashMapKV`** has no `Hash` trait yet — `hashBytes` hashes raw key bytes (`:745`), `keysEqual:719` compares `@sizeOf(K)` bytes.

`HashSet(T)` (`hash_set.ara:15`) is a thin wrapper over `HashMapKV(T, u8)`; the byte-string sets (`StringHashSet:1337`, `OwnedStringHashSet`) wrap `HashMap(u8)`. Set ops (`setUnion:1397`, `setIntersect:1412`, `setDifference:1430`) and `mapKeys:1445`/`mapValues:1466`/`mapClone:1487` iterate the `states` array directly.

---

## 9. Arena, fixed-buffer, and pool allocators (`std/src/mem/arena.ara`, `alloc.ara`, `smp.ara`, `slab.ara`)

**ArenaAllocator `arena.ara:151`** — interior-mutable bump allocator usable as `*const dyn Allocator`: every mutating entry point goes through `mutArena:206` (§3), the node chain lives in `arenaAllocation:720`-shaped helpers over the child allocator, and `reset`/`deinit` (`:176-190`) either keep or release the chunk list. Single-threaded; the child `rawFree` of a carried-over chunk is deferred to `deinit`, so drop resources before `reset`. `rawRealloc` preserves the leading `min(old, new)` bytes.

**FixedBufferAllocator `alloc.ara:160`** — bumps through a caller `[]u8`, no parent heap; same alignment rounding as arena, `rawFree` a no-op, and `ownsPtr`/`ownsSlice`/`isLastAllocation` (`:192-210`) answer "is this mine?" by address range. `U64Pool:309` is a fixed-slot `u64` slab behind `poolNew`/`poolAlloc`/`poolFree`/`poolDeinit`.

**BrkAllocator / WasmAllocator (`std/src/mem/brk.ara`, OLA-910/OLA-911/OLA-991/OLA-1251).** A single-threaded allocator over the raw program break, ported from Zig's `heap/BrkAllocator.zig`: per-size-class free lists, 64 KiB bigpage classes, and a `Brk = *const fn(usize) usize` primitive injected at construction so the allocator logic is testable on any host. `defaultBackend()` selects `linux.brk` on a single-threaded Linux build; on a single-threaded **wasm** build `allocBigPages` takes a dedicated `comptime (builtin.is_wasm and builtin.single_threaded)` branch that calls `@wasmMemoryGrow(0, pages)` and returns `previous_pages * page_size`, matching Zig's unsigned `-1` failure sentinel. `@wasmMemoryGrow` is the WebAssembly `memory.grow` builtin (sema rejects it on non-wasm targets with A5005 and it lowers to `llvm.wasm.memory.grow`); a non-wasm or multi-threaded build prunes the arm and the allocator honestly refuses every request instead of falling back. `WasmAllocator` is the alias. The word-width table serves both 32-bit (wasm32) and 64-bit hosts. The `wasm32-wasi` target is preview-tier: `zig build test-wasm` links and runs the grow arm under wasmtime (OLA-1251).

**Allocation and free sites and bounded stack capture (`std/src/mem/alloc_api.ara`, `std/src/debug.ara`, OLA-912 / OLA-1580 / OLA-1582).** The reviewed `Allocator` interface gains additive hooks: `rawAllocSite(size, alignment, site)` defaults to `rawAlloc` and ignores `site`, and `rawFreeSizedSite(pointer, size, alignment, site)` defaults to `rawFreeSized` and ignores `site`, so every existing allocator is unaffected and no call site changes. `allocSite`/`alignedAllocSite` and `freeSite`/`alignedFreeSite` read `@returnAddress()` and dispatch the matching hook through `*const dyn Allocator`, so a checking allocator can attribute a block to the site that allocated or freed it (the free-function path is deliberate: a default method calling another body-bearing method resolves the receiver concretely and would not dispatch). `std.debug.allocSite` is the thin `@returnAddress()` wrapper. For a real trace, `std.debug.captureStack` walks the frame chain from `@frameAddress()` (`llvm.frameaddress(0)`), bounded to `MAX_STACK_FRAMES` and validating alignment, monotonic growth, and a non-null return address before every dereference; `formatStack` writes whole 0x-prefixed frames (the structural raw form). `resolveFrame` / `formatFrame` / `formatStackSymbolized` (OLA-1580) name those frames through the single hosted DWARF reader in `araba_runtime` (OLA-849): Darwin embedded DWARF and adjacent `.dSYM`, Linux ELF `.debug_info`, no allocation, address-only fallback when debug data is absent or stripped without an adjacent artifact. The walk is comptime-gated on `builtin.has_frame_pointers` (the `debug` profile retains frame pointers) and a 64-bit non-wasm target, so a release build without frame pointers gets an empty capture rather than an unsound walk. The checking allocator (`SafeAllocator`/`safe.ara`) consumes the symbolized formatter for violation and leak lines and records per-free sites so a double-free report names the second free's caller (OLA-1252 / OLA-1580 / OLA-1582).

**Slab / Smp large-object segment cache and alignment fold (OLA-681/682).** `std/src/mem/slab.ara` and `std/src/mem/smp.ara` share `std/src/mem/large_cache.ara`: a freed page-backed object is retained in a bounded, power-of-two size-bucketed cache (4 MiB or 32 segments) instead of being unmapped immediately, so a repeated large alloc/free reuses one mapping. The cache is invisible to the `alloc_calls`/`free_calls` counters and is released by `SlabAllocator.deinit` (the process-wide `SmpAllocator` singleton has no `deinit`; its cache lives until exit). `slabAllocRaw` folds alignment into the class index (`classFor(@max(size, alignment))`) and gives each slot a capacity-sized tag region, so every payload is capacity-aligned and an alignment up to `MAX_SLAB_ALIGNMENT` (8 KiB) is one slab slot rather than a page mapping; the free path still recovers the class from the 16-byte tag with no size argument. The larger `SmpAllocator` (inline tag/header, 32 KiB largest slab class) applies the same segment cache.

---

## 10. Atomic bridging (`std/src/sync/atomic.ara`)

Load/store/CAS/fence and RMW go through compiler builtins (`@atomicLoad`,
`@atomicStore`, `@cmpxchgStrong`, `@fence`, `@atomicRmw`) — no C shim
(OLA-613 retired `sync_atomics.c`). `MemoryOrder` selects LLVM orderings at
each call site (invalid load/store/failure combinations promote to `seq_cst`).
Pointer cells use a `usize` image:

```ara
pub fn loadU32(ptr: *u32, order: MemoryOrder) u32 {
    return loadTyped(ptr, order);
}
pub trust fn loadPtr(cell: *?*anyopaque, order: MemoryOrder) ?*anyopaque {
    const bits_ptr: *usize = @ptrCast(*usize, cell);
    const bits = loadTyped(bits_ptr, order);
    if (bits == 0) return null;
    return @ptrFromInt(*anyopaque, bits);
}
```

`std/src/sync/` builds `Mutex`/`RwLock`/`WaitGroup` on top of the hosted
runtime; `callOnce` double-checks `state` with `loadU32(.acquire)` /
`storeU32(2, .release)`.

---

## 11. Boxed tasks, queues, and closures — erased `*anyopaque` + `drop`

`std/src/sync/concurrency.ara` and `std/src/sync/closure.ara` box heterogeneous work behind `*anyopaque`:

- **`Io.async:179`** allocates `TaskBox(A, R)` with `rawAlloc`, retypes it with the two ordinary steps `const many: [*]TaskBox(A, R) = @ptrCast([*]TaskBox(A, R), raw_mem); const slot: []TaskBox(A, R) = @ptrSlice(many, 1);`, then erases both the box and the entry point with plain `@ptrCast(*anyopaque, …)` before `spawnRaw`. No step needs `trust` — every cast names a `[*]T`, `[]T`, or `*anyopaque` target that the cast rules already accept. `taskTrampoline:40-43` (an `export(.c) fn`) reverses it with `const box: raw *TaskBox(A, R) = @ptrFromInt(*TaskBox(A, R), @intFromPtr(raw));` and writes through the raw slot; `Future.await`/`drop` `rawFree` the box after `move result` / `drop result`. `concurrent:201` is the same shape with `try self.spawnRaw(…, true)`.

- **`TaskGroup:483`** and **`Queue(T)`** do the same for `GroupTaskBox` and raw element slots, with `raw: *anyopaque` + `io`/`clock` capability fields and `drop` joining/cancelling.

- **`Closure` (`closure.ara`)** stores a captured env the same way — `@ptrFromInt([*]void, address)` to free it and `@ptrCast(*void, &slot[0])` to hand it to the erased body (`:21,73`).

Pattern: **typed → `rawAlloc` + `@ptrCast`/`@ptrSlice` → `*anyopaque` → erased C entry point → trampoline rebinds a `raw *T`**. Only the C-facing `spawnRaw` call itself is wrapped in `trust`. Always `drop`/`await` frees the box — never leak the `rawAlloc`.

---

## 12. Vendored C libraries

`std/src/compress/compress.ara` (`zlib`), `std/src/hash/crc.ara`/`adler32.ara` (`crc32`/`adler`), `std/src/net/tls.ara` (`mbedTLS`-shaped glue), and `std/src/encoding/json.ara` (`cJSON`) all follow one rule: Ara `[]u8` buffer pointers and scalar lengths cross to C. The crossing itself is an ordinary cast — `@ptrCast([*c]void, buf)` (`std/src/net/tls.ara:40,56`) or `@ptrCast([*c]void, stream)` (`compress.ara:335`) names a `[*c]T` target and needs no `trust`. Sizes still truncate to `c_ulong`/`c_uint` via `@truncate`, and handshake/parse errors map to `null`/`error.Failed`. The one `trust` at these boundaries wraps the C call, because calling into C is a separate trust boundary from the pointer decay: `trust { c_posix.write(fd, cstr.constBufPtr(remaining), @truncate(c_ulong, remaining.len)) }` (`std/src/fs/fs.ara:195`).

---

## 13. Stack promotion and allocation elision (OLA-952)

Stdlib collections allocate through an explicit allocator. The compiler may
**stack-promote** or **elide** an allocation only when escape analysis proves
the value never leaves its function frame and the allocator has no declared
observable side effect:

- Frame-local aggregates whose address is never returned, stored into escaping
  storage, passed to an unknown/effectful call, captured by `dyn`/closures,
  compared for address identity, or manufactured through `trust`/raw keep a
  `stack_promote` license. With `--pass=escape_elide` (default in release
  profiles) the LLVM backend emits `llvm.lifetime.start` markers and
  `!araba.stack_promote` metadata so the slot is reclaimable after last use.
- Unique frame-local `@atomicRmw` cells may be rewritten to non-atomic
  load/store. `Send`/`Sync` alone never licenses this — ownership does.
- Full heap→stack rewrite of `rawAlloc`/`create` pairs is residual; the elision
  *license* is computed and verifier-checked today so a later rewrite cannot
  invent a fact.

Audit with `araba --explain-escape`. See
[Compile-time baseline](/docs/design/compile-time-baseline) for measured IR
deltas and [Memory Behavior](/docs/guide/memory) for user-facing
implications.

---

## When to use these yourself

- You almost never need to write `@ptrFromInt([*]T, 1)` outside a collection-like type. Prefer `[]T` slices and `std.alloc.Allocator.alloc(T, ...)` which need no `trust` and no raw types ([Chapter 03](/docs/guide/memory/heap)).
- If you do build a raw-buffer container, copy the same invariant: sentinel `1` while `capacity==0`, guard every deref with a capacity check, restore `1` after free. Match stdlib's `deinit` to avoid use-after-free.
- When an API must hand out a checked `*T` it manufactured, spell it as a `trust fn` claim (`raw *T` in, `*T` out) — never `trust { @ptrFromInt(...) }`, which the compiler rejects. Keep the raw form (`raw *T`, `[*]T`) whenever the caller has no reason to see a checked pointer.
- For FFI, always go through `std/src/mem/cstr.ara` helpers and `?*anyopaque` handles — don't reimplement `@ptrCast` at each call site.
- Any new `trust` site deserves a comment citing which invariant makes it safe — future readers will thank you.

---

## Further reading

- [Pointers & Memory](/docs/guide/memory/views) — checked/raw pointer model and the builtin table
- [Memory Behavior](/docs/guide/memory) — `forget`, `A3029`, provenance
- `std/src/collections/array_list.ara` + `hash_map.ara` — canonical sentinel/raw-buffer containers
- `std/src/mem/alloc.ara` — `SmpAllocator`/`ArenaAllocator`/`FixedBufferAllocator` + `std/src/mem/cstr.ara` + `std/src/mem/mem.ara`
