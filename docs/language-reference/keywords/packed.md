---
title: "packed"
description: Byte-packed struct layout with alignment 1 and no interior or tail padding.
sidebar:
  label: packed
---

<RefHeader kind="Keyword · Modifier" status="language.final-syntax" />

## Syntax

```ara
const PacketHeader = packed struct {
    version: u8,
    flags: u8,
    length: u16,
};
```

## Rules

<Rules>
  <Rule n="R1">`packed struct` lays out fields sequentially at byte boundaries with no interior padding and no tail padding, matching C `__attribute__((packed))` / `#pragma pack(1)`.</Rule>
  <Rule n="R2">A `packed struct` has ABI alignment `1`. `@sizeOf`, `@alignOf`, field offsets, and emitted LLVM `<{ ... }>` records agree across reflection and codegen.</Rule>
  <Rule n="R3">Because Ara does not have sub-byte integer types, `packed` performs byte-level packing rather than bit-field packing; C bit-fields come from `.h` imports.</Rule>
</Rules>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/struct">struct</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/extern">extern</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/c-interop-layout">Types, layout and ABI</RelatedLink>
</Related>
