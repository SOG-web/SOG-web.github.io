---
title: "std.collections.sorted_set"
description: "Generated API reference for std.collections.sorted_set."
sidebar:
  label: "std.collections.sorted_set"
---

# API Reference: `std.collections.sorted_set`

Source: `collections/sorted_set.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

A sorted set of byte-string members, each with a floating-point score.

This is the data structure behind a Redis "sorted set" (`ZADD`, `ZRANK`,
`ZRANGE`, `ZRANGEBYSCORE`, `ZCOUNT`, `ZREM`). Members are unique; they are
kept in ascending order of `(score, member bytes)`, so equal scores are
ordered by the bytes of the member name.

| Operation | Cost |
| --- | --- |
| `add` (insert or change score) | O(log n) |
| `remove`, `rank`, `at(rank)`, `countInScoreRange` | O(log n) |
| `score(member)` | O(1) |

## How it works

Two structures are kept in step:

- a hash map from member to its node, so `score(member)` is instant;
- an *order-statistic treap* (a randomised balanced binary tree whose nodes
know their subtree size), so walking down the tree finds a member's
position in the order (`rank`) or the member at a position (`at`) without
visiting everything.

Nodes live in one growable array and refer to each other by index, so there
are no raw pointers and removed nodes are recycled.

## Ownership

The set copies every member you add; `remove`/`clear`/`deinit` release the
copies. Slices returned by `at` borrow from the set and stay valid until the
next `add`/`remove`/`clear`.

Scores must not be NaN (`add` rejects them). Not thread-safe.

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

if (board.rank("bob") != 0) return 4;     // lowest score first
if (board.rank("alice") != 2) return 5;
const second = board.at(1) orelse return 6;
if (second.score != 82.0) return 7;
return 0;
}
```

---

## Structs

### `const Node = struct`

Internal tree node (public only because it appears in a field type).


**Fields:**

- `member`
- `score`
- `prio`
- `left`
- `right`
- `size`
- `live`

### `const Entry = struct`

One member and its score, as returned by `SortedSet.at`.


**Fields:**

- `member`
- `score`

### `const SortedSet = struct`

**Fields:**

- `allocator`
- `nodes`
- `index`
- `root`
- `free_head`
- `length`
- `rng`

**Methods:**

- `fn new(...)`

  An empty set. Treap balance uses a fixed internal seed, so the shape for
  a given insert order is reproducible.

- `fn len(...)`

  Number of members.

- `fn isEmpty(...)`
- `fn sizeOf(...)`
- `fn leftOf(...)`
- `fn rightOf(...)`
- `fn setLeft(...)`
- `fn setRight(...)`
- `fn refresh(...)`
- `fn compareNode(...)`

  Order of node `n` against the key `(score, member)`.

- `fn merge(...)`

  Join two treaps where every key in `a` is below every key in `b`.

- `fn split(...)`

  Split into (nodes with key < `(score, member)`, nodes with key >= it).

- `fn takeFree(...)`
- `fn newNode(...)`

  Allocate a node holding a private copy of `member`.

- `fn releaseNode(...)`
- `fn freeAllMembers(...)`
- `fn erase(...)`

  Remove the node with exactly key `(score, member)` from the treap rooted
  at `t`; returns the new root of that subtree.

- `fn add(...)`

  Insert `member` with `score`, or change its score if it already exists.
  Fails with `InvalidScore` for NaN and `OutOfMemory` when storage cannot
  grow (the set is left unchanged).

- `fn remove(...)`

  Remove `member`. Returns false if it was not present.

- `fn score(...)`

  The score of `member`, or `null`.

- `fn contains(...)`
- `fn rank(...)`

  Zero-based position of `member` in ascending order (`ZRANK`), or `null`.
  The highest-scored member has rank `len() - 1`; `ZREVRANK` is
  `len() - 1 - rank`.

- `fn at(...)`

  The member at zero-based position `position`, or `null` when out of
  range. Walk a range by calling `at(start)`, `at(start + 1)`, …

- `fn countBelowScore(...)`

  How many members have a score below `value` (or at most `value` when
  `inclusive` is true). This is also the rank of the first member at or
  above that boundary, the starting point for `ZRANGEBYSCORE`.

- `fn countInScoreRange(...)`

  Number of members whose score is within `[min, max]` (`ZCOUNT`); pass
  `min_exclusive` / `max_exclusive` for `(min` / `(max` bounds.

- `fn clear(...)`

  Remove every member.

- `fn deinit(...)`

  Release all storage now (also done automatically at scope exit).


## Functions

### `fn compareBytes(`a, b`)`

### `fn compareKeys(`score_a, member_a, score_b, member_b`)`

Order of `(score_a, member_a)` against `(score_b, member_b)`.


## Enums

### `const AddResult = enum`

- `.added`
- `.updated`
- `.unchanged`

