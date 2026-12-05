---
title: Continuous Integration
description: Linux/macOS CI gates for the Araba bootstrap compiler and the release-gate dashboard (OLA-28, OLA-455).
sidebar:
  label: Continuous Integration
  icon: github
  order: 43
---

## Continuous Integration (OLA-28, OLA-455)

GitHub Actions workflow: [`.github/workflows/ci.yml`](https://github.com/SOG-web/araba/blob/compiler-rewrite/.github/workflows/ci.yml)).
Compiler push/PR jobs are **hermetic**: no public network, pinned
locale/timezone (`TZ=UTC`, `LC_ALL=C`, `LANG=C`), and no repository-global
mutable scratch state. The product jobs (below) additionally install their
pinned package dependencies. The nightly schedule opts into the public-TLS e2e
cases, the extended fuzz campaign, and the vendored-dependency advisory scan, and
retains the live-network interoperability result as a build artifact.

Every `stable` surface in the [capability matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md)) names at
least one gate the workflow runs; `tools/capability_matrix.py --check` enforces
that. Mandatory optimizer/IR gates for the five required Ara 1.0 compile-time
items are owned by [OLA-474](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-474.md)), listed in the
[compile-time baseline](/docs/design/compile-time-baseline)), and run as
`zig build test-optimizer` ([OLA-735](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-735.md))): a
pass-on/off differential matrix, refusal IR shapes, and proof shapes against
committed caps. The differential, refusal, and positive-proof halves are all
active (OLA-953, OLA-954, and the OLA-474 CFG/format proofs).

The job matrix below is what the workflow *defines*, not what the mainline
currently *observes*: `ci.yml` triggers only on `master` push/PR plus a nightly
schedule, work lands on `compiler-rewrite`, and every `master` job currently
fails before executing a step (an account/runner condition, not a repo bug).
Until [OLA-1735](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/open/OLA-1735.md)) lands there is no green hosted
CI run to cite, so treat every "runs in CI" claim on this page and in the
[release gates dashboard](/docs/design/release-gates)) as unverified, and never close a gate
on an assumed CI pass.

| Job | Runner | Gates |
|---|---|---|
| `linux` | `ubuntu-24.04` | `zig build check`; `zig build test-format`; `capability_matrix.py --check`; `zig build test-version`; `zig build test-release`; `zig build test-abi-oracle`; `zig build test-case-inventory`; `zig build test-sections`; `check_issue_hygiene.py`; `doc_link_check.py`; `test-doc-sync`; `check_third_party_notices.py`; `zig build test-unit`, `test-snapshots`, `test-native`, `test-pending`, `test-lsp`, `test-lsp-native`, `test-fuzz-targets`, `test-fuzz`, `test-fuzz-shim`, `test-profiles`, `test-repro`, `test-baselines`, `test-optimizer`, `test-perf`, `test-permissiveness`, `test-legacy-package`, `test-workflow-pins`, `test-vuln-inventory`, `test-e2e` |
| `macos` | `macos-14` | same gates with `-Dllvm-prefix=/opt/homebrew/opt/llvm@20` |
| `linux-sanitizers` / `macos-sanitizers` | Tier 1 | `zig build test-sanitizers` — ASan/UBSan/TSan reproducers plus stabilized OLA-736 stress |
| `dap-linux` | `ubuntu-24.04` | `zig build test-dap` (OLA-465 / OLA-965): Phase A–H covering initialize, Debug locals, ReleaseSafe line tables, conditional/function breakpoints, exceptionInfo, ownership scope under Debug **and** ReleaseSafe, the desugared stepping matrix, and aggregate DWARF types; requires `gdb`, **experimental** / `continue-on-error` |
| `dap-macos` | `macos-14` | `zig build test-dap` against `lldb-dap`; **experimental**, requires Xcode/`lldb-dap`, `continue-on-error` |
| `site` | `ubuntu-24.04` | `bun install --frozen-lockfile`; `bun run check`; `bun run build` (OLA-737) |
| `tree-sitter` | `ubuntu-24.04` | `tree-sitter generate` (committed parser must match); `tree-sitter test`; query compilation (OLA-737) |
| `editors` | `ubuntu-24.04` | `npm run compile` (VS Code, `tsc`); `cargo build --locked --release --target wasm32-wasip2` (Zed LSP); manifest/Toml parse; `tools/zed_extension_check.py` (`test-zed-extension`, OLA-863) |
| `tsan-stress` | `ubuntu-24.04`, nightly | `zig build test-sanitizers-stress` — OLA-736 TSan stress of OLA-457 trusted handoff paths |
| `fuzz-long` | `ubuntu-24.04`, nightly | `test-fuzz-targets -Dfuzz-iterations=5000`; coverage-guided `test-fuzz-targets --fuzz=200000` (OLA-732 shim); a widened compiler-CLI corpus; the grown corpus/crashes are uploaded |
| `vuln-scan` | `ubuntu-24.04`, nightly | `tools/vuln_scan.py --online` — OSV advisories by vendored commit, uploaded with the inventory |
| `perf-long` | `ubuntu-24.04`, nightly | `zig build test-compile-latency` — the warm/cold cache-reuse ratio gate, whose cold half is minutes on C-heavy leaves |

## Gates

Required on every PR, on Linux and macOS unless noted:

- `zig build check` — compile the compiler, language server, DAP adapter, and
  `araba-fuzz` without installing.
- Repository checkers: `tools/capability_matrix.py --check`,
  `tools/check_issue_hygiene.py`,
  `tools/doc_link_check.py`, `tools/check_third_party_notices.py`,
  `tools/version_check.py` (single-source release identity and diagnostic-code
  uniqueness), and `tools/release.py check` (release metadata, SBOM, and
  checksum tooling). The notices checker runs in its CI mode (no checkout
  required); a reviewer adapting ZLS-derived code materializes the pin with
  `tools/fetch_zls_reference.sh` and runs
  `tools/check_third_party_notices.py --require-checkout`, which fails on a
  missing, revision-less, or drifted checkout (OLA-667).
- `zig build test-legacy-package` (OLA-739) — the removed package/build text
  gate. `tools/legacy_package_scan.py` rejects `araba.pkg`, `araba.workspace`, {/* legacy-package-scan: allowed */}
  `ara.toml`, and the legacy brace manifest shape in user-facing docs, with {/* legacy-package-scan: allowed */}
  per-file/per-fence allowlisting for historical and issue records. It does not
  scan language syntax; the final-syntax parser rejects that directly.
- `zig build test-workflow-pins` (OLA-455) — `tools/check_workflow_pins.py`
  requires every `uses:` reference under `.github/workflows/**` to name a full
  40-hex commit SHA (a local `./` action or a digest-pinned `docker://` image is
  exempt). A mutable tag or branch is not an immutable build input, so a
  retargeted action fails the gate. This also covers `release.yml`, whose
  artifact/cosign/provenance actions were still on floating tags until this
  gate was added.
- Release dry-run (OLA-796) — `release.yml` accepts `workflow_dispatch` with
  `mode=dry-run` to build Tier 1 artifacts, keylessly sign and attest, then
  verify with `cosign verify-blob` and
  `python3 tools/release.py verify-release --require-signatures --require-attestation`
  without the protected `release` environment and without publishing. Per-job
  OIDC/attestation permissions are least-privilege (documented in
  [Release Process](/docs/design/release-process))). `tools/release.py check`
  (`zig build test-release`) fails if that dry-run job regresses. Tag pushes and
  `mode=publish` keep the protected publish path.
- Toolchain version artifact (OLA-455) — `tools/record_toolchain_versions.py`
  writes `toolchain-versions.json` (Zig, Clang, LLVM) on every Linux/macOS
  required job and uploads it as `toolchain-versions-linux` /
  `toolchain-versions-macos`, so a wrong-library failure has an artifact rather
  than only a job-log line.
- `zig build test-doc-sync` (OLA-963) — the documentation sync gate
  (`tools/doc_sync/doc_sync.py`). It requires every `capabilities.json` surface
  and every tracked RFC to name a real `docs/` page and section, requires every
  lexer keyword and declaration attribute to be listed in the
  [surface inventory](/docs/language-reference/surface)), and compares the generated
  [diagnostics reference](/docs/language-reference/diagnostics)) with the compiler's
  stable `Code` registry. A language-visible change without a same-series docs
  update fails here; see [Documentation Sync](/docs/design/doc-sync)). The same gate also
  validates every [release-gate dashboard](/docs/design/release-gates)) row against the
  `linear/` registry, so a `met`/`in progress` claim cannot contradict its
  tracking issues (OLA-1736).
- `zig build test-format` — repository-wide formatter check and linter gate
  (OLA-733). `tools/format_gate.py` runs `araba fmt --check` and `araba lint`
  over every authored `.ara` source; an unformatted change, or a source the
  linter cannot accept, fails. Fix a failure with
  `python3 tools/format_gate.py --write` (or `araba fmt <file>`) and commit the
  result; never hand-edit to satisfy the formatter. Linter *warnings* are the
  RFC 0012 `unchecked` → `raw` migration signal (OLA-398/OLA-445) and are
  reported, not gated.
- `zig build test-abi-oracle` — paired cross-target C/Ara layout oracle
  (OLA-451).
- `zig build test-case-inventory` and `zig build test-case-gate` — the gate for
  `build.zig`'s own registered e2e cases (OLA-1815). Four registered cases sat
  red without anything noticing, because `zig build check` compiles the *Zig
  compiler* and structurally cannot see an Ara-level defect.
  `tools/case_gate.py` enumerates the case tables out of `build.zig` itself
  (it carries no list of its own, so a case added to the build is covered
  automatically) and reports five distinct outcomes:

  | Exit | Class | Meaning |
  | --- | --- | --- |
  | `0` | green | every registered case compiled, ran, and returned its declared exit code |
  | `1` | `RED CASE` | a registered case does not compile, or compiles and returns the wrong exit code — a **repository defect** (the table and the tree disagree), not a test result, and deliberately distinct from `3` |
  | `2` | usage | no `araba` binary, or a `--filter` that matches nothing |
  | `3` | `EXIT INTEGRITY` | `build.zig` is not what the gate reads: an unrecognized case table, an entry the parser cannot read, a field it does not verify, a source the tree does not contain. Reported before anything is compiled |
  | `4` | `EXIT SELF TEST` | `--self-test` did not prove a named class fires |
  | `5` | `HARNESS FAULT` | the case was **never measured**: a *dependency's* `build.ara` configure step faulted, so the case's own source was never handed to the compiler. A defect in the configure path, not in the case (OLA-1933) |

  The exit-code half is the point: a fixture that builds and then answers wrongly
  produces no diagnostic, so "does it compile" is the wrong question. The
  toolchain-free half (`--inventory`) is its own step and a dependency of
  `test-e2e`, so `test-e2e` cannot be green against a case table the gate cannot
  read, and a drifted table is reported as `MISSING SOURCE` rather than as
  whichever case happened to fail first. (Zig's `dependOn` is a success
  dependency, not a sequencing one: the other e2e steps still run in parallel.)
  It also runs on a tree whose `araba` will not build at all — a check that only
  ran once the thing it guards was already broken would not be a check.
  `--self-test` proves every named class fires and is wired as a dependency of
  both halves, because a loss check that quietly stops detecting its class looks
  exactly like coverage.
  `python3 tools/case_gate.py --scan` additionally reports the `@ptrFromInt`
  single-item-pointer residue across `std/`, `packages/`, `runtime/`, `tests/`,
  and `examples/` (it reports sites; it never rewrites them).
- `zig build test-sections` — per-function/data sections must let the linker
  drop a dead non-`internal` function on ELF/COFF (OLA-712). It was part of the
  aggregate `test` step but absent from the required matrix until OLA-455
  closed the gap.
- `zig build test-unit`, `test-snapshots`, `test-native`, `test-pending`,
  `test-lsp`, `test-lsp-native`, `test-e2e` (hermetic: `-Dlive-net=false` on
  push/PR).
- Batch/query shadow parity (OLA-968, RFC 0017 slice 1) — the resolution query
  path is keyed by `ContainerId`/`DefId`/`ImportId` and must agree with the
  batch resolver and the coherence pass. `tests` inside `test-unit` enforce
  this: `header_index`'s impl enumeration must equal the batch nested-loop
  order, and `resolution_queries.verifyParity` compares every module graph,
  import binding, declaration header, resolved name, visible declaration, and
  impl contract/target against the batch result, including order-independent
  determinism and the demand-plan (`planAnalysis`) body/C-module split.
  Registered positive/negative coherence fixtures
  (`tests/bootstrap/ola968_sibling_coherence`,
  `tests/compile_fail/ola968_sibling_duplicate`) keep sibling-module impl
  attachment and A3011 rejection identical under the header index.
  `araba --explain-loading` reports the same comparison
  (`shadow parity: checked=N mismatches=0`) plus the demand plan for a real
  compile. `araba --explain-invalidation` (OLA-960) seeds semantic module
  fingerprints and reports the red-green dependent cone for a simulated
  root-module edit. A divergence is a test failure, never a silently accepted
  difference.
- `zig build test-fuzz-targets` — replay the committed parser corpus and run a
  bounded mutation campaign (`tests/fuzz/README.md`), including the
  package-archive target over the vendored libarchive extractor
  (`test-fuzz-archive`, whose sibling `araba-fuzz-archive` driver keeps the
  default build free of the C library); `zig build test-fuzz` separately runs
  the compiler-CLI crash-regression corpus.
- `zig build test-profiles` — the OLA-453 profile contract end to end, including
  the rejected combinations.
- `zig build test-repro` — double-compile IR/HIR/MIR equality, absolute-path
  variation, sequential and concurrent diagnostic ordering, binary determinism.
- `zig build test-baselines` — profile identity, IR shape, and cross-target code
  size against `tests/baselines/baselines.json` (see its README for the
  tolerance and update procedure).
- `zig build test-optimizer` — the OLA-474 optimizer gate (OLA-735): each pass
  individually enabled/disabled with identical observable behavior (including
  checked traps and resource cleanup), refusal IR shapes that must survive, and
  proof shapes against committed caps (`tests/optimizer/README.md`).
- `zig build test-perf` — the OLA-964 optimizer/performance regression gate:
  code size, IR check counts, pass counters, fact totals, and compile/runtime
  ceilings from `--perf-report=json` (`tests/perf/README.md`). Thresholds
  tighten only; CI uploads `tests/perf/last-report.json`.
- `zig build test-permissiveness` — the OLA-967 permissiveness metric:
  conservative false-positive rejections on the annotated corpus in
  `tests/permissiveness/` (`tools/permissiveness_gate.py`). The committed
  false-positive total may only drop; regressions fail CI. JSON diagnostics
  carry a `permissiveness` block (`analysis_gap`, `fixing_issues`,
  `repair_locality`). CI uploads `tests/permissiveness/last-report.json`.
- `zig build test-notices` — the third-party provenance/license audit
  (OLA-506).
- `zig build test-vuln-inventory` (OLA-738) — inventories the vendored C trees
  from `std/vendor/*/VENDORED_VERSION` and self-tests the advisory matcher
  against a synthetic vulnerable/fixed pair. Offline and hermetic; the scheduled
  `vuln-scan` job runs `tools/vuln_scan.py --online` for the OSV lookup. The
  committed offline snapshot is `tools/advisories/vendored_c.json`.
- `zig build test-tier0-c` (OLA-612) — verifies `third-party-tier0.json` against
  every vendored pin, `araba.aon`/`build.ara` importers, retired façades, tree
  hashes, and the CycloneDX SBOM enumeration.
- `zig build test-sanitizers` (dedicated jobs) — ASan heap-buffer-overflow in
  Ara-generated code, a TSan data race in an Ara function, UBSan coverage for
  Ara-generated signed overflow / division by zero / invalid shift /
  out-of-bounds (OLA-711) plus a signed-overflow C dependency, and the
  stabilized OLA-736 TSan stress fixtures for OLA-457 trusted handoff paths
  (`Mutex(T)`, move-only queues, cancellation, `localAsync`, trusted FFI
  wrappers). A combination the toolchain cannot instrument is reported
  explicitly, never silently skipped. The scheduled `tsan-stress` job runs
  `zig build test-sanitizers-stress` (extra stress rounds).

## Product builds (OLA-737)

Three required jobs cover the shipped surfaces outside the compiler; each names
a gate in [`capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)):

- **`site`** (`test-site`) — `bun install --frozen-lockfile` is the only network
  step; the theme fonts are locally-installed Fontsource packages, so
  `bun run check` (Astro/TypeScript + content/link diagnostics) and
  `bun run build` (the static export, including `llms.txt`) run offline. A broken
  docs page fails the job.
- **`tree-sitter`** (`test-tree-sitter`) — regenerates `src/parser.c` with the
  pinned CLI and requires it to match the committed tree, runs the grammar corpus
  (including enum/struct/union/trait `const` containers), and compiles every
  editor query against a final-syntax fixture. The Zed query copies must match
  `editors/tree-sitter-araba/queries/`.
- **`editors`** (`test-editors`, `test-zed-extension`) — type-checks/compiles the
  VS Code extension with `tsc`, builds the Zed LSP extension for `wasm32-wasip2`
  with a locked Cargo graph, validates the editor manifests, and checks the Zed
  language extension's committed grammar reference
  (`tools/zed_extension_check.py`): the committed `[grammars.araba].repository`
  must be the public publish URL, never a machine-local `file://` path, and a
  concrete `rev` must match the `tree-sitter-araba` branch when it is available.
  The Zed *language* extension itself cannot be built offline (Zed compiles
  language extensions in-process); the accepted substitute is the documented
  local dev flow — `./editors/zed/install-dev.sh` rewrites the grammar to the
  in-tree checkout via `file://`, then **zed: install dev extension** →
  `editors/zed` — and its tree-sitter queries are gated by the `tree-sitter` job.

Bun, Node, and the Rust toolchain are pinned; Bun/npm/Cargo caches are keyed on
their lockfiles. Product jobs run on Linux because the artifacts are
platform-independent.

## Toolchain

Toolchain pins match the Cloud/AGENTS snapshot: **Zig 0.16.0**, **LLVM 20**,
**clang**. `actions/checkout` is pinned to the v4.2.2
commit; both Zig tarballs are verified against their published SHA-256 before
extraction; the workflow declares `permissions: contents: read`. The per-surface
gate list, including gates that only run locally, is the
[capability matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md)); the release-gate status is the
[release gates dashboard](/docs/design/release-gates)).

## Windows

**Windows** hosted programs cross-compile from Linux/macOS with
`araba --target=x86_64-windows-gnu`. CI **compile-only** smokes
(`tests/windows/hello.ara`) assert a PE32+ image; they are **not executed** (no
wine / no Windows runner). The hosted app smoke remains parked behind
`-Dwindows-app-smoke=true`: the historical MinGW `mkdir` arity conflict is fixed
(OLA-824), but MinGW `stdlib.h` pointer macros (`_environ`, `_pgmptr`, …) still
project into integer shim accessors and fail the hosted C compile (OLA-694
residual). Known gaps vs POSIX `hosted.c`: syslog maps to `OutputDebugString`;
signals are console ctrl handlers (`SIGINT`/`SIGTERM` only); sockets are tagged
`SOCKET` values rather than CRT fds. TLS and a native Windows CI runner remain
follow-ups.

## Linux aarch64 (qemu-user)

OLA-694 promotes `aarch64-linux-gnu` to tier 2 / preview with emulated
execution. The Linux CI job installs `qemu-user-static` and
`libc6-dev-arm64-cross`; `zig build test-aarch64` (also pulled into `test-e2e`
on Linux hosts) cross-compiles a hosted hello and `tests/abi_oracle`, then runs
them under `qemu-aarch64-static -L /usr/aarch64-linux-gnu`. There is no native
arm64 runner yet; platform packages stay off on that target.

## Fuzzing and reliability follow-ups

Coverage-guided `--fuzz` mode runs on the pinned Zig 0.16.0 through
`tools/fuzz_runner/test_runner_shim.zig` ([OLA-732](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-732.md))):
a verbatim copy of the stock server-mode test runner with the single
`writeErrorReturnTrace` fix the toolchain lacks, verified against the installed
runner by the required `test-fuzz-shim` step (also depended on by `test-fuzz`).
The committed corpus and the
deterministic mutation campaign remain the enforced PR gates; the scheduled
`fuzz-long` job additionally drives 200k coverage-guided iterations over the
same hooks and uploads the grown corpus and any crash. The generic
substitution/clone fuzz seam landed under
[OLA-1401](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-1401.md)). Remaining reliability follow-ups
are tracked in
[OLA-734](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-734.md))/[OLA-921](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-921.md))
and OLA-736 (`test-sanitizers` / scheduled `test-sanitizers-stress`); the OLA-474 optimizer gate is `test-optimizer` (OLA-735, landed);
the vendored-dependency advisory scan is `tools/vuln_scan.py`
([OLA-738](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-738.md))); the zlib advisories it found were
cleared by the v1.3.2 bump ([OLA-920](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-920.md))); the Zed
language-extension grammar-reference gate is
`test-zed-extension` ([OLA-863](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-863.md))).
