---
title: Design notes
description: Contributor-facing notes on how Ara's compiler, standard library, and release process are designed, grouped by area.
sidebar:
  label: Overview
---

These notes are for people who work on Ara itself: compiler and standard-library contributors, release engineers, and anyone who wants to know why a rule exists. If you want to write Ara programs, start with the [guide](/docs/guide) or the [language reference](/docs/language-reference) instead.

Each note records a design as it stands today. Many start with a **Status** line (shipped, partial, deferred, or placeholder) and the issue that tracks the work. A note is not a promise: the [feature status](/docs/status) page is the authority on what is stable, and an accepted [RFC](https://github.com/SOG-web/araba/tree/compiler-rewrite/rfcs) is the authority on the language itself. When a note and the compiler disagree, the compiler wins and the note needs fixing.

Read them in any order. Notes link to each other where they depend on one another.

## Decisions

- [Design decisions](/docs/design/open-decisions): The language and library design decisions that are settled, and the questions still open, each with the issue that tracks it.

## Language and safety

- [Resource View Escape Analysis](/docs/design/resource-view-escape): Design and implementation of the local resource-view escape check (A3029).
- [Local Resource-View Safety](/docs/design/local-resource-view-safety): Superseded exploratory note — see RFC 0012 Stage 2 for drop/move-while-view-live.
- [Sync & Atomics](/docs/design/sync-atomics): std.sync / std.atomic — C11 atomics and OS mutexes after thread-backed tasks.
- [Fn trait objects](/docs/design/fn-trait-objects): How type-erased callables work now that tuple packs exist, and what is still not a dyn Fn.
- [Inline assembly operands](/docs/design/inline-asm): GCC-style extended asm syntax for Ara (OLA-429 / OLA-387).
- [Source Location Builtin (`@src`)](/docs/design/src-location): Compile-time file/line/column via `@src()` for tests and diagnostics.
- [String Capabilities](/docs/design/string-capabilities): Status, roadmap, and capabilities for strings, sentinel slices, UTF-8 text, and formatting.
- [Unicode grapheme clusters and terminal width](/docs/design/unicode-graphemes): How std.text segments user-perceived characters and measures terminal display width.
- [Regular Expressions (Design)](/docs/design/regexp): std.text.regexp — PCRE2 via direct .h binding; subset-engine option recorded.
- [Formatting and Structured Logging (Design)](/docs/design/logging): One comptime template whose destination selects the sink, reflection-derived rendering, typed log records, and injection-safe sinks.
- [Compiler Extensibility — Research Plan](/docs/design/compiler-extensibility): An exploratory program on user-defined compiler effects, a compiler plugin host, user-declared optimizer licenses, and the other extension points Ara's effects, provenance, comptime, and identity machinery make possible — with the guardrails any such system must respect.

## Compiler, backend, and tooling

- [Compile-Time & Optimizer Baseline](/docs/design/compile-time-baseline): Ara 1.0 required compile-time evaluation and typed-MIR optimization baseline (OLA-474, OLA-462).
- [Code-generation profiles](/docs/design/profiles): The four build profiles (debug, release-safe, release-fast, release-small) and the axes each one sets.
- [Debugging and runtime observability](/docs/design/debugging): The contract between the compiler, the debug adapter, and the runtime for debugging Ara programs.
- [Exporting C Symbols](/docs/design/c-export): Design and implementation of export(.c) for exporting Araba functions and variadics to C.
- [C-standard / libc boundary](/docs/design/c-standard-boundary): Which araba_runtime entry points stay C, which become syscalls/headers, and which platform package owns each (POSIX and Windows).
- [Native Plugins](/docs/design/native-plugins): Design space for Ara native plugins — shared-library artifacts, typed plugin ABIs, host capability tables, and ergonomic loading.

## Standard library and platforms

- [Stdlib Internals & Raw-Pointer Idioms](/docs/design/stdlib-internals): Implementation patterns behind the standard library's raw pointers and trust claims — why empty collections point at address 1 and other low-level idioms.
- [Platform packages](/docs/design/platform-packages): Layout and naming for win32 / macos / linux / posix packages (OLA-116).
- [Freestanding and Wasm std profile](/docs/design/freestanding): How to build Ara without a hosted OS, and which parts of std are available there.
- [Signals](/docs/design/signals): How std.os.signal catches POSIX signals safely, what Windows supports, and the design rule that keeps handlers async-signal-safe.
- [Crypto backends](/docs/design/crypto-primitives): Which standard-library crypto primitives are pure Ara and which still call vendored C, with the tests that pin them.
- [Compression and archive layout](/docs/design/archive-compress): Which compression codecs and archive formats the standard library provides, and which parts are Ara versus vendored C.
- [Tier-0 C retention](/docs/design/tier0-c): Pin, audit, bump, and SBOM policy for the C libraries Ara intentionally keeps.

## Quality, release, and compatibility

- [Continuous Integration](/docs/design/ci): Linux/macOS CI gates for the Araba bootstrap compiler and the release-gate dashboard (OLA-28, OLA-455).
- [E2E Fixture Consolidation](/docs/design/e2e-fixture-consolidation): How positive e2e fixtures are merged into multi-assert suites and batched through a positive-run manifest.
- [Documentation Sync Gate](/docs/design/doc-sync): How language-visible changes are kept in sync with docs — the doc-sync gate, the declaration ledger, and the reviewer checklist (OLA-963).
- [Release Gates & Known Limitations](/docs/design/release-gates): The Ara 1.0 release-gate dashboard and known limitations, linked to the authoritative capability and target matrices.
- [Release Process](/docs/design/release-process): How Ara release artifacts are built, verified, checksummed, signed, attested, and published immutably.
- [Compatibility & Editions](/docs/design/compatibility): The accepted Ara source, schema, protocol, and ABI compatibility contract, and how each change is signalled.
- [Registry Trust Model](/docs/design/registry-trust): The threat model, selection semantics, and trust/operations requirements for Ara registry dependencies — the local content-hash contract plus the remote-registry requirements that must be specified before a public registry launches.
