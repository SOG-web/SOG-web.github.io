---
title: "std.net.dns"
description: "Generated API reference for std.net.dns."
sidebar:
  label: "std.net.dns"
---

# API Reference: `std.net.dns`

Source: `net/dns.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

DNS: a `getaddrinfo` facade plus a direct wire-protocol client.

`resolveIp`, `resolveIpv4`, `resolveIpv6`, `resolveAll`, `lookupHost`, and
`resolveFirst` stay the C-library facade they always were. On top of that
this module now implements the RFC 1035 message format in pure Ara:
a 12-byte header (id, flags, section counts), question encoding,
resource-record encoding/decoding, name compression-pointer following
(backwards-only, loop- and length-bounded), and truncation detection.
`Resolver` drives that codec over `std.net.socket.UdpSocket` with bounded
retries and supports A/AAAA/CNAME/MX/TXT/SRV/PTR/SOA records.

All decoded storage is owned by the caller's allocator; free a `Message`
with `Message.deinit` and wrapper results with the documented owner rules.

---

## Structs

### `const Flags = struct`

Decoded header flags.


**Fields:**

- `raw`

**Methods:**

- `fn qr(...)`

  True for a response (`QR`).

- `fn opcode(...)`

  4-bit `OPCODE`.

- `fn aa(...)`

  Authoritative-answer (`AA`).

- `fn tc(...)`

  Truncated (`TC`): the reply did not fit and must be retried.

- `fn rd(...)`

  Recursion desired (`RD`).

- `fn ra(...)`

  Recursion available (`RA`).

- `fn rcode(...)`

  4-bit response code.


### `const Mx = struct`

MX payload.


**Fields:**

- `preference`
- `exchange`

### `const Txt = struct`

TXT payload: every character-string concatenated, plus the segment count.


**Fields:**

- `text`
- `segments`

### `const Srv = struct`

SRV payload (RFC 2782).


**Fields:**

- `priority`
- `weight`
- `port`
- `target`

### `const Soa = struct`

SOA payload (RFC 1035 section 3.3.13).


**Fields:**

- `mname`
- `rname`
- `serial`
- `refresh`
- `retry`
- `expire`
- `minimum`

### `const Record = struct`

A decoded resource record.


**Fields:**

- `name`
- `rtype`
- `rclass`
- `ttl`
- `data`

**Methods:**

- `fn deinit(...)`

  Release the owner name and every payload buffer.


### `const Question = struct`

A decoded question.


**Fields:**

- `name`
- `qtype`
- `qclass`

**Methods:**

- `fn deinit(...)`

  Release the question name.


### `const Message = struct`

A decoded DNS message. Free with `Message.deinit`.


**Fields:**

- `id`
- `flags`
- `questions`
- `answers`
- `authorities`
- `additionals`

**Methods:**

- `fn deinit(...)`
- `fn rcode(...)`

  Response code of this message.

- `fn isResponse(...)`

  True when this message carries the response bit.


### `const Reader = struct`

Sequential cursor over a received message.


**Fields:**

- `data`
- `pos`

### `const Named = struct`

Result of decoding one name: the presentation form plus the offset just
past the name in the original byte sequence (after the first pointer, if
one was followed).


**Fields:**

- `name`
- `next`

### `const Resolver = struct`

A synchronous UDP resolver bound to one server address.

`query` opens a fresh ephemeral UDP socket per call, retries up to
`MAX_ATTEMPTS` times on receive timeout or id mismatch, and maps the
header response code onto `DnsError` (NXDOMAIN, SERVFAIL, REFUSED, NOTIMP).
`timeout` applies to each receive; `null` blocks until a datagram arrives.


**Fields:**

- `server`

**Methods:**

- `fn new(...)`
- `fn fromDefault(...)`

  Server from the first `nameserver` line of `/etc/resolv.conf`, or
  `127.0.0.1:53` when that file is missing or has no usable entry.

- `fn query(...)`

  Send one query and return the matching response message. The caller
  owns the result and must call `Message.deinit`.

- `fn resolveAll(...)`

  Every A and AAAA address for `name`, in that order. The caller owns
  the returned slice and frees it with the same allocator.

- `fn lookupA(...)`

  First A answer, or `null` when the response has none.

- `fn lookupAaaa(...)`

  First AAAA answer, or `null` when the response has none.

- `fn lookupCname(...)`

  First CNAME target, or `null`. The returned name is owned by the caller.

- `fn lookupMx(...)`

  First MX answer, or `null`. `exchange` in the result is owned.

- `fn lookupTxt(...)`

  First TXT answer, or `null`. `text` in the result is owned.

- `fn lookupSrv(...)`

  First SRV answer, or `null`. `target` in the result is owned.

- `fn lookupPtr(...)`

  First PTR target, or `null`. The returned name is owned by the caller.


## Functions

### `fn mapGaiError(`rc`)`

### `fn zeroBytes(`ptr, len`)`

### `fn copyBytes(`dst_ptr, src`)`

### `fn resolveIp(`host`)`

Resolve `host` to its first available IP address (IPv6 or IPv4).


### `fn resolveIpv4(`host`)`

Resolve `host` specifically to an IPv4 address.


### `fn resolveIpv6(`host`)`

Resolve `host` specifically to an IPv6 address.


### `fn resolveAll(`host, out_addrs`)`

Resolve `host` to all returned addresses (both IPv4 and IPv6),
filling up to `out_addrs.len` entries and returning the count written.


### `fn lookupHost(`addr, name_buf`)`

Reverse DNS lookup: resolve an `IpAddr` back to its host name.


### `fn resolveFirst(`host, buffer`)`

Backward-compatible helper: resolves `host` to the first IPv4 text string into `buffer`.


### `fn recordTypeFromWire(`value`)`

Map a wire `TYPE` value, or `null` for types the codec does not model.


### `fn emptyBytes(``)`

Sentinel empty views: never dereferenced, and `freeBytes`/`freeRecords`
skip zero-length slices, so these never reach the allocator.


### `fn emptyRecords(``)`

### `fn emptyQuestions(``)`

### `fn freeBytes(`allocator, bytes`)`

### `fn freeRdata(`allocator, data`)`

### `fn freeQuestions(`allocator, questions`)`

### `fn freeRecords(`allocator, records`)`

### `fn readU16(`reader`)`

### `fn readU32(`reader`)`

### `fn decodeName(`allocator, data, start`)`

Decode a possibly-compressed name starting at `start`.

Compression pointers must point strictly backwards within `data`, at most
64 may be followed for a single name, and the assembled name is bounded by
`MAX_NAME`. Labels that are not terminated inside `data` report
`error.Truncated`.


### `fn decode(`allocator, bytes`)`

Decode the message header and every section.


### `fn decodeQuestions(`allocator, reader, count`)`

### `fn decodeQuestion(`allocator, reader`)`

### `fn decodeRecords(`allocator, reader, count`)`

Decode `count` resource records. Records whose type or class is not modeled
are skipped (their bytes are consumed) and do not appear in the result.


### `fn decodeRecord(`allocator, reader`)`

### `fn decodeRdataName(`allocator, reader, rd_end`)`

Decode one name that occupies exactly the remainder of an RDATA section.


### `fn decodeRdata(`allocator, reader, rtype, rd_end, rdlength`)`

### `fn writeU16(`dest, offset, value`)`

### `fn writeU32(`dest, offset, value`)`

### `fn encodeHeader(`dest, id, flags, question_count, answer_count, authority_count, additional_count`)`

Write a header, returning `HEADER_LEN`.


### `fn encodeLabels(`dest, name`)`

Write the length-prefixed labels of `name` (no terminator, no pointer).
A trailing dot on `name` is accepted and ignored.


### `fn encodeName(`dest, name`)`

Encode a full name with its terminating root label. Returns bytes written.


### `fn encodeNameWithPointer(`dest, name, pointer_offset`)`

Encode `name`'s labels followed by a compression pointer to
`pointer_offset`. Passing an empty `name` writes the pointer alone.


### `fn encodeQuestion(`dest, name, qtype, qclass`)`

Encode one question (name, type, class). Returns bytes written.


### `fn encodeQuery(`dest, id, name, qtype`)`

Encode a recursive query for `name`/`qtype`. Returns bytes written.


### `fn encodeRecordAt(`dest, owner_offset, rtype, rclass, ttl, rdata`)`

Encode a resource record whose owner name is the compression pointer at
`owner_offset` (12 names the first question's name). `rdata` is written
verbatim with its length patched in. Returns bytes written.


### `fn encodeRecordA(`dest, owner_offset, ttl, addr`)`

Encode an A record.


### `fn encodeRecordAaaa(`dest, owner_offset, ttl, addr`)`

Encode an AAAA record.


### `fn encodeRecordName(`dest, owner_offset, rtype, ttl, target`)`

Encode a record whose RDATA is a single uncompressed name (CNAME, PTR).


### `fn encodeRecordNameCompressed(`dest, owner_offset, rtype, ttl, target, suffix, suffix_offset`)`

Encode a record whose RDATA is a name sharing `suffix` (found at
`suffix_offset`): the labels before the suffix are written, then a
compression pointer to `suffix_offset`.


### `fn encodeRecordTxt(`dest, owner_offset, ttl, segments`)`

Encode a TXT record from one character-string per `segments` entry.


### `fn encodeRecordMx(`dest, owner_offset, ttl, preference, exchange`)`

Encode an MX record.


### `fn encodeRecordSrv(`dest, owner_offset, ttl, priority, weight, port, target`)`

Encode an SRV record (RFC 2782).


### `fn nextQueryId(``)`

Monotonic id source mixed with the monotonic clock so consecutive queries
are not trivially predictable.


### `fn mapRcode(`rcode`)`

### `fn ipv4Eql(`lhs, rhs`)`

### `fn addrEql(`lhs, rhs`)`

### `fn cloneBytes(`allocator, source`)`

### `fn asZString(`buffer, length`)`

Write `buffer[0..length]` as a NUL-terminated view into the same storage.


### `fn receiveReply(`sock, buffer, timeout`)`

Wait for one datagram. A null result means the socket timed out (configured
via `timeout`); a receive failure without a timeout is `ResolveFailed`.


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

## Enums

### `const RecordType = enum`

- `.A`
- `.AAAA`
- `.CNAME`
- `.MX`
- `.TXT`
- `.SRV`
- `.PTR`
- `.SOA`

### `const RecordClass = enum`

- `.IN`

