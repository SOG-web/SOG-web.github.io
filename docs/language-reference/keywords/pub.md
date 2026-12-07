---
title: "pub / private"
description: Control which declarations other modules can see.
sidebar:
  label: pub · private
---

<RefHeader kind="Keyword · Modifier" status="language.final-syntax" />

## Syntax

```ara
pub const NAME: u32 = 1;
pub var total: i32 = 0;
pub fn run() void { ... }
pub const Thing = struct {
    private secret_id: u32,
    pub fn new() Thing { ... }
};
pub const alias = @import("other.module");   // re-export

private impl Contract for Type { ... }
```

## Rules

<Rules>
  <Rule n="R1">Every file is a module. A declaration is private to its module unless it is written `pub`.</Rule>
  <Rule n="R2">Using another module's private declaration or a struct's `private` field is **A4004**. Naming a member that the module does not export is **A4005**.</Rule>
  <Rule n="R3">A public declaration cannot expose a private type in its signature. That is **A4008**.</Rule>
  <Rule n="R4">`pub const alias = @import("...");` re-exports a module under a new name.</Rule>
  <Rule n="R5">A `pub` function must name its error set, as in `FileError!u8`, or use `anyerror!T`. An inferred `!T` is allowed only on private functions (**A3014**).</Rule>
  <Rule n="R6">Methods in an `extend` block are never marked `pub` one by one. Their visibility follows the extended type.</Rule>
  <Rule n="R7">`private` is accepted in front of `impl` and in front of struct fields (`private name: T`). A `private` struct field is readable, writable, constructible, and destructurable only inside its defining module (**A4004**). A `private impl` witnesses its contract inside its own module and is not visible to importers (**A3025**).</Rule>
</Rules>

## Example: a public type with public methods

<Program
  file="counter.ara"
  code={`pub const Counter = struct {   // R3: pub, because its methods are pub
    const Self = @This();
    value: u32,

    pub fn new(initial: u32) Counter {
        return .{ .value = initial };
    }

    pub fn add(self: *Self, amount: u32) void {
        self.value = self.value + amount;
    }

    pub fn read(self: *const Self) u32 {
        return self.value;
    }
};

fn helper(c: *Counter) void {   // R1: private to this module
    c.add(2);
}

pub fn main() u8 {
    var counter = Counter.new(40);
    helper(&counter);
    if (counter.read() != 42) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

Visibility only shows across files. With `hidden.ara` next to `main.ara`:

```ara
// hidden.ara
fn secret() u8 {
    return 42;
}
```

<CompilerSays
  file="main.ara"
  code={`const hidden = @import("hidden");

pub fn main() u8 {
    return hidden.secret();
}`}
  mark={4}
  error="A4004"
  message="function is private to its defining module"
  help="mark the declaration `pub` or access it only inside its defining module"
  at="main.ara:4:12"
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A4004`](/docs/language-reference/diagnostics) | Private declaration used from another module | Mark it `pub`, or stay inside the module |
| [`A4005`](/docs/language-reference/diagnostics) | Module has no such public member | Use a declaration the module exports |
| [`A4008`](/docs/language-reference/diagnostics) | Public declaration exposes a private type | Make the type `pub`, or make the declaration private |
| [`A3014`](/docs/language-reference/diagnostics) | `pub` function with an inferred error set | Name the error set or use `anyerror!T` |
| [`A3025`](/docs/language-reference/diagnostics) | `private impl` used outside its module | Use a plain `impl`, or call it from inside the module |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/structs-and-methods">Structs and methods</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/impl">impl</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/extend">extend</RelatedLink>
</Related>
