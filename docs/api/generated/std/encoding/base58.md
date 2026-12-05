---
title: "std.encoding.base58"
description: "Generated API reference for std.encoding.base58."
sidebar:
  label: "std.encoding.base58"
---

# API Reference: `std.encoding.base58`

Source: `encoding/base58.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Base58 (Bitcoin alphabet) encoding/decoding over caller-supplied buffers —
no allocation.

The payload is treated as a big-endian integer, so the encoded length is
data-dependent; leading zero bytes are preserved as leading `1`
characters. `encodedLen`/`decodedLen` return safe upper bounds for sizing.

`checkEncode`/`checkDecode` add and verify a 4-byte checksum produced by a
caller-supplied double-hash callback: `hash(payload)` then
`hash(first_digest)`, keeping the first four bytes. `std.crypto.crypto`
exposes SHA-256; wrap it in a `fn([]u8, []const u8) void` shim to use
Bitcoin-style check encoding.

---

## Functions

### `fn alphabet(``)`

### `fn valueInAlphabet(`c`)`

### `fn encodedLen(`src_len`)`

Upper bound for the number of base58 characters produced from `src_len`
bytes, including leading `1` characters for zero bytes.


### `fn decodedLen(`src_len`)`

Upper bound for the decoded bytes produced from `src_len` characters. Each
character carries less than one byte, so the decoded length never exceeds
the input length.


### `fn encode(`dest, src`)`

Base58-encode `src` into `dest`. Returns bytes written, or `null` when
`dest` is smaller than `encodedLen(src.len)`.


### `fn decode(`dest, src`)`

Base58-decode `src` into `dest` and return bytes written. `dest` must be at
least `decodedLen(src.len)` bytes; `Overflow` reports an undersized
destination, `InvalidCharacter` a byte outside the Bitcoin alphabet.


### `fn encodeAlloc(`a, src`)`

Allocate `encodedLen(src.len)` bytes and base58-encode `src`.


### `fn decodeAlloc(`a, src`)`

Allocate `decodedLen(src.len)` bytes and base58-decode `src`.


### `fn checksum(`hash, payload`)`

Compute the four checksum bytes for `payload` using `hash`, a callback that
writes a 32-byte digest of its second argument into its first.


### `fn checkEncode(`dest, payload, hash`)`

Check-encode `payload` (payload bytes followed by a 4-byte checksum).
`dest` must hold `encodedLen(payload.len + 4)` bytes plus the payload
itself, which is staged inside `dest`. Returns the encoded length, or
`null` when `dest` is too small.


### `fn checkDecode(`dest, src, hash`)`

Verify and strip the trailing 4-byte checksum from a check-encoded
string. Returns the payload length written to `dest`; `dest` must hold at
least `decodedLen(src.len)` bytes. `InvalidChecksum` reports a mismatch or a
decoded value shorter than the checksum.


