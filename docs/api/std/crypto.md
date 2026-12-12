---
title: Cryptography
description: std.crypto — hashes, HMAC and key derivation, authenticated encryption, signatures, key exchange, secure random numbers, and identifiers.
sidebar:
  label: Cryptography
  icon: lock
  order: 10
---

`std.crypto` provides the building blocks for keeping data secret, proving it was
not changed, and proving who sent it. They are written in Ara, so you can read
them and they need no C library.

## When to reach for it

Use it when a wrong answer is a security problem: password hashing, message
authentication, encryption, signatures, session tokens.

| You need | Use instead |
| --- | --- |
| A fast checksum or hash-table hash with no security need | [`std.hash`](/docs/api/std/hash) |
| Random numbers for a game, a simulation, or a test | `std.rand`, or `std.crypto.random.Xoshiro256` for a seeded, repeatable stream |
| An encrypted network connection | TLS in [`std.net`](/docs/api/std/net); it is built on vendored mbedTLS, not on this module |
| A key kept safe for months on disk | Not provided. These APIs compute and verify. They do not store keys |

## Import

```ara
const crypto = @import("std.crypto");
const uuid = @import("std.crypto.uuid");
```

The other leaves are `std.crypto.random` (a fast, seedable, **non-cryptographic**
generator), `std.crypto.hash` (compatibility aliases for the non-cryptographic
hashes), `std.crypto.curve25519`, `std.crypto.ecdsa` (ECDSA P-256 sign/verify),
and `std.crypto.x509` (PEM/DER/X.509 certificate parsing and chain checks).

## A first example

This program computes a SHA-256 digest and an HMAC, draws operating-system
entropy, and compares two buffers in constant time. It exits with `0`.

```ara
const crypto = @import("std.crypto");

fn main() u8 {
    var digest: [32]u8 = [0];
    crypto.sha256(digest[0..], "hello") catch return 1;

    var mac: [32]u8 = [0];
    crypto.hmacSha256(mac[0..], "key", "message") catch return 2;

    var entropy: [16]u8 = [0];
    crypto.fill(entropy[0..]) catch return 3;

    var a: [4]u8 = [1, 2, 3, 4];
    var b: [4]u8 = [1, 2, 3, 4];
    if (!crypto.timingSafeEqual(a[0..], b[0..])) return 4;
    return 0;
}
```

Look at the shape of every call: you pass the destination buffer first, then the
inputs. A SHA-256 digest is always 32 bytes, so you supply a `[32]u8`. Nothing is
allocated.

## Key types and functions

A *hash* turns any input into a fixed-size fingerprint. A *MAC* (message
authentication code) is a hash that also needs a secret key, so only someone with
the key can produce it. An *AEAD* cipher (authenticated encryption with associated
data) both encrypts a message and detects tampering. A *signature* is a MAC that
anyone can verify but only the key holder can produce.

| Family | Functions | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| Hashing | `sha256`, `sha384`, `sha512`, `sha1`, `md5`, `sha3_256`, `blake2b`, `blake2s`, `blake3`, ...: `(out, input)` | `CryptoError` | no; you supply `out` |
| XOF | `shake128`, `shake256`: `(out, input)` with any output length; streaming `Shake` | no | no |
| Password hashing | `argon2` (Argon2d/i/id), `scrypt`, `bcryptHash`/`bcryptVerify` | `CryptoError` | no; you supply scratch workspace |
| Signatures (ECDSA) | `std.crypto.ecdsa`: `ecdsaP256PublicKey`, `ecdsaP256Sign` (RFC 6979), `ecdsaP256Verify`, DER encode/decode | `InvalidKey` on bad keys | no |
| Certificates | `std.crypto.x509`: `pemDecode`, `parseCertificate`, `certSignedBy`, `certValidAt`, SAN iteration | `X509Error` | no; fields borrow your DER buffer |
| Streaming hashing | `Sha256.init()`, `update(bytes)`, `finalize(out)`, `deinit()` (also `Sha512`, ...) | `finalize`: `CryptoError` | no; value state, call `deinit` |
| MAC | `hmacSha256`, `hmacSha512`: `(out, key, message)` | `CryptoError` | no |
| Key derivation | `pbkdf2Sha256`, `hkdfSha256` (and `...Sha512`) | `CryptoError` | no |
| Authenticated encryption | `chacha20Poly1305Encrypt`/`Decrypt`, `xchacha20Poly1305Encrypt`/`Decrypt`, `aesGcmEncrypt`/`Decrypt` | `AuthFailed` on tamper | no |
| Signatures | `ed25519PublicKey`, `ed25519Sign`, `ed25519Verify` | `InvalidKey`, `AuthFailed` | no |
| Key exchange | `x25519PublicKey`, `x25519` | `CryptoError` | no |
| OS entropy | `fill(buffer)` | `Unavailable` | no |
| Secure random stream | `CryptoRandom.init()`, `bytes(dest)`, `u64()`, `deinit()` | `CryptoError` | holds its own state |
| Hygiene | `timingSafeEqual(a, b)`, `secureZero(bytes)` / `wipe` | no | no |
| Identifiers | `uuid.v4()`, `uuid.format`, `uuid.parse`, `uuid.ulidNew`, ... | `v4`: `CryptoError`; `parse`: `ParseError` | no |

`CryptoError` has three cases: `Unavailable` (a size or source problem),
`AuthFailed` (a tag or signature did not verify), and `InvalidKey` (the key has
the wrong length).

Every function writes into a destination you own and sized for the algorithm: 32
bytes for SHA-256, 64 for SHA-512, 16 for an AEAD tag, 12 for a ChaCha20 nonce, 32
for a key, 64 for an Ed25519 signature.

## Common patterns

### Encrypt and decrypt a message

ChaCha20-Poly1305 takes a 32-byte key, a 12-byte nonce, optional *associated
data* (text that is authenticated but not encrypted, such as a header), and the
plaintext. It writes the ciphertext and a 16-byte tag. Decrypting checks the tag
first.

```ara
const crypto = @import("std.crypto");

fn main() u8 {
    var key: [32]u8 = [0];
    crypto.fill(key[0..]) catch return 1;
    var nonce: [12]u8 = [0];
    crypto.fill(nonce[0..]) catch return 2;

    const message: []const u8 = "attack at dawn";
    var sealed: [14]u8 = [0];
    var tag: [16]u8 = [0];
    crypto.chacha20Poly1305Encrypt(sealed[0..], tag[0..], key[0..], nonce[0..], "header", message) catch return 3;

    var opened: [14]u8 = [0];
    crypto.chacha20Poly1305Decrypt(opened[0..], key[0..], nonce[0..], "header", sealed[0..], tag[0..]) catch return 4;
    if (!crypto.timingSafeEqual(opened[0..], message)) return 5;

    // A changed byte must be rejected.
    sealed[0] = sealed[0] ^ 1;
    var rejected = false;
    crypto.chacha20Poly1305Decrypt(opened[0..], key[0..], nonce[0..], "header", sealed[0..], tag[0..]) catch {
        rejected = true;
    };
    if (!rejected) return 6;

    crypto.secureZero(key[0..]);
    return 0;
}
```

### Sign and verify

An Ed25519 key pair starts from a 32-byte *seed*. Keep the seed secret and share
the public key.

```ara
const crypto = @import("std.crypto");

fn main() u8 {
    var seed: [32]u8 = [0];
    crypto.fill(seed[0..]) catch return 1;

    var public_key: [32]u8 = [0];
    crypto.ed25519PublicKey(public_key[0..], seed[0..]) catch return 2;

    const message: []const u8 = "release 1.0";
    var signature: [64]u8 = [0];
    crypto.ed25519Sign(signature[0..], seed[0..], message) catch return 3;

    crypto.ed25519Verify(public_key[0..], message, signature[0..]) catch return 4;
    crypto.ed25519Verify(public_key[0..], "release 2.0", signature[0..]) catch return 0;
    return 5; // a different message must not verify
}
```

### Tokens and identifiers

`std.crypto.uuid` builds UUID v4 and ULID values from `crypto.fill`, never from the
seeded generator. `format` writes the 36-character form into your buffer.

```ara
const uuid = @import("std.crypto.uuid");

fn main() u8 {
    const id = uuid.v4() catch return 1;
    if (uuid.version(&id) != 4) return 2;

    var text: [36]u8 = [0];
    const n = uuid.format(text[0..], &id) orelse return 3;
    if (n != 36) return 4;

    const again = uuid.parse(text[0..n]) catch return 5;
    if (!uuid.eql(&id, &again)) return 6;
    return 0;
}
```

For password storage, use a memory-hard hash (`argon2` with mode `.id`, or
`scrypt`/`bcryptHash`) with a fresh random salt from `fill`, and verify with a
constant-time comparison (`bcryptVerify` already does). Unlike the fixed-size
hashes above, `scrypt` and `argon2` take a caller-owned `scratch` buffer sized
for the cost parameters; nothing here allocates it for you.

For a long stream of secure random bytes, use `CryptoRandom` (an HMAC-DRBG seeded
from the operating system, and reseeded from it regularly). Do not copy a
`CryptoRandom` after seeding, because the copy produces the same stream, and do not
share one between threads.

## Pitfalls

- **Never reuse a nonce with the same key.** For ChaCha20-Poly1305 and AES-GCM,
  one repeated `(key, nonce)` pair breaks the secrecy of the messages. Draw a fresh
  nonce with `fill` or count up with a counter you persist.
- **Compare secrets with `timingSafeEqual`.** An ordinary `==` over bytes can stop
  at the first difference, and the time it takes leaks which byte differed.
- **Wipe secrets yourself.** `secureZero(bytes)` clears keys, seeds, and plaintext
  in a way the optimizer cannot remove. Nothing here clears memory for you.
  See [Memory in Àrà](/docs/guide/memory) for how stack and heap values end.
- **Check every result.** A failed `ed25519Verify` or `...Decrypt` returns
  `AuthFailed`. Treat any error as "do not trust this data", and never fall back to
  using the unverified bytes.
- **Sizes are exact.** A key of the wrong length gives `InvalidKey`. A destination
  that is too small gives `Unavailable`.
- **`Xoshiro256` is not secure.** It is fast and repeatable, which is wrong for keys
  and tokens. Use `fill` or `CryptoRandom` for those.
- **No key storage.** There is no key vault here. Keep keys in memory you manage and
  clear them when done.

## Status

<Status id="std.core" />

## Full API

[std.crypto](/docs/api/generated/std/crypto) lists every leaf. The main ones are
[crypto](/docs/api/generated/std/crypto/crypto),
[uuid](/docs/api/generated/std/crypto/uuid), and
[random](/docs/api/generated/std/crypto/random).
