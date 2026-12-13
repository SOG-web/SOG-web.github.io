---
title: "std.debug.pe"
description: "Generated API reference for std.debug.pe."
sidebar:
  label: "std.debug.pe"
---

# API Reference: `std.debug.pe`

Source: `debug/pe.ara`

Reference generated from typed HIR by `araba doc`.

---

Read-only PE/COFF (PE32 and PE32+) header/section/symbol parser.

`parse` follows the DOS stub `e_lfanew` pointer to the PE signature and
decodes the COFF and optional headers; section and symbol records are
then decoded on demand (`sectionAt`, `symbolAt`), bounds-checked, as
views into the caller's buffer. `symbolCount` is the raw COFF symbol
count from the header — auxiliary entries are counted in it, so symbol
indexes walk the raw table (an auxiliary record follows its symbol).

---

## Structs

### `const Pe = struct`

Decoded PE32/PE32+ headers.


| Field | Type |
| --- | --- |
| `src` | `[]const u8` |
| `is64` | `bool` |
| `machine` | `u16` |
| `nsections` | `u16` |
| `timestamp` | `u32` |
| `symoff` | `u32` |
| `nsyms` | `u32` |
| `optsize` | `u16` |
| `characteristics` | `u16` |
| `entry` | `u32` |
| `imagebase` | `u64` |
| `sectable_off` | `usize` |

### `const Section = struct`

One section-table record (`name` is the NUL-trimmed 8-byte field).


| Field | Type |
| --- | --- |
| `name` | `[]const u8` |
| `vsize` | `u32` |
| `vaddr` | `u32` |
| `rawsize` | `u32` |
| `rawptr` | `u32` |
| `chars` | `u32` |

### `const Symbol = struct`

One COFF symbol record (18 bytes) with its name resolved — inline
8-byte name, or the string-table offset form (first 4 bytes zero).
`section` is the (signed) section number/index plus one as stored.


| Field | Type |
| --- | --- |
| `name` | `[]const u8` |
| `value` | `u32` |
| `section` | `i16` |
| `ty` | `u16` |
| `storage` | `u8` |
| `aux` | `u8` |

## Functions

### `fn u16At(src: []const u8, off: usize) ?u16`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u32At(src: []const u8, off: usize) ?u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u64At(src: []const u8, off: usize) ?u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn cstrAt(src: []const u8, off: usize) ?[]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn parse(src: []const u8) ObjError!Pe`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Parses DOS + PE + COFF + optional headers from `src`.


### `fn sectionAt(pe: *const Pe, index: usize) ?Section`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Section-table record `index`, or `null` when out of range/truncated.


### `fn sectionData(pe: *const Pe, sec: Section) ?[]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Raw file bytes of a section (bounds-checked against the buffer).


### `fn symbolCount(pe: *const Pe) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Raw COFF symbol count from the header (auxiliary entries included).


### `fn symbolAt(pe: *const Pe, index: usize) ?Symbol`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Symbol-table record `index` (18-byte records at `symoff`). Names in the
string-table form (first four bytes zero) resolve through the table that
follows the symbol records.


## Error Sets

### `const ObjError = error`

- `Invalid`
- `Truncated`

