---
title: "std.debug.macho"
description: "Generated API reference for std.debug.macho."
sidebar:
  label: "std.debug.macho"
---

# API Reference: `std.debug.macho`

Source: `debug/macho.ara`

Reference generated from typed HIR by `araba doc`.

---

Read-only Mach-O (32/64-bit, either byte order, plus fat headers)
header/load-command/section/symbol parser.

`parse` validates a thin Mach-O header; `parseFat`/`fatArch` describe
fat binaries. All results are views into the caller's buffer and every
accessor bounds-checks, returning `null` instead of reading past the
end. Load commands are walked with `commands` (raw command words) or
decoded directly with `segmentAt`/`sectionAt`/`symtab`.

---

## Structs

### `const MachO = struct`

Decoded thin Mach-O header (32-bit `reserved` dropped).


| Field | Type |
| --- | --- |
| `src` | `[]const u8` |
| `is64` | `bool` |
| `little` | `bool` |
| `cputype` | `u32` |
| `cpusubtype` | `u32` |
| `filetype` | `u32` |
| `ncmds` | `u32` |
| `sizeofcmds` | `u32` |
| `flags` | `u32` |

### `const Command = struct`

One raw load command header at `offset` in the file.


| Field | Type |
| --- | --- |
| `cmd` | `u32` |
| `cmdsize` | `u32` |
| `offset` | `usize` |

### `const Segment = struct`

One `LC_SEGMENT` / `LC_SEGMENT_64` command (sections follow it inline;
`cmd_offset` is the command's file offset, for `sectionAt`).


| Field | Type |
| --- | --- |
| `name` | `[]const u8` |
| `vmaddr` | `u64` |
| `vmsize` | `u64` |
| `fileoff` | `u64` |
| `filesize` | `u64` |
| `maxprot` | `i32` |
| `initprot` | `i32` |
| `nsects` | `u32` |
| `flags` | `u32` |
| `cmd_offset` | `usize` |

### `const Section = struct`

One section record inside a segment command.


| Field | Type |
| --- | --- |
| `name` | `[]const u8` |
| `segname` | `[]const u8` |
| `addr` | `u64` |
| `size` | `u64` |
| `offset` | `u32` |
| `align` | `u32` |
| `reloff` | `u32` |
| `nreloc` | `u32` |
| `flags` | `u32` |

### `const Symtab = struct`

Decoded `LC_SYMTAB` payload (offsets are file offsets).


| Field | Type |
| --- | --- |
| `symoff` | `u32` |
| `nsyms` | `u32` |
| `stroff` | `u32` |
| `strsize` | `u32` |

### `const Symbol = struct`

One `nlist` symbol with its name resolved from the string table.


| Field | Type |
| --- | --- |
| `name` | `[]const u8` |
| `ty` | `u8` |
| `sect` | `u8` |
| `desc` | `u16` |
| `value` | `u64` |

### `const Arch = struct`

One fat architecture entry.


| Field | Type |
| --- | --- |
| `cputype` | `u32` |
| `cpusubtype` | `u32` |
| `offset` | `u32` |
| `size` | `u32` |
| `align` | `u32` |

### `const Commands = struct`

Walker over the load commands following the header. `next` is sticky at
`null`/error once the command stream is exhausted or malformed.


| Field | Type |
| --- | --- |
| `m` | `*const MachO` |
| `offset` | `usize` |
| `remaining` | `u32` |

## Functions

### `fn next(self: *Commands) ?Command`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u16At(src: []const u8, off: usize, little: bool) ?u16`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u32At(src: []const u8, off: usize, little: bool) ?u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn u64At(src: []const u8, off: usize, little: bool) ?u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn byteName(src: []const u8, off: usize, max: usize) []const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn cstrAt(src: []const u8, off: usize) ?[]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn parse(src: []const u8) ObjError!MachO`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Parses a thin Mach-O header (rejects fat binaries — see `parseFat`).


### `fn isFat(src: []const u8) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

True when `src` starts with a fat (`FAT_MAGIC`/`FAT_CIGAM`) header.


### `fn fatCount(src: []const u8) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Number of architectures in a fat binary (0 when not fat/truncated).


### `fn fatArch(src: []const u8, index: usize) ?Arch`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Fat architecture entry `index` (20-byte records after the 8-byte header).


### `fn commands(m: *const MachO) Commands`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Load-command walker starting at `m.cmdsOffset()` (first command).


### `fn segmentAt(m: *const MachO, index: usize) ?Segment`

**Declared effects:** unannotated

**Inferred effects:** `pure`

The `index`-th segment command (both `LC_SEGMENT` widths count), decoded.


### `fn segmentCount(m: *const MachO) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Number of segment commands.


### `fn decodeSegment(m: *const MachO, command: Command) ?Segment`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn sectionAt(m: *const MachO, seg: Segment, index: usize) ?Section`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Section `index` within `seg` (records follow the segment command:
80 bytes each for 64-bit, 68 for 32-bit).


### `fn symtab(m: *const MachO) ?Symtab`

**Declared effects:** unannotated

**Inferred effects:** `pure`

The `LC_SYMTAB` payload, when present.


### `fn symbolAt(m: *const MachO, tab: Symtab, index: usize) ?Symbol`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Symbol `index` from `LC_SYMTAB` (16-byte `nlist_64`, 12-byte `nlist`).


## Error Sets

### `const ObjError = error`

- `Invalid`
- `Truncated`

