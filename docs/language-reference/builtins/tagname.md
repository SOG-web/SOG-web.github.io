---
title: "@tagName / @activeTag / @payload / @enumFromInt"
description: Read the active case of an enum or tagged union, and build an enum from its tag.
sidebar:
  label: "@tagName · @activeTag · @payload · @enumFromInt"
---

<RefHeader kind="Builtin · Comptime" status="language.compile-time" />

## Syntax

```ara
@tagName(value)          // -> []const u8
@activeTag(value)        // -> usize
@payload(value, "Case")  // -> the case's payload
@enumFromInt(tag)        // -> an enum, type from context
```

## Rules

<Rules>
  <Rule n="R1">`@tagName(v)` is the name of the active case of an enum, error set, or tagged union. For a compile-time-known value it folds to a constant.</Rule>
  <Rule n="R2">`@activeTag(v)` is the index of the active case, as a `usize`. For an optional, `null` is `0` and a value is `1`. For an error union, success is `0`.</Rule>
  <Rule n="R3">`@payload(v, "Case")` is the payload of the named tagged-union case. Check `@activeTag` first: reading a case that is not active traps.</Rule>
  <Rule n="R4">`@enumFromInt(tag)` builds an enum from its discriminant number. The enum type comes from context, so declare the result type. A compile-time tag that is out of range is a type error.</Rule>
  <Rule n="R5">`@enumFromInt` does not check a run-time tag for you. To decode untrusted numbers or names, use `std.meta.enums.enumFromInt` and `enumFromName`, which return `null` on a miss.</Rule>
</Rules>

## Example: names and tags

<Program
  file="tags.ara"
  code={`const Color = enum {
    red,
    green,
    blue,
};

pub fn main() u8 {
    const c: Color = @enumFromInt(2);        // R4: type from context
    if (@tagName(c) != "blue") return 1;     // R1
    if (@activeTag(c) != 2) return 2;        // R2

    if (@tagName(Color.green) != "green") return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/enum">enum</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/union">union</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/typeof">@TypeOf / @field</RelatedLink>
</Related>
