---
title: "std.encoding.toml"
description: "Generated API reference for std.encoding.toml."
sidebar:
  label: "std.encoding.toml"
---

# API Reference: `std.encoding.toml`

Source: `encoding/toml.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Dynamic TOML parser and typed reader.

Pure-Ara TOML v1.0 parser. Documents parse into an ordered tree
that is then flattened into the `{section, key, value}` table the public
API exposes; nested table paths are joined with `.`. The reader reproduces
the retired tomlc17 shim's flattened semantics exactly:

- only strings, integers, floats, booleans, and tables are representable;
- values are stringified as the C path did (`%.17g` floats, decimal
integers, `true`/`false`, decoded strings);
- arrays, arrays-of-tables, and date/time values are valid TOML but not
representable in a flat string table, so they return `error.Invalid`,
matching the retired reader;
- malformed documents return `error.Invalid` and never panic.

Memory is owned by the table's document arena and released by
`deinit`/`drop`; the entry slices borrow it, exactly the lifetime the C
`araba_toml_free` had. Allocation goes through the process-wide
`std.mem.alloc.defaultAllocator` as an implementation detail of the reader;
the tree is small and freed as a unit.

---

## Structs

### `const Entry = struct`

**Fields:**

- `section`
- `key`
- `value`

### `const Node = struct`

One node in the parsed tree. A table owns an ordered child list; a scalar
owns its stringified value. The three table flags mirror tomlc17 exactly:
`inlined` marks an inline table (`{...}`) and every descendant it had when
it closed, `explicit` marks a table opened with a `[header]` (or a table
that received a key inside an inline table), and `stdexpr` marks a table
created as a header path segment. They drive duplicate/redefinition errors.


**Fields:**

- `kind`
- `name`
- `sibling`
- `first_child`
- `last_child`
- `value`
- `explicit`
- `stdexpr`
- `inlined`

### `const Doc = struct`

**Fields:**

- `arena`
- `nodes`
- `entries`

### `const Parser = struct`

**Fields:**

- `doc`
- `src`
- `pos`
- `current`
- `segments`

### `const Table = struct`

**Fields:**

- `entries`
- `count`
- `capacity`
- `_doc`
- `_owns_doc`
- `_prefix`

**Methods:**

- `fn get(...)`
- `fn getString(...)`
- `fn getInt(...)`
- `fn getFloat(...)`
- `fn getBool(...)`
- `fn entryList(...)`

  Borrow all flattened entries in document order. The slices borrow the
  table's owned document and stay valid until `deinit`/`drop`.

- `fn getTable(...)`
- `fn deinit(...)`

## Functions

### `fn empty(``)`

### `fn claimDoc(`pointer`)`

### `fn destroyDoc(`doc`)`

### `fn deinit(`table`)`

Release resources from a prior `parse`.


### `fn nodeAt(`p, index`)`

### `fn childOf(`p, parent, name`)`

### `fn intern(`p, text`)`

### `fn internValue(`p, text`)`

Intern `text`, stopping at the first NUL. The retired C shim stored values
with `strlen`, so a `\u0000` escape truncated the value it produced; the
pure reader keeps that observable shape.


### `fn appendNode(`p, parent, name, kind`)`

### `fn atEnd(`p`)`

### `fn peek(`p`)`

### `fn peekAt(`p, offset`)`

### `fn byteAt(`p, offset`)`

Byte at `offset`, or NUL at/after end. Only used for text comparisons where
NUL can never be a match.


### `fn isSpace(`c`)`

### `fn isNewline(`c`)`

### `fn isValueEnd(`c`)`

### `fn skipSpaces(`p`)`

### `fn skipInlineWhitespace(`p`)`

### `fn skipComment(`p`)`

### `fn consumeNewline(`p`)`

### `fn requireValueEnd(`p`)`

### `fn hexValue(`c`)`

### `fn appendCodepoint(`p, out, cp`)`

### `fn finishString(`p, out`)`

### `fn escapeInto(`p, out`)`

### `fn readHexCodepoint(`p, out, digits`)`

### `fn parseBasicString(`p`)`

### `fn parseLiteralString(`p`)`

### `fn trimOpeningNewline(`p`)`

### `fn parseMultilineBasic(`p`)`

### `fn parseMultilineLiteral(`p`)`

### `fn parseStringValue(`p`)`

### `fn isBareKeyChar(`c`)`

### `fn parseKeyPath(`p`)`

### `fn isDecimalDigit(`c`)`

### `fn baseDigit(`c, base`)`

### `fn parseBaseInt(`p, base`)`

### `fn parseDecimalInt(`p, negative`)`

### `fn validateMantissaPart(`p, text`)`

### `fn digitCount(`text`)`

### `fn copyDigits(`dest, text`)`

### `fn parseFloatValue(`p, negative`)`

### `fn matchWord(`p, word`)`

### `fn parseScalarValue(`p`)`

### `fn setInlinedRecursive(`p, index`)`

### `fn parseInlineTable(`p, table_index`)`

### `fn parseKeyval(`p, base`)`

### `fn parseHeader(`p`)`

### `fn parseDocument(`p`)`

### `fn flattenNode(`p, index, section`)`

### `fn parse(`table, src`)`

Parse a TOML document into `table`. Dynamic entry buffer grows as needed.


### `fn get(`table, section, key`)`

Look up `key` in optional `section` (empty section = top-level).


### `fn getBool(`table, section, key`)`

Parse value as bool (`true`/`false`).


### `fn getI64(`table, section, key`)`

Parse value as i64.


### `fn format(`dest, table`)`

Serialize entries back to a simple TOML text into `dest`.


### `fn writeTable(`dest, table`)`

