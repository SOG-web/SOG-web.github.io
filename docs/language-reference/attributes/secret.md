---
title: "@(secret)"
description: Mark a type or a field so it prints as [redacted] in formatting, logs, and panics.
sidebar:
  label: "@(secret)"
---

<RefHeader kind="Attribute · Struct, field" />

## Syntax

```ara
@(secret)
const Password = struct {
    hash: []const u8,
};

const Account = struct {
    user: []const u8,
    @(secret)
    api_key: []const u8,        // only this field is redacted
};
```

## Rules

<Rules>
  <Rule n="R1">A `@(secret)` type renders as `[redacted]` at the formatting boundary, wherever it appears, including inside other types.</Rule>
  <Rule n="R2">A `@(secret)` field redacts in place. Its siblings keep their default rendering.</Rule>
  <Rule n="R3">The redaction applies to reflection-based rendering, structured log sinks, and typed panic routing. A format spec cannot bypass it: width and padding only apply to the redacted marker.</Rule>
  <Rule n="R4">`reflect.is_secret(T)` reports whether `T` is a `@(secret)` type, and each `reflect.fields(T)` descriptor has an `is_secret` member. Both fold at compile time.</Rule>
  <Rule n="R5">The standard library also has a move-only `Secret(T)` wrapper in `std.text.secret`. It redacts the same way and gives the payload back only through its consuming `raw` unwrap.</Rule>
  <Rule n="R6">The attribute marks the value for the formatter. It does not encrypt, zero, or restrict access to the data.</Rule>
</Rules>

## Example: type-level and field-level redaction

<Program
  file="redact.ara"
  code={`const render = @import("std.text.render");
const str = @import("std.text.str");

@(secret)
const Password = struct {
    hash: []const u8,
};

const Account = struct {
    user: []const u8,
    @(secret)
    api_key: []const u8,
};

const Login = struct {
    user: []const u8,
    password: Password,
};

fn check(value: V: type, expected: []const u8) bool {
    var buffer: [128]u8 = [0];
    const n = render.renderBuf(buffer[0..], value) orelse return false;
    return str.eql(buffer[0..n], expected);
}

pub fn main() u8 {
    if (!check(Password { .hash = "hunter2" }, "[redacted]")) return 1;                  // R1
    const login = Login { .user = "ada", .password = Password { .hash = "pw" } };
    if (!check(login, "Login { user: ada, password: [redacted] }")) return 2;            // R1, nested
    const acct = Account { .user = "ada", .api_key = "sk-live" };
    if (!check(acct, "Account { user: ada, api_key: [redacted] }")) return 3;            // R2
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

`@(secret)` has no diagnostics of its own. A misspelled attribute name is a parse error (`A2001`).

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/standard-library">Standard library</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/resource">@(resource)</RelatedLink>
</Related>
