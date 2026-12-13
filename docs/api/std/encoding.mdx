---
title: Encoding
description: std.encoding — hex, base64, base32, base58, LEB128 and big-endian binary helpers, CSV, JSON, TOML, YAML, XML, HTML escaping, CBOR, AON, UTF-16/32, INI, Punycode, Ascii85, and Protobuf wire helpers.
sidebar:
  label: Encoding
  icon: binary
  order: 9
---

`std.encoding` converts data between its in-memory form and a form you can store
or send: text like hex and base64, structured formats like JSON and CSV, and
compact binary integers.

## When to reach for it

Use it at a boundary: reading a config file, calling a web service, writing a
network packet. Inside your program, keep data in ordinary types.

| You need | Use instead |
| --- | --- |
| To turn a number or struct into text for a person | [`std.console`](/docs/api/std/console) or `std.io.printf` |
| String searching, splitting, and conversion (`parseInt`) | [`std.text`](/docs/api/std/text) |
| A checksum of the bytes | [`std.hash`](/docs/api/std/hash) |
| Package manifests (`araba.aon`) | The package tooling. JSON here is for protocols and diagnostics |

Two families live here. **Buffer codecs** (hex, base64, base32, base58, LEB128,
`binary`, HTML escaping) write into a destination you supply and allocate nothing.
**Document formats** (JSON, YAML, XML, TOML, CSV, CBOR) build a structure, so they
take an allocator or hold storage that you release.

## Import

Import the leaf you need:

```ara
const hex = @import("std.encoding.hex");
const base64 = @import("std.encoding.base64");
const json = @import("std.encoding.json");
const csv = @import("std.encoding.csv");
```

The buffer-oriented leaves also include `base32`, `base58`, `leb128`, `binary`,
`utf`, `punycode`, `ascii85`, and `protobuf`; the document formats also include
`toml`, `yaml`, `xml`, `html`, `cbor`, `aon`, and `ini`.

## A first example

This program writes `"hello"` as hex and base64 and reads the hex back. It exits
with `0` when every check holds.

```ara
const hex = @import("std.encoding.hex");
const base64 = @import("std.encoding.base64");
const str = @import("std.text.str");

fn main() u8 {
    const src: []const u8 = "hello";

    var hex_buf: [16]u8 = [0];
    const hex_n = hex.encode(hex_buf[0..], src) orelse return 1;
    if (!str.eql(hex_buf[0..hex_n], "68656c6c6f")) return 2;

    var back: [8]u8 = [0];
    const back_n = hex.decode(back[0..], hex_buf[0..hex_n]) orelse return 3;
    if (!str.eql(back[0..back_n], src)) return 4;

    var b64: [16]u8 = [0];
    const b64_n = base64.encode(b64[0..], src) orelse return 5;
    if (!str.eql(b64[0..b64_n], "aGVsbG8=")) return 6;
    return 0;
}
```

Each encoder returns the number of bytes it wrote, or `null` when your
destination is too small. Ask the module how large the destination must be with
`encodedLen(src.len)` (hex is twice the input; base64 is `(n + 2) / 3 * 4`).

## Key types and functions

| Module | Main functions | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `hex` | `encode(dest, src)`, `decode(dest, src)`, `encodedLen`; decoding accepts either case | `null` on a short buffer, odd length, or bad character | no |
| `base64` | `encode`, `decode`, `encodeUrl`, `decodeUrl`, `encodedLen`; the URL form uses `-` and `_` | `null` | no |
| `base32`, `base58` | `encode`, `decode`, `encodedLen`, `decodedLen`; plus `encodeAlloc`, `decodeAlloc` | `decode` returns a `DecodeError`; `encode` returns `null` | the `*Alloc` forms return memory you free |
| `leb128` | `encodeUnsigned`, `encodeSigned`, `decodeUnsigned`, `decodeSigned`, `Reader`, `Writer` | `Overflow`, `UnexpectedEof` | no |
| `binary` | `putU16/U32/U64`, `getU16/U32/U64` (and signed and float), `putVarInt`, `getVarInt`; all big-endian | `EndOfStream` | no |
| `csv` | `reader(allocator, input)` with `readRecord()`; `Writer.new(allocator)` with `writeRecord` | `CsvError` | the reader and writer own their buffers |
| `json` | `validate`, `parse(allocator, input)`, `stringify(allocator, value, pretty)`, `Lexer`, streaming writers | `JsonError`, `ParseError` | `parse` returns an owning `Value`; `stringify` returns bytes you free |
| `yaml`, `xml` | `parse(allocator, input)` | `YamlError`, `XmlError` | owning `Value` or `Document`; call `deinit` |
| `toml` | `parse(table, src)` into a `Table`; `getString`, `getInt`, `getBool` | `ParseError` | the table owns its entries |
| `html` | `escapeInto(dest, text)`, `escapeAlloc`, `unescapeAlloc`, `escapedLength` | `null` on a short buffer | `*Alloc` forms return memory you free |
| `cbor` | `Value` constructors (`unsigned`, `text`, `array`, `map`, ...) and accessors | `CborError` | borrows the slices you give it |
| `aon` | `parse(allocator, input)`, `format`/`formatAlloc`, `Value.get`/`at`/`asString`/`asInt` | `AonError` | `parse` returns an owning `Value`; `formatAlloc` returns bytes you free |
| `utf` | `encodeUtf16`/`decodeUtf16`, `encodeUtf32`/`decodeUtf32`, `utf16Len`, `utf8LenFromUtf16`, ... | `UtfError` | no; strict surrogate/range checks |
| `ini` | `parse(input)`, `get`, `format`, `Iterator` | `IniError` | no; entries are views into your input |
| `punycode` | `encode`, `decode`, `toAsciiLabel`, `fromAsciiLabel` | `PunycodeError` | no |
| `ascii85` | `encode`, `decode`, `encodedLen`, `decodedLen` | `Ascii85Error` | no |
| `protobuf` | `Iterator` over fields, `putVarint`/`getVarint`, `putTag`, `zigzagEncode`/`zigzagDecode` | `ProtoError` | no; payloads borrow the message |

For typed data, `json.Scanner` is a zero-copy token walker over a slice
(`next`/`expect`/`skipValue`), and `json.TokenStream.skipValue` does the same
over a streaming reader. `json.parseTyped(T, allocator, input)` decodes into a
plain-data `T` (structs field-by-field, tagged unions via `{"tag": ..., "payload": ...}`,
enums by name, slices/arrays elementwise, integers range-checked, byte-slice
fields duplicated through the allocator), and `json.stringifyTyped(allocator, value)`
writes a `T` back out. Both are comptime-reflected, so `T` must be a concrete
data type in your module.

AON (`std.encoding.aon`) is the parser/formatter for Araba's own literal-data
notation — the same grammar as `araba.aon` and `version.aon`. `parse` builds an
owning `Value` tree (`get`/`at`/`asString`/`asInt`/`asBool`/`asEnumLiteral`);
`formatAlloc` renders it back. INI documents are the opposite trade: view-based,
no allocation, values borrowed from your input buffer.

JSON numbers keep their precision: an integer that fits `i64` is `Kind.Int`,
a larger one is kept as its exact digits (`Kind.BigInt`), and a decimal is
`Kind.Float`. The parser rejects duplicate object keys, bad escapes, bad UTF-8,
and nesting deeper than 128 levels.

## Common patterns

### Parse JSON and read fields

`json.validate` checks a document without allocating. `json.parse` builds a tree
you can query. The tree owns the memory, and `deinit` takes the allocator back.

```ara
const json = @import("std.encoding.json");
const alloc = @import("std.mem.alloc");
const str = @import("std.text.str");

fn main() u8 {
    const src: []const u8 = "{\"name\":\"araba\",\"ok\":true}";
    json.validate(src) catch return 1;

    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;
    var doc = json.parse(allocator, src) catch return 2;
    defer doc.deinit(allocator);

    const name = doc.get("name") orelse return 3;
    if (!str.eql(name.asString() orelse return 4, "araba")) return 5;
    const ok = doc.get("ok") orelse return 6;
    if (!(ok.asBool() orelse return 7)) return 8;
    return 0;
}
```

`get(name)` looks up an object member and `at(index)` an array element; both
return `null` when absent. `asString`, `asInt`, `asFloat`, and `asBool` return
`null` when the value is a different kind.

### Write JSON back out

`stringify` returns a new byte slice. You own it and free it with the allocator
that made it.

```ara
const json = @import("std.encoding.json");
const alloc = @import("std.mem.alloc");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    var doc = json.parse(allocator, "[1,2,3]") catch return 1;
    defer doc.deinit(allocator);

    const text = json.stringify(allocator, &doc, false) catch return 2;
    defer allocator.free(u8, text);
    if (text.len == 0) return 3;
    return 0;
}
```

### Read CSV records

`readRecord` returns the next row as a slice of fields, then `null` at the end.
The reader is drop-managed, so it frees itself.

```ara
const csv = @import("std.encoding.csv");
const alloc = @import("std.mem.alloc");
const str = @import("std.text.str");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    var rows = csv.reader(allocator, "name,age\nada,36\n");
    const first = rows.readRecord() catch return 1;
    const header = first orelse return 2;
    if (header.len != 2) return 3;
    if (!str.eql(header[0], "name")) return 4;

    const second = rows.readRecord() catch return 5;
    const row = second orelse return 6;
    if (!str.eql(row[1], "36")) return 7;
    return 0;
}
```

### Pack integers into a packet

`std.encoding.binary` is big-endian ("network order"). Each call names the byte
offset, so you build a packet in a fixed buffer.

```ara
const binary = @import("std.encoding.binary");

fn main() u8 {
    var packet: [8]u8 = [0];
    binary.putU32(packet[0..], 0, 0xCAFEBABE) catch return 1;
    binary.putU16(packet[0..], 4, 513) catch return 2;

    const magic = binary.getU32(packet[0..], 0) catch return 3;
    if (magic != 0xCAFEBABE) return 4;
    if (packet[0] != 0xCA) return 5;           // the high byte comes first
    if (packet[4] != 2 or packet[5] != 1) return 6;

    binary.putU32(packet[0..], 6, 1) catch return 0; // 2 bytes left: refused
    return 7;
}
```

## Pitfalls

- **Size the destination first.** A buffer codec returns `null` (or
  `EndOfStream`) instead of writing a partial result. Use `encodedLen` and test the
  result with `orelse` or `catch`.
- **Child nodes borrow.** In JSON, YAML, and XML, a value you get from `get` or
  `at` points into its parent. Do not keep it after the parent's `deinit`. Free
  the root only. See [Memory in Àrà](/docs/guide/memory).
- **Match the allocator.** `doc.deinit(allocator)` and
  `allocator.free(u8, text)` need the same allocator that produced the memory.
- **Strings may be views into your input.** A decoded JSON string is usually a
  slice of the source text. Keep the source alive, or copy the string.
- **CSV rows are reused.** The slice from `readRecord` is valid until the next
  call. Copy a field you want to keep.
- **Endianness is explicit.** `std.encoding.binary` always writes big-endian. For
  native-endian values, see the endian helpers in
  [Memory and allocators](/docs/api/std/memory).
- **Base64 is not encryption.** Encoding hides nothing. For secrecy, see
  [Cryptography](/docs/api/std/crypto).

## Status

<Status id="std.core" />

## Full API

[std.encoding](/docs/api/generated/std/encoding) lists every leaf, including
[json](/docs/api/generated/std/encoding/json),
[csv](/docs/api/generated/std/encoding/csv),
[base64](/docs/api/generated/std/encoding/base64),
[aon](/docs/api/generated/std/encoding/aon),
[utf](/docs/api/generated/std/encoding/utf),
[ini](/docs/api/generated/std/encoding/ini),
[punycode](/docs/api/generated/std/encoding/punycode),
[ascii85](/docs/api/generated/std/encoding/ascii85),
[protobuf](/docs/api/generated/std/encoding/protobuf), and
[hex](/docs/api/generated/std/encoding/hex).
