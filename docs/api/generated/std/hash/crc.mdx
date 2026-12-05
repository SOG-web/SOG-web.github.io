---
title: "std.hash.crc"
description: "Generated API reference for std.hash.crc."
sidebar:
  label: "std.hash.crc"
---

# API Reference: `std.hash.crc`

Source: `hash/crc.ara`

Reference generated from typed HIR by `araba doc`.

---

CRC checksums used by archive/compression formats and general tooling.

Covered variants:
- `Crc32`  — CRC-32/ISO-HDLC (IEEE 802.3), the zlib/zip/gzip checksum.
- `Crc32c` — CRC-32C (Castagnoli), used by iSCSI/ext4/btrfs.
- `Crc64Xz` — CRC-64/XZ, used by the xz/lzma container.
- `Crc64Ecm` — CRC-64/ECMA-182 (non-reflected).
- `Crc64Jones` — CRC-64/Jones, the checksum Redis writes at the end of an RDB
snapshot and in `DUMP` payloads.

The implementation is bit-serial (eight shifts per input byte): no lookup
tables to initialize, no static state, and the streaming state is a small
value that can be copied to fork a computation.
Table-driven acceleration is a follow-up optimization; the public shape
(`init`/`update`/`final`/`hash`) will not change.
Reflected CRC-32 (IEEE 802.3, zlib/zip/gzip) polynomial.

---

## Structs

### `const Crc32 = struct`

CRC-32/ISO-HDLC (IEEE 802.3): the zlib, gzip, zip, and PNG checksum.


| Field | Type |
| --- | --- |
| `state` | `u32` |

### `const Crc32c = struct`

CRC-32C (Castagnoli), used by iSCSI, ext4, and btrfs.


| Field | Type |
| --- | --- |
| `state` | `u32` |

### `const Crc64Xz = struct`

CRC-64/XZ, the checksum of the xz/lzma container format.


| Field | Type |
| --- | --- |
| `state` | `u64` |

### `const Crc64Ecm = struct`

CRC-64/ECMA-182 (non-reflected, zero initial value and final xor).


| Field | Type |
| --- | --- |
| `state` | `u64` |

### `const Crc64Jones = struct`

CRC-64/Jones: reflected, normal polynomial `0xAD93D23594C935A9` (`0x95AC9329AC4BC9B5` bit-reversed), initial value 0,
no final XOR. This is the checksum Redis appends to RDB files and `DUMP`
payloads. The check value for the ASCII text `123456789` is
`0xE9C6D914C4B8D9CA`.

Because init is 0 and there is no final XOR, the checksum of a stream can be
continued from a previous result: `crc64Jones(prior, more)`.


| Field | Type |
| --- | --- |
| `state` | `u64` |

## Functions

### `fn init() Crc32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Crc32, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Crc32) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Crc32c`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Crc32c, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Crc32c) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Crc64Xz`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Crc64Xz, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Crc64Xz) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Crc64Ecm`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Crc64Ecm, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Crc64Ecm) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init() Crc64Jones`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn update(self: *Crc64Jones, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Crc64Jones) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn crc32Step(poly: u32, state: u32, byte: u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn crc64ReflectedStep(poly: u64, state: u64, byte: u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn crcForwardStep(poly: u64, state: u64, byte: u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn crc32(prior: u32, bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

`crc32(prior, bytes)` with the zlib calling convention: `prior` is a
previous `crc32`/`Crc32.finalize` result (use `0` to start).


### `fn crc32c(prior: u32, bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

`crc32c(prior, bytes)`, zlib-style running state.


### `fn crc64xz(prior: u64, bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

`crc64xz(prior, bytes)`, xz-style running state.


### `fn crc64Jones(prior: u64, bytes: []const u8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Continue a CRC-64/Jones from a previous result (use `0` to start), like
Redis's `crc64(crc, data, len)`.


