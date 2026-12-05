---
title: "std.net.http2"
description: "Generated API reference for std.net.http2."
sidebar:
  label: "std.net.http2"
---

# API Reference: `std.net.http2`

Source: `net/http2.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

HTTP/2 framing + HPACK (RFC 7540 §4/§6, RFC 7541), pure Ara. No C shims.

**Experimental:** this module is a framing/HPACK toolkit and
smoke client helpers — not a stable multiplexed session API. Do not treat
it as part of the production HTTP surface; prefer `std.net.http` for
HTTP/1.1. Connection/client/server/mux completion remains follow-up work.

Layered codec architecture: frame wire codec → HPACK codec → connection,
client, server, and mux layers. All encoders
write into caller buffers; decoded payloads borrow the input.

---

## Structs

### `const H2Setting = struct`

**Fields:**

- `id`
- `value`

### `const Frame = struct`

One parsed frame. `payload` borrows the input buffer (fragment, DATA
bytes, PING/debug data); `settings` is copied (at most 16 entries).


**Fields:**

- `kind`
- `typ`
- `stream_id`
- `flags`
- `end_stream`
- `end_headers`
- `ack`
- `error_code`
- `last_stream_id`
- `window_inc`
- `flow`
- `ping`
- `settings`
- `settings_len`
- `payload`
- `has_priority`
- `exclusive`
- `stream_dep`
- `weight`
- `promised_id`

### `const ParsedFrame = struct`

**Fields:**

- `frame`
- `total`

### `const H2Field = struct`

One header field. Decoded names/values borrow the input block, the
dynamic-table store, or static storage — never ambient allocation.


**Fields:**

- `name`
- `value`

### `const StaticHit = struct`

**Fields:**

- `idx`
- `exact`

### `const HuffCodec = struct`

Canonical-code codec. `init` rebuilds codes from lengths (MSB-first);
encode is a table lookup, decode scans bit-at-a-time.


**Fields:**

- `codes`

### `const ReadInt = struct`

**Fields:**

- `value`
- `next`

### `const ReadStr = struct`

**Fields:**

- `text`
- `next`

### `const DynEntry = struct`

**Fields:**

- `name_off`
- `name_len`
- `val_off`
- `val_len`
- `size`

### `const Decoder = struct`

HPACK decoder. Decoded literal slices borrow the input block; dynamic
entries own copies in `store` (FIFO, newest first in `entries`).


**Fields:**

- `entries`
- `entry_len`
- `cur_size`
- `max_size`
- `max_allowed`
- `store`
- `store_len`

### `const ReadLiteral = struct`

**Fields:**

- `field`
- `next`

### `const TlsTransport = struct`

TLS transport adapter (ALPN-negotiated `h2` in production).


**Fields:**

- `stream`

**Methods:**

- `fn closeTransport(...)`
- `fn isH2(...)`
- `fn readSome(...)`
- `fn writeAllData(...)`

### `const TcpTransport = struct`

Plain-TCP transport adapter (h2c prior knowledge; tests and cleartext).


**Fields:**

- `stream`

**Methods:**

- `fn closeTransport(...)`
- `fn readSome(...)`
- `fn writeAllData(...)`

### `const PendingFrame = struct`

Raw stashed frame (heap bytes) for replay after a send-side wait.


**Fields:**

- `raw`
- `len`

### `const ConnBufs = struct`

Heap buffer bundle for one connection (see `Conn`: by-value bulk
buffers overflow the backend, so these live on the heap).


**Fields:**

- `rbuf`
- `fbuf`
- `hblock`
- `arena`
- `p0`
- `p1`
- `p2`
- `p3`

### `const Conn = struct`

Client connection over an owned TLS stream. Drives one request at a time;
connection-level frames (SETTINGS, PING, WINDOW_UPDATE, GOAWAY) are
serviced inline.


**Fields:**

- `allocator`
- `transport`
- `codec`
- `decoder`
- `peer_max_frame`
- `peer_init_window`
- `peer_max_header_list`
- `send_window`
- `stream_send_window`
- `next_stream_id`
- `cur_stream_id`
- `handshaked`
- `goaway`
- `aborted`
- `rbuf`
- `rlen`
- `fbuf`
- `flen`
- `hblock`
- `pending`
- `pending_len`
- `scratchFields`
- `scratchCount`
- `scratchArena`
- `scratchArenaUsed`

**Methods:**

- `fn freeBufs(...)`
- `fn close(...)`
- `fn writeAll(...)`
- `fn fillAtLeast(...)`
- `fn drain(...)`
- `fn readFrame(...)`

  Read one frame into `fbuf`; the returned frame borrows it and stays
  valid until the next `nextFrame` call.

- `fn nextFrame(...)`

  Next frame, replaying stashed raw frames first (also via `fbuf`).

- `fn stash(...)`

  Stash the unconsumed `fbuf` frame for later replay.

- `fn handshake(...)`
- `fn do(...)`

  Send one request and return its response. `extra` holds lowercase
  regular headers; pseudo-headers come from the other params.
  Response fields (headers, then any trailers) land arena-owned in
  `fields_out`; the body streams into `body_out` (`TooLarge` past it).

- `fn sendHeaderBlock(...)`
- `fn sendBody(...)`
- `fn sendWindowUpdate(...)`
- `fn handleConnFrame(...)`
- `fn applySettings(...)`
- `fn readResponse(...)`
- `fn collectRest(...)`

  Copy the first fragment to hblock, then CONTINUATIONs; return total.

- `fn drainBody(...)`

  Drain remaining DATA of `sid` after an overfull body.


### `const H2Response = struct`

**Fields:**

- `status`
- `body_len`
- `field_count`

## Functions

### `fn errorName(`code`)`

### `fn beU16(`b, o`)`

### `fn beU24(`b, o`)`

### `fn beU32(`b, o`)`

### `fn parseFrame(`buf`)`

Parse one frame (header + payload) at the start of `buf`.


### `fn stripPadding(`payload, flags`)`

### `fn encodeHeader(`dest, length, typ, flags, stream_id`)`

Write a 9-byte frame header. Caller ensures 9 bytes.


### `fn copyInto(`dest, src`)`

### `fn encodeSettings(`dest, ack, settings`)`

Encode a SETTINGS frame (ack or with entries). Null when small.


### `fn encodeHeaders(`dest, stream_id, fragment, end_stream, end_headers`)`

Encode HEADERS (fragment already framed; no padding/priority emitted).


### `fn encodeContinuation(`dest, stream_id, fragment, end_headers`)`

Encode a CONTINUATION fragment.


### `fn encodeData(`dest, stream_id, data, end_stream`)`

Encode DATA (never padded).


### `fn encodePing(`dest, ack, data`)`

Encode PING (always 8 bytes).


### `fn encodeWindowUpdate(`dest, stream_id, inc`)`

Encode WINDOW_UPDATE.


### `fn encodeRst(`dest, stream_id, code`)`

Encode RST_STREAM.


### `fn encodeGoaway(`dest, last_id, code, debug`)`

Encode GOAWAY.


### `fn staticEntry(`idx`)`

Static table (RFC 7541 Appendix A), 1-based. Null past entry 61.


### `fn staticFind(`name, value`)`

Search the static table for `name`/`value`. Returns the 1-based index
(0 when the name is absent) and whether the value also matched.


### `fn huffmanInit(``)`

### `fn huffmanEncode(`codec, src, dest`)`

Huffman-encode `src` into `dest`. Null when small. Final byte padded with
EOS ones (RFC 7541 §5.2).


### `fn huffmanDecode(`codec, src, dest`)`

Huffman-decode `src` into `dest`. Rejects EOS, >7-bit padding, and
non-one padding (RFC 7541 §5.2).


### `fn huffFind(`codec, code, len`)`

### `fn readInt(`buf, pos, prefix_bits`)`

Read a variable-length integer with `prefix_bits` at `buf[pos..]`.


### `fn writeInt(`dest, pos, value, prefix_bits, high`)`

Append an integer with `prefix_bits` (high bits from `high`). Null when small.


### `fn readStr(`codec, buf, pos, scratch`)`

Read a string literal (Huffman-decoded into `scratch` when needed).
The returned slice borrows `buf` (raw) or `scratch` (Huffman).


### `fn writeStr(`codec, dest, pos, s, scratch`)`

Append a string literal, using Huffman when shorter. Null when small.


### `fn isSensitive(`name`)`

### `fn encodeFields(`codec, fields, dest, scratch`)`

Encode `fields` into `dest` (scratch for Huffman staging). Null when small.


### `fn encodeField(`codec, f, dest, pos, scratch`)`

### `fn decoderNew(``)`

### `fn dynGet(`d, i`)`

### `fn dynLookup(`d, idx`)`

### `fn dynStore(`d, name, value`)`

### `fn dynEvictOldest(`d`)`

### `fn dynClear(`d`)`

### `fn dynSetMax(`d, n`)`

### `fn decodeBlock(`codec, d, block, out, scratch, arena, arena_used`)`

Decode one header block into `out` (at most `out.len` fields). `scratch`
stages Huffman-decoded strings; output fields own copies in `arena`
(`arena_used` advances). Returns the field count.


### `fn arenaCopy(`arena, used, s`)`

### `fn arenaField(`arena, used, f`)`

### `fn readLiteral(`codec, d, block, pos, prefix, scratch`)`

Name decodes into the first half of `scratch`, value into the second —
the two never alias. Either half overflowing is `Failed`.


### `fn hexNibble(`c`)`

### `fn hexInto(`hex, dest`)`

### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

### `fn __araba_test_2(``)`

### `fn __araba_test_3(``)`

### `fn __araba_test_4(``)`

### `fn __araba_test_5(``)`

### `fn __araba_test_6(``)`

### `fn __araba_test_7(``)`

### `fn __araba_test_8(``)`

### `fn __araba_test_9(``)`

### `fn __araba_test_10(``)`

### `fn __araba_test_11(``)`

### `fn __araba_test_12(``)`

### `fn __araba_test_13(``)`

### `fn __araba_test_14(``)`

### `fn allocConnBufs(`allocator`)`

Allocate all connection buffers, unwinding on failure (owns nothing out).


### `fn allocatorBufs(`allocator, n`)`

Allocate a zeroed `n`-byte buffer, or `Failed` (maps `OutOfMemory`).


### `fn freeSlice(`allocator, slot`)`

Release a heap buffer and reset the slot to empty (idempotent).


### `fn connectTls(`allocator, host, port, timeout`)`

Connect with TLS (ALPN `h2` required). The preface goes out lazily on
the first `do()`.


### `fn serveTlsStream(`allocator, stream`)`

Take ownership of a connected TLS stream and require ALPN `h2`.
Used by the H1 client for negotiated upgrades.


### `fn serveTcpStream(`allocator, stream`)`

Take ownership of a connected TCP stream speaking prior-knowledge h2c
(no ALPN check). Used by tests and cleartext servers.


### `fn encodeSettingsAck(`dest`)`

Encode a bare SETTINGS ACK.


### `fn widenU32(`v`)`

### `fn lowerInto(`buf, used, s`)`

### `fn headerListSize(`fields`)`

### `fn isConnHeader(`name`)`

### `fn checkFieldName(`name`)`

### `fn parseDigits(`s`)`

### `fn responseStatus(`fields, count`)`

Validate `:status` across decoded fields (100-599, never 101).


## Enums

### `const ErrorCode = enum`

- `.NO_ERROR`
- `.PROTOCOL_ERROR`
- `.INTERNAL_ERROR`
- `.FLOW_CONTROL_ERROR`
- `.SETTINGS_TIMEOUT`
- `.STREAM_CLOSED`
- `.FRAME_SIZE_ERROR`
- `.REFUSED_STREAM`
- `.CANCEL`
- `.COMPRESSION_ERROR`
- `.CONNECT_ERROR`
- `.ENHANCE_YOUR_CALM`
- `.INADEQUATE_SECURITY`
- `.HTTP_1_1_REQUIRED`

### `const FrameKind = enum`

- `.data`
- `.headers`
- `.priority`
- `.rst`
- `.settings`
- `.push`
- `.ping`
- `.goaway`
- `.window_update`
- `.continuation`
- `.unknown`

