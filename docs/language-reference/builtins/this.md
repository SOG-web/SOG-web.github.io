---
title: "@This"
description: Name the innermost enclosing container type.
sidebar:
  label: "@This"
---

<RefHeader kind="Builtin · Type" status="language.final-syntax" />

## Syntax

```ara
const Self = @This();
```

## Rules

<Rules>
  <Rule n="R1">`@This()` takes no arguments and evaluates to the type of the innermost container (`struct`, `enum`, `union`, `trait`, ...) that encloses it.</Rule>
  <Rule n="R2">The convention is to bind it once inside a concrete container: `const Self = @This();`. Methods then write `Self` instead of repeating the type name.</Rule>
  <Rule n="R3">It works the same in a generic container. Inside a generic type it names the instance being built.</Rule>
</Rules>

## Example: a self-referring method

<Program
  file="this.ara"
  code={`const Counter = struct {
    const Self = @This();     // R1, R2
    value: u8,

    fn bump(self: *Self) void {
        self.value = self.value + 1;
    }

    fn read(self: *const Self) u8 {
        return self.value;
    }
};

pub fn main() u8 {
    var c = Counter { .value = 40 };
    c.bump();
    c.bump();
    if (c.read() != 42) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/struct">struct</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/impl">impl</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/structs-and-methods">Structs and methods</RelatedLink>
</Related>
