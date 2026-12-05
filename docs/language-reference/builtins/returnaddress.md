---
title: "@returnAddress / @frameAddress / @wasmMemoryGrow"
description: Platform primitives for stack inspection and WebAssembly memory.
sidebar:
  label: "@returnAddress · @frameAddress · @wasmMemoryGrow"
---

<RefHeader kind="Builtin · Platform" status="language.final-syntax" />

These builtins expose facts about the machine. Most programs reach them through `std.debug` and the allocators in `std.mem`.

## Syntax

```ara
@returnAddress()                    // -> usize
@frameAddress()                     // -> usize
@wasmMemoryGrow(index, delta_pages) // -> isize
```

## Rules

<Rules>
  <Rule n="R1">`@returnAddress()` is the address the current function will return to. A checking allocator records it as the allocation site.</Rule>
  <Rule n="R2">`@frameAddress()` is the current frame pointer. `std.debug.captureStack` uses it to walk the stack. The value is only meaningful when the build keeps frame pointers (the `debug` profile does).</Rule>
  <Rule n="R3">If a target has no implemented return-address support, the backend reports an error instead of returning a made-up value.</Rule>
  <Rule n="R4">`@wasmMemoryGrow(index, n)` grows WebAssembly linear memory `index` by `n` pages of 64 KiB. It returns the previous page count, or `-1` if the memory could not grow.</Rule>
  <Rule n="R5">`@wasmMemoryGrow` exists on wasm targets only. On any other target it is **A5005**, so guard it with a `comptime` target check.</Rule>
</Rules>

## Example: reading the frame

<Program
  file="frame.ara"
  code={`pub fn main() u8 {
    const frame = @frameAddress();          // R2
    if (frame == 0) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A5005`](/docs/language-reference/diagnostics) | `@wasmMemoryGrow` used on a non-wasm target | Select it under a `comptime` wasm predicate |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/targets">Targets</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/developer-tools">Developer tools</RelatedLink>
</Related>
