---
title: asm
description: Embed machine instructions in a function, inside a trust block.
sidebar:
  label: asm
---

<RefHeader kind="Keyword · Expression" status="language.provenance" />

## Syntax

```ara
trust { asm("template" : outputs : inputs : clobbers) };

trust { asm("syscall" : "=a"(result) : "a"(number) : "rcx", "r11", "memory") };
```

## Rules

<Rules>
  <Rule n="R1">`asm` is a `trust`-only expression. Using it outside a `trust` block is **A3028**.</Rule>
  <Rule n="R2">The form is GCC/Clang extended asm: a template string, then outputs, inputs, and clobbers, separated by colons. Zig's struct-operand form (`asm("syscall", .{ .in = ... })`) is not used.</Rule>
  <Rule n="R3">Each operand is `"constraint"(expression)`. An output (`"=a"`) must be a mutable place. An input is any value.</Rule>
  <Rule n="R4">The clobber list names registers the instructions change, plus `"memory"` when they write memory and `"cc"` when they change flags.</Rule>
  <Rule n="R5">Constraint letters follow the GCC/LLVM mapping on x86-64: `"a"` is `rax`, `"D"` is `rdi`, `"S"` is `rsi`, `"d"` is `rdx`, and `"r"` is any general register.</Rule>
  <Rule n="R6">The compiler always emits the asm as having side effects, so it is not removed or reordered away.</Rule>
  <Rule n="R7">A whole-function form, `asm fn`, is planned and is not available. Use the operand form inside `trust`.</Rule>
  <Rule n="R8">A `trust` expression is reported as the `unsafe` effect, so `@effects(pure)` rejects it.</Rule>
</Rules>

Prefer the wrappers over writing `asm` yourself: `packages/linux` provides `syscall0` through `syscall6`.

## Example: a Linux system call

This program targets Linux on x86-64. Compile it with `--target=x86_64-linux-gnu`, and run it there.

<Program
  file="syscall.ara"
  code={`pub fn main() u8 {
    var pid: usize = 0;
    // R1, R2: operand-form asm inside trust. Syscall 39 is getpid.
    trust { asm("syscall" : "=a"(pid) : "a"(39) : "rcx", "r11", "memory") };
    if (pid == 0) return 1;
    return 0;
}`}
  command="araba --target=x86_64-linux-gnu syscall.ara syscall"
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3028`](/docs/language-reference/diagnostics) | `asm` used outside a `trust` block | Wrap it in `trust { ... }` |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trust">trust / unchecked</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/targets">Targets and cross-compiling</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory">Pointers and memory</RelatedLink>
</Related>
