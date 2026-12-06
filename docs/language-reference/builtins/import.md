---
title: "@import"
description: Bring a module or a C header into scope by a literal name.
sidebar:
  label: "@import"
---

<RefHeader kind="Builtin · Module" status="language.final-syntax" />

## Syntax

```ara
const m = @import("logical.module");  // an Ara module
const h = @import("header.h");        // a C header
const g = @import("game.lua");        // a Lua file
```

## Rules

<Rules>
  <Rule n="R1">`@import` takes exactly one string literal. A computed name, a constant, or any other expression is **A4006**.</Rule>
  <Rule n="R2">A logical name such as `"math.geometry"` resolves through the package and workspace module map. Dots separate path segments (`src/math/geometry.ara`).</Rule>
  <Rule n="R3">A name that ends in `.h` goes to the C frontend, which translates the header into declarations.</Rule>
  <Rule n="R4">A header name must be a plain relative name. Absolute paths, parent paths (`..`), and URIs are rejected, and a missing header is a compile error.</Rule>
  <Rule n="R5">The result is a value you bind with `const`. You reach members through it (`m.name`). There is no `import name;` statement and no `#import`.</Rule>
  <Rule n="R6">Binding two imports to the same name in one scope is an error.</Rule>
  <Rule n="R7">A name that ends in `.lua` and names a Lua file, relative to the importing file or the package source root, goes to the Lua frontend. Lua's parser checks the file (**A5031** on a syntax error), and its annotated top-level functions become members returning `lua.LuaError!T` ([Embedded Lua](/docs/guide/lua)). A `.lua` name may contain `/` but not `..`. A `.lua` name with no such file is a logical module name (`"std.lua"`), and one that names both a Lua file and an Ara module is ambiguous.</Rule>
</Rules>

## Example: importing the standard library

<Program
  file="import.ara"
  code={`const str = @import("std.text.str");     // R2, R5

pub fn main() u8 {
    if (!str.eql("ara", "ara")) return 1;
    if (str.eql("ara", "arb")) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A4006`](/docs/language-reference/diagnostics) | `@import` argument is not a single string literal, or the name is not a valid module or header path | Pass a literal, relative name |
| [`A5031`](/docs/language-reference/diagnostics) | An imported `.lua` file is not valid Lua | Fix the Lua error at the reported line |

<CompilerSays
  file="bad.ara"
  code={`const name = "std";
const m = @import(name);
fn main() u8 {
    _ = m;
    return 0;
}`}
  mark={2}
  error="A4006"
  message="`@import` takes one string literal argument"
  at="bad.ara:2:19"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/c-interop">C interop</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/lua">Embedded Lua</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/pub">pub</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/this">@This</RelatedLink>
</Related>
