---
title: "std.debug.elf"
description: "Generated API reference for std.debug.elf."
sidebar:
  label: "std.debug.elf"
---

# API Reference: `std.debug.elf`

Source: `debug/elf.ara`

Reference generated from typed HIR by `araba doc`.

---

Read-only ELF (32/64-bit, either byte order) header/section/symbol parser.

Everything is a view into the caller's buffer: `parse` validates and
decodes the ELF header, and the `*At` accessors decode one section,
program header, or symbol table entry on demand, returning `null` for
out-of-range indexes or truncated data instead of reading past the end.
Extended section numbering (`PN_XNUM` / `SHN_XINDEX`) is not resolved —
objects needing it report their truncated counts as stored.

---

## Structs

### `const Elf = struct`

Decoded ELF header. `phnum`/`shnum` are the raw header counts.


| Field | Type |
| --- | --- |
| `src` | `[]const u8` |
| `is64` | `bool` |
| `little` | `bool` |
| `ty` | `u16` |
| `machine` | `u16` |
| `entry` | `u64` |
| `phoff` | `u64` |
| `shoff` | `u64` |
| `flags` | `u32` |
| `phentsize` | `u16` |
| `phnum` | `u16` |
| `shentsize` | `u16` |
| `shnum` | `u16` |
| `shstrndx` | `u16` |

### `const Section = struct`

One section header (32-bit fields widened to 64).


| Field | Type |
| --- | --- |
| `name_off` | `u32` |
| `ty` | `u32` |
| `flags` | `u64` |
| `addr` | `u64` |
| `offset` | `u64` |
| `size` | `u64` |
| `link` | `u32` |
| `info` | `u32` |
| `addralign` | `u64` |
| `entsize` | `u64` |

### `const Program = struct`

One program header.


| Field | Type |
| --- | --- |
| `ty` | `u32` |
| `flags` | `u32` |
| `offset` | `u64` |
| `vaddr` | `u64` |
| `paddr` | `u64` |
| `filesz` | `u64` |
| `memsz` | `u64` |
| `align` | `u64` |

### `const Symbol = struct`

One symbol-table entry with its name resolved from the linked string
table (`name` borrows the file buffer).


| Field | Type |
| --- | --- |
| `name` | `[]const u8` |
| `info` | `u8` |
| `other` | `u8` |
| `shndx` | `u16` |
| `value` | `u64` |
| `size` | `u64` |

## Functions

### `fn u16At(src: []const u8, off: usize, little: bool) ?u16`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u32At(src: []const u8, off: usize, little: bool) ?u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u64At(src: []const u8, off: usize, little: bool) ?u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn cstrAt(src: []const u8, off: usize) ?[]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn parse(src: []const u8) ObjError!Elf`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Parses and validates the ELF header of `src`.


### `fn sectionRaw(e: *const Elf, index: u16) ?Section`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn sectionAt(e: *const Elf, index: u16) ?Section`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Section header `index`, or `null` when out of range/truncated.


### `fn sectionData(e: *const Elf, sec: Section) ?[]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

File bytes of a section (`SHT_NOBITS` sections have no bytes: `null`).


### `fn sectionName(e: *const Elf, sec: Section) []const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Name of a section from the section-header string table (`""` when the
table or the offset is missing).


### `fn programAt(e: *const Elf, index: u16) ?Program`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Program header `index`, or `null` when out of range/truncated.


### `fn symtabSection(e: *const Elf) ?Section`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn symbolCount(e: *const Elf) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Number of symbols in `.symtab` (0 when the file has none).


### `fn symbolAt(e: *const Elf, index: usize) ?Symbol`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Symbol `index` from `.symtab`, name resolved via its linked string
table; `null` when out of range.


## Error Sets

### `const ObjError = error`

- `Invalid`
- `Truncated`

