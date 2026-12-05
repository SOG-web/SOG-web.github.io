---
title: Source Location Builtin (`@src`)
description: Compile-time file/line/column via `@src()` for tests and diagnostics.
sidebar:
  label: Source Location (`@src`)
  icon: map-pin
  order: 42
---

:::note[Committed Ara 1.0 syntax]
`@src()` behavior is implemented, and the examples use the committed final Ara
1.0 container syntax.
:::

## Shape

```ara
pub const SourceLocation = struct {
    file: [:0]const u8,
    line: u32,
    column: u32,
};

const here = @src(); // type context required (usually SourceLocation)
```

`@src()` is a compile-time constant aggregate. Unused locations are never
materialized at runtime beyond the string/integer constants already present
in the binary for that call site.

## Call-site defaults

When a parameter defaults to `@src()`, evaluation uses the **call** site
(Zig-style), not the definition site of the callee. `std.testing.expect*`
relies on this:

```ara
const std = @import("std");

pub fn expect(ok: bool, loc: SourceLocation = @src()) void { ... }

test "example" {
    std.testing.expect(false); // loc is this call's file:line:column
}
```

Generic inference also allows omitting trailing defaulted parameters
(so `std.testing.expectErr(result)` works without an explicit location).

## Test runner

`araba test` reports a failing test's **declaration** site from the test
name span (`file:line:column` on the original input path). Expect failures
print their `@src()` call site, and panic locations use the same authored-source
map; generated selector bundles and temporary executables are not exposed.
