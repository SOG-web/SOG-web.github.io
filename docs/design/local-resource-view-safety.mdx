---
title: Local Resource-View Safety
description: Superseded exploratory note — see RFC 0012 Stage 2 for drop/move-while-view-live.
sidebar:
  label: Local Resource Safety
  icon: shield-check
  badge: Superseded
  order: 16
---

<Badge variant="warning">Superseded</Badge>

Status: **Superseded by [RFC 0012](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0012-safe-borrowing.mdx)) Stage 2** (tracked as OLA-394).

This exploratory note proposed tracking local pointer views so an owner could not be moved or dropped while a derived view remained live. That rule is now part of RFC 0012's sequenced stages:

- **Stage 0 (landed):** resource-view escape (`A3029`) and interior-view warning (`A3030`). See [Resource View Escape](/docs/design/resource-view-escape).
- **Stage 2 (landed, OLA-394):** drop/move/mutation while a local view is live (`A3031`/`A3032`/`A3034`) and plain-local escape (`A3035`).
- **Stage 4 (landed, OLA-400):** checked versus raw pointer boundary (`A3036`).
- **Stage 5 (landed, OLA-396):** function and module provenance summaries, with `A3038` for a public checked result that cannot be summarized.
- **Stage 6 (landed, OLA-397):** interface contract summaries plus closure and task capture (`A3039`).
- **Stage 7 (landed, OLA-398):** last-use shortening and field/index disjointness (OLA-401).

**OLA-445 closed the last fixtured gaps:** checked views stored through
pointer/slice indirection and addresses laundered through
`@intFromPtr`/`@ptrFromInt` now report `A3035`, their interprocedural summaries
keep the caller loan (`A3032`), and an untracked raw manufacture is `A3038`.
`tests/pending/` holds no open RFC 0012 fixture; `zig build test-pending` stays
as the mechanism for the next staged tightening.

**OLA-445 also closed the descriptor and coercion boundaries.** A descriptor
loaded from storage that records no view no longer mints an owner root for the
binding that merely holds it, and a resource's own pointer field still does
(matching the `resource_view_escape_*` fixtures). `&view[i]` on a pointer/slice
binding inherits its pointee's provenance. Optional, error-union, slice, and
sentinel-slice coercions carry provenance, so views stored in globals or
optionals cannot read as owned storage (a zero-length range stays owned). An
address converted from an unproved `[*c]T` FFI pointer is a deliberate contract
(dependency-free summary), not an untracked integer (`A3038`), and `raw *T` /
`raw []T` parse as type-only syntax behind a `const` alias while keeping raw
identity.

**OLA-492/OLA-781 landed the interior/reconstructed and residual-coercion
holes.** A pointer/slice *field* reached through a pointer dereference
(`p.items`, `self.items`) is attributed to the dereferenced pointer's formal
roots when the pointee aggregate declares `@(stable_address)`: such an
aggregate owns address-stable storage, so its descriptor is a view into that
storage and an interior accessor summarizes as receiver/parameter-dependent
(`tests/bootstrap/reconstructed_owner_view.ara`). An ordinary struct's
descriptor may instead point at wholly external storage (an arena `GrowBuf`),
where a receiver loan would be a false dependency, so it stays owned. Read-only
element *values* out of slice/pointer storage do not inherit the container
owner's loan (`tests/bootstrap/element_value_copy.ara`), an array literal that
stores checked views keeps their roots
(`tests/compile_fail/array_literal_view_store.ara`), and reconstruction through
`@intFromPtr`/`@ptrFromInt`/`@ptrSlice` loans the owner
(`tests/compile_fail/reconstructed_view_drop.ara`). `try`, `catch`/`orelse`,
and optional/error-union return payloads now carry provenance too, and a
`@(stable_address)` descriptor search may be named in the `A3038` repair list.

**OLA-778 checked the function-value boundary.** A function value may not
promise less than it is: assigning a callee that manufactures a checked view
from an untracked address to a function-pointer whose type was inferred from an
owned-result callee is `A3009`
(`tests/compile_fail/function_summary_exceeds_type.ara`). Addresses into
program-lifetime globals carry a `global` provenance root, so they are
dependency-free rather than untracked (`A3038`).

**OLA-779 landed one representable stored-view form on heap storage.** A view
taken through a slice or pointer of `@(stable_address)` aggregates loans the
binding that holds the allocation, so an owner-coupled aggregate behaves the
same on the heap as inline: `tests/bootstrap/heap_owner_view.ara` and
`tests/bootstrap/heap_reconstructed_view.ara` run to exit 42, dropping or moving
the heap owner while the view is live is `A3032`/`A3031`, and a foreign local
view stored through heap indirection stays `A3035`. Container-element, global,
nested-aggregate, closure-environment, task, and interface-object owner
relationships remain deliberate rejections.

**OLA-776 / OLA-1351 landed return-provenance summaries and the public
type/signature surface across package boundaries.**
`compiler/package/return_summary.zig` defines the versioned, checksummed,
identity-keyed serialization of `ReturnProvenance` with stale/corrupt rejection.
`compiler/package/interface_artifact.zig` wraps that table plus parameter/return
types, passing modes, and effect rows in a package-root `araba.iface`, emits it
via `araba pkg emit-interface` / `collectFromHir` + `collectSurface`, and seeds
body-less imports so callers loan arguments without the callee body (`A3032` on
early `drop`; missing summary stays `A3038`). The surface reconstructs stubs
without `.ara` sources so a precompiled package boundary needs no declaration
stubs for types and signatures.

## Optimizer facts from these proofs (RFC 0016 / OLA-951)

The same provenance facts RFC 0012 proves for diagnostics are now carried past
sema as a typed MIR fact set (RFC 0016). The mapping is direct:

- an exclusive view (`*T`/`[]T`/`[*]T`) becomes a `noalias` attribute (when the
  function reaches no foreign pointer);
- a shared (`*const T`) view becomes `readonly`;
- a checked-pointer parameter becomes `nonnull` + `align` + (for `*T`)
  `dereferenceable(N)` from the target pointee layout;
- a `ReturnProvenance.owned_result` return becomes `noalias`/`nonnull` on the
  return;
- a load/store rooted at a non-escaping local pairs `lifetime`/`noescape` with
  `!alias.scope`/`!noalias` metadata;
- a load through a never-mutated `*const` parameter (or an unwritten
  non-escaping local) carries `!invariant.load`, dropped on mutation,
  `@(may_reallocate)`, or escape.

The fact set is computed once at MIR lowering and lowered deterministically to
LLVM; `--emit-facts` shows it and `--no-facts` restores the pre-fact baseline
for differential testing. Facts are metadata only, so the safety diagnostics and
program behavior above are unchanged. OLA-952 consumes `noescape`/`lifetime` for
stack promotion and atomic elision via the `escape_elide` pass; it builds the
escape graph once (shared with fact attachment) rather than re-deriving a
weaker local analysis.

Runtime-checked exclusivity containers ([RFC 0021](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0021-runtime-checked-exclusivity.mdx)),
OLA-966) compose with this model: a `Ref`/`RefMut` (or `SyncRef`/`SyncRefMut`)
guard yields a checked view rooted at the container, so shared guards feed
`readonly`/`readnone` facts and exclusive guards permit mutation facts for the
guard's duration. The runtime borrow flag (or lock) covers dynamic aliasing
only — it is not a use-after-free detector, and move/drop while a guard is live
remains a static `A3031`/`A3032` rejection.

Do not treat this page as the current design. Prefer RFC 0012 and the guides ([Pointers & Memory](/docs/guide/memory/views), [Memory Behavior](/docs/guide/memory)).
