---
title: Compile-Time Reflection (`reflect`)
description: Inspect types, fields, enum/union cases, contract conformance, secrets, and tuple elements at compile time.
sidebar:
  label: Reflection
  icon: sparkles
---

# Compile-Time Reflection (`reflect`)

`reflect` is a built-in compile-time namespace for inspecting types and generating
per-field or per-case code with `comptime if` and `comptime for`. Every query
folds during semantic analysis with zero runtime metadata by default.

<Status id="language.compile-time" />

## Query inventory

| Query | Result | Operands / Notes |
| --- | --- | --- |
| `reflect.kind(T)` | `[]const u8` | Kind tag string (`"struct"`, `"enum"`, `"union"`, `"void"`, etc.) |
| `reflect.name(T)` | `[]const u8` | Display name of `T` |
| `reflect.signed(T)` | `bool` | `true` for signed scalar types (`i8`..`i128`, `isize`, floats) |
| `reflect.byte_slice(T)` | `bool` | `true` for `[]u8`, `[]const u8`, `[:0]u8`, `[:0]const u8` |
| `reflect.field_count(T)` | `usize` | User-declared field count for a struct (`0` for non-structs) |
| `reflect.fields(T)` | slice of field descriptors | Struct/tuple descriptors with `.name`, `.size`, `.alignment`, `.offset`, `.is_secret` |
| `reflect.enum_cases(T)` | slice of case descriptors | Enum descriptors with `.name`, `.tag` |
| `reflect.union_cases(T)` | slice of case descriptors | Union descriptors with `.name`, `.tag`, `.size`, `.alignment` |
| `reflect.implements(T, Contract)` | `bool` | `true` if `T` has an `impl` witness for `interface` `Contract` |
| `reflect.is_secret(T)` | `bool` | `true` if `T` is a struct marked `@(secret)` |
| `reflect.len(T)` | `usize` | Element count of a tuple type (`A3064` for non-tuples) |
| `reflect.elem_type(T, i)` | `type` | Element `type` at compile-time index `i` of a tuple (`A3064` if non-tuple or out of range) |
| `reflect.payloadType(T)` | `type` | Payload/element `type` of an optional, error union, array, slice, or pointer (`A3064` otherwise) |
| `reflect.typeMeta(T, M)` | `?M` | Compile-time `@meta(M{ ... })` value attached to struct `T`, or `null` if absent (`A3080` on duplicate type, `A3081` on non-const/resource value) |
| `reflect.fieldMeta(T, "field", M)` | `?M` | Compile-time `@meta(M{ ... })` value attached to field `"field"` of struct `T`, or `null` if absent |

## Rules

<Rules>
  <Rule n="R1">Every `reflect.*` query requires a compile-time `type` argument (incomplete/unsized types by value are rejected).</Rule>
  <Rule n="R2">`reflect.fields(T)` excludes compiler-synthesized base/closure fields and reflects user-declared fields in source order, respecting `@(secret)` via `.is_secret`.</Rule>
  <Rule n="R3">Tuple element types are compile-time-only values and cannot be stored in runtime field descriptors; use `reflect.len(T)` and `reflect.elem_type(T, i)` inside `comptime for (0..reflect.len(T))` to inspect tuples.</Rule>
  <Rule n="R4">`reflect.implements(T, Contract)` requires `Contract` to name an `interface` (**A3009** otherwise).</Rule>
</Rules>

## Example: walking fields and checking tuple elements

```ara
const Point = struct {
    x: i32,
    y: i32,
};

fn fieldCount(comptime T: type) usize {
    var count: usize = 0;
    comptime for (reflect.fields(T)) |_field| {
        count = count + 1;
    }
    return count;
}

fn firstTupleSize(comptime Pair: type) usize {
    const First = reflect.elem_type(Pair, 0);
    return @sizeOf(First);
}
```

## Related

- [Compile-time evaluation guide](/docs/guide/comptime)
- [Tuples](/docs/language-reference/types/tuples)
- [`@sizeOf` / `@alignOf` / `@typeName` / `@typeInfo`](/docs/language-reference/builtins/sizeof)
- [`@(secret)`](/docs/language-reference/attributes/secret)
