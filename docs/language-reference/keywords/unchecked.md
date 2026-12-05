---
title: "unchecked"
description: Explicit keyword reserved for unchecked low-level operations.
sidebar:
  label: unchecked
---

<RefHeader kind="Keyword · Capability" status="language.final-syntax" />

## Syntax

```ara
// Reserved capability keyword in the Ara 1.0 lexical surface;
// low-level safety escapes use `trust { ... }`, `trust fn`, and raw pointers.
```

## Rules

<Rules>
  <Rule n="R1">`unchecked` is a reserved keyword in the compiler lexer (`compiler/lexer/tokens.zig`) and listed in the [surface inventory](/docs/language-reference/surface#keywords).</Rule>
  <Rule n="R2">In current Ara 1.0 code, explicit safety escapes (raw-pointer adoption via `@ptrFromInt`, `@forget`, and inline `asm`) are gated by [`trust`](/docs/language-reference/keywords/trust) rather than `unchecked`.</Rule>
</Rules>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trust">trust</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/trust-and-raw">Trust and raw pointers</RelatedLink>
</Related>
