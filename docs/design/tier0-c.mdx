---
title: Tier-0 C retention
description: Pin, audit, bump, and SBOM policy for the C libraries Ara intentionally keeps.
---

After the dead-code and façade retirements and the pure-Ara crypto port, a
defined set of C libraries stays on purpose.
These are **Tier-0 C**: large, high-assurance engines where a near-term pure-Ara
port is not justified. The machine-readable inventory is
[`third-party-tier0.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/third-party-tier0.json)); `python3
tools/check_tier0_c.py` (`zig build test-tier0-c`) is the gate.

Monocypher is **not** Tier-0 — it was removed with the crypto port. mbedTLS
remains only for [`std.net.tls`](/docs/api/std/crypto.mdx)).

## What stays

| Library | Version | Importer | Why |
| --- | --- | --- | --- |
| mbedTLS | 3.6.7 | `mbedtls` via `std.net.tls` | TLS 1.2/1.3 + X.509 |
| PCRE2 | 10.45 | `pcre2` via `std.regexp` | Regexp engine (façade retired) |
| libarchive | 3.7.9 | `araba_archive` via `std.archive` | Multi-format archives |
| SQLite | 3.49.1 | `sqlite3` in `packages/sqlite` | Amalgamation VFS+VM |
| zlib | 1.3.2 | `zlib` via `std.compress` | Deflate body (pure-Ara port candidate) |
| zstd | 1.5.6 | `zstd` via `std.compress` | Ratio/correctness-sensitive codec |
| liblzma | 5.6.4 | `lzma` via `std.compress` | XZ/LZMA (façade retired) |
| brotli | 1.1.0 | `brotli` via `std.compress` | Brotli (façade retired) |

Each entry records upstream URL, SPDX license id, sha256-tree-v1 of the pinned
tree, the importing `c_modules`, the owning package's `araba.aon` /
`build.ara`, the advisory feed, and the gate tests that must pass on a bump.

## Source-list rule

Duplicate bare/wrapper source lists are forbidden. The retired façades
(`araba_regexp`, `araba_brotli`, `araba_lzma`, `araba_tls`, Monocypher) must not
reappear as `addCModule` names. libarchive is reached only through
`araba_archive` (no bare `libarchive` module). Codec and regexp bindings list
each vendor tree once.

## Bump procedure

1. Read the entry's `advisories` URL and confirm the target release clears the
   advisory (or that the bump is routine maintenance).
2. Re-vendor the tree under the recorded `path`, preserving any local patches
   documented in that tree's `VENDORED_VERSION`.
3. Update `VENDORED_VERSION` (first line must parse to the new version).
4. Refresh `third-party-tier0.json`: set `version`, then run
   `python3 tools/check_tier0_c.py --write-hashes`.
5. If the advisory is already known, update
   [`tools/advisories/vendored_c.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tools/advisories/vendored_c.json))
   so the offline matcher stays accurate.
6. Run the entry's `gate_tests` (at minimum `python3 tools/vuln_scan.py` and the
   named `zig build` steps) plus `python3 tools/check_tier0_c.py` and
   `python3 tools/release.py check`.
7. Record the bump in the PR description with the advisory id(s) and the new
   pin.

## Security response

- Triage upstream advisories against the pin in `third-party-tier0.json` (and
  the offline snapshot consumed by `tools/vuln_scan.py`).
- Version bumps are recorded in `third-party-tier0.json`; the CycloneDX SBOM
  (`python3 tools/release.py sbom`) enumerates every Tier-0 name, version,
  license, hash, and advisory URL.
- See root [`SECURITY.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/SECURITY.md)) for disclosure and release
  republish rules.

## Related

- [C-standard / libc boundary](/docs/design/c-standard-boundary) — which
  `araba_runtime` entry points stay C
- [Compression and archive bindings](/docs/api/std/tooling) — Tier-0 codec status
- [Crypto](/docs/api/std/crypto) — mbedTLS TLS retention
- SBOM generation and the publish path are driven by `python3 tools/release.py`;
  long-horizon pure-Ara codec ports stay open as candidates.
