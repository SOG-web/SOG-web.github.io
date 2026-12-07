---
title: "std.collections"
description: "Generated API reference for std.collections."
sidebar:
  label: "std.collections"
---

# API Reference: `std.collections`

Source: `collections/mod.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Dynamic data structures: sequences, maps, sets, queues, and iterators.

This is the aggregate entry point for `std.collections`; each member
re-exports one concrete module.

## Model

Every container is a generic type factory (`ArrayList(i32)`,
`HashMap(u32)`) that captures a `*const dyn Allocator` at construction.
Containers that hold an allocator expose `deinit`; the `Owned*` variants
additionally carry a `drop fn` that calls `deinit` automatically, so they
clean up at scope exit. Unless stated otherwise, element values are copied
in and out (`pop`, `remove`, and `get` return copies); use the `*Ptr`
accessors to borrow in place. Removing an element transfers ownership to
the caller and does **not** drop it.

None of these containers is synchronized; guard shared use with
`std.sync`.

## Members

- `array_list` — `ArrayList(T)` / `OwnedArrayList(T)`, a growable array.
- `hash_map` — `HashMap(V)` (owned string keys), `HashMapKV(K, V)` (POD
keys), and the byte-string `StringHashSet` / `OwnedStringHashSet`, plus
set operations.
- `array_hash_map` — `ArrayHashMap(K, V)`, insertion-ordered map.
- `bit_set` — `BitSet`, dense bits over `[]u64`.
- `deque` — `Deque(T)`, double-ended queue.
- `ring_buffer` — `RingBuffer(T)`, fixed-capacity overwriting queue.
- `priority_queue` — `PriorityQueue(T)`, binary heap with a comparator.
- `linked_list` — `LinkedList(T)`, doubly linked list.
- `hash_set` — `HashSet(T)`, unique POD values, drop-managed.
- `sorted_set` — `SortedSet`, scored members with rank and range queries.
- `byte_queue` — `ByteQueue`, a growable FIFO byte buffer for protocols.
- `iter` — the `Iterator`/`IntoIterator` protocols and adapters.
- `slice` — free algorithms over `[]T` (`sort`, `binarySearch`, ...).
- `cmp` — `Ordering` and comparison helpers.
- `option` — helpers for `?T`.

## Example

A complete program that appends to an `ArrayList`, looks up in a
`HashMap`, and inserts into a `HashSet`. Exit code `0`.

```ara
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");
const hash_map = @import("std.collections.hash_map");
const hash_set = @import("std.collections.hash_set");

fn main() u8 {
var gpa = alloc.SmpAllocator {};
const allocator = &gpa;

var list = array_list.ArrayList(i32).new(allocator);
defer list.deinit();
list.append(10) catch return 1;
list.append(20) catch return 2;
if (list.len() != 2) return 3;

var map = hash_map.HashMap(u32).new(allocator);
defer map.deinit();
map.put("alice", 100) catch return 4;
if ((map.get("alice") orelse 0) != 100) return 5;

// `hash_set.HashSet(T)` has a `drop fn`, so it frees itself at scope
// exit; do not also call `deinit`.
var set = hash_set.HashSet(u64).new(allocator);
_ = set.insert(7) catch return 6;
if (!set.contains(7)) return 7;
return 0;
}
```

---

## Submodules

- [`std.collections.array_hash_map`](/docs/api/generated/std/collections/array_hash_map)
- [`std.collections.array_list`](/docs/api/generated/std/collections/array_list)
- [`std.collections.bit_set`](/docs/api/generated/std/collections/bit_set)
- [`std.collections.bloom_filter`](/docs/api/generated/std/collections/bloom_filter)
- [`std.collections.bstree`](/docs/api/generated/std/collections/bstree)
- [`std.collections.byte_queue`](/docs/api/generated/std/collections/byte_queue)
- [`std.collections.cmp`](/docs/api/generated/std/collections/cmp)
- [`std.collections.deque`](/docs/api/generated/std/collections/deque)
- [`std.collections.fsm`](/docs/api/generated/std/collections/fsm)
- [`std.collections.hash_map`](/docs/api/generated/std/collections/hash_map)
- [`std.collections.hash_set`](/docs/api/generated/std/collections/hash_set)
- [`std.collections.iter`](/docs/api/generated/std/collections/iter)
- [`std.collections.linked_list`](/docs/api/generated/std/collections/linked_list)
- [`std.collections.option`](/docs/api/generated/std/collections/option)
- [`std.collections.pool`](/docs/api/generated/std/collections/pool)
- [`std.collections.priority_queue`](/docs/api/generated/std/collections/priority_queue)
- [`std.collections.quadtree`](/docs/api/generated/std/collections/quadtree)
- [`std.collections.ring_buffer`](/docs/api/generated/std/collections/ring_buffer)
- [`std.collections.slice`](/docs/api/generated/std/collections/slice)
- [`std.collections.sorted_set`](/docs/api/generated/std/collections/sorted_set)

