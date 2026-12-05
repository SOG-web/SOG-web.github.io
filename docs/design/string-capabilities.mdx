---
title: String Capabilities
description: Status, roadmap, and capabilities for strings, sentinel slices, UTF-8 text, and formatting.
sidebar:
  label: String Capabilities
  icon: type
  order: 14
---

Bootstrap strings in Ara are **NUL-backed byte slices**. String literals default to `[:0]const u8` (sentinel slice), coercible to standard `[]const u8` slices.

---

## What Works Today

| Capability              | Notes                                                                                  |
| ----------------------- | -------------------------------------------------------------------------------------- |
| `"..."` literals        | Default `[:0]const u8`; `.len` is length; `.ptr` is `[*:0]u8`                          |
| Escapes                 | `\n`, `\t`, `\r`, `\0`, `\\`, `\"`, `\'`, `\xHH`, `\u{…}`                              |
| Character & Raw         | `'A'`, `r"…"`, `"""…"""`                                                               |
| Sentinel types          | `[*:0]T`, `[:0]T`, `[:0]const T` (sentinel part of type)                               |
| Slice comparison        | `==` / `!=` byte comparison on `[]u8` / `[]const u8` / `[:0]…`                         |
| Comptime `+` / `f"..."` | Folds at compile time; runtime string concatenation requires explicit buffer/allocator |
| String matching         | `switch (str)` arms on literal string slices                                           |
| `std.str`               | Byte utilities, `Str` UTF-8 wrapper, `parseF64`/`formatF64`                            |
| `std.unicode`           | UTF-8 validation, encoding, and codepoint counting                                     |

---

## Design Principles

<CardGroup cols={2}>
  <Card title="Bytes First" icon="binary">
    `std.str` remains fast and byte-oriented; UTF-8 validation is opt-in via
    `std.unicode` and `std.str.Str`.
  </Card>
  <Card title="No Hidden Allocations" icon="zap-off">
    Operators do not allocate behind your back. Runtime formatting and joining
    require explicit buffers or allocators.
  </Card>
  <Card title="First-Class C Interop" icon="link">
    Literals guarantee a trailing NUL byte so they can be passed directly to C
    functions without copying.
  </Card>
</CardGroup>
