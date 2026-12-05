---
title: Exporting C Symbols
description: Design and implementation of export(.c) for exporting Araba functions and variadics to C.
sidebar:
  label: Exporting C Symbols
  icon: link-2
  order: 13
---

<Badge variant="success">Implemented</Badge>

Status: Implemented in the bootstrap compiler for free `export(.c)` functions, including defined C variadics and `c.va_list`/`c.va_*` support. Companion to [RFC 0005](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0005-c-integration.mdx)).

:::note[Committed Ara 1.0 syntax]
The C-export semantics are implemented, and the examples on this page use the
committed final 1.0 source model with an implicit file container. The bootstrap
parser has migrated to that model.
:::

---

## Proposed Syntax

```ara
export(.c, name = "araba_add")
fn add(a: c_int, b: c_int) c_int {
    return a + b;
}

// Omit `name` to use the Araba identifier as the link symbol
export(.c)
fn rich_on_event(value: c_int) void {
    // ...
}
```

### Attribute Options

| Field  | Meaning                                                 |
| ------ | ------------------------------------------------------- |
| `.c`   | Calling convention / ABI is C (SysV / AAPCS / Win64)    |
| `name` | Optional link-visible symbol; defaults to function name |

---

## Type Safety Rules

**Allowed (C-ABI Safe)**

- `c_*` integers and floats, `bool` - `[*c]T`, `*T`, `*const T` where `T` is
C-safe or opaque - `extern struct` / `extern union` values or imported C
containers - C function pointer types (`[*c]fn(…) callconv_c`) - `void`
return types

**Rejected (Compile Error)**

- Error unions (`error!T`) and optionals - Slices (`[]T`), `dyn` interface
fat pointers - Resources with `drop fn` - Generic functions or method
receivers (`Self`)

---

## Compiler Pipeline

1. **Parse**

    Parse `export(.c, ...)` attribute on function declarations.

2. **Sema Validation**

    Validate parameter and return types; set `callconv_c = true` so taking
    function addresses yields C-compatible function pointers.

3. **MIR Lowering**

    Mark function definition as `extern_c` with C calling convention.

4. **LLVM Emission**

    Emit `define` with the unmangled export symbol. Apply SysV `sret` / `byval`
    rules for aggregates exceeding 16 bytes. A register-classified aggregate is
    emitted with the same per-eightbyte coercion the imported-call path uses
    (an Ara `extern struct` `{int,int}` becomes an `i64` parameter or return),
    and the imported declaration for the same symbol is emitted with the
    matching signature (OLA-693). A record the coercion cannot represent
    (bit-fields, packed storage, an x87 member, or AAPCS64 today) is rejected
    with `error[A5008]`.
