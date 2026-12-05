---
title: "Compiler Extensibility — Research Plan"
description: "An exploratory program on user-defined compiler effects, a compiler plugin host, user-declared optimizer licenses, and the other extension points Ara's effects, provenance, comptime, and identity machinery make possible — with the guardrails any such system must respect."
sidebar:
  label: "Compiler Extensibility"
  icon: compass
---

This is a **research plan**, not a committed design. Nothing here is promised
for a release; the goal is to pick a direction with evidence, then promote the
accepted pieces to an RFC. It exists because Ara's differentiators — checked
effects, provenance, comptime reflection, and stable semantic identity — create
extension points that Zig, C, C++, and Rust do not have, and it is worth knowing
which of them are worth building before the architecture hardens.

Related: [Effects and Capabilities](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0019-effects-and-capabilities.mdx)) (RFC 0019),
[Compiler Architecture 2.0](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0020-compiler-architecture-2.mdx)), [Native Plugins](/docs/design/native-plugins)),
[Runtime-Checked Exclusivity](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0021-runtime-checked-exclusivity.mdx)) (RFC 0021), and the
[Formatting & Structured Logging](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0022-formatting-and-logging.mdx)) program (RFC 0022).

## Why research this now

The compiler is becoming fact-driven: provenance and ownership become optimizer
facts (RFC 0016), resolution becomes a query engine (RFC 0017), effects become
declared rows (RFC 0019). Each of those is a place where a *user* could
plausibly contribute a fact, an analysis, or a transformation — and each is a
place where an unsound contribution could silently break a guarantee. Deciding
the boundary between "user-extensible" and "compiler-internal" is an
architecture decision, and it is cheaper to make it deliberately than to
discover it by accident.

## Pillar 1 — User-defined compiler effects

Today the effect set is closed: `alloc`, `io`, `panic`, `async`, `block`,
`atomics`, `unsafe`, and so on (RFC 0019). A library cannot say "this function
must not touch the database" or "this code is real-time safe" as a compiler
fact.

**Idea.** Let a declaration introduce a named effect and let the effect row be
inferred transitively over it:

```ara
@(effect)
pub const DbQuery = struct {};

@effects(DbQuery)
pub fn lookup(conn: *Conn, key: []const u8) !Row { ... }

@effects(no_db_query)
fn render(view: View) []const u8 { ... }   // calling lookup here is rejected
```

**What makes this tractable.** A user effect is a *label plus a proof
obligation*, not magic: the leaf that performs the real operation declares it,
everything that calls the leaf inherits it, and a boundary can assert its
absence, which the compiler verifies. This is exactly the shape RFC 0019
already gives to `no_alloc`/`no_io`.

**Hard questions.**
- **Acquisition.** How does a function acquire a user effect? Declaration only,
  or also a call to an effectful leaf? If declaration only, a `trust`/FFI
  boundary can launder it; if inferred, the leaf must be annotatable.
- **FFI.** An `extern` C function must carry a declared effect set (defaulting
  conservatively to the union), or the guarantee is unsound.
- **Optimizer licenses.** A user effect is a *check*, not a license. A user
  effect may only feed the optimizer if it also declares a semantic fact the
  compiler can trust (see Pillar 3).
- **Composition.** Effect sets need union/subset/negation and interaction with
  function types (RFC 0019 already puts rows on function types).
- **Ergonomics.** Inference must keep annotations to boundaries; a user effect
  that must be written everywhere has failed.

**Staged experiments.**
1. A closed-vocabulary prototype: add one domain effect in-tree (`DbQuery`) and
   prove inference + `no_db_query` enforcement end to end.
2. Open the vocabulary to `@(effect)` declarations; measure inference cost and
   diagnostic quality.
3. Cross-package effect rows (serialize the row with the interface artifact —
   the same layer OLA-776/OLA-1351 need).
4. Effect-polymorphic functions (`fn map<T, E: effects>(...)`) so higher-order
   code can be effect-transparent.

## Pillar 2 — A compiler plugin host

Two very different things are called "plugins", and they should not share a
design:

**(a) In-language comptime plugins (preferred).** A plugin is an ordinary Ara
package evaluated by the existing comptime interpreter, exporting typed hooks
against a stable API. It inherits everything the language already guarantees:
declared authority (OLA-450), hermeticity, bounded budgets (OLA-462/958), and
no ambient authority. No second language, no separate ABI.

**(b) Native/compiled plugins (high risk).** A shared library loaded by the
compiler. [Native Plugins](/docs/design/native-plugins)) (OLA-480) already defines the
runtime-side versioned ABI; a *compiler* plugin would extend that to IR passes.
This is powerful and ABI-unstable forever.

**A middle option worth studying: sandboxed wasm plugins.** Compile the plugin
to wasm and run it in a host with declared imports. That gives portability,
determinism, and a real sandbox, and it aligns with the wasm target direction
(OLA-991/OLA-1251). The cost is a host boundary and a serialization format.

**The non-negotiable: a verifier at the boundary.** Whatever a plugin produces
must cross the HIR/MIR verifier, which enforces the semantic invariants the
compiler relies on. A plugin must not be able to forge identity
(`ContainerId`/`DefId`/`TypeId`/`InstantiationId`), fabricate provenance or
effect facts, or violate the type invariants. If the verifier cannot reject a
bad plugin, the plugin API is not safe to ship.

**Safe first step: read-only analysis plugins.** Lints, custom diagnostics, and
reports that change no codegen. They exercise the host, the versioned API, and
the diagnostic-code namespace with no soundness risk.

**Staged experiments.**
1. Read-only analysis/diagnostic plugin API over a versioned HIR view.
2. Comptime plugin host: a package exporting a typed hook, run under declared
   authority with budgets.
3. Verifier boundary: prove a deliberately-bad plugin is rejected, not
   miscompiled.
4. Compare native vs wasm hosts on safety, portability, and cache identity.
5. (Only if 1–4 succeed) codegen/target plugins.

## Pillar 3 — User-declared optimizer licenses

The optimizer may only use facts it can prove. A user could declare semantic
facts the compiler cannot derive — `@(pure)`, `@(idempotent)`, `@(commutative)`,
`@(associative)`, `@(no_side_effects)`, a custom alias rule — and the optimizer
could use them.

**The danger is total:** a wrong license is a silent miscompile. Any such
mechanism needs proof obligations, not trust: property-based tests the compiler
runs, a refinement/contract check (OLA-957), or an explicit `unsafe`-tier
declaration with the same visibility as `trust`. This pillar should stay
*research* until there is a verification story.

## Pillar 4 — Other extension points worth inventorying

- **FFI effect/contract annotation**: attach effects and ownership contracts to
  imported C declarations (RFC 0005 + RFC 0019).
- **Query plugins**: let a package define a query in the RFC 0017 engine with
  correct invalidation (e.g., "compute a symbol index for module M"). The hard
  part is dependency correctness, not the API.
- **Custom diagnostic codes and repairs**: a namespaced code registry (the
  version gate already enforces code uniqueness) and a repair-hint API.
- **Refinement/contract plugins** (OLA-957): solver-backed proof obligations.
- **Codegen/target plugins**: a new target or intrinsic family; highest risk,
  last.
- **Build-step plugins**: already partly covered by OLA-473's typed steps and
  OLA-480's native artifacts.
- **Profile-guided feedback** as a first-class input to the optimizer.

## Guardrails (non-negotiable for any accepted design)

1. **Declared authority only** — a plugin or effectful extension runs under the
   capability model (OLA-450), never ambient filesystem/network/env.
2. **Hermetic and deterministic** — same inputs, same output, or the
   incremental cache and reproducibility guarantees break.
3. **Verified boundary** — plugin output crosses the HIR/MIR verifier; identity
   and provenance cannot be forged.
4. **Versioned interfaces** — a plugin API is forever; version it and gate
   compatibility, and record it in the SBOM.
5. **Cache identity** — plugin identity, version, and inputs enter cache keys.
6. **No second language** — metaprogramming stays in-language; do not grow a
   macro DSL beside comptime.
7. **Visible escapes** — any `trust`-tier override is as visible as `trust`
   itself, never silent.

## Risks

- **Soundness**: effects and licenses are claims; FFI and `trust` can launder
  them. Under-approximating an effect set is a safety bug.
- **Complexity**: a plugin ABI is a permanent compatibility surface.
- **Performance**: effect inference and plugin hosting must not tax ordinary
  builds.
- **Security**: plugins are code execution; a bad host is a supply-chain vector.
- **Fragmentation**: a plugin ecosystem can ossify internal APIs; versioning
  and a narrow, stable surface are essential.
- **Ecosystem mismatch**: if the design is too unlike Zig/Rust idioms, adoption
  suffers regardless of soundness.

## Open questions

- Is the effect vocabulary open to packages, or curated in-tree with a
  contribution path?
- Is a user effect checking-only, or may it ever carry an optimizer license?
- Sandboxed wasm vs native shared library for compiler plugins — or both, with
  different trust tiers?
- What is the *stable* HIR/MIR view a plugin sees, and who owns its version?
- Does effect serialization reuse the compiled-package interface artifact
  (OLA-776/OLA-1351), or need its own format?

## Suggested direction (to be validated by the spikes)

- **Pursue user-defined effects first** — highest value, closest to existing
  RFC 0019 machinery, mostly a checking feature.
- **Start plugins as read-only analysis/comptime, sandboxed** — prove the host
  and verifier before any codegen.
- **Keep optimizer licenses in research** until proof obligations exist.
- **Inventory extension points and set stability tiers** before shipping any
  plugin API, so the permanent surface is deliberate.
