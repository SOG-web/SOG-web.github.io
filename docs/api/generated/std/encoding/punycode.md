---
title: "std.encoding.punycode"
description: "Generated API reference for std.encoding.punycode."
sidebar:
  label: "std.encoding.punycode"
---

# API Reference: `std.encoding.punycode`

Source: `encoding/punycode.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Punycode (RFC 3492) encoding for internationalized domain labels.

`encode` turns a UTF-8 string into its ASCII punycode form (without the
`xn--` prefix); `decode` reverses it. `toAsciiLabel` / `fromAsciiLabel`
add and strip that prefix, passing pure-ASCII labels through unchanged.
All operations are strict: overlong encodings, overflow, and invalid
UTF-8 are rejected rather than approximated. No allocation — decode into
a caller buffer validated by `decodedLen`, encode into one validated by
`encodedLen` where the caller can bound it, or handle `error.BufferTooSmall`.

---

## Functions

### `fn digitValue(`c`)`

### `fn digitChar(`v`)`

### `fn adapt(`delta, numpoints, firsttime`)`

### `fn encodeUtf8(`cp, dest, pos`)`

### `fn encode(`dest, src`)`

Punycode-encodes UTF-8 `src` into `dest` (no `xn--` prefix). The basic
(ASCII) codepoints are copied first, followed by `-` when any were
present, then the encoded remainder. Returns bytes written.


### `fn threshold(`k, bias`)`

### `fn reserve(`pos, need, limit`)`

### `fn decode(`dest, src`)`

Punycode-decodes `src` into UTF-8 in `dest`. Returns bytes written.


### `fn toAsciiLabel(`dest, label`)`

Encodes `label` for DNS: pure-ASCII labels pass through; others gain the
`xn--` prefix. Returns bytes written.


### `fn fromAsciiLabel(`dest, label`)`

Decodes a DNS label: `xn--` labels are punycode-decoded, others pass
through. Returns bytes written.


### `fn mapError(`err`)`

