---
title: "std.encoding.xml"
description: "Generated API reference for std.encoding.xml."
sidebar:
  label: "std.encoding.xml"
---

# API Reference: `std.encoding.xml`

Source: `encoding/xml.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Zero-copy XML 1.0 parser with a caller-owned DOM.

`parse` (or `Parser.parse`) builds a `Document` whose `Node` fields are
views into the caller's `input` buffer: tag names, text, comments, CDATA,
processing-instruction payloads, and attribute values without entity
references are never copied. Text and attribute values that contain entity
references (`&lt;`, `&gt;`, `&amp;`, `&apos;`, `&quot;`, `&#NNN;`,
`&#xHH;`) are decoded into allocator-owned buffers tracked by the
`Document`. `Document.deinit` releases exactly the DOM structure and those
decoded buffers, nothing else.

The `input` slice must stay alive and unmodified for as long as the
returned `Document` is used. Documents with no element (only comments /
processing instructions / whitespace) parse successfully and expose
`root() == null`.

Failure offsets: `parse` returns a plain `XmlError`. Callers that need the
byte offset of a failure use `Parser`: its `errorOffset()` returns the
0-based byte offset into `input` of the most recent failure.
- `MismatchedTag`: the `<` that opens the mismatching end tag
- `UnclosedTag`: the `<` that opens the innermost element still open at EOF
- `UnexpectedEof`: `input.len` (one past the last input byte)
- other errors: where the malformed construct was detected

Scope notes: DOCTYPE declarations (including internal subsets) are skipped
without interpretation, and entity declarations inside a DTD are not
honored. Character data outside the root element must be whitespace.
Names are compared byte-for-byte; the parser does not validate each name
byte against the full XML `Name` production (reserved bytes `<`, `&`,
quotes are rejected).

---

## Structs

### `const Attribute = struct`

**Fields:**

- `name`
- `value`

### `const NodeBase = struct`

Base of `Node` carrying the upward link.

The ownership rules reject a checked pointer field that names its own
struct, so `parent: ?*Node` is declared on a public open base and inherited
by `Node`. That keeps the required `node.parent` member with its natural
`?*Node` type.


**Fields:**

- `parent`

### `const Node = struct`

**Fields:**

- `kind`
- `tag`
- `attrs`
- `children`
- `text`

**Methods:**

- `fn hasTag(...)`

  True when this is an element named `name` (case-sensitive).

- `fn attribute(...)`

  Value of attribute `name`, or `null` when absent.

- `fn findFirst(...)`

  First descendant reachable through the `/`-separated element path
  relative to this node. The first segment matches a direct child
  element; later segments descend matching element children only (text,
  comments, PIs, and CDATA are skipped). Leading, trailing, and repeated
  separators are ignored, so `"a/b"`, `"/a/b"`, and `"a//b"` are
  equivalent. Returns the node itself never: an empty path matches
  nothing.

- `fn findAll(...)`

  Every descendant matching `path` (see `findFirst`), in document order.
  The returned slice of node pointers is caller-owned and must be
  released with `allocator.free(*Node, result)`; the nodes themselves
  still belong to their `Document`.

- `fn textContent(...)`

  Concatenated character data of this node and its descendants in
  document order: `Text` and `Cdata` payloads only, skipping comments
  and processing instructions. The result is caller-owned and must be
  released with `allocator.free(u8, result)`.


### `const Document = struct`

Parsed document. All node views belong to this structure (or to the
caller's `input` buffer); call `deinit` when done. `deinit` is idempotent,
so a `drop` after an explicit `deinit` is a safe no-op.


**Fields:**

- `allocator`
- `nodes`
- `children`
- `attrs`
- `top`
- `owned`
- `root_node`
- `released`

**Methods:**

- `fn root(...)`

  The document's root element, or `null` when the document contains no
  element.

- `fn topLevel(...)`

  Top-level nodes in document order: the root element plus any comments
  and processing instructions before or after it. The XML prolog is
  recorded here as a `ProcessingInstruction` whose `tag` is `xml`.

- `fn deinit(...)`

  Release the DOM structure and every decoded entity buffer. The input
  buffer is caller-owned and untouched. Idempotent.


### `const NodeRecord = struct`

One parsed node before the DOM is materialized. Public so a public
`Parser` can hold `ArrayList(NodeRecord)` without leaking a private type.


**Fields:**

- `kind`
- `tag`
- `text`
- `attr_start`
- `attr_count`
- `parent`
- `child_count`

### `const Parser = struct`

Reusable parse session. `parse` is single-use: the session consumes its
input and either returns a `Document` (which owns the DOM) or reports a
failure with the byte offset in `errorOffset`.


**Fields:**

- `allocator`
- `input`
- `pos`
- `error_offset`
- `root_seen`
- `records`
- `attrs`
- `owned`
- `tops`
- `stack`
- `stack_starts`

**Methods:**

- `fn new(...)`
- `fn errorOffset(...)`

  0-based byte offset of the most recent failure. Only meaningful after
  `parse` has returned an error.

- `fn parse(...)`

  Parse the session input into a `Document`.

- `fn fail(...)`
- `fn cleanup(...)`
- `fn run(...)`
- `fn parseMarkup(...)`
- `fn parseText(...)`
- `fn parseStartTag(...)`
- `fn parseEndTag(...)`
- `fn parseComment(...)`
- `fn parseCdata(...)`
- `fn parseInstruction(...)`
- `fn skipDeclaration(...)`

  Skip `<!DOCTYPE ...>`, including a bracketed internal subset, and any
  other `<!...>` declaration, without interpreting it.

- `fn addRecord(...)`
- `fn hasAttribute(...)`
- `fn skipWhitespace(...)`
- `fn decodeEntities(...)`

  Decode the predefined entities and numeric character references in
  `raw` (a view into `input` starting at `base`). Returns `raw` itself
  when it contains no `&`, otherwise a buffer tracked in `self.owned`
  and owned by the resulting `Document`.

- `fn decodeEntity(...)`
- `fn appendByte(...)`
- `fn materialize(...)`

  Build the DOM from the collected records. On failure everything
  allocated here is released; on success ownership transfers to the
  returned `Document` and the session is spent.


## Functions

### `fn findFirstFrom(`node, path, start`)`

### `fn collectAll(`node, path, start, results`)`

### `fn parse(`allocator, input`)`

One-shot parse. The generated structure (and any decoded entity buffers)
is owned by the returned `Document`; release it with `deinit`. For failure
byte offsets use `Parser` instead.


### `fn isWhitespace(`c`)`

### `fn isWhitespaceOnly(`s`)`

### `fn isNameViolation(`c`)`

### `fn parseCharacterReference(`name`)`

Parse the body of a `&#...;`/`&#x...;` reference (the name excludes `&`
and `;`) and validate it against the XML `Char` production.


### `fn hexDigit(`c`)`

### `fn isXmlChar(`codepoint`)`

## Enums

### `const NodeKind = enum`

- `.Element`
- `.Text`
- `.Comment`
- `.ProcessingInstruction`
- `.Cdata`

