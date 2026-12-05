---
title: Compatibility & Editions
description: The accepted Ara source, schema, protocol, and ABI compatibility contract, and how each change is signalled.
sidebar:
  label: Compatibility
  icon: git-compare
  order: 46
---

This page is the accepted compatibility contract for Ara. It states what may
change, how a change is signalled, and what is explicitly **not** promised. It
does not add capabilities: the authoritative surface/target status is
[`capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)) rendered into
[`CAPABILITIES.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md)), and the release-gate state is
[Release Gates](/docs/design/release-gates)). The artifact/publication mechanics are
[Release Process](/docs/design/release-process)).

The version and the accepted edition are single-sourced from
[`version.aon`](https://github.com/SOG-web/araba/blob/compiler-rewrite/version.aon)) and printed by `araba --build-info`:

```json
{"name":"araba","version":"0.1.0","edition":"2026","commit":"…","diagnostic_schema_version":1,"test_report_schema_version":1,"manifest_schema_version":1,"runtime_trace_schema_version":1,"runtime_metadata_schema_version":2}
```

## Source editions

- **Pre-1.0.** Ara is pre-1.0 (RFC 0000): accepted RFCs may change between minor
  releases, and each change is recorded in the [changelog](https://github.com/SOG-web/araba/blob/compiler-rewrite/CHANGELOG.md))
  with migration notes. Semantic versioning is used, but a minor bump may be
  source-breaking.
- **The committed syntax is final.** The Zig-shaped container model
  ([RFC 0015](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0015-zig-shaped-containers-and-syntax.mdx)), OLA-477) is
  implemented corpus-wide as a **hard cutover**. There is no legacy parser mode,
  compatibility edition, migration flag, or in-compiler source rewriter for the
  pre-cutover bootstrap syntax, and none will be added.
- **Post-1.0 editions.** After 1.0, a source incompatibility requires an
  **edition** (RFC 0000); the compiler does not silently reinterpret old source.
- **Signalling.** The compiler implements exactly one edition,
  `version.aon` `.language_edition` (currently `2026`). A package may declare
  `.package.edition` (or `.workspace.package.edition`); if it does, it must name
  the compiler's edition or the load fails with `error[A5018]`. A package may
  also declare `.package.ara_version`, a semver requirement checked against the
  compiler version, so an incompatible compiler refuses the package instead of
  miscompiling it.

## Machine-readable schemas

Every schema below is versioned and the compiler rejects a version it cannot
read instead of guessing.

| Schema | Field | Current | Evolution rule |
| --- | --- | --- | --- |
| JSON diagnostics | `schema_version` | `1` | Additive fields may appear within a version; a changed or removed field, a changed meaning, or a changed code mapping bumps it. Codes are stable identifiers. |
| `araba test --format=json` report | `schema_version` | `1` | Additive fields may appear within a version; removed or retyped fields, changed status meanings, or changed summary semantics bump it. Single-sourced from `version.aon` `.test_report_schema_version`. |
| `araba.aon` manifest | `.manifest_version` | `1` | A field added, removed, renamed, or retyped bumps it. The compiler reads one version and reports `error[A5016]` for another. |
| Target capability registry | `capabilities.json` `schema_version`, `target-capabilities.json` `schema_version` | `1` | Validated by `tools/capability_matrix.py`; a shape change bumps both. |
| Release metadata / SBOM | `tools/release.py` `schema_version`; SBOM `specVersion` | `1`; CycloneDX `1.5` | Release metadata is additive within a version; the SBOM follows the CycloneDX spec version it declares. |

### Diagnostic codes and the JSON schema

- Diagnostic codes (`A1001`, `A2001`, …, `A5018`, `A9001`) are **stable
  identifiers**. A code is never reused for a different meaning.
- `zig build test-version` (`tools/version_check.py`) enforces that the
  diagnostic-code enum has no duplicated or missing ids; the manifest family is
  `A5013`–`A5018`, the C-interop family is `A5005`–`A5008`, and input-open
  failures are `A5011` (OLA-668).
- The JSON form is produced by `--diagnostic-format=json`. Branch on `code`,
  navigate with `primary_span` (`byte_start`/`byte_end`/`line_*`/`column_*`), and
  treat `secondary_spans`/`fixes` as arrays that may grow. The flag is accepted
  by the direct compile and by the `check`/`build` subcommands (before or after
  the subcommand name); the same schema-version-1 objects are emitted.
- Build diagnostics include an additive `file` field in each related span.
  A mapped span uses the actual source path; `null` means the foreign source
  could not be located. Consumers must not interpret an unlocated foreign
  span using the primary file's text. Older emitters may omit this field.
- The human form is not machine-stable; only the JSON schema and the codes are.

### Manifest, workspace, lockfile, build handoff, and registry

- `araba.aon` is the only manifest (OLA-467); `araba.pkg`/`araba.workspace` are {/* legacy-package-scan: allowed */}
  removed and are never parsed, discovered, or generated.
- The manifest is literal data parsed without evaluation; unknown or duplicate
  fields are errors (`A5014`/`A5015`).
- **Untrusted manifest strings are grammars, not paths.** `.registry` is one
  lowercase path segment matching `[a-z0-9][a-z0-9_.-]{0,63}`; a locked registry
  `pin` is strict `MAJOR.MINOR.PATCH[-pre]`. A name with `/`, `\`, `..`, a NUL,
  a leading `.`, or an absolute prefix is `A5028` `invalid_registry_name` at the
  offending literal; a non-semver pin or locator in `araba.lock` is `A5019`
  `lock_schema`. The grammar lives in one module (`compiler/package/trust.zig`)
  and is enforced by the manifest parser, the lock parser, and again before each
  join, after which the joined path is asserted to be inside the registry root
  once symlinks are resolved (OLA-1730).
- **A `.path` edge is bounded by who wrote it (OLA-1729).** The workspace root, a
  declared `.workspace.members` member, the compiler-provided `std`/`runtime`
  packages, and any package reached from one of those by another `.path` edge
  may name any local path. A git- or registry-fetched package, and anything it
  reaches, may only use paths inside its own checkout (checked after `realpath`);
  anything else is `A5027` `dependency_escape`.
- **`araba.lock` covers every package that can influence the build.** The only
  exclusions are the root, a declared workspace member, and the explicit
  toolchain marker on the injected `std`/`runtime` packages and the platform
  packages `std` declares by path. A path package outside the workspace root is
  *not* excluded, and records a requirer-relative locator so a committed lock is
  machine-independent.
- **Git dependencies are fetched under a fixed policy (OLA-1731).** Only
  `https://`, `ssh://`, and `git@host:path` are reachable from a fetched
  package; `file://`, a local path, and `git://` require a requirer in your own
  tree, and anything outside the allowlist is `A5029` `unsafe_git_source`. Git
  runs with system and global configuration disabled, credential prompting
  disabled, a fixed `PATH`, a per-invocation wall-clock timeout, and
  `GIT_ALLOW_PROTOCOL`; the content-addressed cache key is the SHA-256 of the
  normalized URL.
- `araba.lock` is the versioned, deterministic, content-addressed lock schema
  (OLA-449). Locked builds verify content and never rewrite resolution state;
  `araba pkg resolve` / `pkg update` are the only mutations;
  `araba build --locked|--frozen|--offline` fail rather than re-resolve or touch
  the network.
- The configure/make handoff is the typed `ResolvedWorkspace`/`BuildGraph`,
  serialized with schema/version and checksum metadata in
  `.araba-cache/build_graph.handoff`. The optional JSON graph dump is derived
  debug output only; it is never read as a build input or authoring format.
- The registry protocol is **not** a released contract; no public registry is
  launched before its operations/trust specification is accepted (OLA-456
  non-goal).

## Protocol compatibility

| Protocol | Compatibility |
| --- | --- |
| LSP | The server advertises `LSP 3.17` and reports `serverInfo.version` from the release identity. Standard requests follow the 3.17 spec; custom requests are additive. |
| DAP | `araba-dap` is `experimental`: portable backends (`gdb-mi` / `lldb-dap`), Debug/ReleaseSafe metadata, and protocol tests landed under OLA-465. The surface may still change without migration notes while it remains experimental; Windows debugging is `unsupported`. |

## Standard library

The standard library and runtime are `preview`
([capability matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md))); individual verticals and their
gates are listed there. Pre-1.0 there are no long deprecation windows: a removal
is recorded in the [changelog](https://github.com/SOG-web/araba/blob/compiler-rewrite/CHANGELOG.md)) with a migration note.
Post-1.0 deprecation windows will be stated here and in the changelog.

Native `str` / `String` / `char` / `CStr` / `CString` semantics (OLA-475) are the
accepted text/byte/ownership/C distinctions. Bare `"…"` defaults to `str` and
contextually materializes as `[]const u8`, a sentinel slice, or `CStr` without
a redundant `b`/`c` prefix; it never silently allocates a `String`/`CString`.
`str`/`String` always contain valid UTF-8; byte and C-string types keep their
own invariants. The surface status and gates are
`language.native-strings` in the capability registry; full stdlib text-domain
migration (paths, JSON, logging) remains OLA-459. See
[Native strings](/docs/language-reference/native-strings)) and the
[upgrade guide](/docs/guide/migration)).

## ABI

- **C ABI is stable per target triple.** Import/export follows the selected
  target's C ABI (System V AMD64, AAPCS64/Darwin, Windows x64) on the Tier 1
  hosts; the paired C/Ara layout oracle (`zig build test-abi-oracle`) gates it.
  Imported and exported C aggregates cross by value through Clang's frontend
  psABI coercion (`{int,int}` → `i64`, a small union → `i32`,
  `{char,char,char}` → `i24`, `{float,float}` → `<2 x float>`, and the
  multi-eightbyte `{double,long}` → `(double, i64)` / `{ double, i64 }`).
  AAPCS64 register aggregates and records the coercion cannot represent
  (bit-fields, packed storage, an x87 member) are rejected with `A5008` rather
  than miscompiled (OLA-693).
- **Ara-internal ABI is unstable.** The layout of Ara structs, witnesses, and
  vtables is private to the compiler and carries **no** compatibility promise
  unless an artifact explicitly declares one. `dyn` vtable layout is explicitly
  private (see the ABI column of [`capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json))).
- Exported C symbols are the only stable linkage boundary; generated Ara symbol
  names are not stable.

## Effects

`@effects(...)` ([RFC 0019](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0019-effects-and-capabilities.mdx)), OLA-955) is a new,
purely additive surface. Unannotated code compiles and behaves identically and
gains **no** diagnostic; the compiler only rejects a body that violates a
ceiling the author explicitly declared. Function-type effect rows are advisory
metadata used by inference and tooling today and do **not** participate in
structural function-type identity (`functionEql`), so existing function-pointer
and callback compatibility — including assigning an unannotated function value —
is unchanged. Enforcing "a call site that requires fewer effects may not receive
a function with more" as a type-compatibility rule, and binding `comptime`/build
authority to the row, are tracked follow-ups in OLA-955.

## Related

- [Upgrade & Migration](/docs/guide/migration)) — practical upgrade map.
- [Release Gates](/docs/design/release-gates)) — gate dashboard and known limitations.
- [Release Process](/docs/design/release-process)) — artifacts, checksums, signing, SBOM.
- [Support policy](https://github.com/SOG-web/araba/blob/compiler-rewrite/SUPPORT.md)) — status labels and lifecycle.
- [RFC 0000](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0000-rfc-process.mdx)) — the RFC/compatibility process.
