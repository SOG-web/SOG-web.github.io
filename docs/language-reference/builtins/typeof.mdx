---
title: "@TypeOf / @field"
description: Get the type of an expression, and read a struct field by a compile-time name.
sidebar:
  label: "@TypeOf · @field"
---

<RefHeader kind="Builtin · Comptime" status="language.compile-time" />

## Syntax

```ara
@TypeOf(expr)            // -> type
@field(value, "name")    // -> the field's value
```

## Rules

<Rules>
  <Rule n="R1">`@TypeOf(expr)` is the type of `expr` as a compile-time type value. It does not evaluate `expr` at run time.</Rule>
  <Rule n="R2">The result can be used as an explicit generic type argument and in a `comptime const` binding.</Rule>
  <Rule n="R3">`@field(value, name)` reads the field of `value` called `name`. The name must be known at compile time, such as a string literal or a `comptime` loop value.</Rule>
  <Rule n="R4">Together they let one generic function walk the fields of any struct. The standard library's JSON and CBOR encoders do this.</Rule>
</Rules>

## Example: sizing a field by name

<Program
  file="field.ara"
  code={`const Pair = struct {
    x: i32,
    y: i64,
};

fn sizeOfField(value: V: type) usize {
    _ = value;
    return @sizeOf(V);
}

pub fn main() u8 {
    const p = Pair { .x = 1, .y = 2 };
    if (@field(p, "x") != 1) return 1;                 // R3
    if (sizeOfField(@field(p, "x")) != 4) return 2;    // x is an i32
    if (sizeOfField(@field(p, "y")) != 8) return 3;    // y is an i64
    return 0;
}`}
  output=""
  exit={0}
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/sizeof">@sizeOf / @alignOf</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/tagname">@tagName / @activeTag / @payload</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/comptime">Compile-time evaluation</RelatedLink>
</Related>
