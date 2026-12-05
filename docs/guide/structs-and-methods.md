---
title: Structs & methods
description: Group fields and methods into one type with a struct. Constructors, receivers, field defaults, packed and extern layouts, arrays and slices, and a first look at reflection.
sidebar:
  label: Structs & methods
---

<ChapterHeader part="Part I · Basics" minutes={14} needs="Control flow" needsHref="/docs/guide/basics-control-flow" />

A **struct** groups related values, called *fields*, and the functions that work on them,
called *methods*, into one type. If you have used a class in another language, a struct is
the closest thing, without inheritance by default. In Ara a struct is an ordinary binding:
`const Counter = struct { ... };`. This chapter shows how to write constructors and methods,
how a method says whether it may change the value, how fields get defaults, and how to
control the memory layout.

<Objectives>
  <li>declare a struct with a static constructor and methods</li>
  <li>choose a receiver type: `*Self`, `*const Self`, or `Self`</li>
  <li>give fields defaults, and build literals with `.{ ... }`</li>
  <li>pick a layout: default, `packed`, or `extern`</li>
</Objectives>

## Declare a struct with methods

<Program
  file="counter.ara"
  code={`pub const Counter = struct {
    const Self = @This();

    value: u32,

    // Static constructor function
    pub fn new(initial: u32 = 0) Counter {
        return .{ .value = initial };
    }

    // Method taking mutable receiver
    pub fn add(self: *Self, amount: u32) void {
        self.value = self.value + amount;
    }

    // Method taking immutable receiver
    pub fn read(self: *const Self) u32 {
        return self.value;
    }
};

fn main() u8 {
    var counter = Counter.new(40);
    counter.add(2); // Automatically takes \`&counter\`
    return @truncate(u8, counter.read());
}`}
  exit={42}
  note="`pub` is needed on the struct because its methods are `pub`. A public method cannot expose a private type."
/>

`Counter.new(40)` is a *static* call, because `new` has no `self` parameter: it belongs to the
type, not to one value. The method call `counter.add(2)` passes `&counter` for you. The
keyword pages are [`struct`](/docs/language-reference/keywords/struct) and
[`pub`](/docs/language-reference/keywords/pub).

The line `const Self = @This();` binds the innermost concrete container type. Inside
a `trait` or `interface`, `Self` means the implementing type instead.

### Receivers

| Receiver | Meaning |
| --- | --- |
| `self: *Self` | Mutable receiver. You may change fields: `self.value = ...`. |
| `self: *const Self` | Immutable receiver. Read-only access. |
| `self: Self` | Value receiver. Rare. It copies a plain struct, or transfers ownership of a resource. |

A method call such as `counter.add(2)` borrows the receiver as the method's signature
requires. You do not write `&` yourself.

A `const` receiver cannot change the fields it reads. The compiler rejects the
assignment with `A3008`:

<CompilerSays
  code={`pub const Counter = struct {
    const Self = @This();

    value: u32,

    pub fn reset(self: *const Self) void {
        self.value = 0;
    }
};

fn main() u8 {
    var counter: Counter = .{ .value = 5 };
    counter.reset();
    return 0;
}`}
  mark={7}
  error="A3008"
  message="cannot assign to a read-only value"
  help="declare the binding with `var` if mutation is intended"
  at="main.ara:7:9"
/>

Change the receiver to `self: *Self` when the method must write.

### Static calls through an expected type

A type annotation or a return type can supply the struct for a static call:

```ara
const counter: Counter = .new(40);
```

This selects `Counter.new(40)` from the expected type. The same shorthand works
in `return .new(40);` in a function that returns `Counter`. It needs a static member,
meaning one without a `self` receiver. It follows the usual rules for arguments,
visibility, and result type. Without an expected type, write
`const counter = Counter.new(40);`.

## Inferred struct literals

When the target type is known, you can drop the type name and write `.{ .field = value, ... }`.
That happens in a `const` or `var` with a type annotation, in a `return`, or as a
function argument:

```ara
const Point = struct { x: i32, y: i32 };

fn origin() Point {
    return .{ .x = 0, .y = 0 };
}

fn main() u8 {
    const p: Point = .{ .x = 3, .y = 4 };
    if (p.x != 3 or p.y != 4) return 1;
    if (origin().x != 0) return 2;
    return 42;
}
```

Every direct field must still be initialized. Use the inferred `.{ .x = ..., .y = ... }`
form whenever context supplies the type.

Here is the same kind of literal given a wrong count of fields. The field `y` is
missing, so the compiler stops with `A3009`:

<CompilerSays
  code={`const Point = struct { x: i32, y: i32 };

fn main() u8 {
    const p: Point = .{ .x = 3 };
    return @truncate(u8, p.x);
}`}
  mark={4}
  error="A3009"
  message="missing struct field initializer"
  help="make both sides use the same type or apply an explicit conversion"
  at="main.ara:4:22"
/>

## Field defaults

A field can declare a default with `field: Type = expr`. A struct literal can then
leave that field out. The default is analyzed at each literal site as if you had
written it there. Fields without a default stay mandatory:

<Program
  file="config.ara"
  code={`const Config = struct {
    name: []const u8 = "default",
    retries: u8 = 3,
    verbose: bool = false,
};

fn main() u8 {
    const all_defaults: Config = .{};
    if (all_defaults.retries != 3) return 1;

    // Omitted fields keep their defaults; supplied fields override them.
    const custom: Config = .{ .name = "custom", .retries = 9 };
    if (custom.name.len != 6) return 2;
    if (custom.verbose) return 3;
    return custom.retries + 33;
}`}
  exit={42}
  note="A literal that omits every field uses all three defaults. Defaults also work on a generic factory's result."
/>

Defaults work in inferred literals (`.{ ... }`) and on types that a generic type
factory produces. An instantiation inherits the factory's defaults, and any type
names in them resolve for the concrete arguments:

<Program
  file="pair.ara"
  code={`fn Pair(comptime K: type, comptime V: type) type {
    return struct {
        key: K,
        value: V,
        label: []const u8 = "pair",
    };
}

fn main() u8 {
    const pair: Pair(u32, u8) = .{ .key = 1, .value = 2 };
    if (pair.label.len != 4) return 1;
    return pair.value + 40;
}`}
  exit={42}
  note="`label` is omitted, so it takes the factory's default, pair."
/>

Defaults are ordinary expressions. They can use constants and call comptime-known
operations. They cannot refer to other fields of the same literal, or to locals of
the function that builds the literal.

Each default is evaluated at each literal site, not once at the declaration.

## Layout: `packed` and `extern`

By default, Ara arranges struct fields for good hardware alignment. For a binary
protocol or a C library, choose a layout explicitly:

<Program
  file="layout.ara"
  code={`// Byte-packed, alignment 1: fields sit back-to-back with no padding.
const PacketHeader = packed struct {
    version: u8,
    flags: u8,
    length: u16,
};

// Guaranteed C ABI struct layout:
const CInteropPayload = extern struct {
    tag: u32,
    data: u64,
};

fn main() u8 {
    if (@sizeOf(PacketHeader) != 4) return 1;
    return @truncate(u8, @sizeOf(CInteropPayload));
}`}
  exit={16}
  note="The packed header is 4 bytes. The extern payload is 16 bytes: a 4-byte tag, 4 bytes of padding, then the 8-byte data."
/>

| Layout | Meaning |
| --- | --- |
| `struct` | Default. Ara lays the fields out for good hardware alignment. |
| `packed struct` | Alignment 1. Fields sit back to back, with no interior or tail padding. This matches C `__attribute__((packed))` and `#pragma pack(1)`. |
| `extern struct` | The C ABI layout, guaranteed. |

A `packed struct` has no sub-byte integer type, so there are no `u1`, `u3`, or `u4`
fields. Every field is one byte or wider. Bit-level packing of sub-byte fields is
not implemented yet.

:::note[Pod qualification]
A `packed struct` or `extern struct` whose fields are themselves `Pod` satisfies the
built-in `Pod` constraint. That makes it usable for zero-copy views through
`@import("std.mem.mem")`. The checked interpretation is a `trust fn`, so the caller
marks the call. The slice constructors check divisibility and alignment before they
return borrowed views.
:::

<QuickCheck
  question="A method is declared `fn show(self: *const Self) u32`. Can its body write `self.value = 0;`?"
  options={[
    "Yes, a method can always change its fields",
    "*No. A `*const Self` receiver is read-only, and the assignment is `A3008`",
    "Yes, but only in a `pub` method",
  ]}
  explain="The receiver type decides what a method may do. Use `*Self` for a method that writes."
/>

## Arrays and slices

An **array**, `[N]T`, holds a fixed number of values of one type. A **slice**, `[]T`, is a
view of some of them: a pointer and a length. Both work as struct fields like any other
value:

<Program
  file="slices.ara"
  code={`const Pair = struct {
    left: u8,
    right: u8,
};

fn combine(pair: *Pair, values: []u8) u8 {
    pair.left = values[0];
    values[1] = pair.right;
    return pair.left + values[1];
}

fn main() u8 {
    var pair: Pair = .{ .left = 0, .right = 2 };
    var values: [2]u8 = [40, 0]; // Fixed-size array [N]T
    return combine(&pair, values[..]); // Slice []T
}`}
  exit={42}
  note="`values[..]` turns the fixed-size array into a slice. `combine` writes through it."
/>

| Type | Description |
| --- | --- |
| `[N]T` | Fixed-size array of `N` elements, stored inline |
| `[]T` | Mutable slice: a pointer and a `usize` length, with runtime bounds checks |
| `[]const T` | Immutable slice |
| `[:0]const u8` | NUL-terminated sentinel slice, used for string literals and C interop |

## Reflection

*Reflection* lets code ask questions about a type, such as its fields or size, while the
program is being compiled. It is an advanced tool, so skip this section and the next on
a first read. [Compile-time execution](/docs/guide/comptime) teaches the same ideas in order.

Reflection queries are compile-time descriptors. Enumeration follows source order.
A private type from another module cannot be named, so it cannot be reflected.

<Program
  file="reflect.ara"
  code={`const Point = struct { x: i32, y: i32 };

fn describe(comptime T: type) u8 {
    comptime if (reflect.kind(T) == "struct") return 1;
    comptime if (reflect.signed(T)) return 2;
    return 0;
}

fn countMembers(t: (i32, f64, i64)) usize {
    comptime const T = @TypeOf(t);
    var seen: usize = 0;
    comptime for (0..reflect.len(T)) |i| {
        comptime const E = reflect.elem_type(T, i);
        comptime if (reflect.kind(E) == "integer") {
            seen = seen + 1;
        }
    }
    return seen;
}

fn Matrix(comptime T: type, comptime Rows: usize, comptime Cols: usize) type {
    return reflect.Struct(.{
        .name = "Matrix",
        .fields = .{
            .{ .name = "values", .type = [Rows][Cols]T },
        },
    });
}

fn main() u8 {
    const P = reflect.Struct(.{
        .name = "Point",
        .fields = .{
            .{ .name = "x", .type = i32 },
            .{ .name = "y", .type = i32 },
        },
    });
    var p: P = .{ .x = 3, .y = 4 };
    const M = Matrix(u8, 2, 2);
    var m: M = .{ .values = [[1, 2], [3, 4]] };
    const tuple_count = countMembers((1, 2.5, 3));
    const d = describe(i32);
    if (p.x + p.y != 7) return 9;
    return m.values[0][0] + @truncate(u8, tuple_count) + d + 37;
}`}
  exit={42}
  note="1 from the matrix, 2 integer members in the tuple, 2 from `describe(i32)`, and 37."
/>

| Query | Result |
| --- | --- |
| `@typeInfo(T)` / `reflect.kind(T)` | `"integer"`, `"struct"`, `"enum"`, `"union"`, `"bool"`, … |
| `@typeName(T)` / `reflect.name(T)` | The type name (`"i32"`, `"Point"`, …) |
| `@sizeOf(T)` / `@alignOf(T)` | The layout, as a `usize` |
| `reflect.signed(T)` | Whether an integer type is signed (a compile-time `bool`) |
| `reflect.byte_slice(T)` | Whether a slice's element is `u8` (a compile-time `bool`) |
| `reflect.field_count(T)` | The number of user fields of a struct (a foldable `usize`) |
| `reflect.fields(T)` | `[]const { name, size, alignment, offset }`, empty for non-structs |
| `reflect.len(T)` | The element count of a **tuple type** (a foldable `usize`). `A3064` for non-tuples. |
| `reflect.elem_type(T, i)` | The element `type` of a tuple type at compile-time index `i`. `A3064` for non-tuples or an index out of range. |
| `reflect.enum_cases(T)` | `[]const { name, tag }` |
| `reflect.union_cases(T)` | `[]const { name, tag, size, alignment }` |
| `@enumFromInt(tag)` | An enum value from its discriminant. The type comes from context. |
| `enums.enumFromName` / `enums.enumFromInt` from `std.meta.enums` | A checked `?E` decoded from a name or a tag |

`reflect.kind(T)`, `reflect.signed(T)`, and `reflect.byte_slice(T)` fold at compile
time. A generic function can branch on them with `comptime if`, and the untaken arm
is never resolved, as `describe` above shows.

Tuple types are read by position with `reflect.len(T)` and `reflect.elem_type(T, i)`.
Both fold, so a compile-time loop reaches every element type. Asking either about a
non-tuple, or an out-of-range index, is the compile-time error `A3064`. It is never
a silent `0`. A tuple's element types exist only at compile time, so get them from
`@TypeOf` on a tuple-typed value, as `countMembers` does above.

### Type builders

`reflect.Struct`, `reflect.Enum`, and `reflect.Union` build types at compile time.
An invalid layout, such as a duplicate name or a missing `.name` or `.fields`, fails with
`error[A3046]`. A function can return the metatype `type`, as `Matrix` does above.

## Compile-time generation

`comptime for` runs its iterable at compile time and unrolls the body once for each
element. The loop variable is known at compile time. The body stays ordinary
runtime code unless an enclosing or explicit `comptime` context requires evaluation.
Runtime calls and local bindings are allowed in the body. Use `comptime const` or
`comptime if` for compile-time work inside one iteration. This suits tables, sums,
and field metadata taken from reflection.

`comptime generate { ... }` injects named declarations into the surrounding block.
A plain `comptime { ... }` keeps its bindings local.

<Program
  file="generate.ara"
  code={`const Point = struct {
    x: i32,
    y: i32,
};

fn main() u8 {
    var field_count: usize = 0;
    comptime for (reflect.fields(Point)) |_field| {
        field_count = field_count + 1;
    }
    if (field_count != 2) {
        return 1;
    }

    comptime generate {
        const generated_answer = 40 + 2;
        const generated_flag = true;
    }

    if (generated_answer != 42 or !generated_flag) {
        return 1;
    }
    return 42;
}`}
  exit={42}
  note="The two declarations inside `comptime generate` are visible after it, as if you had written them there."
/>

Compile-time evaluation is deterministic and has a resource budget. I/O,
randomness, threads, inline assembly, and unknown C effects are rejected. A budget
breach stops the compiler with an error, and it does not hang. A type factory,
`fn Name(comptime T: type, ...) type`, usually fits better than `comptime generate`
when callers need a named type. Reflection exposes semantic descriptors in source
order, and it respects module visibility. It is not runtime reflection by default.

## Struct inheritance

A struct can inherit fields and methods from base structs. It does this with an
`open struct` base and `struct(Base1, Base2) { ... }`. Multiple inheritance, explicit
initialization of named base subobjects, virtual overrides, and downcasting are
covered in [Generics & struct inheritance](/docs/guide/generics-and-inheritance). The
reference pages are [`open`](/docs/language-reference/keywords/open),
[`packed`](/docs/language-reference/keywords/packed), and
[`extern`](/docs/language-reference/keywords/extern).

<Recap>

- A struct is a `const` binding of `struct { ... }`. Static constructors have no `self`.
- The receiver decides what a method may do: `*Self` writes, `*const Self` reads.
- Literals are `.{ ... }`, and fields with defaults may be left out.
- The layout is `struct` by default, `packed struct` for a bytes-exact format, and `extern struct` for C.
</Recap>

<NextUp prev="Control flow" prevHref="/docs/guide/basics-control-flow" next="switch & patterns" nextHref="/docs/guide/pattern-matching" />
