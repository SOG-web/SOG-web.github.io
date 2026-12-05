---
title: "@(stable_address)"
description: Declare that a type's storage keeps its address when the owner moves.
sidebar:
  label: "@(stable_address)"
---

<RefHeader kind="Attribute · Struct, function" status="language.provenance" />

## Syntax

```ara
@(stable_address)
pub const Pool = struct {
    items: []u8,
};
```

## Rules

<Rules>
  <Rule n="R1">`@(stable_address)` is a promise by the type's author: the out-of-line storage it owns (a heap slice, a pointer, an owned container) does not change address when the owner is moved.</Rule>
  <Rule n="R2">Because of that promise, a view into the storage can stay live while the owner is moved. Without the attribute, `move owner` while a checked view is live is **A3031**.</Rule>
  <Rule n="R3">Stability is a declared property, never inferred from a type's name. A third-party type that is merely called `ArrayList` is address-sensitive unless it declares the attribute.</Rule>
  <Rule n="R4">The attribute cannot make a storage-less value stable. A struct with no pointer, slice, or owned-container field keeps its bytes in the slot that `move` vacates, so moving it while viewed stays **A3031**.</Rule>
  <Rule n="R5">The compiler checks the promise against the type's own methods. A method that replaces or grows the storage without `@(may_reallocate)` contradicts it (**A3072**). A declared relocation is the documented shape for a growable list.</Rule>
  <Rule n="R6">`@(stable_address)` and [`@(may_reallocate)`](/docs/language-reference/attributes/may-reallocate) are opposite promises. One says the address survives a move. The other says element views do not survive a call.</Rule>
</Rules>

## Example: a view that survives a move

<Program
  file="pool.ara"
  code={`const mem = @import("std.mem");

@(stable_address)
pub const Pool = struct {
    items: []u8,
};

pub fn main() u8 {
    const allocator = mem.SmpAllocator {};
    const backing = allocator.alloc(u8, 4) catch return 1;   // real heap storage
    var pool = Pool { .items = backing };
    const view = &pool;
    const moved = move pool;                // R2: allowed, the storage stays put
    _ = view;
    _ = moved;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3072`](/docs/language-reference/diagnostics) | A `@(stable_address)` type has a method that relocates its storage without declaring it | Add `@(may_reallocate)` to the method, or drop the stability claim |
| [`A3031`](/docs/language-reference/diagnostics) | An owner is moved while a view into it is live | End the view first, or declare real out-of-line storage stable |

<CompilerSays
  file="storageless.ara"
  code={`@(stable_address)
const Handle = struct {
    value: u8,
};

pub fn main() u8 {
    var handle = Handle { .value = 7 };
    const view = &handle;
    const moved = move handle;
    _ = view;
    _ = moved;
    return 0;
}`}
  mark={9}
  error="A3031"
  message="cannot move `handle` while `view` still points into it"
  help="end the view before moving the owner, or avoid taking the address of address-sensitive storage"
  at="storageless.ara:9:19"
/>

<Related>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/may-reallocate">@(may_reallocate)</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/views">Memory behavior</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/moves-and-drops">Moves, drops, parameters</RelatedLink>
</Related>
