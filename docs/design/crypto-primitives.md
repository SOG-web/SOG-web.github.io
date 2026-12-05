---
title: Crypto backends
description: Which standard-library crypto primitives are pure Ara and which still call vendored C, with the tests that pin them.
sidebar:
  label: Crypto backends
---

**Status:** current as of the pure-Ara port (OLA-1630, closed). Source: `std/src/crypto/`. Originally tracked as OLA-129.

`std.crypto` is written in Ara. Vendored mbedTLS 3.6.7 remains only for the TLS client (`std.net`), not for the primitives below.

| Primitive | Where it lives | Notes |
| --- | --- | --- |
| OS entropy (`fill`) | `std/src/crypto/crypto.ara`, via platform calls | `getrandom` / `arc4random` / `/dev/urandom` on POSIX, the Windows random API on Windows |
| SHA-1, SHA-256/384/512, SHA-3, MD5, BLAKE2b | pure Ara in `crypto.ara` | One-shot functions plus incremental structs |
| HMAC, HKDF, PBKDF2 (SHA-256 and SHA-512) | pure Ara in `crypto.ara` | |
| AES-GCM, ChaCha20-Poly1305, Poly1305 | pure Ara in `crypto.ara` | |
| Ed25519 and X25519 | pure Ara in `crypto.ara` and `curve25519.ara` | Ported off vendored Monocypher by OLA-1630 |
| `secureZero`, `wipe`, `timingSafeEqual` | pure Ara | |
| TLS client | vendored mbedTLS 3.6.7 (`std/vendor/mbedtls`) | Used by `std.net`; see [Tier-0 C retention](/docs/design/tier0-c) |

Known-answer tests live in `tests/bootstrap/crypto_complete.ara` and `tests/bootstrap/crypto_extra.ara`.

`std.crypto.random` is a different thing: a seedable xoshiro256 generator for tests and sampling. It is not for secrets. Use `std.crypto.fill` for keys, tokens, and nonces.
