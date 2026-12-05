---
title: Inline assembly operands
description: GCC-style extended asm syntax for Ara (OLA-429 / OLA-387).
sidebar:
  label: Inline assembly
  icon: file-code
  order: 18
---

Ara keeps the existing `trust { asm("…") }` template form and extends it with
GCC/Clang operand lists. This is the settled syntax for v1 (Zig-style
`asm ("syscall", .{ .in = … })` is not used).

```ara
trust {
    asm("template" : outputs : inputs : clobbers);
}
```

Each operand is `"constraint"(expr)`. Outputs must be mutable places. Inputs
are values. Clobbers are register or `"memory"` / `"cc"` names.

```ara
var result: usize = 0;
trust {
    asm("syscall" : "=a"(result) : "a"(number) : "rcx", "r11", "memory");
}
```

Constraints use the GCC/LLVM mapping (`a` → `rax`, `D` → `rdi`, `S` → `rsi`,
`d` → `rdx`, `r` general). The compiler always emits `asm sideeffect`. Inline
asm remains `trust`-only (`A3028`).

Raw Linux syscalls live in `packages/linux` as `syscall0`…`syscall6`.

## Future: `asm fn` (OLA-1682 program)

A second form is accepted but **deferred** (low priority; last-queue /
`agent_defer` work — part of the *last* language surface, not M8 production
readiness): naked/leaf **`asm fn`** declarations whose body is raw Intel-syntax
assembly, for hardware accessors where the whole function is the asm.
Operand-list `asm(...)` stays for mid-function use with Ara locals.

Program and children (all deferred until a human lifts the hold):

| Issue | Slice |
| --- | --- |
| [OLA-1682](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1682.md)) | Parent program / dual-form decision |
| [OLA-1683](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1683.md)) | RFC + design pins |
| [OLA-1684](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1684.md)) | Frontend (parse / AST / fmt / surface) |
| [OLA-1685](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1685.md)) | Sema (trust / ABI / target) |
| [OLA-1686](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1686.md)) | Backend (naked LLVM emission) |
| [OLA-1687](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1687.md)) | Closeout (fixtures / docs / capability) |

Do not implement from this note alone — start at OLA-1683 when the deferral
lifts, and deliver the full vertical (no syntax-only merge).
