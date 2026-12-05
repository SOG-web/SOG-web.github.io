---
title: Compression and archive layout
description: Which compression codecs and archive formats the standard library provides, and which parts are Ara versus vendored C.
sidebar:
  label: Compression & archives
---

**Status:** shipped, with a codec port in progress (OLA-611, open). Source: `std/src/compress/`. Originally tracked as OLA-121.

| Format | Module | Implementation |
| --- | --- | --- |
| tar (ustar) | `std.compress.tar` | Pure Ara. Reads plain ustar, GNU long names, and pax headers; writes ustar with long-name fallback |
| zip store / deflate | `std.compress.zip` | Pure Ara containers plus CRC-32 |
| gzip / zlib / raw deflate | `std.compress.compress` (`gzipCompress`, `Deflater`, `Inflater`, `deflateRaw`) | Vendored zlib, called directly from Ara |
| zstd | `zstdCompress`, `zstdDecompress` | Vendored zstd 1.5.6 |
| xz / lzma | `lzmaCompress`, `lzmaDecompress` | Vendored liblzma |
| brotli | `brotliCompress`, `brotliDecompress` | Vendored brotli |
| tar / zip via libarchive | `std.compress.archive` | Vendored libarchive 3.7.9, called directly from Ara |

Compression cores stay as audited C modules by default, because mistakes in hand-rolled entropy coders are easy to make. OLA-603 (closed) removed the old `araba_compress` / `araba_brotli` / `araba_lzma` shims, so Ara now calls the public C APIs directly.

## Pure-Ara codec bodies

OLA-611 is porting the codec bodies. `std.compress.deflate` and `std.compress.inflate` are pure-Ara DEFLATE implementations. They sit alongside the C-backed helpers and are not the production default: the C zlib stays the default until the OLA-611 acceptance criteria (parity vectors, measured ratio and throughput) are met. Their module headers state the guarantees; byte-identical output with zlib is not claimed.

Streaming over `std.io` readers and writers is separate from the buffer-oriented one-shot calls. See the module docs for the current streaming surface.

## Related

- [Tier-0 C retention](/docs/design/tier0-c): which vendored C libraries stay, and how they are pinned.
