---
title: "std.encoding.ini"
description: "Generated API reference for std.encoding.ini."
sidebar:
  label: "std.encoding.ini"
---

# API Reference: `std.encoding.ini`

Source: `encoding/ini.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

INI / `.env`-style configuration documents (view-based, no allocation).

Lines are `key = value` or `key : value` (delimiter optional spacing),
`[section]` headers, `;`/`#` full-line comments, and blank lines.
Values are trimmed; a value wrapped in matching single or double quotes
is unquoted (escapes are not processed — the bytes between the quotes are
the value). Entries are views into the caller's input buffer, which must
outlive any entry or value returned. `get` scans the document linearly,
so duplicate keys resolve to the *last* occurrence (common `.env` overlay
behaviour); `format` rewrites a validated document in canonical
`key = value` form, dropping comments and blank lines.

---

## Structs

### `const Entry = struct`

One `key = value` pair, borrowing `section`, `key`, and `value` from the
input document (`section` is empty for pairs before any header).


**Fields:**

- `section`
- `key`
- `value`

### `const Iterator = struct`

Iterator over the entries of an INI document (views into `input`).


**Fields:**

- `input`
- `pos`
- `section`

**Methods:**

- `fn init(...)`
- `fn next(...)`

  Next entry, or `null` at end of input. Errors are sticky: once a
  malformed line is hit every later call returns the same error.


## Functions

### `fn trim(`s`)`

### `fn unquote(`v`)`

### `fn parse(`input`)`

Validates the whole document; `error.InvalidLine` /
`error.UnterminatedSection` on the first malformed line.


### `fn get(`input, section, key`)`

Last value for `key` under `section` (empty section = keys before any
header), or `null` when absent or the document is malformed up to the
match. The returned slice borrows `input`.


### `fn appendBytes(`dest, pos, bytes`)`

### `fn format(`dest, input`)`

Rewrites `input` canonically (`[section]` headers, `key = value`, one
entry per line, comments dropped) into `dest`. Returns bytes written.


