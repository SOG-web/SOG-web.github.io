---
title: "std.mem.pool"
description: "Generated API reference for std.mem.pool."
sidebar:
  label: "std.mem.pool"
---

# API Reference: `std.mem.pool`

Source: `mem/pool.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const MemoryPool = struct`

The object pool factory. `MemoryPool(Item)` is a type.


**Fields:**

- `allocator`
- `free_head`
- `blocks`
- `growable`
- `live_count`

**Methods:**

- `fn itemSize(...)`

  Payload bytes per item: at least the free-list link.

- `fn itemAlignment(...)`

  Item alignment: at least the link/word alignment.

- `fn headerBytes(...)`

  Bytes reserved before each item for the block-list link. Sized to
  the item alignment so the item address is aligned and the link is
  word-accessible.

- `fn claimItem(...)`

  Free-list items are plain addresses, so `create` manufactures the
  item address and hands it back as a checked `*Item`. Raw never
  silently becomes checked, so that adoption goes through this claim —
  the OLA-932 shape. It is true by construction: the pool owns every
  block on its list, and `create` only reaches the claim with an
  address that came off `free_head` or out of `allocBlock`.

- `fn init(...)`

  An empty pool. `growable == false` means `create` fails once the
  free list is exhausted.

- `fn initCapacity(...)`

  A pool preheated with `num` items.

- `fn addCapacity(...)`

  Allocate `num` more items and push them onto the free list.

- `fn create(...)`

  Take an item from the pool, allocating one when needed and the pool
  is growable.

- `fn destroy(...)`

  Return `item` (which must have come from this pool) to the free
  list. Does not run `Item`'s destructor.

- `fn liveCount(...)`

  Number of items currently handed out.

- `fn reset(...)`

  Reset the pool. `keep_memory` rebuilds the free list from every
  allocated block; `free_all` releases them to the parent. Outstanding
  items must not be used afterwards.

- `fn deinit(...)`

  Release every block back to the parent allocator.

- `fn itemBytes(...)`

  Payload bytes per item (excludes the per-item header).

- `fn allocBlock(...)`

  Allocate one block and return its item address.


## Functions

### `fn readWord(`address`)`

### `fn writeWord(`address, value`)`

## Enums

### `const ResetMode = enum`

- `.keep_memory`
- `.free_all`

