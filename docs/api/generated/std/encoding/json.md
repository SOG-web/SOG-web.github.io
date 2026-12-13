---
title: "std.encoding.json"
description: "Generated API reference for std.encoding.json."
sidebar:
  label: "std.encoding.json"
---

# API Reference: `std.encoding.json`

Source: `encoding/json.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

JSON: pure-Ara allocator-explicit document model + streaming helpers.

The DOM (`Value`/`Parser`/`parse`/`eql`/`stringify`) is a strict RFC 8259
parser: exact number grammar (no leading zeros), validated escapes and
UTF-8 (including surrogate pairs), rejected duplicate object keys, and a
depth limit. Number handling never loses precision silently — integers in
`i64` range are `Kind.Int`; integer tokens outside that range are kept
verbatim as `Kind.BigInt` (exact digits in `raw`); floating-point tokens
are `Kind.Float`; a float that overflows `f64` is rejected. Errors report
byte offset / line / column and an RFC 6901 value path. Allocation is
always the caller's allocator: scalar strings are zero-copy views into the
input unless escape decoding needed storage; child arrays are owned and
released by `Value.deinit`.

## text domain

Borrowed JSON strings/keys are validated UTF-8. Prefer `Value.asStr()` for
a provenance-carrying native `str` view; `asString()` remains the byte
slice for protocol code that must not assume text. Owned DOM storage for
escaped strings is allocator-backed bytes released by `deinit` — promote
with `String.from` when an owned `String` is required. Malformed source
bytes fail with explicit UTF-8 diagnostics rather than lossy conversion.

Streaming: `Lexer` yields tokens from an in-memory slice, `TokenStream`
pulls tokens incrementally from any `std.io.Reader`, `parseReader` reads a
whole document from an `io.Reader`, and `StreamWriter` serializes directly
to an `io.Writer` without buffering. `JsonWriter` is the buffered
serializer; `stringifyOptions` can emit object keys in deterministic
(byte-lexicographic) order. `stringifyTyped` walks
aggregates via reflection (`@TypeOf`/`@field`/`@tagName`/`@payload`).

## API contract

- Ownership: DOM children borrow the parent; `deinit` only on roots.
- Allocation: caller allocator only; streaming writers allocate nothing.
- Blocking: pure CPU except `parseReader` / `TokenStream` which read the
caller's `Reader` (blocking inherits from that reader).
- Thread safety: `Value` is same-thread unless wrapped; plain enums and
finished owned `String` values follow `Send`/`Sync`.
- Trust: no FFI; no call-site trust.

Package-keyed inputs (`araba.aon`) use the literal-data front end, and
`araba.lock` has its own canonical schema; JSON here is for protocols,
diagnostics, and tooling, not package configuration.

---

## Structs

### `const Token = struct`

**Fields:**

- `kind`
- `text`

### `const Lexer = struct`

**Fields:**

- `input`
- `pos`

### `const StringScan = struct`

**Fields:**

- `end`
- `has_escape`

### `const Scanner = struct`

Escape `src` as a JSON string (including quotes) into `dest`. Returns the
number of bytes written, or `null` if `dest` is too small. All control
bytes are escaped (`\b`, `\f`, `\n`, `\r`, `\t`, or `\u00XX`).
Streaming token scanner over an in-memory slice (Zig `Scanner`
shape): `next` yields tokens, `expect` demands a specific kind, and
`skipValue` consumes one complete JSON value (scalar or balanced
container) without materializing it — the building block for
streaming consumers that only need selected subtrees. `TokenStream`
below is the `io.Reader` sibling with the same `skipValue`.


**Fields:**

- `lexer`

**Methods:**

- `fn init(...)`

  Create a scanner over `input` (borrowed).

- `fn next(...)`

  Next token, or `null` at EOF.

- `fn expect(...)`

  Consume the next token and require it to be `kind`.

- `fn skipValue(...)`

  Consume one complete JSON value (any scalar, or a balanced
  array/object including nested containers, depth-limited like the
  DOM parser). Commas/colons inside containers are consumed as part
  of the value; the terminating comma/colon of the *enclosing*
  container is not consumed.


### `const Value = struct`

**Fields:**

- `kind`
- `key`
- `key_owned`
- `boolean`
- `integer`
- `float`
- `text`
- `text_owned`
- `raw`
- `items`
- `items_len`

**Methods:**

- `fn nullValue(...)`
- `fn boolValue(...)`
- `fn intValue(...)`
- `fn bigIntValue(...)`

  Construct a `BigInt` from its exact decimal spelling (no leading `+`).

- `fn floatValue(...)`
- `fn stringValue(...)`
- `fn children(...)`

  Child view for arrays/objects (length = number of children).

- `fn count(...)`
- `fn get(...)`

  Object member lookup (linear scan; insertion order preserved).

- `fn at(...)`

  Array element access.

- `fn asBool(...)`
- `fn asInt(...)`
- `fn asFloat(...)`
- `fn rawNumber(...)`

  Exact decimal spelling for numbers (`Kind.Int`, `Kind.BigInt`,
  `Kind.Float`); empty for other kinds.

- `fn asString(...)`
- `fn asStr(...)`

  Provenance-carrying native `str` view of a JSON string.
  The bytes are already UTF-8-validated by the parser; the view borrows
  either the input document or owned escape storage for the lifetime of
  the owning `Value`.

- `fn isNull(...)`
- `fn deinit(...)`

  Release every allocation reachable from this value. Safe to call on a
  zero-initialized/null value; do not call on child views returned by
  `get`/`at` (they borrow the parent's storage).


### `const Parser = struct`

Streaming parser state over an input buffer. Errors are reported through the
`error_*` fields (set at the failing byte) as well as the returned error,
and `errorPath()` yields an RFC 6901 JSON Pointer to the failing value.


**Fields:**

- `input`
- `pos`
- `line`
- `column`
- `depth`
- `error_offset`
- `error_line`
- `error_column`
- `last_string_owned`
- `path_kind`
- `path_keys`
- `path_indices`
- `path_len`
- `path_text`
- `path_text_len`

**Methods:**

- `fn new(...)`
- `fn errorPath(...)`

  RFC 6901 JSON Pointer of the value being parsed when the last error was
  reported (empty for the document root). Valid only after a failure.

- `fn fail(...)`
- `fn failAt(...)`

  Report an error at an already-validated byte offset inside the current
  line (used by string scanning, which cannot contain raw newlines).

- `fn pushKey(...)`
- `fn pushIndex(...)`
- `fn popPath(...)`
- `fn pathAppend(...)`
- `fn formatPath(...)`
- `fn advance(...)`
- `fn peek(...)`
- `fn peekIs(...)`
- `fn skipWs(...)`
- `fn parse(...)`

  Parse a complete document and require end-of-input afterwards.

- `fn expectLiteral(...)`
- `fn parseValue(...)`
- `fn parseObject(...)`
- `fn parseArray(...)`
- `fn parseString(...)`
- `fn parseHex4(...)`
- `fn parseNumber(...)`

### `const PrintOptions = struct`

Serialization options. `sort_keys` emits object members in byte-
lexicographic key order (stable for equal keys), giving tests and
reproducible metadata a deterministic layout; the default preserves input
order.


**Fields:**

- `pretty`
- `sort_keys`

### `const JsonWriter = struct`

**Fields:**

- `allocator`
- `builder`
- `pretty`
- `indent`
- `depth`
- `has_element`
- `is_object`

**Methods:**

- `fn new(...)`
- `fn newPretty(...)`
- `fn writeIndent(...)`
- `fn prepareValue(...)`
- `fn beginObject(...)`
- `fn endObject(...)`
- `fn beginArray(...)`
- `fn endArray(...)`
- `fn writeKey(...)`
- `fn writeString(...)`
- `fn writeInt(...)`
- `fn writeFloat(...)`

  Write a JSON number from `f64`. Non-finite values (`NaN`/`Inf`) are not
  JSON numbers; guard callers, or they will be emitted as invalid text.

- `fn writeBool(...)`
- `fn writeNull(...)`
- `fn writeRaw(...)`

  Insert already-serialized JSON. The caller guarantees `text` is valid
  JSON; used to compose documents from separately built fragments.

- `fn asSlice(...)`
- `fn deinit(...)`

### `const StreamWriter = struct`

Incremental JSON serializer that writes straight to an `io.Writer` with no
buffering. The builder DSL mirrors `JsonWriter`, but the error set is
`io.StreamError` because nothing is allocated. Nesting deeper than
`MaxWriterDepth` keeps emitting valid JSON but stops inserting separators
(the caller is expected to bound nesting like the DOM parser does).


**Fields:**

- `writer`
- `pretty`
- `indent`
- `depth`
- `has_element`
- `is_object`

**Methods:**

- `fn writeIndent(...)`
- `fn prepareValue(...)`
- `fn beginObject(...)`
- `fn endObject(...)`
- `fn beginArray(...)`
- `fn endArray(...)`
- `fn writeKey(...)`
- `fn writeEscaped(...)`
- `fn writeString(...)`
- `fn writeInt(...)`
- `fn writeFloat(...)`

  Write a JSON number from `f64`. Non-finite values (`NaN`/`Inf`) are not
  JSON numbers; guard callers, or they will be emitted as invalid text.

- `fn writeBool(...)`
- `fn writeNull(...)`
- `fn writeRaw(...)`

  Insert already-serialized JSON. The caller guarantees `text` is valid
  JSON.


### `const TokenStream = struct`

Incremental JSON tokenizer over any `io.Reader`. It reads one token of
lookahead; `Token.text` is owned by the stream and stays valid until the
next `next()` call (or `deinit`). `scratch` is caller-owned read buffer
storage and must be non-empty. Grammar strictness matches `parse`:
malformed numbers, bad escapes, lone surrogates, invalid UTF-8, and
keyword prefixes are rejected.


**Fields:**

- `reader`
- `scratch`
- `fill_len`
- `fill_pos`
- `current`
- `text`
- `offset`
- `line`
- `column`
- `error_offset`
- `error_line`
- `error_column`

**Methods:**

- `fn new(...)`
- `fn deinit(...)`
- `fn errorOffset(...)`
- `fn errorLine(...)`
- `fn errorColumn(...)`
- `fn fail(...)`
- `fn refill(...)`
- `fn peek(...)`
- `fn advance(...)`
- `fn emit(...)`

  Append the current byte to the token text and consume it.

- `fn skipWs(...)`
- `fn readKeyword(...)`
- `fn readHex4(...)`
- `fn readString(...)`
- `fn readNumber(...)`
- `fn next(...)`

  Next token, or `null` at end of input.

- `fn skipValue(...)`

  Consume one complete JSON value (scalar or balanced container,
  depth-limited) without materializing it. Mirrors `Scanner.skipValue`
  for the streaming reader.


### `const OwnedDocument = struct`

A parsed document whose input bytes are owned alongside the tree. `value`
borrows `input` for zero-copy strings, so both are released by `deinit`
(tree first, then bytes).


**Fields:**

- `input`
- `value`

**Methods:**

- `fn deinit(...)`

### `const JsonMagnitude = struct`

**Fields:**

- `magnitude`
- `negative`

## Functions

### `fn lexer(`input`)`

### `fn skipWs(`self`)`

### `fn peek(`self`)`

### `fn next(`self`)`

Next token, or `null` at EOF after whitespace.


### `fn isTokenBoundary(`c`)`

Byte after a keyword/`null` must end the token, or the literal is a prefix
of a longer identifier (`truex`) and must be rejected.


### `fn readKeyword(`self, word, kind`)`

### `fn readString(`self`)`

### `fn scanErrorToParse(`err`)`

### `fn scanErrorToJson(`err`)`

Map a string-scan failure to the DOM parser's error set.


### `fn readNumber(`self`)`

Strict RFC 8259 number grammar; returns the raw spelling. Rejects leading
zeros, a missing integer/fraction/exponent digit, and trailing junk.


### `fn utf8SeqLen(`b0`)`

Expected UTF-8 sequence length from its lead byte; `null` for an invalid
lead byte (continuation byte, overlong lead, or out-of-range lead).


### `fn utf8SeqValid(`seq`)`

Validate a complete UTF-8 sequence (byte 0 plus its continuations),
rejecting overlong encodings, surrogates, and values above U+10FFFF.


### `fn utf8Len(`input, i`)`

Validate the UTF-8 sequence starting at `input[i]`; returns its length or
`null` when the sequence is malformed or runs past the end.


### `fn scanStringBody(`input, start, bad`)`

Validate one JSON string body starting at `start` (the byte after the
opening quote). Returns the closing-quote index and whether escapes were
used; `bad` receives the offset of the first offending byte on failure.


### `fn scanHex4(`input, start, bad`)`

Read exactly four hex digits starting at `start` (after the `u`).


### `fn writeString(`dest, src`)`

### `fn writeNumber(`dest, value`)`

Write a JSON number from `f64` into `dest`.


### `fn validate(`input`)`

Validate that `input` is a single complete RFC 8259 JSON value without
allocating a document. Structural errors, malformed numbers/keywords,
invalid escapes, invalid UTF-8, and lone surrogates are all rejected,
mirroring the strict `parse` grammar.


### `fn validateValue(`lex, depth`)`

### `fn freeConst(`a, text`)`

Release a string that was allocated as mutable but is exposed as `[]const u8`.


### `fn emptyChildValues(``)`

Empty owning child slice sentinel (never dereferenced; capacity stays 0).


### `fn eq(`a, b`)`

### `fn copyInto(`dst, src`)`

### `fn isDigit(`c`)`

### `fn isWs(`c`)`

### `fn tryParseI64(`text`)`

### `fn isFinite(`value`)`

Whether `parsed` is a representable finite `f64` (rejects `inf`/`nan` that
would otherwise be emitted as non-JSON).


### `fn parse(`a, input`)`

Parse `input` into an owning `Value` tree allocated from `a`.


### `fn hexDigit(`c`)`

### `fn encodeUtf8(`dest, point`)`

Encode `point` as UTF-8 into `dest` (must have room for 4 bytes); returns
the number of bytes written.


### `fn reserveChild(`a, storage, capacity, length`)`

Ensure `storage` has room for one more child. Does not count the child:
callers assign into the reserved slot and bump `length` without any
intervening fallible operation, so a failed parse leaves only the counted
(already-validated) children to be released by the caller's `errdefer`.


### `fn hasKey(`storage, length, key`)`

Whether one of the first `length` child values already uses object key
`key` (used to reject duplicate members).


### `fn eql(`left, right`)`

Structural equality (kind-strict: `1` is not equal to `1.0`).


### `fn escapeInto(`builder, text`)`

Append a JSON string literal (quotes + escapes) for `text`. Only
allocation can fail, so this is usable from both the buffered `JsonWriter`
(`alloc.AllocError`) and the DOM serializer (`JsonError`).


### `fn writeEscaped(`builder, text`)`

### `fn hexChar(`value`)`

### `fn writeI64(`builder, value`)`

### `fn writeNumberValue(`builder, value`)`

### `fn writeValue(`a, builder, value, options, indent`)`

### `fn writeNewlineIndent(`builder, indent`)`

### `fn stringifyOptions(`a, value, options`)`

Serialize `value` with explicit options (raw number spellings preserved
when present).


### `fn stringify(`a, value, pretty`)`

Serialize `value` (raw number spellings preserved when present).


### `fn streamWriter(`writer`)`

Create a compact `StreamWriter` over `writer`.


### `fn streamWriterPretty(`writer, indent`)`

Create an indented `StreamWriter` over `writer`.


### `fn parseReader(`a, reader`)`

Read `reader` to EOF into an owning buffer and parse one document. This is
the convenience path for a non-streaming consumer; `TokenStream` is the
token-at-a-time streaming reader. The returned `OwnedDocument` keeps the
backing bytes alive because unescaped scalar strings in `value` are
zero-copy views into them.


### `fn stringifyTyped(`a, value`)`

Serialize a typed Ara value by reflection.

Structs become JSON objects (source field order), enums become their
`@tagName` string, optionals become `null` or the payload, tagged unions
become `{"tag": name, "payload": ...}` (void payloads omit `payload`),
and integers/bools/floats/byte-slices become JSON scalars.


### `fn writeTyped(`writer, value`)`

### `fn parseAfterTyped(`a, value`)`

Round-trip helper: `stringifyTyped` then `parse`.


### `fn parseTyped(`a, input`)`

Parse JSON text directly into a typed Ara value by reflection (the
decode half of `stringifyTyped`): structs from objects by field name
(missing fields are `UnexpectedToken`), enums from their `@tagName`
strings, optionals from `null`/payload, tagged unions from
`{"tag": name, "payload": ...}` (void cases omit `payload`), arrays
and slices elementwise, scalars with range checks. Byte-slice fields
are duplicated through `a` (caller frees them); `str` fields borrow
the input unless the string needed escape decoding. Target types
should be plain data:
construction starts from `undefined` storage, so resource fields with
`drop fn` must not be decode targets.


### `fn jsonIntMagnitude(`value`)`

### `fn forceSomeTag(`p`)`

### `fn readTypedSlice(`a, out, value`)`

### `fn readTypedArray(`a, out, value`)`

### `fn readTypedInto(`a, value, out`)`

## Enums

### `const TokenKind = enum`

- `.ObjectBegin`
- `.ObjectEnd`
- `.ArrayBegin`
- `.ArrayEnd`
- `.String`
- `.Number`
- `.True`
- `.False`
- `.Null`
- `.Comma`
- `.Colon`

### `const Kind = enum`

- `.Null`
- `.Bool`
- `.Int`
- `.BigInt`
- `.Float`
- `.String`
- `.Array`
- `.Object`

