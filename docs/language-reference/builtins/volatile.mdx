---
title: "@volatileLoad / @volatileStore"
description: Volatile memory access for MMIO and device registers — never elided, never reordered with other volatile accesses.
sidebar:
  label: "@volatileLoad · @volatileStore"
---

<RefHeader kind="Builtin · Platform" status="language.final-syntax" />

`@volatileLoad(ptr)` and `@volatileStore(ptr, value)` perform a single
volatile access to the pointee (RFC 0024 §6): the hardware access always
happens, in program order relative to other volatile accesses. This is
the MMIO / kernel-bypass primitive.

<Rules>
  <Rule n="R1"><strong>Volatile is not synchronization.</strong> A volatile access is not atomic and not a fence: it creates no happens-before between threads. Use `std.atomic` / `std.sync` operations (and fences) to communicate between threads; use volatile only to talk to devices.</Rule>
  <Rule n="R2">Any pointer kind is accepted (checked, raw, many-item, C). `@volatileLoad` accepts const pointers; `@volatileStore` requires a mutable pointer.</Rule>
  <Rule n="R3">Through a raw pointer the access carries the `unsafe` effect; through a checked pointer it is an ordinary access. There is no implicit `trust` requirement beyond the usual raw-pointer discipline.</Rule>
  <Rule n="R4">Volatile accesses are never elided, merged, or reordered with respect to each other, and the compiler may not invent accesses. Plain (non-volatile) accesses around them keep their usual rules.</Rule>
</Rules>

## Syntax

```ara
const status = @volatileLoad(&device.status);   // -> pointee value
@volatileStore(&device.command, 1);             // -> void
```

## Example

<Program
  file="volatile.ara"
  code={`pub fn main() u8 {
    var reg: u32 = 0;
    @volatileStore(&reg, 41);
    const a = @volatileLoad(&reg);
    const b = @volatileLoad(&reg);
    if (a != 41 or b != 41) return 1;
    @volatileStore(&reg, b + 1);
    return @truncate(u8, reg);
}`}
  output=""
  exit={42}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | Operand is not a pointer, or `@volatileStore` through a const pointer | Pass a (mutable, for stores) pointer |
| [`A4010`](/docs/language-reference/diagnostics) | Volatile access through a raw pointer inside a function whose `@effects` ceiling excludes `unsafe` | Drop the `unsafe`-excluding ceiling entry, or route the access through a checked pointer |

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/atomicrmw">Atomics (the synchronization counterpart)</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/prefetch">@prefetch</RelatedLink>
</Related>
