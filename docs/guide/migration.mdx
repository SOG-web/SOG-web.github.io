---
title: Upgrade and Migration
description: How to move source, packages, and tooling across Ara releases — editions, hard cutovers, and where to look for migration notes.
sidebar:
  label: Upgrade & Migration
  icon: arrow-right-left
  order: 20
---

Ara is **pre-1.0**. Accepted language changes may differ between minor
releases. Each change is recorded in the [changelog](../../CHANGELOG.md) with
migration notes, alongside the full compatibility contract — editions,
schemas, protocols, and ABI. This page is the practical
upgrade map: what a hard cutover means, how to declare the edition your package
expects, and how to verify a release you just downloaded.

## Hard cutovers (no compatibility edition)

Two cutovers are permanent. The compiler does **not** provide a legacy grammar,
a migration mode, a dual-format loader, or an in-compiler source rewriter for
either of them.

| Cutover | What changed | What to do |
| --- | --- | --- |
| Final syntax | Root containers, `@import("…")`, exhaustive `switch`, `for`/`while` captures, labeled value blocks, inline generic binders, `fn Name(comptime T: type, …) type` factories, `.{ … }` literals | Write source in the final forms in this guide. |
| Package surface | `araba.aon` is the only manifest; `araba.lock` is the only lockfile; every command is `araba <command>` | Declare packages and dependencies with the current literal-data manifest and typed `build.ara`. |

Older formats are unsupported. There is no compatibility edition, migration
command, dual-format loader, or compiler source rewriter for either cutover.

## Declare the edition and compiler requirement

The accepted source edition and the toolchain version are single-sourced from
[`version.aon`](../../version.aon) and printed by `araba --build-info`. A package
may pin both so an incompatible compiler refuses the tree instead of
miscompiling it:

```aon
.{
    .manifest_version = 1,
    .package = .{
        .name = "example",
        .version = "0.1.0",
        .edition = "2026",
        .ara_version = ">=0.1.0",
    },
}
```

- `.package.edition` must name the compiler's `language_edition` (currently
  `2026`). A mismatch is `error[A5018]` at the offending span.
- `.package.ara_version` is a semver requirement checked against the compiler
  version from `version.aon`.
- Workspace defaults under `.workspace.package` apply the same rules.

There is no edition that preserves pre-cutover syntax. A post-1.0 source
incompatibility will require a **new** edition, not a silent
reinterpretation of old source.

## What changes between pre-1.0 minors

Expect migration notes in the changelog for:

- **Source surface** — keywords, declaration attributes, and semantic rules
  (also updated in `docs/language-reference/` and this guide in the same
  series).
- **Diagnostic codes** — codes are stable identifiers and are never reused; a
  new meaning gets a new code. Prefer `--diagnostic-format=json` and branch on
  `code`.
- **Manifest / lock / schema versions** — a field added, removed, renamed, or
  retyped bumps the schema version in `version.aon`; the compiler rejects a
  version it cannot read.
- **Standard library** — the stdlib is `preview`; removals are recorded in the
  changelog. There are no long pre-1.0 deprecation windows.
- **Native strings** — `str` / `String` / `char` / `CStr` / `CString` are the
  accepted text/byte/ownership/C distinctions ([native strings
  reference](../language-reference/native-strings)). Bare `"…"` defaults to
  `str` and contextually materializes as bytes or `CStr`; it never silently
  allocates a `String`/`CString`.

What is **not** promised across releases: Ara-internal struct/witness/vtable
layout, generated Ara symbol names, and the experimental `araba-dap` protocol
surface. The C ABI per target triple **is** promised.

## Upgrade a package

1. Read the [changelog](../../CHANGELOG.md) entries between your current version
   and the target.
2. Update `.package.ara_version` (and `.package.edition` if a new edition
   shipped).
3. Run `araba check` (or `araba build --locked`) and fix diagnostics by code.
4. Refresh `araba.lock` only through `araba pkg resolve` / `araba pkg update`.
   Locked, frozen, and offline builds refuse to rewrite resolution state.
5. Re-run your package tests under `--frozen` before publishing.

## Verify a downloaded release

Release artifacts are checksummed, keylessly signed, and accompanied by a
CycloneDX SBOM and build-provenance attestation. After downloading a release
directory:

```sh
python3 tools/release.py verify-release /path/to/downloaded-release
```

That single command verifies every `SHA256SUMS` against its artifacts, validates
the SBOM and release-metadata JSON, and reports missing companions. Cosign and
GitHub attestation checks are documented with the
release artifacts when the signature and attestation files are present.

## Related

- The compatibility contract (editions, schemas, protocols, ABI) and the release
  process (artifacts, signing, SBOM, immutability) are the normative documents
  behind this map.
- [Support policy](../../SUPPORT.md) — status labels and lifecycle.
- [SECURITY.md](../../SECURITY.md) — private reporting and the re-release path.
- [Changelog](../../CHANGELOG.md) — per-release migration notes.
