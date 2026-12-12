---
title: "std.crypto.ecdsa"
description: "Generated API reference for std.crypto.ecdsa."
sidebar:
  label: "std.crypto.ecdsa"
---

# API Reference: `std.crypto.ecdsa`

Source: `crypto/ecdsa.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

ECDSA over NIST P-256 (FIPS 186-5) with RFC 6979 deterministic nonce
generation, raw `r || s` signatures, and DER codec helpers for the
X.509 layer. Pure Ara; caller-owned buffers only (no heap allocation).

Field and scalar arithmetic share one generic `[8]u32` modular core
(modulus passed per operation): addition/subtraction are branchless
mask-selects, multiplication is a fixed 256-iteration double-and-add
over masked addends, and inversion is Fermat exponentiation mod the
prime. Scalar multiplication uses a Montgomery ladder with branchless
conditional swaps, plus a constant correction point (2^255 * G) so
scalars with a zero top bit are handled without secret branches.

---

## Structs

### `const Point = struct`

**Fields:**

- `x`
- `y`
- `z`

## Functions

### `fn feZero(``)`

### `fn feOne(``)`

### `fn feIsZero(`a`)`

### `fn feCmp(`a, b`)`

### `fn feAddMod(`a, b, m`)`

(a + b) mod m for a,b < m, branchless.


### `fn feSubMod(`a, b, m`)`

(a - b) mod m for a,b < m, branchless.


### `fn feMulMod(`a, b, m`)`

(a * b) mod m by branchless double-and-add over all 256 bits of `b`.


### `fn feMulSmall(`a, k, m`)`

### `fn feInvMod(`a, m`)`

Modular inverse via Fermat's little theorem (m prime): a^(m-2) mod m.


### `fn feFromBytesBE(`bytes`)`

### `fn feToBytesBE(`out, a`)`

### `fn pointInfinity(``)`

### `fn pointDouble(`p`)`

### `fn pointAdd(`p, q`)`

### `fn feCswap(`a, b, mask`)`

### `fn pointSelect(`mask, a, b`)`

### `fn scalarMulLadder(`base, scalar, correction`)`

Branchless Montgomery ladder: (R0, R1) always differ by `base`.
Seeded with (P, 2P); iterates bits 254..0. Scalars with bit 255 clear
are corrected at the end by subtracting (2^255)*base when base is the
generator through the precomputed constant point — the correction is
applied by the caller wrappers that know the base.


### `fn pointToAffine(`p`)`

### `fn generator(``)`

### `fn negCorrectionPoint(``)`

### `fn ecdsaP256PublicKey(`out, priv`)`

Derive the P-256 public key (uncompressed `0x04 || X || Y`, 65 bytes)
from a 32-byte private scalar in `[1, n-1]`.


### `fn rfc6979Nonce(`priv, digest, out_k`)`

RFC 6979 deterministic nonce (HMAC-SHA256 DRBG, section 3.2).
Writes the first in-range candidate to `out_k`.


### `fn ecdsaP256Sign(`sig, priv, digest`)`

Sign a 32-byte digest with ECDSA P-256 and an RFC 6979 deterministic
nonce. `sig` receives the raw `r || s` pair (64 bytes). Low-s is NOT
normalized (malleability is the caller's policy choice, as in most
raw-ECDSA APIs).


### `fn ecdsaP256Verify(`pubkey, digest, sig`)`

Verify an ECDSA P-256 raw `r || s` signature over a 32-byte digest
against an uncompressed public key (`0x04 || X || Y`, 65 bytes).
Returns false for any malformed input, off-curve point, or bad pair.


### `fn ecdsaDerEncode(`out, sig`)`

Encode a raw `r || s` pair as an ECDSA DER signature
(`SEQUENCE { INTEGER r, INTEGER s }`). Returns bytes written, or 0 if
`out` is too small (72 bytes always suffices).


### `fn derWriteInt(`out, at, value32`)`

### `fn ecdsaDerDecode(`sig, der`)`

Decode an ECDSA DER signature into raw `r || s`. Returns false on any
malformation (trailing bytes are not allowed).


### `fn derReadInt(`der, at, out32`)`

### `fn wipeBytes(`bytes`)`

