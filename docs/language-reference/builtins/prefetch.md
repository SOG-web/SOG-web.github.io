---
title: "@prefetch"
description: Cache prefetch hint — ask the hardware to bring a cache line in early, without dereferencing it.
sidebar:
  label: "@prefetch"
---

<RefHeader kind="Builtin · Cache" status="language.final-syntax" />

`@prefetch(pointer, options)` is a pure performance hint (RFC 0024 §4): it
asks the hardware to start fetching the cache line containing `pointer` so a
later access misses less. It reads no memory, writes no memory, never faults,
and carries no effect — it needs no `trust`, even on a raw pointer.

## Syntax

```ara
@prefetch(pointer, .{ .rw = .read, .locality = 3, .cache = .data });
```

## Rules

<Rules>
  <Rule n="R1">`pointer` may be any pointer kind: a checked `*T`/`*const T`, a raw `raw *T`, a many-item `[*]T`/`[*c]T`, or a sentinel pointer. The address it points at is never dereferenced, so the target does not even need to be mapped.</Rule>
  <Rule n="R2">`options` must be a compile-time anonymous struct literal. Missing fields take defaults: `rw = .read`, `locality = 3` (keep the line as long as possible), `cache = .data`. Unknown fields are an error (A3076); repeating a field is an error.</Rule>
  <Rule n="R3">`rw` is `.read` or `.write` (a prefetch-for-write asks for the line in a shareable, writable state). `cache` is `.data` or `.instruction`. Both also accept the comptime integer codes `0` and `1` in that order.</Rule>
  <Rule n="R4">`locality` is an integer in `0..3`: higher values ask the hardware to keep the line longer (3 = keep as long as possible, 0 = fetch once and drop soon). Values outside `0..3` are an error (A3003), and a non-compile-time value is an error (A3042).</Rule>
  <Rule n="R5">The hint lowers to LLVM `llvm.prefetch` with the `rw`, `locality`, and `cache` operands in that order. Whether it materializes as a hardware prefetch depends on the target; on targets without one it is dropped. It never changes observable program behavior, and evaluating it at compile time is a no-op.</Rule>
</Rules>

## Example

<Program
  file="prefetch.ara"
  code={`pub fn main() u8 {
    var row: [8]u8 = [0, 0, 0, 0, 0, 0, 0, 0];
    @prefetch(&row[6], .{ .locality = 3 });
    const raw: raw *u8 = @ptrCast(raw *u8, &row[0]);
    @prefetch(raw, .{ .rw = .write, .cache = .instruction });
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | First operand is not a pointer | Pass the address of a value or a pointer variable |
| [`A3003`](/docs/language-reference/diagnostics) | `locality` is outside `0..3` | Use `0`, `1`, `2`, or `3` |
| [`A3042`](/docs/language-reference/diagnostics) | Options are not a compile-time struct literal, or an option value is not compile-time known | Write the options inline as `.{ ... }` with constant values |
| [`A3020`](/docs/language-reference/diagnostics) | `rw` is not `.read`/`.write`, or `cache` is not `.data`/`.instruction` | Use one of the two cases |
| [`A3076`](/docs/language-reference/diagnostics) | Unknown option field | Use only `.rw`, `.locality`, and `.cache` |
| [`A3007`](/docs/language-reference/diagnostics) | An option field is repeated | Keep one initializer per field |

<CompilerSays
  file="bad.ara"
  code={`fn main() u8 {
    var cell: u8 = 0;
    @prefetch(&cell, .{ .locality = 7 });
    return 0;
}`}
  mark={3}
  error="A3003"
  message="@prefetch `locality` option must be in the range 0..3"
  at="bad.ara:3:37"
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/ptrcast">@ptrCast / @alignCast</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/heap">Heap memory and pre-faulting</RelatedLink>
</Related>
