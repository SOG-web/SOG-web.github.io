---
title: Collections
description: std.collections — growable lists, hash maps and sets, queues, heaps, bit sets, sorted sets, iterators, and slice algorithms.
sidebar:
  label: Collections
  icon: layers
  order: 3
---

`std.collections` holds the containers you reach for when an array of a fixed
size is not enough: a list that grows, a map from names to values, a queue, a
priority heap.

## When to reach for it

Use a collection when the number of items is not known until the program runs.
If you know the size up front, a plain array (`[8]i32`) or a slice is simpler and
needs no allocator.

| You need | Use |
| --- | --- |
| A list that grows at the end | `ArrayList(T)` |
| Look up a value by a text key | `HashMap(V)` (or `ArrayHashMap(V)` to keep insertion order) |
| Look up a value by a number or other fixed-size key | `HashMapKV(K, V)` |
| "Have I seen this before?" | `HashSet(T)`, or `StringHashSet` for text |
| First in, first out | `Deque(T)` |
| A fixed-size buffer that overwrites the oldest entry | `RingBuffer(T)` |
| Always take the smallest (or largest) next | `PriorityQueue(T)` |
| Ranked members with scores | `SortedSet` |
| Raw bytes arriving in chunks | `ByteQueue` |
| Flags packed one bit each | `Bitset` |

A container stores its elements on the heap, so it needs an *allocator*: the
object that hands out memory. Text strings and byte buffers live in
[Memory and allocators](/docs/api/std/memory); text-specific types are in
[Text](/docs/api/std/text).

## Import

Import the leaf you need, as the examples on this page do:

```ara
const array_list = @import("std.collections.array_list");
const hash_map = @import("std.collections.hash_map");
```

The other leaves are `array_hash_map`, `hash_set`, `bit_set`, `deque`,
`ring_buffer`, `priority_queue`, `linked_list`, `sorted_set`, `byte_queue`,
`iter`, `slice`, `cmp`, and `option`.

## A first example

This program builds a list, inserts and removes an element, and checks the
result. It exits with `0` when every check holds.

```ara
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    var list = array_list.ArrayList(i32).new(allocator);
    defer list.deinit();
    list.append(10) catch return 1;
    list.append(20) catch return 2;
    list.insert(0, 5) catch return 3;

    if (list.len() != 3) return 4;
    if (list.asSlice()[0] != 5) return 5;

    const removed = list.orderedRemove(1) orelse return 6;
    if (removed != 10) return 7;
    if (list.len() != 2) return 8;
    return 0;
}
```

Three things to notice:

- `ArrayList(i32)` is a *generic type*: a function that takes a type and returns
  a new type. `.new(allocator)` builds an empty list that remembers the
  allocator.
- `append` can fail (`alloc.AllocError`, meaning out of memory), so it returns an
  error union. `catch return 1` leaves `main` with exit code `1` if it fails.
- `defer list.deinit()` frees the list's memory when `main` returns.

## Key types and functions

Every container takes `*const dyn alloc.Allocator` in `new` and keeps it. None of
them is synchronized: if two threads share one, guard it with
[`std.sync`](/docs/api/std/sync).

### Sequences

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `ArrayList(T).new(allocator)` | Empty growable array | no | no allocation until the first `append` |
| `append`, `appendSlice`, `insert`, `insertSlice`, `appendNTimes`, `resize` | Add or shape elements; they copy values | yes (`AllocError`) | the list owns its storage |
| `appendMove`, `insertMove` | Add a value that owns a resource; the value is moved in | yes | the list owns the moved value |
| `pop`, `remove`, `swapRemove`, `orderedRemove` | Remove an element, returning `?T` | no (`null` if out of range) | the removed element is handed to the caller |
| `len`, `capacity`, `isEmpty`, `asSlice`, `getPtr`, `getPtrMut`, `last`, `lastPtr` | Look at the list | no | borrowed view, invalid after the next change |
| `toOwnedSlice` | Hand the contents out as a new exact-size slice | yes | caller owns the slice and frees it with the same allocator |
| `fromOwnedSlice(allocator, slice)` | Adopt a slice allocated with that allocator | no | the list takes ownership |
| `deinit` | Release the storage | no | frees the memory |
| `Deque(T)`: `pushBack`, `pushFront`, `popBack`, `popFront`, `peekFront`, `peekBack`, `get` | Queue or stack at both ends, O(1) at each end | push: yes; pop: returns `?T` | drop-managed (frees itself) |
| `RingBuffer(T).init(allocator, capacity)`: `push`, `pushOverwrite`, `pop`, `peek`, `isFull` | Fixed-capacity circular buffer; `push` returns `false` when full, `pushOverwrite` evicts the oldest | `init`: yes | drop-managed |
| `PriorityQueue(T).new(allocator, compare)`: `push`, `peek`, `pop` | Binary heap ordered by `compare(*const T, *const T) bool` | `push`: yes | drop-managed |
| `LinkedList(T)`: `pushBack`, `pushFront`, `popFront`, `popBack` | One heap node per element | push: yes | drop-managed |

### Maps and sets

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `HashMap(V)` | Map from byte-string keys to `V`; `put`, `get`, `contains`, `remove`, `getOrPutValue`, `fetchPut`, `clear` | `put`, `getOrPutValue`, `fetchPut`: yes | a successful `put` stores its own copy of the key; call `deinit` |
| `HashMapKV(K, V)` | Same table with keys of type `K` | `put`: yes | call `deinit` |
| `ArrayHashMap(V)` | Byte-string keys, iterated in insertion order | `put`: yes | call `deinit` |
| `HashSet(T)` | Unique values; `insert` returns `bool` (was it new) | `insert`: yes | drop-managed |
| `StringHashSet` | Unique byte strings; stores copies | `insert`: yes | call `deinit` |
| `SortedSet` | Unique members each with an `f64` score, ordered by score then bytes | `add`: yes (`InvalidScore` for NaN) | stores copies; call `deinit` |
| `ByteQueue` | Growable first-in, first-out byte buffer | `append`, `ensureWritable`: yes | call `deinit` |
| `Bitset` | Bits over a caller-provided `[]u64` | no | borrows the buffer, allocates nothing |

The `Owned*` variants (`OwnedArrayList(T)`, `OwnedHashMap(V)`,
`OwnedStringHashSet`) behave like their plain twins but free themselves at scope
exit.

### Algorithms

| Name | What it does | Can it fail | Allocates |
| --- | --- | --- | --- |
| `slice.sort(T, values)`, `sortBy`, `reverse`, `fill`, `swap` | In-place algorithms over `[]T` | no | no |
| `slice.binarySearch(T, values, target)`, `indexOf`, `contains`, `eql` | Search and compare | no (`null` when absent) | no |
| `iter.map`, `filter`, `enumerate`, `take`, `skip`, `zip` | Lazy adapters | no | no |
| `iter.count`, `fold`, `any`, `all`, `find`, `collect` | Consumers | `collect`: yes | `collect` allocates |
| `cmp.compare`, `cmp.compareBytes`, `option.unwrapOr` | Three-way comparison and optional helpers | no | no |

## Common patterns

### Count things with a hash map

`HashMap(V)` is an *open-addressed* table: it stores entries in one array and
probes nearby slots on a collision. `getOrPutValue` returns a pointer to the
value for a key, inserting a default first when the key is new. That makes a
counter one line.

```ara
const alloc = @import("std.mem.alloc");
const hash_map = @import("std.collections.hash_map");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    var scores = hash_map.HashMap(u32).new(allocator);
    defer scores.deinit();
    scores.put("alice", 100) catch return 1;
    scores.put("bob", 200) catch return 2;
    if ((scores.get("alice") orelse 0) != 100) return 3;
    if (!scores.contains("bob")) return 4;

    const slot = scores.getOrPutValue("alice", 0) catch return 5;
    slot.* = slot.* + 1;
    if ((scores.get("alice") orelse 0) != 101) return 6;
    return 0;
}
```

`fetchPut(key, value)` stores a value and returns the one it replaced.
`ensureTotalCapacity(count)` reserves room before a bulk load so the table
rehashes once. `clear()` empties the map and releases its table;
`clearRetainingCapacity()` empties it and keeps the storage for refilling.

### Keys that are not text, and sets

```ara
const alloc = @import("std.mem.alloc");
const hash_map = @import("std.collections.hash_map");
const hash_set = @import("std.collections.hash_set");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    var ages = hash_map.HashMapKV(u64, i32).new(allocator);
    defer ages.deinit();
    ages.put(1, 42) catch return 1;
    const entry = ages.getOrPutValue(2, 7) catch return 2;
    if (entry.value_ptr.* != 7) return 3;

    var set = hash_set.HashSet(u64).new(allocator);
    _ = set.insert(7) catch return 4;
    if (!set.contains(7)) return 5;

    var names = hash_map.StringHashSet.new(allocator);
    defer names.deinit();
    names.insert("alice") catch return 6;
    if (!names.contains("alice")) return 7;
    return 0;
}
```

The `HashSet(u64)` frees itself at scope exit. `StringHashSet` needs the explicit
`deinit`.

### Sort a slice and keep a priority queue

The slice algorithms take the element type as their first argument, because
passing a slice alone does not infer `T` yet: write `slice.sort(i32, values[0..])`.
Comparators are plain functions: a named function or a closure without captures.

```ara
const alloc = @import("std.mem.alloc");
const slice = @import("std.collections.slice");
const priority_queue = @import("std.collections.priority_queue");

fn descending(a: *const i32, b: *const i32) bool {
    return a.* > b.*;
}

fn main() u8 {
    var values: [5]i32 = [3, 1, 4, 1, 5];
    slice.sort(i32, values[0..]);
    if (values[0] != 1 or values[4] != 5) return 1;
    if (slice.binarySearch(i32, values[0..], 4) == null) return 2;

    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;
    var queue = priority_queue.PriorityQueue(i32).new(allocator, descending);
    queue.push(2) catch return 3;
    queue.push(9) catch return 4;
    if ((queue.pop() orelse 0) != 9) return 5;
    return 0;
}
```

A closure that captures a variable has a different function type and is
rejected (diagnostic A3009, see the
[diagnostics list](/docs/language-reference/diagnostics)). Pass state through a
named function or another data structure instead.

### Buffer a network stream with `ByteQueue`

Data read from a socket arrives in arbitrary chunks: half a command, three
commands and the start of a fourth. `ByteQueue` holds those bytes until you can
parse a whole message.

```text
   socket ──read──►  [ consumed | readable bytes | free space ]
                                  ▲ parse here    ▲ next read lands here
```

```ara
const alloc = @import("std.mem.alloc");
const byte_queue = @import("std.collections.byte_queue");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    var q = byte_queue.ByteQueue.new(&gpa);
    defer q.deinit();

    q.append("PING\r\nPI") catch return 1;       // a chunk ends mid-message
    const end = q.indexOfCrlf() orelse return 2;
    if (end != 4) return 3;                       // "PING" is complete
    q.consume(end + 2);                           // drop "PING\r\n"
    if (q.len() != 2) return 4;                   // "PI" is still waiting
    q.append("NG\r\n") catch return 5;
    if ((q.indexOfCrlf() orelse 99) != 4) return 6;
    return 0;
}
```

`writable()` and `commit(n)` let you read straight into the free space with no
extra copy. Slices from `readable()` and `writable()` are views: `append`,
`ensureWritable`, `consume`, and `clear` can move or drop the bytes, so fetch
them again afterwards.

### Ranked members with `SortedSet`

`SortedSet` keeps unique byte-string members, each with an `f64` score, ordered
by `(score, member bytes)`. Everything that depends on order is O(log n), and
looking up a member's score is O(1). It is the structure behind a leaderboard.

```ara
const alloc = @import("std.mem.alloc");
const sorted_set = @import("std.collections.sorted_set");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    var board = sorted_set.SortedSet.new(&gpa);
    defer board.deinit();

    _ = board.add("alice", 90.0) catch return 1;
    _ = board.add("bob", 75.5) catch return 2;
    _ = board.add("carol", 82.0) catch return 3;

    if ((board.rank("bob") orelse 99) != 0) return 4;    // lowest score first
    if ((board.rank("alice") orelse 99) != 2) return 5;
    const second = board.at(1) orelse return 6;
    if (second.score != 82.0) return 7;

    if (board.countInScoreRange(80.0, 100.0, false, false) != 2) return 8;

    const result = board.add("bob", 99.0) catch return 9;
    if (result != .updated) return 10;
    if ((board.rank("bob") orelse 99) != 2) return 11;
    return 0;
}
```

`add` returns `.added`, `.updated`, or `.unchanged`. `rank(member)` is the
zero-based position in ascending order. `at(position)` returns an `Entry` whose
`member` bytes belong to the set until the next change.

### Walk a map slot by slot

`HashMap(V)` is an array of *slots*. Each slot is empty, filled, or a tombstone
(a deleted entry). A cursor-style scan, a random pick, and a sampling evictor
all need to look at slots directly, and they can do it without allocating:

| Method | Result |
| --- | --- |
| `slotCount()` | Number of slots (valid numbers are `0 .. slotCount()`) |
| `nextFilledSlot(from)` | The first filled slot at or after `from`, or `null` |
| `keyAtSlot(slot)` / `valueAtSlot(slot)` | Borrowed key / value pointer, or `null` if the slot is not filled |
| `filledSlotNear(random)` | A filled slot chosen by a random number you supply |

```ara
const alloc = @import("std.mem.alloc");
const hash_map = @import("std.collections.hash_map");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    var map = hash_map.HashMap(u32).new(&gpa);
    defer map.deinit();
    map.put("a", 1) catch return 1;
    map.put("b", 2) catch return 2;
    map.put("c", 3) catch return 3;

    var sum: u32 = 0;
    var cursor: usize = 0;
    while (map.nextFilledSlot(cursor)) |slot| {
        const value = map.valueAtSlot(slot) orelse return 4;
        sum = sum + value.*;
        cursor = slot + 1;
    }
    if (sum != 6) return 5;
    return 0;
}
```

Slot numbers mean something only until the next `put` or `remove`, because the
table may be rebuilt and move every entry.

### Bits, comparison, and options

`Bitset` is `{ words: []u64, bit_capacity: usize }`. `init(words, bit_capacity)`
borrows a zeroed buffer of at least `(bit_capacity + 63) / 64` words. It neither
allocates nor resizes.

| API | Meaning |
| --- | --- |
| `set`, `clear`, `toggle` | change one bit; an out-of-range index is ignored |
| `isSet` | read one bit; out of range is `false` |
| `countOnes` | count within `bit_capacity` |
| `clearAll`, `setAll` | reset or fill the declared bit range |
| `unionInPlace`, `intersectInPlace`, `differenceInPlace` | combine two sets over the shorter word span |
| `collectIndices(out)` | write the set indexes to `out`, smallest first, and return the count |

```ara
const bit_set = @import("std.collections.bit_set");

fn fragment() usize {
    var words = [1]u64{ 0 };
    var out = [1]usize{ 0 };
    var set = bit_set.init(words[0..], 65);
    set.set(64);
    if (!set.isSet(64) or set.countOnes() != 1) return 1;
    return set.collectIndices(out[0..]);
}
```

`std.collections.cmp` has `Ordering` (`Less`, `Equal`, `Greater`), `compare`,
`compareBytes`, `eq`, and `less`. `std.collections.option` has `unwrapOr`,
`isSome`, and `isNone`. They are conveniences around an exhaustive `switch`; they
do not change how optionals are stored.

## Pitfalls

**Pick one owner.** A container frees itself in one of two ways. Plain
containers (`ArrayList`, `HashMap`, `HashMapKV`, `ArrayHashMap`, `StringHashSet`,
`SortedSet`, `ByteQueue`) need an explicit `defer x.deinit()`. Drop-managed ones
(`HashSet`, `Deque`, `RingBuffer`, `LinkedList`, `PriorityQueue`, and every
`Owned*` variant) free themselves at scope exit. Copying a live plain container
gives you two values that both think they own the storage, and both will free it.
Move it instead. See [Memory in Àrà](/docs/guide/memory) and
[moves and drops](/docs/guide/memory/moves-and-drops).

**Removing hands the element to you.** `pop`, `remove`, `swapRemove`,
`orderedRemove`, and `fetchRemove` return the element and do not drop it. If the
element owns a resource, you now own that resource. `clear` drops every element
and keeps the allocation; `deinit` drops the elements and releases the storage.

**Views die when the container changes.** `asSlice`, `getPtr`, `getPtrMut`,
`last`, `lastPtr`, `valueAtSlot`, and the `getOrPutValue` pointer all point into
the container's storage. The next `append`, `put`, `remove`, `clear`, or
`consume` can move or free that storage, and the old pointer then reads freed
memory. Re-fetch after every change.

**The allocator must outlive the container.** A container keeps the allocator you
gave it. If the allocator is destroyed first, `deinit` calls into freed memory.

**Allocation can fail.** Every method that can grow returns `alloc.AllocError!`.
Handle it with `try`, `catch`, or `orelse` rather than ignoring it.

**`HashMap` copies keys; `HashMapKV` does not need to.** `HashMap(V).put` stores
its own copy of the key bytes and frees them for you. `HashMapKV(K, V)` keys are
plain `K` values.

**Name the element type.** `slice.sort(i32, values[0..])` needs the `i32`; a bare
`slice.sort(values[0..])` does not infer it.

## Status

<Status id="std.core" />

## Full API

Every declaration, with its source comment, is in the generated reference:
[std.collections](/docs/api/generated/std/collections), and per leaf, for example
[array_list](/docs/api/generated/std/collections/array_list),
[hash_map](/docs/api/generated/std/collections/hash_map), and
[slice](/docs/api/generated/std/collections/slice).
