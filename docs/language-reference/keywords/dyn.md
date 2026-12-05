---
title: "dyn"
description: Opt into explicit runtime erasure through an interface fat pointer.
sidebar:
  label: dyn
---

<RefHeader kind="Keyword · Modifier" status="language.final-syntax" />

## Syntax

```ara
fn logAll(writer: *const dyn Writer, allocator: *dyn Allocator) void { ... }
```

## Rules

<Rules>
  <Rule n="R1">`dyn` is always written explicitly at the erasure site (`*const dyn Interface` or `*dyn Interface`). Generic bounds (`T: Interface`) use static monomorphization and never erase implicitly.</Rule>
  <Rule n="R2">`*const dyn Interface` dispatches read-only methods (`*const Self`) through a witness table; `*dyn Interface` allows `*Self` mutating methods.</Rule>
  <Rule n="R3">Generic methods declared on an `interface` monomorphize when the concrete type is known or infer type arguments at a `dyn` call site when expressible (**A3012** when inference cannot determine a generic argument through `dyn`).</Rule>
</Rules>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/interface">interface</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trait">trait</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/interfaces">Interfaces</RelatedLink>
</Related>
