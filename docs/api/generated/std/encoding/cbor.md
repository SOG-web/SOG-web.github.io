---
title: "std.encoding.cbor"
description: "Generated API reference for std.encoding.cbor."
sidebar:
  label: "std.encoding.cbor"
---

# API Reference: `std.encoding.cbor`

Source: `encoding/cbor.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

CBOR (RFC 8949) subset codec.

Supported major types:
0/1 unsigned and negative integers (full 64-bit range),
2/3 byte and text strings,
4 arrays,
5 maps (insertion order preserved),
7 false/true/null/undefined, simple values 0..23, f32 and f64.

Not supported: tags (major type 6), indefinite-length items, f16, and
simple values 24..255. These report `error.Unsupported`.

`encodeTyped` builds a CBOR tree from an Ara value via reflection.

Encoding always uses minimal length headers and 64-bit floats. Decoding is
strict by default: truncated items, trailing bytes after the top-level
value, reserved additional-information values, and non-minimal length
headers are rejected (`error.Truncated`, `error.TrailingBytes`,
`error.Malformed`, `error.NonMinimal`). Set `Decoder.strict = false` to
accept non-minimal length headers.

`Value` is a struct-tagged form: `kind` selects which payload fields are
meaningful. Trees produced by `decode` own their array/map storage and are
released with `Value.deinit(allocator)`; hand-built values borrow the
slices passed to `Value.array`/`Value.map` and `deinit` is a no-op for
them. Byte/text strings are views into the decoded input and stay valid
only while that input does.

---

## Structs

### `const Pair = struct`

One key/value entry of a CBOR map. Pairs are kept in insertion order.


**Fields:**

- `key`
- `value`

### `const Value = struct`

Struct-tagged CBOR data item.


**Fields:**

- `kind`
- `magnitude`
- `float_value`
- `simple_value`
- `bytes`
- `elements`
- `element_count`
- `pairs`
- `pair_count`
- `owned`

**Methods:**

- `fn byteString(...)`

  Byte string payload (`kind == .ByteString`).

- `fn text(...)`

  Text string payload (`kind == .TextString`). The bytes are stored
  verbatim; UTF-8 validation is left to callers.

- `fn array(...)`

  Array of the given elements; the slice is borrowed for encoding.

- `fn map(...)`

  Map of the given insertion-ordered entries; the slice is borrowed.

- `fn unsigned(...)`

  Unsigned integer.

- `fn negative(...)`

  Negative integer `-1 - magnitude` (the raw CBOR argument).

- `fn fromInt(...)`

  Signed integer convenience: non-negative values become unsigned,
  negative values keep their full magnitude.

- `fn boolValue(...)`

  Boolean.

- `fn nullValue(...)`

  Null.

- `fn undefinedValue(...)`

  Undefined.

- `fn float(...)`

  Floating-point value. Decoded f32 items widen to f64; encoding writes
  the 64-bit form.

- `fn simple(...)`

  Simple value 0..23.

- `fn elementsSlice(...)`

  Borrow the array children.

- `fn pairsSlice(...)`

  Borrow the map entries (insertion order).

- `fn elementAt(...)`
- `fn keyAt(...)`
- `fn valueAt(...)`
- `fn getText(...)`

  Map lookup by text key; returns the first matching value.

- `fn asUnsigned(...)`
- `fn asNegativeMagnitude(...)`

  Raw CBOR argument for a negative integer; the value is `-1 - result`.

- `fn asFloat(...)`
- `fn asBool(...)`
- `fn isNull(...)`
- `fn deinit(...)`

  Release array/map storage for a tree produced by `decode`. Safe to call
  more than once and a no-op for hand-built values.


### `const Decoder = struct`

Cursor over a CBOR byte string. `next` decodes one item and advances; a
cursor stops at the end of the input.


**Fields:**

- `input`
- `pos`
- `strict`

**Methods:**

- `fn init(...)`
- `fn remaining(...)`
- `fn next(...)`

  Decode the next item, or `null` at end of input.

- `fn take(...)`
- `fn takeLength(...)`
- `fn readArgument(...)`
- `fn decodeValue(...)`
- `fn decodeArray(...)`
- `fn decodeMap(...)`
- `fn decodeSimple(...)`

## Functions

### `fn bytesEqual(`left, right`)`

### `fn emptyValues(``)`

### `fn emptyPairs(``)`

### `fn emptySlice(``)`

### `fn claimValue(`pointer`)`

Claim the element pointers this module manufactures by address arithmetic
into its own owned buffers, so callers can use them as ordinary borrows.


### `fn claimPair(`pointer`)`

### `fn valuePtr(`items, index`)`

### `fn pairPtr(`entries, index`)`

### `fn hasRoom(`capacity, offset, count`)`

### `fn headLen(`n`)`

### `fn encodedLen(`value`)`

Number of bytes `encodeInto` writes for `value`.


### `fn writeByte(`dest, offset, byte`)`

### `fn writeRaw(`dest, offset, bytes`)`

### `fn writeHead(`dest, offset, major, n`)`

### `fn writeValue(`dest, offset, value`)`

### `fn encodeInto(`dest, value`)`

Write `value` into `dest` at offset 0 and return the bytes written, or
`null` when `dest` is smaller than `encodedLen(value)` (or a simple value
above 23 was constructed directly).


### `fn encode(`a, value`)`

Allocate the minimal encoding of `value` and return it.


### `fn decode(`a, input`)`

Decode a single CBOR item from `input`, rejecting trailing bytes.


### `fn freeValues(`a, items`)`

### `fn freeValueStorage(`a, items`)`

### `fn freePairs(`a, entries`)`

### `fn freePairStorage(`a, entries`)`

### `fn emptyPairSlice(``)`

### `fn readU32(`src`)`

### `fn readU64(`src`)`

### `fn encodeTyped(`a, value`)`

Encode a typed Ara value by reflection.

Structs of scalars/enums/byte-slices become CBOR maps; enums become text
strings via `@tagName`. Nested optionals/unions use `json.stringifyTyped`.


## Enums

### `const ValueKind = enum`

- `.Unsigned`
- `.Negative`
- `.ByteString`
- `.TextString`
- `.Array`
- `.Map`
- `.False`
- `.True`
- `.Null`
- `.Undefined`
- `.Float`
- `.Simple`

