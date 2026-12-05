---
title: "open"
description: Allow a struct to be inherited from by derived structs.
sidebar:
  label: open
---

<RefHeader kind="Keyword · Modifier" status="language.final-syntax" />

## Syntax

```ara
const Base = open struct {
    const Self = @This();
    id: u32,

    virtual fn label(self: *const Self) []const u8 {
        return "base";
    }
};

const Derived = struct(Base) {
    const Self = @This();
    extra: u8,
};
```

## Rules

<Rules>
  <Rule n="R1">`open` modifies a `struct` declaration (`open struct { ... }`) so other structs can list it as a base in `struct(Base)`.</Rule>
  <Rule n="R2">Inheriting from a struct that is not `open` is rejected with **A3026**.</Rule>
  <Rule n="R3">Only an `open struct` may declare `virtual fn` methods. Derived structs override them with `override fn` (and may seal them with `override final fn`).</Rule>
</Rules>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/struct">struct</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/virtual">virtual / override / final</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/generics-and-inheritance">Generics and inheritance</RelatedLink>
</Related>
