---
title: "std.hash.fnv"
description: "Generated API reference for std.hash.fnv."
sidebar:
  label: "std.hash.fnv"
---

# API Reference: `std.hash.fnv`

Source: `hash/fnv.ara`

Reference generated from typed HIR by `araba doc`.

---

FNV-1 and FNV-1a, 32- and 64-bit (http://www.isthe.com/chongo/tech/comp/fnv/).

All four variants share the streaming shape `init`/`update`/`final` plus a
one-shot `hash`. States are plain integers and can be copied to fork.

---

## Structs

### `const Fnv1a32 = struct`

FNV-1a 32-bit: XOR the byte first, then multiply.


| Field | Type |
| --- | --- |
| `state` | `u32` |

### `const Fnv132 = struct`

FNV-1 32-bit: multiply first, then XOR the byte.


| Field | Type |
| --- | --- |
| `state` | `u32` |

### `const Fnv1a64 = struct`

FNV-1a 64-bit: XOR the byte first, then multiply.


| Field | Type |
| --- | --- |
| `state` | `u64` |

### `const Fnv164 = struct`

FNV-1 64-bit: multiply first, then XOR the byte.


| Field | Type |
| --- | --- |
| `state` | `u64` |

## Functions

### `fn init() Fnv1a32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Fnv1a32, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Fnv1a32) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Fnv132`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Fnv132, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Fnv132) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Fnv1a64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Fnv1a64, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Fnv1a64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Fnv164`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Fnv164, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Fnv164) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

