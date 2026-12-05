---
title: "std.debug_dwarf"
description: "Generated API reference for std.debug_dwarf."
sidebar:
  label: "std.debug_dwarf"
---

# API Reference: `std.debug_dwarf`

Source: `debug_dwarf.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Hosted DWARF 4 reader and panic/symbolization reentrancy guard (pure Ara).

Maps the running executable's `.debug_info` / `.debug_abbrev` / `.debug_str` /
`.debug_ranges` sections once (Linux ELF64 via direct `fcntl`/`stat`/`mmap`/
`elf.h`/`dlfcn.h`, macOS Mach-O / `.dSYM` via `mach-o` headers) and walks
`DW_TAG_subprogram` / `DW_TAG_inlined_subroutine` ranges without heap
allocation or recursion. Shared by `std.debug` and `runtime.panic`.

---

## Structs

### `const FormValue = struct`

**Fields:**

- `num`
- `str_addr`

### `const DlPhdrInfo = struct`

**Fields:**

- `dlpi_addr`
- `dlpi_name`
- `dlpi_phdr`
- `dlpi_phnum`

## Functions

### `fn beginReport(``)`

Enter the shared report/unwind reentrancy guard. Returns `false` when already
active on this thread so nested failures fall back cleanly.


### `fn endReport(``)`

Release the shared report/unwind reentrancy guard.


### `fn readByte(`base, offset`)`

### `fn readBe32(`base, offset`)`

### `fn readUint(`base, len, cursor, bytes`)`

### `fn readUleb(`base, len, cursor`)`

### `fn skipSleb(`base, len, cursor`)`

### `fn readSleb(`base, len, cursor`)`

### `fn addSignedLine(`line, delta`)`

### `fn strAddrAt(`offset`)`

### `fn cstrAddrMatches(`cstr_addr, target`)`

### `fn loadAbbrevs(`off`)`

### `fn findAbbrevSlot(`code`)`

### `fn readForm(`form, addr_size, is64, cu_start, cursor, end, out`)`

### `fn rangesContain(`off, initial_base, addr_size, pc`)`

### `fn nameAt(`off, addr_size, cu_start, is64, depth`)`

### `fn lookupDwarf(`pc, start_out, stmt_list_out, have_stmt_out`)`

### `fn finishLineMatch(`file_idx, line_num, dirs, dir_count, file_names, file_dirs, file_count, file_out, dir_out, line_out`)`

### `fn lookupLineProgram(`stmt_off, pc, file_out, dir_out, line_out`)`

### `fn resetSections(``)`

### `fn onElfPhdr(`info, size, data`)`

### `fn mapReadOnly(`path_addr, out_len`)`

### `fn loadElf(`path_addr`)`

### `fn loadMacho(`path_addr`)`

### `fn fillExecutablePath(``)`

### `fn ensureLoaded(``)`

### `fn resolveLocation(`pc, name_out, offset_out, file_out, dir_out, line_out`)`

Resolve `pc` into a function name, byte offset, and optional `dir`/`file`/`line`.
Caller MUST already hold `beginReport()`. Never allocates.


### `fn resolveAddress(`pc, name_out, offset_out`)`

Resolve `pc` into a function name and byte offset. Caller MUST already hold
`beginReport()`. Never allocates.


### `fn symbolize(`pc, name_out, offset_out`)`

Public symbolizer for `std.debug.resolveFrame`. Takes the shared reentrancy
guard for one lookup, never allocates, and returns `false` on nested calls.


