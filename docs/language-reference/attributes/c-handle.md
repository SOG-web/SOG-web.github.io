---
title: "@(c_handle)"
description: Turn a struct that wraps a C handle into a resource whose C destructor runs automatically.
sidebar:
  label: "@(c_handle)"
---

<RefHeader kind="Attribute · Struct" />

## Syntax

```ara
const stdio = @import("stdio.h");

@(resource, c_handle(stdio.fclose))
pub const File = struct {
    handle: [*c]void,
};
```

## Rules

<Rules>
  <Rule n="R1">`@(c_handle(destructor))` names the C function that releases the handle. The argument is a path to a function imported from a C header.</Rule>
  <Rule n="R2">The compiler generates the cleanup. The destructor is called once, when the value goes out of scope, so you do not write a `drop fn`.</Rule>
  <Rule n="R3">`c_handle` implies `@(resource)`. The value is move-only, and writing `resource` next to it is allowed but not required.</Rule>
  <Rule n="R4">A value that is moved is dropped by its new owner, and a moved-from value runs no destructor.</Rule>
  <Rule n="R5">`c_handle` is only a C destructor adapter. For Ara-owned resources, write a `drop fn`.</Rule>
  <Rule n="R6">The destructor must be a function the C header declares. See the [C interop chapter](/docs/guide/c-interop) for how headers are imported.</Rule>
</Rules>

## Example: a file that closes itself

<Program
  file="handle.ara"
  code={`const stdio = @import("stdio.h");

@(resource, c_handle(stdio.fclose))
pub const File = struct {
    handle: [*c]void,
};

pub fn main() u8 {
    const raw = stdio.tmpfile();
    if (raw == null) {
        return 1;
    }
    const file: File = .{ .handle = raw };
    _ = stdio.fputs("closed automatically\\n", file.handle);
    return 0;      // R2: generated drop glue calls stdio.fclose(file.handle)
}`}
  output=""
  exit={0}
/>

## Diagnostics

`@(c_handle)` has no diagnostic of its own. Copying the handle struct is the ordinary resource error **A3022**, and an unknown attribute name is a parse error.

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/c-interop">C interop</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/resource">@(resource)</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/drop">drop and drop fn</RelatedLink>
</Related>
