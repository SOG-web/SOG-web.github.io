---
title: E2E Fixture Consolidation
description: How positive e2e fixtures are merged into multi-assert suites and batched through a positive-run manifest.
sidebar:
  label: E2E Fixture Consolidation
  icon: layers
  order: 44
---

**Status:** landed (OLA-1601, closed). This note records the method so new fixtures follow it.

The e2e positive table in `build.zig` (`positive_cases`) is the source of truth
for compile-and-run contracts. Historically each entry was one bootstrap source
and one build-graph compile+exec pair. That scales poorly: hundreds of cold
`araba` processes, many of which re-resolve `std` and packages.

## Two consolidation tools

### 1. Multi-assert suites (fewer files, fewer compiles)

Closely related exit-42 programs that share a family and need no unique compile
flags are merged into one source. Each former `main` becomes a section helper
that returns `0` on success or a distinct non-zero code on failure. The suite
`main` runs every section and returns `42` only when all pass.

Coverage rule: every former assert must still execute. Distinct failure codes
preserve diagnosability without keeping a separate binary per contract.

### 2. Positive-run manifest (fewer build-graph nodes)

Following the compile-fail batch, eligible positive cases are
serialized into a generated TSV manifest and driven by one
`araba test --positive-run-manifest` step (`test-e2e-positive-run`). The
harness compiles and runs each case with bounded parallelism and asserts:

- expected process exit code
- runtime stderr substrings (when declared)
- compiler stderr substrings (when declared)
- compile args (`--fast`, `--freestanding`, …) and `--frozen`

`host_os`-gated fixtures and cases with extra custom wiring in `build.zig`
(piped IO, panic scripts, `build.ara` steps, hosted CLI) stay on `CaseRunner`
or their dedicated steps.

## What must not change

- Assertion strength (exit codes, stderr contracts, flags)
- Final syntax only; no legacy parsers or rewriters
- `compiler_ara/**` is out of scope for this consolidation

## Related

- [Developer tools](/docs/guide/developer-tools) — the `zig build test-*` steps
- The compile-fail suite uses the same manifest-driven batching. Package configure
  cache races under parallel compiles are a known caveat that manifest
  parallelism inherits until fixed.

## Landed counts

The table is the snapshot taken when the work landed. `positive_cases` has since grown to 370 registrations (5 of them `host_os`-gated) as new fixtures were added, so treat the figures below as the effect of the consolidation, not as current totals.

| Metric | Before | After |
| --- | --- | --- |
| `positive_cases` registrations | 285 | 250 |
| Host-agnostic cases in one batch step | 0 (N CaseRunner nodes) | 245 via `--positive-run-manifest` |
| `host_os` CaseRunner nodes | (included above) | 5 |
| Multi-assert suite sources | 0 | 13 (from 48 former files) |
