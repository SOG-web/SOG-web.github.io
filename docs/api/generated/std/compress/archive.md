---
title: "std.compress.archive"
description: "Generated API reference for std.compress.archive."
sidebar:
  label: "std.compress.archive"
---

# API Reference: `std.compress.archive`

Source: `compress/archive.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Unified tar/zip archive read/write via vendored libarchive 3.7.9.

Calls `archive.h` and `archive_entry.h` directly in pure Ara for memory
buffers (no C shim). The legacy `std.compress.tar` / `std.compress.zip`
store-only helpers remain for minimal builds; prefer this module for
deflate/gzip-aware archives.

---

## Structs

### `const Entry = struct`

**Fields:**

- `name`
- `data`

## Functions

### `fn copyBytes(`dst, src`)`

### `fn writeEntry(`format, dest, name, data`)`

### `fn readFirst(`is_tar, archive, name_out, data_out`)`

### `fn writeTar(`dest, name, data`)`

Write a single-file ustar tar archive into `dest`.


### `fn readTarFirst(`archive, name_out, data_out`)`

Read the first regular file from a tar buffer.


### `fn writeZip(`dest, name, data`)`

Write a single-entry store zip archive into `dest`.


### `fn readZipFirst(`archive, name_out, data_out`)`

Read the first store entry from a zip buffer.


