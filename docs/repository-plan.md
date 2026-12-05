---
title: Repository architecture
description: How the Ara compiler repository is laid out, how the compiler phases depend on each other, and what evidence each area needs before it counts as done.
sidebar:
  label: Repository Architecture
  icon: folder-tree
  order: 18
---

## Who this is for

This page is for people changing the compiler, standard library, or tooling. It shows where code lives, which phase may depend on which, and what evidence each area needs. If you only write Ara programs, start at the [guide](/docs/guide) instead.

The Zig stage-0 compiler implements the language today. The Ara-written compiler (`compiler_ara/`) is in progress. A component being present does not make it stable for every target or profile: public support follows the capability and release gates on the [feature status](/docs/status) page. The keyword and attribute list is checked mechanically in the [surface inventory](/docs/language-reference/surface). Accepted RFCs are in the [`rfcs/` directory](https://github.com/SOG-web/araba/tree/compiler-rewrite/rfcs).

---

## Repository layout

<FileTree tree={`compiler/
  lexer/
  parser/
  ast/
  sir/
  resolver/
  sema/
  types/
  hir/
  mir/
  comptime/
  target/
  package/
  c_frontend/
  backend_llvm/
  driver/
  session/
compiler_ara/      # Ara-written compiler frontend and backend work
std/
  src/
  vendor/
runtime/           # hosted startup, async, platform, panic, and allocator shims
tools/             # language server, formatter, debugger, package/build tools
tests/
  unit/
  bootstrap/
  compile_fail/
  pending/
  snapshots/
  e2e/
site/              # docs site (Bun + Blume)`} />

`compiler/root.zig` is the stage-0 module root. The compiler is intentionally
split by semantic phase rather than collected into one frontend package.

---

## Compiler and graph architecture

```text
araba.aon + araba.lock
        │
        ▼
ResolvedWorkspace ──► optional build.ara ──► verified typed BuildGraph
        │                                      │
        ├──────────── package identities ──────┤
        ▼                                      ▼
source graph → lexer → parser → ordered container AST/SIR → resolver → sema/types
                                                    │
                                                    ▼
                                              verified HIR
                                                    │
                                       comptime ◄───┼───► cache
                                                    ▼
                                              verified MIR
                                                    │
                                                    ▼
                                       backend contract → LLVM → object/link
```

Three connected graphs have distinct responsibilities:

1. **Package graph** — statically parsed from `araba.aon`, resolved and locked
   before package build code runs.
2. **Build graph** — configured by optional `build.ara` using read-only resolved
   package identities and finalized by the trusted runner.
3. **Module graph** — built per artifact from package modules, generated modules,
   native imports, and dependency exports.

Stable IDs—not path spelling, member spelling, generated symbols, or flattened declaration buckets—identify packages, dependencies, modules, containers, definitions, types, implementations, generic instantiations, artifacts, and steps. In particular, semantic overlays key from `ModuleId`, `ContainerId`, and ordered-member `DefId`; syntax-owned AST/SIR remains immutable. Compiler, CLI, LSP, publisher, and cache must consume the same identities.

Verified MIR also carries the RFC 0016 provenance/ownership **fact overlay**
(OLA-951): a typed, canonical, address-free fact set computed once from the
RFC 0012 summaries, the exclusive/shared view model, checked-pointer ABI
layout, and the intra-procedural escape/mutation graph; checked by the MIR
verifier; and lowered deterministically to LLVM attributes and
`!alias.scope`/`!noalias`/`!invariant.load` metadata. `FactSet.encode`/`decode`
is the stable cache payload OLA-960 must persist (no parallel schema). Facts are
a semantic overlay on MIR, not a change to AST/SIR or to program behavior, and
each later optimizer pass (OLA-952–954) consumes this one fact set instead of
re-deriving a weaker analysis.

### RFC 0017 staging: resolution is the first query slice

[RFC 0017](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0017-incremental-query-compiler.mdx) turns that pipeline
into a demand-driven query engine. **Slice 1 — OLA-968 — is resolution-scoped
and lands behind shadow mode**: `compiler/session/query_engine.zig` provides
query identity, a memo table, dependency edges, red-green invalidation,
cooperative cancellation, and deterministic diagnostics; `compiler/sema/resolve/header_index.zig`
extracts cheap declaration **headers** (signatures, trait/interface and impl
targets, declared attributes/effects) and builds a global **coherence index**
without type-checking bodies; `compiler/session/resolution_queries.zig` exposes
`moduleGraph`, `importBinding`, `declHeader`, `resolveName`, `visibleDecls`,
`implLookup`, and `materializeBody`. `sema.materializeContractImpls` enumerates
its impl set through that index, so the coherence pass and the query path share
one source of truth.

The batch resolver still runs the compilation; the query path is compared
against it (`--explain-loading`, `verifyParity`). OLA-960's next foundational
slice adds semantic input fingerprints and `--explain-invalidation` on the same
engine so a changed module marks only its dependent cone red. Splitting headers
from bodies is what makes later lazy loading sound: coherence stays complete
over reachable modules even when no body is materialized. Demand-driven module loading
(OLA-633) is landed in the package loader on top of this slice; the persistent
store (OLA-454), HIR/MIR/backend queries, and LSP embedding (OLA-962) remain
later slices.

---

## Package and build contract

Ara 1.0 uses:

- `araba.aon` for package/workspace identity, dependencies, features, declared
  inputs, publication policy, and build authority;
- optional `build.ara` for typed artifacts and lazy build steps over an already
  resolved workspace;
- generated `araba.lock` for immutable resolution and content integrity.

A conventional package requires no `build.ara`. Custom build code declares work;
it does not directly perform undeclared filesystem, process, environment, or
network operations while configuring the graph. Every relevant input, tool,
permission, target, profile, and generated output must participate in validation
and cache identity.

---

## Dependency rules

- Parser and syntax layers do not depend on semantic analysis or LLVM.
- Resolution produces canonical module/symbol identity before type checking.
- Sema owns checked language meaning; backends do not repair invalid programs.
- HIR and MIR are verified before downstream transformation or emission.
- Comptime executes typed MIR under deterministic resource and authority limits.
- Ara-specific safety optimization happens on verified MIR; incomplete proof
  keeps the original checked operation.
- Clang is the C ABI/declaration oracle, not an alternate source of Ara semantics.
- The target-neutral backend contract keeps LLVM-specific types behind
  `backend_llvm`; the RFC 0018 baseline tier registers behind the same contract
  in `compiler/backend/baseline.zig`, implements a native x86-64 Mach-O emitter
  in `compiler/backend/x86_64/`, and consumes the same typed MIR. The
  profile→tier mapping is declared per RFC 0018 but stays opt-in until
  `test-backend-parity --require-baseline` is green; a construct the baseline
  emitter does not lower fails with `A5010`.
- Runtime and standard-library internals obey the same ownership and `trust`
  contracts as application code.

---

## Validation ownership

| Area                   | Required evidence                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Lexer/parser/AST/SIR   | Token and precedence tests, malformed-input recovery, stable spans, snapshots, fuzzing                            |
| Resolver/package graph | Cycles, visibility, canonical IDs, locked resolution, feature/target selection, integrity failures                |
| Sema/types/HIR         | Positive and compile-fail semantics, verifier checks, stable diagnostic codes/spans, generic/coherence identity   |
| MIR/comptime           | Control-flow and drop verification, runtime/comptime equivalence, deterministic limits, declared-input tracking   |
| Optimization           | Semantic differential tests, focused IR-shape gates, refusal cases, target/profile correctness                    |
| Ergonomics/permissiveness | Annotated false-positive corpus, JSON `permissiveness` metadata, `test-permissiveness` trend gate (OLA-967)   |
| C frontend/ABI         | Clang comparison, layout/calling convention/variadic coverage, cross-target diagnostics                           |
| Backend/linker         | Calling conventions, object emission, host/foreign linking, debug metadata, reproducibility                       |
| Runtime/std            | Allocation-failure paths, leak/drop checks, cancellation, queue ownership, sanitizers, platform capability tests  |
| Build/package/cache    | Graph finalization, sandbox authority, reproducible/offline builds, invalidation explanations, publication safety |
| LSP/DAP/formatter      | Protocol tests, semantic navigation/refactoring, watched-graph invalidation, source/ownership presentation        |
| Release                | Full mandatory CI matrix, fuzz/sanitizer health, signed checksums, capability tables, clean source bootstrap      |

The normal progression is `zig build check` for a fast stage-0 compile, focused unit/snapshot/e2e/LSP/DAP targets, and finally the complete release matrix. The repository source migration is complete and the complete suite is mandatory again; CI names every mandatory gate, and local source presence or a passing demonstration is not completion evidence.

---

## Self-hosting boundary

The Ara compiler follows the same phase contracts as stage 0. Self-hosting is
accepted only when:

```text
araba0 (Zig) → araba1 (Ara) → araba2 (Ara)
```

The generated compilers pass the shared conformance suite, produce equivalent
canonical HIR/MIR after normalization, and agree on diagnostics, C ABI behavior,
and observable program behavior. Zig stage 0 remains maintained as a reproducible
trust root even after ordinary Ara distributions no longer require Zig.

---

## Production direction

The remaining 1.0 work is trust and usefulness rather than syntax conversion: ordered containers and stable identity, checked provenance, native text, `Send`/`Sync` task boundaries, evented I/O, deterministic comptime, proof-backed optimization, incremental builds, target tiers, semantic tooling, release security, package/build unification, and substantial maintained applications. The repository corpus (compiler, stdlib, runtime, packages, self-host sources, tools, tests, docs) already uses the committed final syntax and CI rejects active legacy source; the cutover closes fully with `araba0 → araba1 → araba2` equivalence (OLA-463). See the [feature status](/docs/status), [capability matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md), and [release gates](/docs/design/release-gates) for current status.
