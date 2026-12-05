---
title: "A store's KEYS command: ownership, allocation, and sorting"
description: Implement Store.getkeys with an explicit allocator, return a sorted key snapshot, and get the free-once rule right.
sidebar:
  label: KEYS command
  icon: list
  order: 2
---

A Redis-style key-value store needs a `KEYS` command: "give me the keys I
currently hold." The interesting part is not the loop — it is deciding who owns
the returned list, who frees it, and what the elements actually point at.

This tutorial builds `Store.getkeys` on top of `HashMap(String)`, using explicit
allocator passing throughout. It ends with a complete program; the intermediate
variations are fragments.

## What you are building

A small `Store` with three operations:

- `new(allocator)` — create the backing map;
- `set(key, value)` — move an owned `String` into the map;
- `getkeys(allocator)` — return the current keys, sorted.

The shape we end with:

```ara
pub fn getkeys(self: *const Self, allocator: *const dyn Allocator) alloc.AllocError![][]const u8
```

Read that signature carefully. It says: the caller passes the allocator, the
function can fail with `AllocError`, the outer slice belongs to the caller, and
each element is a borrowed `[]const u8` view.

## The store, with an explicit allocator

```ara
const hash_map = @import("std.collections.hash_map");
const HashMap = hash_map.HashMap;
const alloc = @import("std.mem.alloc");
const Allocator = alloc.Allocator;
const String = @import("std.text.string").String;

pub const Store = struct {
    const Self = @This();

    data: HashMap(String),

    pub fn new(allocator: *const dyn Allocator) Store {
        return .{ .data = HashMap(String).new(allocator) };
    }

    drop fn(self: *Self) void {
        self.data.deinit();
    }

    pub fn set(self: *Self, key: []const u8, value: move String) alloc.AllocError!void {
        try self.data.putMove(key, move value);
    }
};
```

`Store` does **not** store an allocator of its own. `HashMap` keeps the
allocator it was created with because `deinit` must free every duplicated key
and the backing arrays. `getkeys` needs an allocator for a different reason: it
creates a new value whose owner is the caller. Passing the allocator in keeps
allocation and free symmetric:

```ara
const keys = try store.getkeys(allocator);
defer allocator.free([]const u8, keys);
```

The allocator passed to `getkeys` does not have to be the one passed to
`Store.new`. Each allocation is simply freed with the allocator that made it.
That flexibility is the point: a request can hand you an arena, a pool, or a
test allocator, and the store does not get a vote.

Inside hosted `main`, `app.allocator` is that handle. `process.allocator()`
reads the same capability from the ambient context; passing `app.allocator`
explicitly is what keeps the dependency visible at every call site.

## Why `self.data.keys` is not the key list

It is tempting to write:

```ara
const keys = self.data.keys; // not a []const []const u8
```

But `HashMap(V)` is an open-addressing table (`std/src/collections/hash_map.ara`):

```ara
keys: [*][]u8,
values: [*]V,
states: [*]SlotState,
length: usize,
capacity: usize,
```

`keys` is a many-item pointer to **raw slots**, not a slice. It has no length,
and only slots whose `states` entry is `.filled` contain a live key. Empty
slots hold the sentinel `@ptrFromInt([*][]u8, 1)`, and removed slots are
`.tombstone`. Slicing the raw array would hand back garbage entries and the
wrong element type.

The module already ships the supported enumerator:

```ara
pub fn mapKeys(map: *const HashMap(V: type), out: [][]const u8) usize
```

It walks the slots, skips `.empty` and `.tombstone`, writes each live key into
`out`, and returns how many it wrote. That is the function `getkeys` should
build on.

## Decide who owns the returned list

There are four practical shapes. Only the first two are usually worth writing.

| Shape | Signature | Allocations | Use when |
| --- | --- | --- | --- |
| Allocating snapshot | `getkeys(&self, allocator) AllocError![][]const u8` | 1 | The caller wants one value it can pass around. This tutorial. |
| Caller buffer | `getkeysInto(&self, out: [][]const u8) usize` | 0 | A command path with a reusable buffer. |
| Iterator | not available for `HashMap(String)` today | 0 | Use for non-resource values only. |
| Deep copy | `getkeysOwned(&self, allocator) AllocError![][]u8` | n + 1 | Keys must outlive removals or the store itself. |

**Why the iterator is out.** `HashMap(V)` implements `IntoIterator`, and
`for (map) |entry|` works for values such as `HashMap(u64)`. But `MapEntry(V)`
contains `value: V`, and the iterator copies it out of the slot. `String` is
`@(resource)`, so a `HashMap(String)` iterator cannot be instantiated:

```text
error[A3009]: IntoIter does not implement Iterator (missing next)
```

That is the same resource-copy rule that makes `HashMap(String).get` a
compile-time error; use `getPtr` or `remove` when the value matters. For keys,
`mapKeys` sidesteps the value entirely.

**Why deep copies are rare.** The snapshot's elements are views into the map's
own key bytes. They stay valid while the entry exists. `remove` frees those
bytes, so a view held past a delete dangles. If the caller must keep keys after
removals, copy each key explicitly:

```ara
fn freeOwnedPrefix(allocator: *const dyn Allocator, keys: [][]u8, count: usize) void {
    var i: usize = 0;
    while (i < count) : (i += 1) {
        allocator.free(u8, keys[i]);
    }
    allocator.free([]u8, keys);
}

pub fn getkeysOwned(self: *const Self, allocator: *const dyn Allocator) alloc.AllocError![][]u8 {
    const views = try allocator.alloc([]const u8, self.data.len());
    defer allocator.free([]const u8, views);
    _ = hash_map.mapKeys(&self.data, views);

    const out = try allocator.alloc([]u8, views.len);
    var i: usize = 0;
    errdefer freeOwnedPrefix(allocator, out, i);
    while (i < views.len) : (i += 1) {
        out[i] = try allocator.dupe(u8, views[i]);
    }
    return out;
}
```

The caller then frees each `[]u8` before freeing the outer `[][]u8`. That is
real ownership, with two levels of cleanup and two ways to get it wrong.

## The allocating snapshot

```ara
pub fn getkeys(self: *const Self, allocator: *const dyn Allocator) alloc.AllocError![][]const u8 {
    const out = try allocator.alloc([]const u8, self.data.len());
    _ = hash_map.mapKeys(&self.data, out);
    return out;
}
```

Three decisions are visible here:

1. **`*const Self`.** Enumerating keys does not mutate the store, so the method
   takes a shared borrow.
2. **`self.data.len()` is the exact count.** `len()` counts filled entries, and
   `mapKeys` writes one element per filled entry. The allocation and the write
   cannot disagree.
3. **Return the whole allocation.** Do not return `out[0..count]`. Today
   `count == out.len`, but if that ever changes, a truncated slice frees fewer
   bytes than were allocated, and a checking allocator reports a length
   mismatch. Keep the buffer you allocated.

The elements are borrowed views. The map owns the key bytes; the caller owns
only the outer slice. That division is what makes the free rule simple.

Some APIs return `(count, keys)` so the same shape can also describe a larger
caller buffer. For an exactly-sized snapshot the count is always `keys.len`, so
the tuple adds a second value to keep in sync for no new information. Keep the
pair only when the buffer can be larger than the result — and even then, free
the whole buffer, never `buffer[0..count]`.

## Allocation errors are not store errors

A store that only has `NotFound` cannot describe `getkeys`:

```ara
pub const StoreError = error {
    NotFound,
};
```

`getkeys` never produces `NotFound`; it produces `OutOfMemory`. Use the error
set that actually names the failure:

```ara
pub fn getkeys(self: *const Self, allocator: *const dyn Allocator) alloc.AllocError![][]const u8
```

If you want one public error name for the whole store, compose the sets:

```ara
pub const KeysError = error(StoreError, alloc.AllocError) {};
```

That compiles, but the resulting set advertises `NotFound` on a method that can
never return it, and every `switch` over the error grows a case that cannot
happen. Prefer the smaller set unless the API genuinely needs one unified type.

## Free the outer slice, not the elements

This is the mistake that produces a type error rather than a leak:

```ara
for (keys) |key| {
    allocator.free([]const u8, key); // A3009
}
```

`free` is generic over the element type:

```ara
fn free(self: *const Self, items: []T: type) void
```

So `free([]const u8, ...)` expects `items: []T` where `T = []const u8`, which is
`[][]const u8`. `key` is a single `[]const u8`. More importantly, even if the
types lined up, the loop would free the same outer allocation once per key. The
only allocation `getkeys` made is the outer slice:

```ara
const keys = try store.getkeys(allocator);
defer allocator.free([]const u8, keys);

for (keys) |key| {
    // key is a borrowed view into the map; do not free it
}
```

Free the outer slice once, with the allocator that created it. The map frees the
key bytes when an entry is removed or `Store`'s `drop` runs.

## Sort the snapshot

Sorting happens after collection because `HashMap` has no ordered mode, and it
is an in-place operation over the outer slice:

```ara
const slice = @import("std.collections.slice");
const str = @import("std.text.str");

slice.sortBy(out, str.lessThan);
```

Plain `slice.sort` does **not** work on keys. It is implemented with `<`, and
byte slices only support `==` and `!=`:

```text
error[A3009]: byte-slice comparison only supports == and !=
```

`sortBy` takes the order explicitly:

```ara
pub fn sortBy(slice: []T: type, less: fn(T, T) bool) void
```

`str.lessThan` is lexicographic byte order. The sort is an in-place heapsort:
`O(n log n)`, no allocation, and not stable. Instability does not matter here
because map keys are unique.

A custom order is just another predicate. Descending:

```ara
fn lessReverse(a: []const u8, b: []const u8) bool {
    return str.lessThan(b, a);
}
```

Then `slice.sortBy(out, lessReverse)`. Because the comparison is lexical,
`"key10"` sorts before `"key2"`; encode numeric or natural ordering in the
predicate if the command needs it.

## Variation: a caller-provided buffer

When the command path already owns a reusable buffer, skip the allocation:

```ara
pub fn getkeysInto(self: *const Self, out: [][]const u8) usize {
    return hash_map.mapKeys(&self.data, out);
}
```

The caller owns the buffer and decides where it lives:

```ara
var buf: [16][]const u8 = [""];
const n = store.getkeysInto(buf[..]);
for (buf[0..n]) |key| {
    // sorted here? sort buf[0..n] if the command requires it
}
```

This shape has no error path and no allocation. If `out` is smaller than the
number of keys, `mapKeys` fills what fits and returns that count, so always use
the returned prefix. Sorting, if needed, applies to the same prefix:
`slice.sortBy(buf[0..n], str.lessThan)`.

## Complete program

Save this as `store.ara`, then compile and run it:

```bash
araba store.ara store && ./store
```

```ara
const hash_map = @import("std.collections.hash_map");
const HashMap = hash_map.HashMap;
const slice = @import("std.collections.slice");
const str = @import("std.text.str");
const alloc = @import("std.mem.alloc");
const Allocator = alloc.Allocator;
const String = @import("std.text.string").String;
const process = @import("runtime.process");

pub const Store = struct {
    const Self = @This();

    data: HashMap(String),

    pub fn new(allocator: *const dyn Allocator) Store {
        return .{ .data = HashMap(String).new(allocator) };
    }

    drop fn(self: *Self) void {
        self.data.deinit();
    }

    pub fn set(self: *Self, key: []const u8, value: move String) alloc.AllocError!void {
        try self.data.putMove(key, move value);
    }

    /// The outer slice is caller-owned; each element is a borrowed view into
    /// the map. Free the outer slice with the same allocator.
    pub fn getkeys(self: *const Self, allocator: *const dyn Allocator) alloc.AllocError![][]const u8 {
        const out = try allocator.alloc([]const u8, self.data.len());
        _ = hash_map.mapKeys(&self.data, out);
        slice.sortBy(out, str.lessThan);
        return out;
    }
};

pub fn main(app: *process.App) anyerror!void {
    const allocator = app.allocator;

    var store: Store = .new(allocator);
    var first = try String.from(allocator, "1");
    try store.set("session:2", move first);
    var second = try String.from(allocator, "2");
    try store.set("session:1", move second);
    var third = try String.from(allocator, "3");
    try store.set("anonymous", move third);

    const keys = try store.getkeys(allocator);
    defer allocator.free([]const u8, keys);

    for (keys) |key| {
        app.console.print(key);
        app.console.print("\n");
    }
}
```

Output, sorted even though the keys were inserted out of order:

```text
anonymous
session:1
session:2
```

## Recap

- `HashMap(V).keys` is a raw slot array, not a key list. `mapKeys` compacts the
  live entries.
- The return type names the owner. With explicit allocator passing, the caller
  also receives the allocator obligation, so allocation and free stay symmetric.
- The outer slice is the allocation. Each element is a borrowed view; freeing
  `key` inside the loop is both the wrong type and the wrong ownership.
- Sort after collection with `slice.sortBy` and a byte-slice predicate;
  `slice.sort` cannot compare byte slices.
- Return `AllocError`, not a store-local error set, for a method whose only
  failure is allocation.

Next, revisit [Errors and Cleanup](/docs/guide/errors-and-cleanup) for the
`catch`/`orelse` fallback rules, and
[Standard Library](/docs/guide/standard-library) for the allocation and
collection APIs this tutorial uses.
