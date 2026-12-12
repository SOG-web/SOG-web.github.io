---
title: "std.crypto"
description: "Generated API reference for std.crypto."
sidebar:
  label: "std.crypto"
---

# API Reference: `std.crypto`

Source: `crypto.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Cryptographic primitives: hashes, MACs, ciphers, signatures, key exchange,
and a CSPRNG — all pure Ara except OS entropy (`fill` via direct OS APIs).

Pure Ara: hashing (`Sha256`, `Sha512`, `Sha384`, `Sha1`, `Md5`, `Sha3`,
`Shake` (SHAKE128/256 XOF), `Blake2b`, `Blake2s`, `Blake3` and their
one-shot forms), `hmacSha256`, `hmacSha512`,
`pbkdf2Sha256`, `pbkdf2Sha512`, `hkdfSha256`, `hkdfSha512`, `scrypt`,
`argon2` (Argon2d/i/id), `bcryptHash`/`bcryptVerify`, `Poly1305`,
`Aes` (ECB/CBC/CTR), `aesGcm*`, `chacha20Poly1305*`,
`xchacha20Poly1305*`, Ed25519, X25519, ECDSA P-256 (`std.crypto.ecdsa`,
RFC 6979 deterministic signatures), X.509/PEM/DER parsing
(`std.crypto.x509`), HMAC-DRBG-SHA256 (`CryptoRandom`), `secureZero`/`wipe`,
`timingSafeEqual`.
`fill` is the OS-entropy source.

Every function writes into a caller-owned destination whose required length
is fixed by the algorithm (e.g. 32 bytes for SHA-256) and allocates nothing.
Hashing contexts (`Sha256.init/update/finalize`) hold Ara value state
released by `deinit`. These are not general-purpose key-storage APIs: keep
secrets in caller-managed memory and wipe them with `secureZero`.

## Example

A complete program that computes a SHA-256 digest of `"hello"`. Exit code
`0`.

```ara
const crypto = @import("std.crypto");

fn main() u8 {
var digest: [32]u8 = [0];
crypto.sha256(digest[0..], "hello") catch return 1;
// digest is the SHA-256 of "hello".
return 0;
}
```

---

## Structs

### `const Sha256 = struct`

Streaming SHA-256 digest hasher.


**Fields:**

- `h`
- `buf`
- `buf_len`
- `total_len`

**Methods:**

- `fn init(...)`
- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

### `const Sha512 = struct`

Streaming SHA-512 digest hasher.


**Fields:**

- `h`
- `buf`
- `buf_len`
- `total_len`

**Methods:**

- `fn init(...)`
- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

### `const Sha384 = struct`

Streaming SHA-384 digest hasher.


**Fields:**

- `inner`

**Methods:**

- `fn init(...)`
- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

### `const Sha1 = struct`

Streaming SHA-1 digest hasher.


**Fields:**

- `h`
- `buf`
- `buf_len`
- `total_len`

**Methods:**

- `fn init(...)`
- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

### `const Md5 = struct`

Streaming MD5 digest hasher (pure Ara, RFC 1321).

MD5 is cryptographically broken — collisions are practical — so it is here
for legacy checksums and file-format interop only. New code that needs a
fast integrity check should use `std.hash` (CRC-32/xxHash); new code that
needs a cryptographic digest should use SHA-2, SHA-3, or BLAKE2b.

State is four `u32` chaining words plus a 64-byte staging buffer: the
pure-Ara rewrite replaced the `[11]u64` opaque mbedTLS context with these
visible fields, so
the struct layout is migration-visible even though the API is unchanged.


**Fields:**

- `h`
- `buf`
- `buf_len`
- `total_len`

**Methods:**

- `fn init(...)`
- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

  Zero the chaining state and staging buffer. MD5 holds no secret
  material; this is hygiene, not a side-channel mitigation.


### `const Sha3 = struct`

Streaming SHA-3 hasher for the FIPS 202 fixed-size variants (pure Ara).

Pick the digest size in bits at construction: `Sha3.init(512)`. The output
buffer passed to `finalize` must be at least `bits / 8` bytes. SHAKE128 and
SHAKE256 (the extendable-output functions) use the same permutation with a
different domain suffix and are exposed separately as `Shake`,
`shake128`, and `shake256`.

State is the 1600-bit sponge as 25 `u64` lanes plus a rate-sized staging
buffer: the pure-Ara rewrite replaced the `[26]u64` opaque mbedTLS context,
so the
struct layout is migration-visible even though the API is unchanged.


**Fields:**

- `state`
- `buf`
- `buf_len`
- `rate`
- `digest_len`

**Methods:**

- `fn init(...)`
- `fn absorbBlock(...)`

  XOR the staged rate block into the lanes and permute. The rate is
  `200 - bits / 4` bytes (144/136/104/72), always a whole number of
  8-byte lanes.

- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

  Zero the sponge state and staging buffer.


### `const Shake = struct`

Streaming SHAKE extendable-output function (FIPS 202): same sponge as
SHA-3 with the 0x1F domain suffix and arbitrary-length squeezing.
`init128()` uses rate 168 (capacity 256); `init256()` uses rate 136
(capacity 512). `finalize` may be called once; the output length is
whatever the caller's buffer asks for.


**Fields:**

- `state`
- `buf`
- `buf_len`
- `rate`

**Methods:**

- `fn init128(...)`
- `fn init256(...)`
- `fn absorbBlock(...)`
- `fn update(...)`
- `fn finalize(...)`

  Pad with the SHAKE domain suffix (0x1F) and squeeze `out.len`
  bytes. Consumes the context (state is wiped by `deinit`).

- `fn deinit(...)`

### `const Blake2b = struct`

Streaming BLAKE2b hasher (pure Ara, RFC 7693).

`init(out_len)` selects the digest size in bytes (1..64) — the
"BLAKE2b-NNN" family, where 64 is BLAKE2b-512 and 32 is BLAKE2b-256.
`initKeyed` additionally absorbs a 1..64-byte key (the keyed
instantiation used for MACs and KDFs). The 32-byte-word variant BLAKE2s
is provided separately as `Blake2s`.

State is the eight chaining words, the 128-byte counter-carry buffer and
the `u128` byte counter: the pure-Ara rewrite replaced the `[28]u64` opaque
Monocypher
context, so the struct layout is migration-visible even though the API is
unchanged.


**Fields:**

- `h`
- `buf`
- `buf_len`
- `t`
- `out_len`

**Methods:**

- `fn newWithKeyLen(...)`

  Fresh context with the RFC 7693 parameter block folded into `h[0]`.

- `fn init(...)`

  Unkeyed BLAKE2b with a 1..64-byte digest size.

- `fn initKeyed(...)`

  Keyed BLAKE2b: `key.len` is 1..64, `out_len` is 1..64. The key occupies
  the first (zero-padded) 128-byte block and is compressed with the
  stream, exactly as the unkeyed first block would be.

- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

  Zero the chaining state and staging buffer (key material lives in the
  first block for the keyed form).


### `const Blake2s = struct`

Streaming BLAKE2s hasher (pure Ara, RFC 7693): the 32-bit sibling of
`Blake2b`. `init(out_len)` selects 1..32-byte digests (32 is
BLAKE2s-256); `initKeyed` absorbs a 1..32-byte key.


**Fields:**

- `h`
- `buf`
- `buf_len`
- `t`
- `out_len`

**Methods:**

- `fn newWithKeyLen(...)`
- `fn init(...)`
- `fn initKeyed(...)`
- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

### `const Blake3Output = struct`

**Fields:**

- `input_cv`
- `block_words`
- `counter`
- `block_len`
- `flags`

**Methods:**

- `fn chainingValue(...)`

### `const Blake3Chunk = struct`

**Fields:**

- `cv`
- `chunk_counter`
- `buf`
- `buf_len`
- `blocks_compressed`
- `flags`

**Methods:**

- `fn totalLen(...)`
- `fn startFlag(...)`
- `fn update(...)`
- `fn output(...)`

### `const Blake3 = struct`

Streaming BLAKE3 hasher (pure Ara): unkeyed by default, keyed with a
32-byte key via `initKeyed`, or derive-key mode via `initDeriveKey`
(the context string is hashed once into the key). `finalize` squeezes
arbitrarily many output bytes from the root node.


**Fields:**

- `key`
- `flags`
- `chunk`
- `cv_stack`
- `cv_stack_len`

**Methods:**

- `fn init(...)`
- `fn initKeyed(...)`

  Keyed hashing with a 32-byte key.

- `fn initDeriveKey(...)`

  Derive-key mode: hash `context` (a hardcoded, globally unique string
  such as `"BLAKE3 2019-01-27 16:35:03 +0000 example context"`) into
  the key, then hash input with `DERIVE_KEY_MATERIAL`.

- `fn pushCv(...)`
- `fn update(...)`
- `fn rootOutput(...)`
- `fn finalize(...)`
- `fn deinit(...)`

### `const Aes = struct`

AES block cipher (pure Ara, FIPS 197): 16-byte blocks, 16/24/32-byte keys.

One value holds both key schedules, so encryption and decryption are both
available from the same `Aes`. `encryptBlock`/`decryptBlock` operate on one
block; `ecbEncrypt`/`ecbDecrypt`, `cbcEncrypt`/`cbcDecrypt`, and `ctrXor`
operate on whole buffers. ECB leaks plaintext structure and CTR provides no
integrity: for real protocols use AES-GCM/ChaCha20-Poly1305 above, or pair
these modes with a MAC.

`ctrXor` copies the 16-byte counter block before use, so the caller's
`nonce` buffer is never mutated; reuse of a counter block under one key
destroys confidentiality, so generate a fresh one per message.

The pure-Ara rewrite replaced the opaque `[72]u64` mbedTLS dual-context
buffer with
explicit round-key arrays (`enc`/`dec`, up to 60 words each for AES-256)
plus `nr`. The public method surface is unchanged; the struct layout is
migration-visible.

## Constant-time contract

Every S-box / InvS-box access goes through `aesSbox` / `aesInvSbox`, which
reload the entire 256-byte table under a constant-time equality mask so the
memory access pattern does not depend on the secret byte. MixColumns /
InvMixColumns use a fixed eight-iteration GF multiply (`aesGfMul`) with no
secret-dependent branch. Key expansion and the round loop iterate a
key-length-determined round count (`nr`), which is public. Callers must
still avoid secret-dependent branches on plaintext / ciphertext lengths
when building higher-level protocols. This is a software table-reload /
masking strategy, not hardware AES-NI; it closes the classic cache-line
S-box oracle under the usual model and does not claim resistance to every
microarchitectural leak.


**Fields:**

- `enc`
- `dec`
- `nr`

**Methods:**

- `fn init(...)`
- `fn expand(...)`
- `fn addRoundKey(...)`
- `fn subBytes(...)`
- `fn invSubBytes(...)`
- `fn shiftRows(...)`
- `fn invShiftRows(...)`
- `fn mixColumns(...)`
- `fn invMixColumns(...)`
- `fn encryptBlock(...)`

  Encrypt one 16-byte block from `input` into `out`.

- `fn decryptBlock(...)`

  Decrypt one 16-byte block from `input` into `out`.

- `fn ecbEncrypt(...)`

  ECB-encrypt `input` (length must be a multiple of 16).

- `fn ecbDecrypt(...)`

  ECB-decrypt `input` (length must be a multiple of 16).

- `fn cbcEncrypt(...)`

  CBC-encrypt `input` (length must be a multiple of 16) with a 16-byte `iv`.

- `fn cbcDecrypt(...)`

  CBC-decrypt `input` (length must be a multiple of 16) with a 16-byte `iv`.

- `fn ctrInc(...)`

  Increment a 16-byte counter as a big-endian integer (SP 800-38A CTR).

- `fn ctrXor(...)`

  CTR keystream XOR: `out = input ^ AES(counter)` starting from the
  16-byte `nonce`/counter block (NIST SP 800-38A form). `ctrXor` is
  symmetric, so decrypting re-runs it with the same counter block.

- `fn deinit(...)`

  Zero the key schedules.


### `const Argon2Params = struct`

Argon2 cost parameters. `memory_kib` is the memory usage in kibibytes
(rounded down to a multiple of `4 * parallelism` blocks, minimum
`8 * parallelism` blocks, per RFC 9106 §3.2).


**Fields:**

- `iterations`
- `memory_kib`
- `parallelism`
- `mode`

### `const BlowfishState = struct`

Blowfish block cipher state (Schneier 1993): P-array plus four S-boxes,
initialised from the pi hex-digit constants above (see
`tools/gen_blowfish_constants.py`).


**Fields:**

- `p`
- `s`

### `const Poly1305 = struct`

Streaming Poly1305 one-time authenticator (pure Ara, RFC 8439).

The 32-byte key is single-use: authenticating two messages with one key
destroys the security guarantee. Use inside an AEAD construction
(AES-GCM/ChaCha20-Poly1305 above) rather than raw, and compare tags with
`timingSafeEqual`.

The accumulator is a 130-bit number held as three little-endian `u64`
limbs (`h[2]` keeps only the top two bits between blocks), with `r` split
across two limbs. The pure-Ara rewrite replaced the `[10]u64` opaque
Monocypher
context, so the struct layout is migration-visible even though the API is
unchanged. Multiplications use `u128` intermediates: every partial product
and partial sum below is bounded by 2^125, so the `u128` adds cannot wrap.
The `h += m` and reduction steps are carry chains over `u64` limbs; the
final conditional subtraction of 2^130 - 5 is branch-free (mask-select),
so no secret-dependent control flow leaves this function.


**Fields:**

- `r`
- `h`
- `end_pad`
- `buf`
- `leftover`

**Methods:**

- `fn init(...)`
- `fn blocks(...)`

  Consume whole 16-byte blocks from `m`, folding `2^128` in for every
  block except the last one (which the caller has zero-padded).

- `fn update(...)`
- `fn finalize(...)`
- `fn deinit(...)`

  Zero the accumulator and key material.


### `const CryptoRandom = struct`

Seeded CSPRNG (HMAC-DRBG-SHA256) for keys, tokens, and session ids.

Distinct from `std.crypto.random.Xoshiro256`, which is a fast, seedable,
**non-cryptographic** PRNG: `CryptoRandom` is an HMAC-DRBG seeded from the
platform entropy source (`fill`), personalised with
`"araba std.crypto CryptoRandom"`, and reseeds from fresh OS entropy every
`RESEED_INTERVAL` generates. Every read reports failure
(`error.Unavailable`) instead of returning weakened output. `std.crypto.fill`
remains the direct OS-entropy path when no DRBG expansion is wanted.

The value holds its own DRBG state: do not copy it after seeding (a copy
yields the same stream), and do not share one instance between threads.
`deinit` wipes the state; after it, `bytes`/`u64` return
`error.Unavailable` rather than reusing the dead generator.


**Fields:**

- `key`
- `v`
- `reseed_counter`
- `live`

**Methods:**

- `fn init(...)`

  Create and seed a DRBG from the platform entropy source.

- `fn initSeeded(...)`

  Instantiate HMAC-DRBG from caller-provided seed material
  (entropy || nonce || personalization). Used by known-answer tests;
  production callers should prefer `init`.

- `fn reseed(...)`
- `fn bytes(...)`

  Fill `dest` with CSPRNG output.

- `fn u64(...)`

  A uniformly random `u64` assembled from eight CSPRNG bytes.

- `fn deinit(...)`

  Wipe the DRBG state. Safe to call twice; afterwards the generator
  refuses further reads.


## Functions

### `fn stateBytes(`state`)`

Mutable `[]u8` view over an inline `[N]u64` buffer (digest contexts that
still keep `u64`-shaped state for alignment with historical C layouts).


### `fn fill(`buffer`)`

Fill `buffer` with OS entropy (`getrandom`/`/dev/urandom`, `arc4random_buf`, or
`BCryptGenRandom`). Returns `error.Unavailable` when no source succeeds.


### `fn rotr32(`x, n`)`

### `fn rotl32(`x, n`)`

### `fn rotr64(`x, n`)`

### `fn rotl64(`x, n`)`

Left rotation for `u64`. `n == 0` is handled explicitly because the shift
operands below (Keccak rho offsets, BLAKE2b rotation amounts) reach it.


### `fn readU32Le(`b, at`)`

Little-endian `u32` read at byte offset `at`.


### `fn readU64Le(`b, at`)`

Little-endian `u64` read at byte offset `at`.


### `fn writeU64Le(`b, at, v`)`

Little-endian `u64` write at byte offset `at`.


### `fn addCarry(`a, b, c`)`

`a + b + carry_in` as `{ sum, carry_out }` with `carry` in `0..1`.


### `fn subCarry(`a, b, c`)`

`a - b - carry_in` as `{ difference, borrow_out }` with `carry` in `0..1`.


### `fn mulWide64(`a, b`)`

Full `u64 * u64` product widened to `u128`.


### `fn sha256Block(`h, p`)`

### `fn sha256(`out, input`)`

SHA-256 digest into a 32-byte `out` buffer.


### `fn sha512Block(`h, p`)`

### `fn sha512(`out, input`)`

SHA-512 digest into a 64-byte `out` buffer.


### `fn sha384(`out, input`)`

SHA-384 digest into a 48-byte `out` buffer.


### `fn sha1Block(`h, p`)`

### `fn sha1(`out, input`)`

SHA-1 digest into a 20-byte `out` buffer.


### `fn hmacSha256Parts(`out, key, first, second`)`

HMAC-SHA256 over the concatenation of two message parts, streamed into
the inner hash so callers never copy a long salt to append a suffix
(PBKDF2's `salt || INT32BE(block)` form).


### `fn hmacSha256(`out, key, message`)`

HMAC-SHA256 authentication code into a 32-byte `out` buffer.


### `fn hmacSha512Parts(`out, key, first, second`)`

HMAC-SHA512 over the concatenation of two message parts (see
`hmacSha256Parts`).


### `fn hmacSha512(`out, key, message`)`

HMAC-SHA512 authentication code into a 64-byte `out` buffer.


### `fn timingSafeEqual(`a, b`)`

Constant-time slice comparison to prevent timing attacks.


### `fn pbkdf2Sha256(`out, password, salt, iterations`)`

PBKDF2 key derivation using HMAC-SHA256 (RFC 2898 / PKCS #5).


### `fn hkdfSha256(`okm, ikm, salt, info`)`

HKDF-SHA256 (RFC 5869 extract-and-expand), pure Ara over `hmacSha256`.
`okm` length is the requested output size; `salt` and `info` may be empty.
Outputs longer than `255 * 32` bytes return `error.Unavailable` (the same
refusal the retired mbedTLS path made).


### `fn ed25519PublicKey(`public_key, seed`)`

Derive the Ed25519 public key from a 32-byte seed (RFC 8032 secret key).
Pure Ara over SHA-512 + Curve25519 field arithmetic.


### `fn ed25519Sign(`signature, seed, message`)`

Ed25519 sign (PureEdDSA). `signature` must be 64 bytes. Pure Ara.


### `fn ed25519Verify(`public_key, message, signature`)`

Ed25519 verify. Returns `error.AuthFailed` when the signature is invalid.


### `fn x25519PublicKey(`public_key, secret`)`

X25519 public key from a 32-byte scalar (RFC 7748). Pure Ara.


### `fn x25519(`shared, secret, peer_public`)`

X25519 shared secret. `secret` is this party's scalar; `peer_public` is
the other party's 32-byte public key. Pure Ara.


### `fn md5Block(`h, p`)`

Compress one 64-byte MD5 block into `h` (RFC 1321).


### `fn md5(`out, input`)`

MD5 digest into a 16-byte `out` buffer (legacy/integrity use only).


### `fn keccakF1600(`a`)`

The Keccak-f[1600] permutation: 24 rounds of theta, rho+pi, chi, iota.


### `fn keccakP1600(`a, first_round, round_count`)`

Keccak-p[1600] permutation with `round_count` rounds starting at
`first_round` (KangarooTwelve uses rounds 12..24).


### `fn sha3With(`digest_bits, out, input`)`

### `fn sha3_224(`out, input`)`

SHA3-224 digest into a 28-byte `out` buffer.


### `fn sha3_256(`out, input`)`

SHA3-256 digest into a 32-byte `out` buffer.


### `fn sha3_384(`out, input`)`

SHA3-384 digest into a 48-byte `out` buffer.


### `fn sha3_512(`out, input`)`

SHA3-512 digest into a 64-byte `out` buffer.


### `fn shake128(`out, input`)`

SHAKE128 extendable output: squeeze `out.len` bytes from `input`.


### `fn shake256(`out, input`)`

SHAKE256 extendable output: squeeze `out.len` bytes from `input`.


### `fn blake2bMix(`v, a, b, c, d, x, y`)`

The BLAKE2b `G` mixing function over work-register indices.


### `fn blake2bCompress(`h, block, t, last`)`

Compress one 128-byte BLAKE2b block (RFC 7693 Algorithm 1).


### `fn blake2b(`out, input`)`

BLAKE2b digest where `out.len` (1..64) is the digest size.


### `fn blake2bKeyed(`out, key, input`)`

Keyed BLAKE2b digest where `out.len` (1..64) is the digest size.


### `fn blake2sMix(`v, a, b, c, d, x, y`)`

The BLAKE2s `G` mixing function (RFC 7693 §3.2, rotations 16/12/8/7).


### `fn blake2sCompress(`h, block, t, last`)`

Compress one 64-byte BLAKE2s block (RFC 7693 Algorithm 1, 10 rounds over
the shared BLAKE2 sigma schedule).


### `fn blake2s(`out, input`)`

BLAKE2s digest where `out.len` (1..32) is the digest size.


### `fn blake2sKeyed(`out, key, input`)`

Keyed BLAKE2s digest where `out.len` (1..32) is the digest size.


### `fn blake3G(`v, a, b, c, d, x, y`)`

### `fn blake3Compress(`cv, block_words, counter, block_len, flags, out`)`

BLAKE3 compression over one 64-byte block (7 rounds over the permuted
message schedule), producing all sixteen output words.


### `fn blake3BlockWords(`block`)`

### `fn blake3ParentOutput(`left_cv, right_cv, key, flags`)`

### `fn blake3(`out, input`)`

BLAKE3 digest with `out.len` output bytes (extendable output).


### `fn blake3Keyed(`out, key, input`)`

Keyed BLAKE3 (32-byte key) with `out.len` output bytes.


### `fn blake3DeriveKey(`out, ctx, input`)`

BLAKE3 derive-key mode: `context` is hashed into the key first.


### `fn ctEqMaskU8(`a, b`)`

Constant-time equality mask: `0xFF` when `a == b`, else `0`.


### `fn aesSbox(`x`)`

Masked full-table AES S-box lookup. Touches every entry so the access
pattern does not depend on the secret byte.


### `fn aesInvSbox(`x`)`

### `fn aesXt(`a`)`

### `fn aesGfMul(`a_in, b_in`)`

GF(2^8) multiply used by MixColumns / InvMixColumns. Both operands are
either round-state bytes (secret) or public constants `{2,3,9,0xb,0xd,0xe}`;
the loop always runs eight iterations with no secret-dependent branch.


### `fn aesLoadWordBe(`key, at`)`

### `fn aesSubWord(`w`)`

### `fn aesRotWord(`w`)`

### `fn writeU32Be(`b, at, v`)`

### `fn readU32Be(`b, at`)`

### `fn writeU64Be(`b, at, v`)`

### `fn ghashLoad(`block`)`

Load 16 bytes as a big-endian `u128` (SP 800-38D bit ordering).


### `fn ghashStore(`out, v`)`

### `fn ghashMul(`x, y`)`

GF(2^128) multiply with reduction polynomial `x^128 + x^7 + x^2 + x + 1`
(SP 800-38D). Always runs 128 iterations with mask-select — no
secret-dependent branch.


### `fn ghashUpdate(`y, h, data`)`

GHASH accumulator: for each 16-byte block X (zero-padded at the end),
`Y = (Y xor X) * H`.


### `fn gcmJ0(`out, h_bytes, iv`)`

Build the initial GCM counter block J0 from the IV (SP 800-38D).
For the common 12-byte IV: `J0 = IV || 0x00000001`. Other lengths go
through GHASH as specified. `out` must be at least 16 bytes.


### `fn gcmInc32(`counter`)`

Increment only the low 32 bits of a GCM counter block (big-endian).


### `fn gcmCtrXor(`aes, out, input, counter`)`

### `fn gcmComputeTag(`tag, aes, h_bytes, j0, aad, ciphertext`)`

### `fn aesGcmEncrypt(`ciphertext, tag, key, iv, aad, plaintext`)`

AES-GCM encrypt (pure Ara, SP 800-38D). `key` is 16/24/32 bytes; `tag` must
be 16 bytes; `ciphertext` must be at least `plaintext.len`. IV is typically
12 bytes (other lengths use the GHASH-derived J0).

Constant-time: AES uses the masked S-box path; GHASH uses a fixed 128-step
multiply with mask-select; decrypt tag compare uses `timingSafeEqual`.


### `fn aesGcmDecrypt(`plaintext, key, iv, aad, ciphertext, tag`)`

AES-GCM decrypt + authenticate. Returns `error.AuthFailed` on tag mismatch.


### `fn hkdfExtract(`wide, prk, ikm, salt`)`

HKDF-Extract (RFC 5869 2.2): `PRK = HMAC-Hash(salt, IKM)` with the
SHA-256 (`wide == false`) or SHA-512 (`wide == true`) HMAC — both already
pure Ara in this file. An empty `salt` pads to the all-zero key the RFC
prescribes, which is exactly how the HMACs treat a zero-length key.
`prk` receives the hash-length output (32 or 64 bytes).


### `fn hkdfExpandBlock(`wide, out, prk, prev, info, counter`)`

One HKDF-Expand step (RFC 5869 2.3):
`T(i) = HMAC-Hash(PRK, T(i-1) || info || i)`, where `prev` is `T(i-1)`
(empty for `i == 1`) and `counter` is the single byte `i`. The key is the
PRK — exactly the hash length, never longer than the HMAC block — so the
key-shortening pass of the general HMAC is unnecessary and is omitted; the
three message segments stream into the inner hash instead of being copied
into a bounded scratch buffer, so `info` has no length limit. All branches
depend on the public `wide` selector and public lengths, never on key
material, so the loop runs the same sequence of operations for every key.


### `fn hkdfExpand(`wide, okm, prk, info`)`

HKDF-Expand loop: fills `okm` with the first `okm.len` bytes of
`T(1) || T(2) || ...`, rejecting lengths past RFC 5869's `255 * HashLen`
cap (the same refusal the retired mbedTLS path made).


### `fn hkdfSha512(`okm, ikm, salt, info`)`

HKDF-SHA512 (RFC 5869 extract-and-expand), pure Ara over `hmacSha512`.
`okm` is the requested output length, `salt` and `info` may be empty.
Output is capped at `255 * 64` bytes, matching the retired mbedTLS path.


### `fn pbkdf2Sha512(`out, password, salt, iterations`)`

PBKDF2 key derivation using HMAC-SHA512 (RFC 2898 / PKCS #5).

`iterations` must be at least 1; `salt` is limited to 252 bytes by the
fixed block-index scratch buffer (same limit as `pbkdf2Sha256`).


### `fn salsa20_8(`block`)`

Salsa20/8 core (RFC 7914 §8): eight rounds (four double rounds) over the
sixteen words of one 64-byte block, with the feed-forward addition.


### `fn scryptBlockMix(`input, output, r, tmp`)`

scrypt BlockMix (RFC 7914 §4): `input`/`output` are `128 * r` bytes;
`tmp` holds the running 64-byte block. Output ordering is the even
blocks followed by the odd blocks.


### `fn scryptRomix(`x, v, y, tmp, n, r`)`

scrypt ROMix (RFC 7914 §5) over one `128 * r` block in place; `v` is
`n` blocks of `128 * r` bytes of history, `y` one scratch block.


### `fn scrypt(`out, password, salt, n, r, p, scratch`)`

scrypt password-based key derivation (RFC 7914). `n` must be a power of
two greater than 1; `r`/`p` follow the RFC bounds. `scratch` is
caller-owned zero-heap work space and must hold at least
`128 * r * (p + n + 1) + 64` bytes (`B`, the `V` history array, one
BlockMix block, and the Salsa block); it is wiped before returning.


### `fn argon2Blamka(`a, b`)`

### `fn argon2G(`v, a, b, c, d`)`

### `fn argon2Round(`v`)`

One modified Blake2 round (the Argon2 permutation P) over sixteen words.


### `fn argon2Compress(`x, y, out`)`

Argon2 compression G (RFC 9106 §3.2.1): `R = X xor Y`, rows then columns
of the 8x8 register matrix through P, output `Q xor R`.


### `fn argon2Long(`out, input`)`

Blake2b long-output function H' (RFC 9106 §3.2): variable-length output
by chaining 64-byte Blake2b hashes of 32-byte prefixes.


### `fn argon2LoadBlock(`bytes, words`)`

### `fn argon2StoreBlock(`bytes, words`)`

### `fn argon2(`out, password, salt, params, scratch`)`

Argon2 password hashing (RFC 9106, version 0x13) into a caller-owned
tag buffer. `scratch` holds the memory blocks (`1024` bytes each,
rounded per the RFC) and is wiped before returning; it must be at
least `memory_blocks * 1024` bytes for the rounded block count.
Secret-key and associated-data inputs are empty (the common
password-hashing form); `salt` should be at least 8 bytes.


### `fn blowfishF(`state, x`)`

### `fn blowfishEncryptBlock(`state, lr`)`

### `fn blowfishInitState(``)`

### `fn blowfishNextWord(`stream, nul_terminated, pos`)`

Next 32-bit word from a cyclic byte stream (big-endian), used for both
key-schedule key bytes and salt words. When `nul_terminated` is set the
stream is the password plus its trailing NUL byte (bcrypt's key form).


### `fn blowfishExpandKey(`state, salt, key_stream, key_nul`)`

EksBlowfish key expansion (Provos-Mazières): XOR the P-array with key
words, then encrypt the running block (XORing both words with cyclic
salt words when `salt` is present, per OpenBSD `Blowfish_expandstate`)
across all P/S entries. `key_stream`/`salt` are byte streams cycled as
written; `key_nul` appends the trailing NUL byte to password key
material (the `$2b$` key form).


### `fn bcryptBase64Encode(`out, input`)`

### `fn bcryptBase64Value(`c`)`

### `fn bcryptBase64Decode(`out, input, want`)`

### `fn bcryptHash(`out, password, salt, cost`)`

bcrypt password hashing (Provos-Mazières EksBlowfish, `$2b$` format).
`out` receives the 60-byte encoded string
`$2b$CC$<22-char salt><31-char hash>`; `salt` is 16 bytes; `cost` is
the log2 iteration count (4..31). The key stream is the password plus
a trailing NUL byte, per the OpenBSD construction. Zero heap: the
cipher state lives in stack storage.


### `fn bcryptVerify(`password, encoded`)`

Verify a password against a `$2b$` encoded hash in constant time.


### `fn poly1305(`mac, key, message`)`

Poly1305 authentication tag into a 16-byte `mac` buffer.


### `fn chachaQuarter(`state, ai, bi, ci, di`)`

ChaCha20 quarter round (RFC 8439 §2.1) on four indices of the working
state. Pure ARX — no secret-dependent branches or table lookups.


### `fn chacha20Block(`out, key, nonce, counter`)`

One ChaCha20 block: 20 rounds over the RFC 8439 §2.3 working state.
`key` is 32 bytes, `nonce` is 12 bytes, `counter` is the 32-bit block
counter. Writes 64 keystream bytes into `out`.


### `fn chacha20Xor(`out, input, key, nonce, counter`)`

ChaCha20 keystream XOR starting at block counter `counter` (RFC 8439).


### `fn poly1305Pad16(`p, len`)`

Pad a Poly1305 transcript to the next 16-byte boundary with zeros.


### `fn chacha20Poly1305Encrypt(`ciphertext, tag, key, nonce, aad, plaintext`)`

RFC 8439 ChaCha20-Poly1305 (pure Ara). `key` is 32 bytes, `nonce` is 12
bytes, `tag` is 16 bytes. `ciphertext` must be at least `plaintext.len`.

Constant-time: ChaCha20 is pure ARX; Poly1305 uses the branch-free
reduction already documented on `Poly1305`; tag compare on decrypt uses
`timingSafeEqual`.


### `fn chacha20Poly1305Decrypt(`plaintext, key, nonce, aad, ciphertext, tag`)`

RFC 8439 ChaCha20-Poly1305 decrypt + authenticate.


### `fn hchacha20(`out, key, nonce16`)`

HChaCha20 subkey derivation (draft-arciszewski-xchacha-03 §2.2): run the
ChaCha quarter-round network over constants||key||nonce[0..16] without
the final addition, and emit state words 0-3 and 12-15 as the subkey.


### `fn xchacha20Poly1305Encrypt(`ciphertext, tag, key, nonce, aad, plaintext`)`

XChaCha20-Poly1305 (draft-arciszewski-xchacha-03): HChaCha20 derives a
subkey from the 32-byte key and the first 16 nonce bytes; the remaining
8 nonce bytes form a 12-byte ChaCha20-Poly1305 nonce with a zero prefix.
`key` is 32 bytes, `nonce` is 24 bytes, `tag` is 16 bytes.


### `fn xchacha20Poly1305Decrypt(`plaintext, key, nonce, aad, ciphertext, tag`)`

XChaCha20-Poly1305 decrypt + authenticate (see `xchacha20Poly1305Encrypt`).


### `fn secureZero(`bytes`)`

Overwrite `bytes` with zeros through seq_cst atomic stores plus a fence so
the optimizer cannot elide the erasure. Use on keys, seeds, plaintext
buffers, and anything else whose residency in memory should be minimized.


### `fn claimU8Ptr(`pointer`)`

### `fn wipe(`bytes`)`

Alias for `secureZero`.


### `fn hmacDrbgUpdate(`rng, data, both_halves`)`

HMAC_DRBG_Update. When `both_halves` is true (Instantiate/Reseed with
nonempty seed material), runs the 0x00 and 0x01 halves. When false
(Generate with empty additional_input), runs only the 0x00 half.


### `fn hmacDrbgUpdateHalf(`rng, data, sep`)`

## Enums

### `const Argon2Mode = enum`

- `.d`
- `.i`
- `.id`

## Submodules

- [`std.crypto.curve25519`](/docs/api/generated/std/crypto/curve25519)
- [`std.crypto.ecdsa`](/docs/api/generated/std/crypto/ecdsa)
- [`std.crypto.hash`](/docs/api/generated/std/crypto/hash)
- [`std.crypto.random`](/docs/api/generated/std/crypto/random)
- [`std.crypto.uuid`](/docs/api/generated/std/crypto/uuid)
- [`std.crypto.x509`](/docs/api/generated/std/crypto/x509)

