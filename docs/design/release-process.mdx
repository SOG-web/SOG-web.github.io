---
title: Release Process
description: How Ara release artifacts are built, verified, checksummed, signed, attested, and published immutably.
sidebar:
  label: Release Process
  icon: package
  order: 47
---

This page specifies how an Ara release is produced and verified. The executable
form is [`tools/release.py`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tools/release.py)) and
[`.github/workflows/release.yml`](https://github.com/SOG-web/araba/blob/compiler-rewrite/.github/workflows/release.yml)); the
release gate status is [Release Gates](/docs/design/release-gates)); the compatibility
contract is [Compatibility & Editions](/docs/design/compatibility)).

## One release identity

Everything in a release derives from [`version.aon`](https://github.com/SOG-web/araba/blob/compiler-rewrite/version.aon)):

- `version` — the semantic version (also `build.zig.zon` `.version`);
- `language_edition` — the accepted source edition;
- `diagnostic_schema_version` / `test_report_schema_version` /
  `manifest_schema_version` — the machine-readable diagnostic, test-report,
  and manifest schema versions;
- `runtime_trace_schema_version` / `runtime_metadata_schema_version` — the
  `--trace-alloc` event tag and the `__araba_runtime_meta` table version
  (OLA-794).

`araba --build-info` prints these plus the commit and the resolved toolchain
(OLA-1518): `toolchain.mode` (`self-contained` or `development`), the bundle
root, the `std`/`runtime` roots in effect, and whether the C frontend and link
driver are the bundled Zig or host tools. `toolchain.llvm` is always `static`
because the shipped binaries statically link LLVM. A release records the tagged
commit in its metadata; the development commit stamped at build time never
changes the semantic identity. `zig build test-version`
(`tools/version_check.py`) fails if any consumer copy drifts, if a diagnostic
code is duplicated/missing, or if a schema constant disagrees with
`version.aon`.

## Gate before publishing

`python3 tools/release.py gate` fails while any release blocker is open. The
blocker set is derived, not hardcoded: the gate reads the release issue's
`blocked_by` frontmatter (`linear/open/OLA-456.md`, falling back to
`linear/done/OLA-456.md` once it lands) and checks each listed spec against
`linear/open/` and `linear/done/` (OLA-797). Adding or closing a blocker in the
issue changes gate behaviour with no code edit, and a blocker with no local
spec is an explicit error rather than a silent "open". `zig build test-release`
(`tools/release.py check`) and the issue-hygiene gate
(`tools/check_issue_hygiene.py`) both fail if the gate's derived set ever
drifts from the issue, so there is exactly one blocker matrix: the issue's
frontmatter. The release workflow runs the gate first, so publication is
refused rather than warning. It also requires the OLA-455 CI matrix (compile check, unit, snapshots,
native, pending, LSP, fuzz, e2e, capability matrix, doc links,
issue hygiene, notices, ABI oracle, profiles, reproducibility, baselines,
permissiveness, sanitizers) to have passed on the tagged commit;
`docs/design/ci.mdx` lists the gates.

## Permissiveness trend (OLA-967)

Release notes record the permissiveness metric when the false-positive total
changes. `zig build test-permissiveness` compares the annotated corpus against
`tests/permissiveness/baseline.json`; a higher false-positive count blocks
release the same way a codegen regression does. Improvements (a lower total)
land only with `python3 tools/permissiveness_gate.py --update` in the same
change that fixed the analysis gap. The machine-readable report is
`tests/permissiveness/last-report.json`; methodology and current values live in
[Open Decisions](/docs/design/open-decisions#permissiveness-and-conservative-rejections-ola-967)).

## Tier 1 artifacts

A release builds on every **Tier 1 host** ([target matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md#target-capability-matrix))):
Linux x86_64 and macOS arm64. Each host produces:

- `araba` (compiler/driver), `araba-lsp` (language server), `araba-dap`
  (debug adapter);
- `araba-<host>.tar.gz` — the self-contained, relocatable toolchain a Tier-1
  user downloads (OLA-1518). It is assembled by `tools/bundle_toolchain.py`
  and contains:
  - `bin/araba`, `bin/araba-lsp`, `bin/araba-dap`;
  - `lib/araba/zig/` — a self-contained Zig (`clang`, LLD, libc headers/CRT,
    compiler-rt, libc++) plus `clang`/`clang++` shims;
  - `lib/araba/{std,runtime,packages}/` — the sources `@import("std")` resolves
    against, found exe-relative;
  - `bundle-manifest.json` — what was bundled, emitted per host;
- `araba-<host>-bundle.json` — a copy of that manifest for the release assets;
- `SHA256SUMS` covering the binaries and the tarball;
- `araba-sbom.cdx.json` — a CycloneDX 1.5 SBOM;
- `araba-release.json` — machine-readable release metadata (version, edition,
  commit, schema versions, capability digest, notices digest, gate state, and
  the bundled-toolchain list).

The bundler refuses a Zig that is not itself self-contained (for example a
packager build linked against a system LLVM) and verifies every shipped
executable has no non-system loader dependency, so a release cannot silently
regress the runtime prerequisite set. The `build` job fails if `otool -L`/`ldd`
on `araba` names a `libLLVM*`/`libclang*`/`liblld*` library, and a clean-host
smoke shadows `clang`/`cc`/`ld`/`zig`/`llvm-config` with refusing stubs before
building a `std`-importing and a C-importing program.

The clean-host guarantee covers `araba` (compile, link, run), `araba-lsp`
(std-completion and workspace resolution via the same exe-relative
`compiler/package/toolchain.zig` resolver), and the bundled C/link toolchain.
`araba-dap` is experimental and needs a host debugger (`gdb`) regardless of
layout; it ships in the tarball for completeness but is not part of the
stable matrix.

Editor integrations are published through their own
marketplaces and carry the toolchain version in their protocol `serverInfo`.

## SBOM

`python3 tools/release.py sbom` emits a CycloneDX 1.5 document whose
`metadata.component` is the toolchain and whose `components` include:

- the **adapted third-party** code recorded in
  [`tools/language_server/THIRD_PARTY_NOTICES.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tools/language_server/THIRD_PARTY_NOTICES.md))
  (currently ZLS at the pinned commit, MIT), with its purl and license;
- the **bundled toolchain** components from
  [`tools/bundled-toolchain.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/tools/bundled-toolchain.json))
  (OLA-1518): the statically linked LLVM, the shipped Zig, and the clang/LLD
  it provides, plus static zstd. The manifest is committed so the SBOM cannot
  drift from the release workflow's pins; `tools/release.py check` fails on a
  missing or malformed entry;
- the **Tier-0 C libraries** from
  [`third-party-tier0.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/third-party-tier0.json)) (OLA-612): pins,
  versions, licenses, sha256-tree-v1 digests, advisory URLs, and importing
  `c_modules`. `tools/release.py check` and `zig build test-tier0-c` fail on a
  missing, drifted, or incomplete ledger.

The SBOM timestamp is derived from `SOURCE_DATE_EPOCH` or the commit date, so it
is reproducible. The document also records the capability-registry digest, the
notices digest, and the stable surface list as `properties`.

## Checksums, signing, and provenance

- **Checksums.** `python3 tools/release.py checksums --output dist/SHA256SUMS …`
  writes a `sha256sum`-style manifest; `verify-checksums` re-verifies it. The
  publish job re-verifies every manifest before uploading.
- **Signing.** In the protected `release` environment, the workflow signs each
  host's `SHA256SUMS` with **keyless (OIDC) Sigstore** signatures
  (`cosign sign-blob`), so no long-lived key lives in the repository. Because the
  manifest covers the binaries, verifying the signed manifest verifies the
  release.
- **Provenance.** `actions/attest-build-provenance` emits a SLSA-style
  build-provenance attestation for the binaries, linking them to this workflow,
  the tagged commit, and the pinned toolchain.
- **Dry-run (OLA-796).** A `workflow_dispatch` with `mode=dry-run` builds the
  same Tier 1 artifacts, signs and attests with the same tooling, then verifies
  with `cosign verify-blob` and
  `python3 tools/release.py verify-release --require-signatures --require-attestation`
  before any publish step. The dry-run job does **not** use the protected
  `release` environment and does **not** create a GitHub Release. Tag pushes and
  `mode=publish` keep the protected path. `tools/release.py check` fails if the
  dry-run job regresses (missing verify step, protected environment reattached,
  or `contents: write` on the signing job).
- **Reproducibility.** The toolchain (Zig 0.16.0, LLVM 20, clang) is pinned and
  checksum-verified; the Zig bundled into the tarball is the same pinned,
  self-contained official release (the bundler rejects a dynamically linked
  one), and `-Dcommit="$GITHUB_SHA"` and `SOURCE_DATE_EPOCH` come from
  the tagged commit. Determinism of IR/objects/diagnostics is gated by
  `zig build test-repro` (OLA-455). Byte-identical binaries additionally depend
  on the host linker; that is reported, not assumed. The default
  code-generation tier for every profile is LLVM; the RFC 0018 baseline tier is
  opt-in and experimental (a native x86-64 subset; `--require-baseline` parity is
  not yet complete), so release artifacts are LLVM-tier regardless of
  `--backend`.

## Permissions (least privilege)

Default workflow permissions are `contents: read`. Each job widens only what it
needs; nothing else is granted (OLA-796):

| Job | Environment | Permissions | Why |
| --- | --- | --- | --- |
| `gate`, `build` | none | (workflow default) `contents: read` | Checkout and build only. |
| `sign` | `release` (protected) | `id-token: write`, `contents: read`, `attestations: write` | Keyless cosign OIDC + provenance. No `contents: write`. |
| `sign-dry-run` | **none** | `id-token: write`, `contents: read`, `attestations: write` | Same signing/attest/verify as publish, without the protected environment and without publication. |
| `publish` | `release` (protected) | `contents: write` | Create the immutable GitHub Release. No OIDC/attestation scopes. |

The protected `release` environment, its reviewers, and tag-restricted deployment
branches are repository configuration, not workflow YAML. Dry-run deliberately
omits that environment so the sign → attest → verify path can be exercised
without a release approval.

## Immutability

A published version is **immutable**. The publish job refuses to run if the
release already exists, and `gh release create --verify-tag` requires the tag to
exist. A defect is fixed by publishing a new version, never by replacing assets.
See [SECURITY.md](https://github.com/SOG-web/araba/blob/compiler-rewrite/SECURITY.md)) for the security-response re-release path.

## Verifying a release

```sh
# Preferred: one command over the downloaded release directory.
# Verifies every SHA256SUMS, the CycloneDX SBOM, and araba-release.json.
# Pass --require-signatures / --require-attestation when cosign and gh are
# available and the companions must be present (OLA-796).
python3 tools/release.py verify-release /path/to/downloaded-release

# Or step by step:

# 1. Import the release identity and check the tag/commit.
araba --build-info

# 2. Verify the signed checksum manifest (keyless; uses the workflow identity).
cosign verify-blob \
  --certificate SHA256SUMS.pem --signature SHA256SUMS.sig \
  --certificate-identity-regexp 'https://github\.com/.+/.+/\.github/workflows/release\.yml@.+' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS

# 3. Verify every artifact against the checksums.
python3 tools/release.py verify-checksums SHA256SUMS

# 4. Confirm the self-contained artifact needs no system LLVM/clang/zig.
tar -xzf araba-macos-arm64.tar.gz -C /tmp/araba
/tmp/araba/bin/araba --build-info   # toolchain.mode == "self-contained"
otool -L /tmp/araba/bin/araba | grep -E 'libLLVM|libclang|liblld' || echo 'no LLVM loader dependency'

# 5. Inspect the SBOM and provenance.
cat araba-sbom.cdx.json
gh attestation verify ./araba --repo <owner>/<repo>
```

The upgrade and migration map for source/package changes between releases is
[Upgrade & Migration](/docs/guide/migration)).
## Source archive

The complete source archive (produced from the tagged tree; `build.zig.zon`
`.paths` names every build/test input) builds offline once the declared Zig
dependency (`lsp_kit`, pinned in `build.zig.zon`) is fetched. It carries the
third-party notices verbatim and the same `LICENSE`. Testing the archive in a
clean environment with no repository checkout is part of OLA-455's clean-build
work and is a release prerequisite.

## Related

- [Compatibility & Editions](/docs/design/compatibility)) — what a release promises.
- [Upgrade & Migration](/docs/guide/migration)) — practical upgrade map.
- [Release Gates](/docs/design/release-gates)) — the gate dashboard this process enforces.
- [Support policy](https://github.com/SOG-web/araba/blob/compiler-rewrite/SUPPORT.md)) — status labels and lifecycle.
- [SECURITY.md](https://github.com/SOG-web/araba/blob/compiler-rewrite/SECURITY.md)) — reporting and the re-release path.
