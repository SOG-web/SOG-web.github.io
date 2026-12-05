---
title: Hashes
description: std.hash — fast non-cryptographic checksums and hashes (CRC, Adler-32, FNV, xxHash, Wyhash, Murmur3, SipHash) with streaming and one-shot forms.
sidebar:
  label: Hashes
  icon: hash
  order: 10
---

`std.hash` turns bytes into a small number quickly. The same input always gives
the same number, and a different input almost always gives a different one.

## When to reach for it

Use it to detect accidental change (a checksum), to spread keys across a hash
table, or to fingerprint content you trust.

These hashes are **not secure**. Anyone can build a different input with the same
hash on purpose. Never use them for passwords, signatures, or anything an attacker
controls.

| You need | Use instead |
| --- | --- |
| Authentication, signatures, secrets, password storage | [Cryptography](/docs/api/std/crypto) (`sha256`, `hmacSha256`, `pbkdf2Sha256`) |
| A hash table that survives hostile keys | `SipHash64` with a secret key, below |
| A hash table for ordinary keys | The containers in [Collections](/docs/api/std/collections) already hash for you |
| A zip or PNG checksum | `Crc32` or `Adler32` |

## Import

Import the leaf you need:

```ara
const crc = @import("std.hash.crc");
const xxhash = @import("std.hash.xxhash");
```

The other leaves are `adler32`, `fnv`, `wyhash`, `murmur`, and `siphash`.

## A first example

This program hashes `"araba"` in one call and in two pieces, and checks that the
answers agree. It exits with `0`.

```ara
const hash = @import("std.hash.xxhash");

fn main() u8 {
    var state = hash.XxHash64.init(0);
    state.update("ara");
    state.update("ba");
    const streamed = state.finalize();
    if (streamed != hash.xxHash64("araba", 0)) return 1;
    return 0;
}
```

Every hasher has two forms. The **one-shot** form takes all the bytes at once. The
**streaming** form lets you feed bytes in pieces (`init`, `update`, `finalize`),
which suits data that arrives in chunks or that is too big to hold in memory.

## Key types and functions

| Leaf | Algorithms | Entry points | Result |
| --- | --- | --- | --- |
| `crc` | CRC-32 (IEEE), CRC-32C, CRC-64/XZ, CRC-64/ECMA-182, CRC-64/Jones | `Crc32`, `Crc32c`, `Crc64Xz`, `Crc64Ecm`, `Crc64Jones`; each has `init`, `update`, `finalize`, and a static `hash`. Free functions `crc32(prior, bytes)`, `crc32c`, `crc64xz`, `crc64Jones` | `u32` or `u64` |
| `adler32` | Adler-32 | `Adler32.init/update/finalize/hash`; `adler32(prior, bytes)` | `u32` |
| `fnv` | FNV-1 and FNV-1a, 32 and 64 bit | `Fnv1a32`, `Fnv132`, `Fnv1a64`, `Fnv164` | `u32` or `u64` |
| `wyhash` | Wyhash final, 64 bit | `Wyhash.init(seed)`, `update`, `finalize`, static `hash(seed, input)` | `u64` |
| `xxhash` | XXH32, XXH64 | `XxHash32`, `XxHash64`; `xxHash32(input, seed)`, `xxHash64(input, seed)` | `u32` or `u64` |
| `murmur` | MurmurHash3 x86 32 bit | `Murmur3_32.hash`, `hashWithSeed`, integer helpers, `DEFAULT_SEED` | `u32` |
| `siphash` | SipHash-2-4, 64 bit, keyed | `SipHash64.init(key)`, `update`, `finalize(out)`, `finalInt`, `toInt(message, key)`; `key_length` is 16 | `u64` or 8 bytes |

None of these can fail, and none allocates. The streaming states are small value
structs: they own no heap memory, so there is nothing to free. You can copy one in
the middle of a computation to fork it. They are not synchronized.

Note the argument order, which differs between leaves: the free xxHash functions
take `(input, seed)`, while `XxHash64.hash` and `Wyhash.hash` take `(seed, input)`.
The `crc32`-style free functions take `(prior, bytes)`, where `prior` is the result
so far, or `0` to start.

## Common patterns

### Checksum data that arrives in chunks

The `crc32(prior, bytes)` function continues from an earlier result, so you can feed
a file through it one block at a time.

```ara
const crc = @import("std.hash.crc");

fn main() u8 {
    var state = crc.Crc32.init();
    state.update("1234");
    state.update("56789");
    const streamed = state.finalize();

    if (streamed != crc.Crc32.hash("123456789")) return 1;
    if (streamed != 0xCBF43926) return 2;       // the standard check value

    const first = crc.crc32(0, "1234");
    if (crc.crc32(first, "56789") != streamed) return 3;
    return 0;
}
```

### Redis-style CRC-64

`Crc64Jones` is the checksum Redis writes at the end of an RDB snapshot and inside
`DUMP` payloads (reflected, initial value 0, no final XOR). The check value for
`"123456789"` is `0xE9C6D914C4B8D9CA`. Because there is no final XOR, a checksum can
be continued from an earlier result.

```ara
const crc = @import("std.hash.crc");

fn main() u8 {
    const whole = crc.Crc64Jones.hash("123456789");
    if (whole != 0xE9C6D914C4B8D9CA) return 1;
    const first = crc.crc64Jones(0, "1234");
    if (crc.crc64Jones(first, "56789") != whole) return 2;
    return 0;
}
```

### A fast hash for your own table

`xxHash64(bytes, seed)` and `Wyhash.hash(seed, bytes)` are fast general-purpose
hashes. The seed lets you vary the result: two tables with different seeds hash the
same key differently.

```ara
const xxhash = @import("std.hash.xxhash");

fn bucket(key: []const u8, buckets: u64) u64 {
    return xxhash.xxHash64(key, 0) % buckets;
}

fn main() u8 {
    if (bucket("alice", 16) >= 16) return 1;
    if (bucket("alice", 16) != bucket("alice", 16)) return 2; // deterministic
    return 0;
}
```

`std.crypto.hash.hashBytes(bytes)` is the "hash these bytes" default the
collections use, and it currently delegates to xxHash64 with seed `0`.

### Protect a table from hostile keys

If an attacker chooses your keys, a predictable hash lets them pile every key into
one bucket and slow the program to a crawl. `SipHash64` takes a secret 16-byte key,
so the attacker cannot predict it. Draw the key from
[`crypto.fill`](/docs/api/std/crypto).

```ara
const siphash = @import("std.hash.siphash");

fn main() u8 {
    const key: [16]u8 = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];
    const a = siphash.SipHash64.toInt("request-id", key[0..]);
    const b = siphash.SipHash64.toInt("request-id", key[0..]);
    if (a != b) return 1;
    return 0;
}
```

## Pitfalls

- **Not for security.** CRC, Adler, FNV, xxHash, Wyhash, and Murmur are easy to
  collide on purpose. Use [`std.crypto`](/docs/api/std/crypto) when an attacker is
  in the picture. SipHash resists collision-flooding of a table but is not a general
  cryptographic hash.
- **Pick one convention per file format.** CRC-32 (IEEE, used by zip and PNG) and
  CRC-32C (Castagnoli, used by iSCSI and many storage systems) give different
  numbers for the same bytes. Match the format you read or write.
- **Hashes are not stable promises.** Do not store an xxHash or a Murmur value
  and expect another library or a later version to agree unless you fix the
  algorithm and seed explicitly.
- **Check the argument order.** It differs between leaves (see above): a swapped
  seed and `prior` are both integers, so the compiler cannot catch the mistake when
  both arguments are numbers.
- **A hash is not an identity.** Two different inputs can share a hash. Compare the
  data itself when a collision would matter.

## Status

<Status id="std.core" />

## Full API

[std.hash](/docs/api/generated/std/hash) lists every leaf:
[crc](/docs/api/generated/std/hash/crc),
[xxhash](/docs/api/generated/std/hash/xxhash),
[wyhash](/docs/api/generated/std/hash/wyhash),
[siphash](/docs/api/generated/std/hash/siphash),
[fnv](/docs/api/generated/std/hash/fnv),
[murmur](/docs/api/generated/std/hash/murmur), and
[adler32](/docs/api/generated/std/hash/adler32).
