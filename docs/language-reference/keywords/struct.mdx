---
title: "struct"
description: Declare a record type, choose its memory layout, and compose it from base structs.
sidebar:
  label: struct · extern · packed · open
---

<RefHeader kind="Keyword · Declaration" status="language.final-syntax" />

## Syntax

```ara
const Name = struct {
    const Self = @This();

    field: Type,
    with_default: Type = expr,

    pub fn new() Self { ... }               // static: no self
    pub fn method(self: *Self) void { ... }

    drop fn(self: *Self) void { ... }       // see `drop`
};

const Header = packed struct { ... };       // alignment 1, no padding
const Payload = extern struct { ... };      // C ABI layout
const Base = open struct { ... };           // may be inherited from
const Derived = struct(Base1, Base2) { ... };
```

## Rules

<Rules>
  <Rule n="R1">A struct is bound with `const Name = struct { ... };`. The binding is the type's name. Every file is also a root container with ordered members.</Rule>
  <Rule n="R2">`const Self = @This();` binds the innermost concrete container. A method names its receiver `*Self` (writable), `*const Self` (read-only), or `Self` (by value; copies a plain struct and moves a resource).</Rule>
  <Rule n="R3">A literal is `.{ .field = value }` when the type is known from context, or `Name { .field = value }`. Every field without a default must be initialized, or the compiler reports **A3009**.</Rule>
  <Rule n="R4">A field default (`retries: u8 = 3`) is analysed at each literal site. It may use constants but not other fields of the same literal.</Rule>
  <Rule n="R5">Layout is chosen by the declaration. Plain `struct` lets the compiler arrange the fields and is not a stable ABI. `packed struct` has alignment 1 with no interior or tail padding. `extern struct` has the guaranteed C layout.</Rule>
  <Rule n="R6">Only an `open struct` can be inherited from. `struct(Base)` makes `Base` a named subobject: its fields and methods are reached directly on the derived value, and it is initialized as `.Base = .{ ... }`. Inheriting from a non-open struct is **A3026**.</Rule>
  <Rule n="R7">A struct with a `drop fn`, or with a field that is a resource, is itself a resource: it moves instead of copying. See [`drop`](/docs/language-reference/keywords/drop) and [`linear`](/docs/language-reference/keywords/linear).</Rule>
</Rules>

## Example: methods, defaults, and layout

<Program
  file="records.ara"
  code={`pub const Counter = struct {
    const Self = @This();
    value: u32,

    pub fn new(initial: u32) Counter {       // static: no self
        return .{ .value = initial };
    }

    pub fn add(self: *Self, amount: u32) void {   // R2: writable receiver
        self.value = self.value + amount;
    }

    pub fn read(self: *const Self) u32 {          // R2: read-only receiver
        return self.value;
    }
};

const Config = struct {
    name: []const u8 = "default",
    retries: u8 = 3,
    verbose: bool = false,
};

const PacketHeader = packed struct {
    version: u8,
    flags: u8,
    length: u16,
};

const CPayload = extern struct {
    tag: u32,
    data: u64,
};

pub fn main() u8 {
    var counter = Counter.new(40);
    counter.add(2);
    if (counter.read() != 42) return 1;

    const all_defaults: Config = .{};        // R3 + R4
    if (all_defaults.retries != 3) return 2;
    const custom: Config = .{ .retries = 9 };
    if (custom.retries != 9) return 3;

    if (@sizeOf(PacketHeader) != 4) return 4;   // R5: packed, no padding
    if (@sizeOf(CPayload) != 16) return 5;      // R5: 4 + 4 padding + 8
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: inheriting from an open struct

<Program
  file="inherit.ara"
  code={`const Named = open struct {
    const Self = @This();
    id: u8,

    fn get_id(self: *const Self) u8 {
        return self.id;
    }
};

const Sprite = struct(Named) {
    const Self = @This();
    bonus: u8,
};

fn print_id(item: *const Named) u8 {
    return item.id;
}

pub fn main() u8 {
    const s: Sprite = .{ .Named = .{ .id = 5 }, .bonus = 12 };   // R6
    if (s.id != 5) return 1;            // base field, reached directly
    if (s.get_id() != 5) return 2;      // base method, reached directly
    if (print_id(&s) != 5) return 3;    // &Sprite converts to *const Named
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | Missing or extra field in a struct literal | Initialize every field that has no default |
| [`A3026`](/docs/language-reference/diagnostics) | Inheriting from a struct that is not `open`, or from a repeated base | Declare the base `open`, and name each base once |
| [`A3027`](/docs/language-reference/diagnostics) | A field name is inherited from more than one direct base | Qualify it: `s.Named.id` |
| [`A3011`](/docs/language-reference/diagnostics) | Two methods with the same name in one struct | Rename or remove one |

<CompilerSays
  file="final_base.ara"
  code={`const Final = struct {
};

const Derived = struct(Final) {
};

pub fn main() u8 {
    return 0;
}`}
  mark={4}
  error="A3026"
  message="base struct is final; declare it open to allow inheritance"
  help="inherit only from open structs and remove inheritance cycles or repeated transitive bases"
  at="final_base.ara:4:24"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/structs-and-methods">Structs and methods</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/generics-and-inheritance">Generics and inheritance</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/virtual">virtual, override, final</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/extend">extend</RelatedLink>
</Related>
