---
title: Release Gates & Known Limitations
description: The Ara 1.0 release-gate dashboard and known limitations, linked to the authoritative capability and target matrices.
sidebar:
  label: Release Gates
  icon: milestone
  order: 45
---

This page is the release-gate dashboard and known-limitations index. It does not
restate the support data: the **single authoritative** model is
[`capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)) for surfaces and
[`target-capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/target-capabilities.json)) for per-target support,
both rendered into [`CAPABILITIES.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md)) and validated by
`tools/capability_matrix.py`. The program that owns these gates is
[OLA-444](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-444.md)), which owns the milestone gates.

Do not add a second capability or target matrix anywhere in the tree — link here.

The support labels used by the gates (`stable`, `preview`, `experimental`,
`unsupported`) are defined in the [support policy](https://github.com/SOG-web/araba/blob/compiler-rewrite/SUPPORT.md)); the
source/schema/ABI compatibility contract and the artifact/signing/SBOM
mechanics are [Compatibility & Editions](/docs/design/compatibility)) and
[Release Process](/docs/design/release-process)).

## Gate dashboard

A gate is **met**, **in progress**, or **blocked**. No surface is called stable or production-ready
until its named CI gate runs (see [`capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)) and
[Continuous Integration](/docs/design/ci))).

Rows are machine-checked, not hand-asserted. `zig build test-doc-sync`
(`tools/doc_sync/doc_sync.py`, OLA-1736) validates every row against the
`linear/` registry: each named tracking issue must exist, a `met` row requires
all of its issues in `linear/done/`, and an `in progress` or `blocked` row
requires at least one still-open issue — so a row cannot claim progress after
its last tracking spec closed, and cannot claim `met` while a spec is open.
Rows were re-audited on 2026-09-25 against the findings of the
[OLA-1723 production-readiness audit](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1723.md)), which
filed the residuals of several gates whose original specs had already closed.

One caveat covers every CI-backed claim on this page: `ci.yml` triggers only on
`master`, every `master` job currently fails before running a step, and the
`compiler-rewrite` mainline gets no CI signal at all (OLA-1735). Until OLA-1735
lands, **no gate here can cite a green hosted CI run**. `met` rows below name
an in-tree gate that is runnable locally; a claim whose truth depends on CI
*execution* is held at `in progress` and tracked by OLA-1735.

### Trustworthy alpha

| Gate | Status | Tracked by |
| --- | --- | --- |
| No known checked-code dangling-pointer fixture under `tests/pending/` | in progress | OLA-445 (pending table empty), OLA-1724 (closed: the borrow-expiry residual-use walk is an exhaustive `switch` over `ast.Expr`, so a new expression kind is a compile error rather than a silently-expired loan; `labeled_block`, `is_expr`, `asm_expr` and `guard_statement`'s else body are pinned by `tests/compile_fail/loan_realloc_use_*.ara`, and the plain form stays rejected). OLA-2566 (closed: the audited call-based dangling fixtures reject — `retained_view_helper_store.ara`, `retained_view_map_drop.ara` and `retained_view_map_scope.ara` report `A3032`, alongside the direct `A3029`/`A3032` cases; `retained_view_*.ara` also pin delegating, recursive, function-value, interface, aggregate, and named-binding shapes, with `tests/bootstrap/retained_view_ok.ara` and `tests/bootstrap/retained_view_bare_address_ok.ara` as the accepted controls. Gate: `test-case-gate`). The row stays `in progress` only for the structural class — hand-written non-exhaustive AST walkers — which is still open as OLA-1739 |
| Malformed compiler input returns structured diagnostics, never a panic | in progress | OLA-447 (crash audit + fuzz regressions), OLA-1727 (open: adversarially deep nesting overflows the stack; the driver masks it with a 512 MiB thread stack and the LSP has none), OLA-1728 (open: type-layout arithmetic overflow panics under ReleaseSafe; no max-object-size diagnostic) |
| Generic identity/reachability and name-based-instance bugs closed | in progress | OLA-446, OLA-476 (identity/reachability rework landed), OLA-1725, OLA-1882, OLA-1932 (the reachability walk's omissions closed; OLA-1723 carries the residual audit wave — OLA-1962, OLA-1963, OLA-1964, OLA-1965 are open) |
| OLA-477 final syntax is the only active language; corpus + tooling migrated | met | OLA-477 |
| Every case `build.zig` registers compiles, runs, and returns its declared exit code, and the case table itself is verified | in progress | OLA-1815 (the gate ships: `test-case-gate` re-derives the case tables from `build.zig` and checks exit codes, with `test-case-inventory` as its toolchain-free half and a dependency of `test-e2e`; **ten registered cases are still red** and are named with their classes in that spec, five of them from one `std/src/net/http.ara:1364` site), OLA-1860 (three of the red ones), OLA-1892 (a tenth red case neither inventory listed), OLA-1890/OLA-1891 (13 `@ptrFromInt` sites reach a checked pointer with no `trust fn` claim, and the `?*T`/`Err!*T` return positions where the OLA-932 rule does not reach) |
| `araba pkg init && araba pkg check && araba build` end-to-end on `araba.aon`/`build.ara`/`araba.lock` | met | OLA-448 (lifecycle e2e `tests/bootstrap/pkg_lifecycle.sh`), OLA-467–OLA-473 |
| Tiered host/target matrix exists; unsupported combinations fail early | met | OLA-451 |
| Every mandatory test target runs in CI | in progress | OLA-455 (every mandatory step is wired into `.github/workflows/ci.yml`), OLA-1735 (open: the workflow triggers only on `master` and those jobs fail before any step runs, so no mandatory-target claim has a green run behind it; `test-backend-parity` and `test-cxx-interop` never run in any job) |

### Useful beta

| Gate | Status | Tracked by |
| --- | --- | --- |
| Locked/offline builds are reproducible and verify dependency content | in progress | OLA-449 (content-SHA-256 lock; `--locked`/`--frozen`/`--offline` verify rather than re-resolve; OLA-1729 closed the `.path`-escape hole and replaced the "outside the root ⇒ not locked" heuristic with an explicit toolchain marker), OLA-1731 (a stale git mirror is now fetched instead of failing; git fetching is hermetic, default-deny, and bounded), OLA-1735 (open: no machine-checked green CI run backs any gate on this mainline) |
| Third-party build programs run with declared authority only | in progress | OLA-450 / OLA-1732 (Linux Landlock ABI >= 4 + seccomp / close_range, hermetic env, default-deny grants; older Linux kernels fail closed or run uncacheable under `--allow-unsafe-build`); see [Developer Tools](/docs/guide/developer-tools); OLA-1746 (open: Windows has no sandbox backend; macOS relies on deprecated `sandbox-exec`) |
| Persistent incremental artifacts are correct and explain invalidation | in progress | OLA-454, OLA-1733 (open: cache-store lock is a no-op, rename failures are counted as writes, native-object failure silently falls back to textual IR), OLA-1749 (landed: persisted store digests reproduce across successive source edits, gated by a four-edit one-warm-store test on all three layers), OLA-1760 (open: the HIR/MIR/instance keys mix no `@embed` bytes, so a consume mode would serve a stale body for an embed-only change) |
| LSP navigation/refactoring is semantic and package-graph invalidation works | in progress | OLA-442 (open: semantic resolution phase 3), OLA-443 (watched-file/build-on-save invalidation landed) |
| Release profiles, compact sum types, compiler-enforced `Send`/`Sync` (OLA-457 met), evented I/O available (OLA-458 met) | in progress | OLA-453 (met), OLA-452, OLA-457 (met), OLA-458 (met) |
| At least three substantial dogfood applications maintained in CI | shipped | OLA-459 |

### Ara 1.0 candidate

| Gate | Status | Tracked by |
| --- | --- | --- |
| Signed, checksummed, reproducible release artifacts and published compatibility contracts | in progress | OLA-456 (`tools/release.py`, `release.yml` sign/attest/SBOM, `verify-release`; see [Release Process](/docs/design/release-process)), [Compatibility & Editions](/docs/design/compatibility)), [Support policy](https://github.com/SOG-web/araba/blob/compiler-rewrite/SUPPORT.md))), OLA-1735 (open: no machine-checked green CI run backs a publication today) |
| Fuzzing/sanitizer corpora have no open critical crashes | in progress | OLA-455 (committed per-target corpus + nightly `fuzz-coverage-corpus` upload; ASan/TSan/UBSan jobs required), OLA-1727 and OLA-1728 (open: adversarial-input crashes the parser-only fuzzers cannot reach), OLA-1740 (open: no semantic fuzzing past the parser into sema/MIR/codegen) |
| Performance/code-size baselines are gated | in progress | OLA-455 (`test-baselines`/`test-perf` required jobs, plus the warm/cold compile-latency cache-reuse gate `test-compile-latency`, OLA-930 W3), OLA-1735 (open: these jobs cannot show a green run on the mainline today) |
| All five `compile-time-opportunities.md` items pass their gates | in progress | OLA-474 (all five landed with focused IR-shape gates under `test-optimizer`; see [compile-time baseline](/docs/design/compile-time-baseline))), OLA-1735 (open: the gates have no green CI run behind them, and the surface stays `experimental` until the measured-impact baselines land) |
| Native `str`/`String`/`char`/`CStr`/`CString` contextual-literal contract is complete | met | OLA-475 — see [Native Strings](/docs/language-reference/native-strings)) |
| Ergonomics blockers (OLA-478/479, OLA-481–OLA-496) closed or explicitly waived | in progress | OLA-444 index |
| OLA-477 removed legacy forms rejected by the final-syntax parser directly (the transitional text scan was retired by OLA-930 W2) | met | OLA-477 |
| `araba1`/`araba2` satisfy the conformance/equivalence contract | in progress | OLA-463 |

## Known limitations

The full per-surface list is the limitations column of
[`CAPABILITIES.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md)); this is the short, high-signal index that
must stay prominent rather than buried in implementation notes.

### Safety and language

- RFC 0012 provenance is `preview`: durable package-boundary summary serialization is
  missing, indirect (function-pointer) calls fall back to owned results, and
  standard-library storage stability still uses allowlists (OLA-445, OLA-460).
- Crash-freedom is incomplete: adversarially deep nesting overflows the
  parser/SIR/sema recursion (the driver masks it with a 512 MiB thread stack;
  the LSP has none) and type-layout arithmetic overflow panics under
  `ReleaseSafe` (OLA-1727, OLA-1728). Fuzzing does not yet reach those phases
  (OLA-1740).
- Checked-code borrow expiry no longer misses residual uses inside labeled value
  blocks, `is` tests, `asm` operands or a `guard`'s else body: that walk is an
  exhaustive `switch` over `ast.Expr` with no `else`, so a new expression kind
  is a compile error instead of a silently-expired loan (OLA-1724). The
  structural class it was one instance of — hand-written walkers that end in a
  catch-all — is still open (OLA-1739).
- Compiler-enforced auto `Send`/`Sync`, `localAsync` / `LocalFuture`, and
  `Queue`/`Mutex(T)` transfer rules landed (OLA-457). Native evented backends,
  `AsyncMutex`, `WorkerPool`, and move-aware resource queues landed (OLA-458).
  LSP hover/inlays/diagnostics for the
  derivation trace landed as OLA-859; TSan stress of trusted runtime paths landed as OLA-736.
- Native `str`/`String`/`char`/`CStr`/`CString` and contextual literals landed
  (OLA-475). Stdlib path/JSON/logging text-domain migration and the three
  dogfood verticals landed under OLA-459; hygienic interpolation via
  `@captureTemplate` landed under OLA-1445.
- The five compile-time/optimizer items landed under OLA-474 (comptime
  evaluation OLA-462, devirtualization OLA-953, bounds elimination OLA-954,
  CFG prune, format verification) with focused IR-shape gates in
  `test-optimizer` (OLA-735). The capability surface stays `experimental`
  until the measured-impact baselines land, and the gates have no green CI run
  behind them until OLA-1735 closes.

### Packages and build

- `araba.aon` is the only manifest (OLA-467, met); the removed `c_modules`
  table was replaced by typed `build.ara` C modules (OLA-471).
- The package lifecycle is real since OLA-448 landed: `pkg check` validates
  through the shared package components, `pkg tree` reflects the resolved
  graph, and publication is recursive, deterministic, and path-safe (OLA-673).
  The three untrusted-input escapes the OLA-1723 audit found in this area are
  closed: a fetched package's `.path` dependency is contained inside its own
  checkout after `realpath` and escaping packages are locked and content-hashed
  (OLA-1729), registry names and locked versions are validated as single path
  segments before any join (OLA-1730), and git fetching is hermetic,
  default-deny, prompt-free, and bounded (OLA-1731).
- The lock carries content SHA-256 hashes and `--locked`/`--frozen`/`--offline`
  verify rather than re-resolve (OLA-449); every package that can influence the
  build is covered, with only the root, a declared workspace member, and the
  compiler-provided toolchain packages excluded (OLA-1729).
- The build runner still consumes the JSON build graph; the typed `ResolvedWorkspace`
  and in-memory `BuildGraph` are OLA-468/OLA-469.

### Tooling and targets

- `araba-lsp` is `preview`: watched-file/build-on-save invalidation landed
  (OLA-443); semantic resolution phase 3 is open (OLA-442), and the server has
  no nesting-depth protection, so a deep document crashes it (OLA-1727). The
  protocol and native offset/handler suites (`test-lsp`, `test-lsp-native`) are
  required CI gates.
- `araba-dap` is `experimental`: portable backends (`gdb-mi` on Linux,
  `lldb-dap` on macOS), Debug/ReleaseSafe line tables, the optimized/desugared
  stepping matrix, DWARF container/variant metadata, `--runtime-metadata`
  ownership inspection, and panic symbolization landed under OLA-465 (and its
  children). Windows debugging stays `unsupported` (`tooling.dap.windows`).
  Native protocol jobs (`dap-linux`, `dap-macos`) stay labeled and
  non-blocking. See [Debugging and observability](/docs/design/debugging)).
- Targets are tiered in the [target matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md#target-capability-matrix)):
  Linux x86_64 and macOS arm64 are Tier 1 (native CI); macOS x86_64 is Tier 2 (local
  validation only); Linux aarch64 is Tier 2 emulated (`qemu-user` on ubuntu-24.04,
  `test-aarch64`, OLA-694); Windows x86_64 (gnu) is Tier 3 compile-only (hosted
  app smoke parked on MinGW `std/fs` macro projection gaps, OLA-694 residual).
- Register-classified C aggregates cross a by-value C boundary via Clang's
  frontend psABI coercion (OLA-693): on x86_64 SysV `{int,int}`→`i64`, a small
  union→`i32`, `{char,char,char}`→`i24`, `{float,float}`→`<2 x float>`, and
  multi-eightbyte `{double,long}`→`(double, i64)` parameter / `{double, i64}`
  return; on Win64 a 1/2/4/8-byte aggregate→one integer. The coercion applies to
  the imported, exported `export(.c)`, and indirect-call directions. AAPCS64
  register aggregates and records the coercion cannot represent (bit-fields,
  packed storage, an x87 `long double` member) are rejected with `A5008`.
  `int_fastN_t`/`intmax_t`/`long double` are host-mapped in
  the C frontend (OLA-695).

## Related

- [`CAPABILITIES.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md)) — generated surface + target matrix.
- [OLA-444](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-444.md)) — production-readiness program index and gate ownership.
- [Compatibility & Editions](/docs/design/compatibility)) — source/schema/protocol/ABI contract.
- [Release Process](/docs/design/release-process)) — artifacts, checksums, signing, SBOM.
- [Support policy](https://github.com/SOG-web/araba/blob/compiler-rewrite/SUPPORT.md)) — status labels and host/target lifecycle.
- [Compile-time and optimizer baseline](/docs/design/compile-time-baseline)) — the OLA-474 table.
