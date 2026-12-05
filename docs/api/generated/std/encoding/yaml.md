---
title: "std.encoding.yaml"
description: "Generated API reference for std.encoding.yaml."
sidebar:
  label: "std.encoding.yaml"
---

# API Reference: `std.encoding.yaml`

Source: `encoding/yaml.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

YAML 1.2 subset parser producing an allocator-owned document tree.

**Supported subset**
- one document, with optional leading `---` (body may follow on the same
line) and trailing `...`; additional document markers are
`error.Unsupported`;
- block mappings and block sequences nested arbitrarily;
- plain scalars resolved to null (`null`, `~`, empty), bool
(`true`/`false` plus `yes`/`no`/`on`/`off` spellings), integers
(decimal, `0x` hex, `0o` octal, `0b` binary, `_` separators), floats
(including `.inf`, `-.inf`, `.nan`, exponents), and strings;
- single-quoted strings (`''` escape) and double-quoted strings with
`\0 \a \b \t \n \v \f \r \e \" \\ \/ \xXX \uXXXX \UXXXXXXXX`, both
foldable across lines;
- flow sequences `[a, b]` and flow mappings `{k: v}` with arbitrary
nesting and line spanning;
- comments introduced by `#` outside quotes;
- literal `|` and folded `>` block scalars with `-`/`+` chomping and
optional indentation indicators.

**Unsupported** (reported as `error.Unsupported` instead of being
misparsed): anchors (`&name`), aliases (`*name`), tags (`!tag`), merge
keys (`<<:`), complex `?` keys, and multi-document input. Directive lines
(`%YAML`, `%TAG`) before the document body are ignored. Tabs in
indentation are `error.UnexpectedIndent`; malformed escapes are
`error.InvalidEscape`; unterminated quotes/flow collections are
`error.UnexpectedEof`.

**Allocation and lifetime**
`parse` allocates from `allocator` only. The returned root owns an internal
arena grown from that allocator; every structural node (sequence item,
mapping entry) lives in the arena. Call `Value.deinit` exactly once on the
value returned by `parse`; nested values and copies are non-owning views,
so their `deinit` is a no-op. Scalar text that needs no transformation is
a view into `input` and stays valid while the input buffer lives;
transformed text (escape processing, line folding, block scalars) is copied
into the arena and stays valid until `deinit`.

**Errors**
`parse` returns `YamlError`. `parseWithDiagnostic` additionally fills a
`Diagnostic` with the 0-based byte offset and 1-based line/column of the
failure; for text produced by escape processing the offset points at the
start of the affected scalar. `error.OutOfMemory` is reported alongside
the syntax errors because the parser allocates from the caller's allocator.

---

## Structs

### `const Entry = struct`

One key/value pair of a `Map` value. `key` borrows the input or the
document arena.


**Fields:**

- `key`
- `value`

### `const Value = struct`

A parsed YAML value: a tag plus payload fields (not a `union(enum)`).

`items` and `entries` are only meaningful for `.Seq` and `.Map`
respectively; the other kind-specific payload fields are only meaningful
for their tag.


**Fields:**

- `kind`
- `boolean`
- `integer`
- `float`
- `text`
- `items`
- `entries`
- `_arena`
- `_allocator`

**Methods:**

- `fn get(...)`

  Look up `key` in a mapping. Returns a non-owning copy.

- `fn at(...)`

  Sequence element at `index`. Returns a non-owning copy.

- `fn asString(...)`

  String payload when the value is a `.Str`.

- `fn asInt(...)`

  Integer payload when the value is an `.Int`.

- `fn asBool(...)`

  Boolean payload when the value is a `.Bool`.

- `fn asFloat(...)`

  Float payload when the value is a `.Float`; `.Int` widens to `f64`.

- `fn isNull(...)`

  True when the value is the YAML null node.

- `fn count(...)`

  Number of sequence items or mapping entries; 0 for scalars.

- `fn deinit(...)`

  Release the document arena. Safe to call again; a no-op on nested
  values and copies (only the value returned by `parse` owns storage).


### `const Diagnostic = struct`

Location of a parse failure: 0-based byte offset plus 1-based line/column.


**Fields:**

- `byte_offset`
- `line`
- `column`

### `const GrowBuf = struct`

Append-only byte buffer. Growth uses `rawRealloc`, whose contract
preserves the live prefix over every allocator (an arena bumps a fresh
region and copies; the abandoned region is reclaimed by `reset`).


**Fields:**

- `allocator`
- `data`
- `length`
- `capacity`

### `const BufList = struct`

Minimal growable list over an arena. Growth uses `rawRealloc`, whose
contract preserves the live prefix (the arena bumps a fresh region and
copies); it never drops elements (documents are plain data and the arena
releases everything at once).


**Fields:**

- `items`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn new(...)`
- `fn grow(...)`
- `fn append(...)`
- `fn asSlice(...)`
- `fn deinit(...)`

### `const Line = struct`

**Fields:**

- `start`
- `indent`
- `content_start`
- `content_end`

### `const FlowState = struct`

**Fields:**

- `bracket`
- `brace`
- `in_single`
- `in_double`
- `escape`

### `const Parser = struct`

**Fields:**

- `input`
- `pos`
- `allocator`
- `diagnostic`
- `depth`
- `empty_items`
- `empty_entries`

**Methods:**

- `fn badAt(...)`
- `fn nodeAt(...)`
- `fn newNull(...)`
- `fn newBool(...)`
- `fn newInt(...)`
- `fn newFloat(...)`
- `fn newStr(...)`
- `fn newSeq(...)`
- `fn newMap(...)`
- `fn copyItems(...)`
- `fn copyEntries(...)`
- `fn peekLine(...)`

  Next non-blank, non-comment line without consuming it.

- `fn parseDocument(...)`
- `fn parseBlockNode(...)`
- `fn parseBlockNodeInner(...)`
- `fn parseBlockSeq(...)`
- `fn parseSeq(...)`

  Block sequence at `seq_indent`. When `have_first` is set, the first item
  lives on the current line at `[first_start, first_end)` (compact
  `- - x` / `- key: value` forms); `self.pos` is already on the next line.

- `fn parseSeqItem(...)`
- `fn parseSequenceNested(...)`
- `fn parseMapping(...)`
- `fn parseMappingEntry(...)`
- `fn parseMappingEntryAt(...)`
- `fn parseKey(...)`
- `fn parseValueAt(...)`
- `fn gatherPlain(...)`

  Extend a plain scalar over following lines that belong to the same
  node: indented continuation lines fold to spaces, blank lines become
  newlines. Stops at document markers, sequence items, and mapping
  entries. Consumes the lines it folds.

- `fn resolveScalar(...)`
- `fn stripUnderscores(...)`
- `fn parseQuotedAt(...)`
- `fn decodeQuoted(...)`
- `fn decodeSingle(...)`
- `fn decodeDouble(...)`
- `fn foldQuoted(...)`

  Fold the body of a quoted scalar that spans lines: single line breaks
  between content fold to a space and blank-line runs become newlines.

- `fn parseBlockScalarAt(...)`
- `fn foldBlockLines(...)`
- `fn parseFlowAt(...)`

  Flow collections may span lines. A collection that balances on its
  first line is parsed in place (zero-copy); otherwise the following
  lines are accumulated with comments removed.

- `fn flowParse(...)`

### `const FlowParser = struct`

**Fields:**

- `outer`
- `src`
- `pos`
- `base`
- `depth`

**Methods:**

- `fn badHere(...)`
- `fn skipSpace(...)`
- `fn parseValue(...)`
- `fn parseArray(...)`
- `fn parseObject(...)`
- `fn parseKey(...)`
- `fn parsePlainToken(...)`
- `fn parseQuotedText(...)`

## Functions

### `fn parse(`allocator, input`)`

Parse a single YAML document into an arena-owned tree.


### `fn parseWithDiagnostic(`allocator, input, diagnostic`)`

Parse a single YAML document and report the failure location through
`diagnostic` on error.


### `fn freeArena(`allocator, arena`)`

### `fn isSpaceByte(`c`)`

### `fn findLineEnd(`input, start`)`

### `fn nextLineStart(`input, start`)`

### `fn trimLeftAt(`input, start, end`)`

### `fn trimRightAt(`input, start, end`)`

### `fn trimBoth(`s`)`

### `fn containsByte(`s, needle`)`

### `fn eqlIgnoreCase(`a, b`)`

### `fn quoteMayOpen(`input, index, lower`)`

A quote may start a quoted scalar only when it opens a token: at the start
of the scanned range or after whitespace / an indicator. Apostrophes inside
plain words such as `it's` are ordinary characters.


### `fn stripComment(`input, start, end`)`

End of `[start, end)` with a trailing comment removed. `#` introduces a
comment when it is the first character or follows whitespace; quoted
regions are skipped.


### `fn findMappingColon(`input, start, end`)`

Index of the mapping `:` separator in `[start, end)`, or null. Only a
top-level `:` followed by whitespace or end-of-line separates a key.


### `fn isSequenceIndicator(`content`)`

### `fn isDocStart(`content`)`

### `fn isDocEnd(`content`)`

### `fn digitValue(`c, base`)`

### `fn parseIntegerLiteral(`text`)`

Parse a YAML integer literal: optional sign, then decimal digits with `_`
separators or a `0x`/`0o`/`0b` base prefix. Returns null when the text is
not an integer or does not fit in `i64`.


### `fn specialFloatValue(`text`)`

`.inf`, `-.inf`, `.nan` and the unbounded-spelling variants.


### `fn looksLikeFloat(`text`)`

Heuristic: text contains a `.` or exponent marker and is not a based
integer literal, so it may be a float. Actual validation is `parseFloat`.


### `fn growBufNew(`allocator`)`

### `fn growBufEnsure(`self, needed`)`

### `fn growBufAppend(`self, bytes_in`)`

### `fn growBufByte(`self, c`)`

### `fn growBufSlice(`self`)`

### `fn appendByte(`b, c`)`

### `fn appendCodepoint(`b, code`)`

### `fn readHex(`text, start, count`)`

### `fn diagnosticAt(`input, offset`)`

### `fn flowScanRange(`input, start, end, initial`)`

### `fn flowBalanced(`state`)`

## Enums

### `const Kind = enum`

- `.Null`
- `.Bool`
- `.Int`
- `.Float`
- `.Str`
- `.Seq`
- `.Map`

