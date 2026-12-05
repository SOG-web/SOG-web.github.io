---
title: "private"
description: Restrict a declaration to its owning module.
sidebar:
  label: private
---

<RefHeader kind="Keyword · Visibility" status="language.final-syntax" />

## Syntax

```ara
private const helper_limit: usize = 64;

private fn internalHelper() void { ... }
```

## Rules

<Rules>
  <Rule n="R1">`private` explicitly marks a top-level or member declaration as visible only within its declaring module.</Rule>
  <Rule n="R2">By default, unannotated declarations are module-private; `pub` exports a declaration to importing modules and packages.</Rule>
</Rules>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/pub">pub</RelatedLink>
  <RelatedLink kind="Reference" href="/docs/language-reference/surface">Language Surface</RelatedLink>
</Related>
