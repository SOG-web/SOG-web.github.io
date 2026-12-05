---
title: Recursive value types
description: Owning recursive slices are the sanctioned owner-coupled form for DOM-style trees; intrusive self-referential pointers stay rejected.
sidebar:
  label: Recursive types
  order: 12
---

# Recursive value types

JSON, YAML, CBOR, and similar document models need a value type that contains a
sequence of the same value type. The borrow discipline rejects *intrusive*
self-referential checked pointers but sanctions an owner-coupled form for
recursive *sequences*.

## Sanctioned form: owning recursive slice

```ara
const Value = struct {
    const Self = @This();

    kind: u8,
    /// Heap-backed child sequence. Moves with `Self`; `deinit` frees it.
    items: []Value,
};
```

- The field type is a checked slice of the enclosing struct (`[]Self` /
  `[]const Self`, or a sentinel slice of `Self`).
- Storage is heap-allocated; the slice is a bounded view that moves with the
  owner. Child accessors (`items`, `at`, `children`) return checked views into
  that storage.
- `deinit` walks children then frees the allocation. Nested values returned by
  accessors borrow the parent's storage and must not free it themselves.

Prefer this over raw workarounds (`items: [*]Value` + `items_len`, or
`items: []*Value`) whenever the children form an owned sequence.

## Still rejected: intrusive pointers

```ara
const Node = struct {
    next: ?*Node, // error[A3009]: self-referential checked pointer …
};
```

A checked `*Self` / `?*Self` field can point into stack or sibling storage that
moves. Ordinary `move` does not make such types safe. Use one of:

1. **Owning recursive slice** (above) for DOM-style trees.
2. **Arena indices** — store nodes in an owner-allocated buffer and link by
   `usize` index / bounded view into that buffer — the sanctioned pattern for
   address-stable arenas.
3. **`raw *Self`** only at a deliberate trust boundary when an intrusive layout
   is required.

`tests/compile_fail/self_referential_checked_field.ara` locks the rejection;
`tests/bootstrap/recursive_tree.ara` locks the owning-slice pattern.

## Std encoding

`std.encoding.json`, `yaml`, and `cbor` use owning recursive child storage so
callers get checked child views without carrying raw many-pointers or
pointer-to-node bookkeeping themselves.
