---
title: "move / mut"
description: Hand over ownership with move, or lend a value for writing with mut.
sidebar:
  label: move · mut
---

<RefHeader kind="Keyword · Modifier" status="language.provenance" />

## Syntax

```ara
var b = move a;                 // move a value into a new binding

fn peek(t: Tag) u8 { ... }              // read-only borrow
fn rename(t: mut Tag, id: u8) void { ... }   // exclusive, writable borrow
fn consume(t: move Tag) void { ... }    // takes ownership

peek(t);
rename(mut t, 4);
consume(move t);

const sink: fn(move Tag) void = consume;   // modes are part of a function type
```

## Rules

<Rules>
  <Rule n="R1">A parameter has exactly one of three modes. Unmarked borrows read-only, `mut` borrows exclusively and may write, and `move` owns. There is no implicit pass by value.</Rule>
  <Rule n="R2">The call site repeats the mode: `rename(mut t, 4)`, `consume(move t)`. A bare argument for a `move` parameter of a resource type would be a copy, which is **A3022**.</Rule>
  <Rule n="R3">`move place` takes the value out of `place`. The destination becomes the owner and inherits the duty to drop. The place is left uninitialized, and reading it is **A3021** until you assign it again.</Rule>
  <Rule n="R4">A `move` argument given to a parameter that only borrows is **A3066**. A `mut` argument must go to a `mut` parameter.</Rule>
  <Rule n="R5">A `mut` borrow is exclusive for the length of the call. The same value cannot be passed twice as `mut`, or as `mut` and as a read-only borrow, in one call. Two read-only borrows of the same value are fine.</Rule>
  <Rule n="R6">A `move` parameter is dropped by the callee when its scope ends, unless the callee moves it on or returns it.</Rule>
  <Rule n="R7">A value moved on only some paths gets a hidden drop flag and is still dropped exactly once. A linear value gets no drop flag, and a partial consumption is **A3048**.</Rule>
  <Rule n="R8">`move` also applies to a single field of a struct without its own `drop fn` (a partial move). A field of a type with a `drop fn` cannot be moved out (**A3060**), nor can an array element by a runtime index (**A3061**).</Rule>
  <Rule n="R9">Modes belong to the function type: `fn(move A) void` and `fn(A) void` are different types. A function with the C calling convention has no modes.</Rule>
  <Rule n="R10">A drop-carrying value cannot be moved out of borrowed storage: `move` through a `mut` or read-only parameter, or through a `*const` pointer or `[]const` view, is **A3074**, because the owner would drop the same value again. Take the value with a `move` parameter instead. Moving through an owning mutable `*T` is still allowed.</Rule>
  <Rule n="R11">Borrowing a value that has had a field moved out (`&pair`, `mut pair`, or passing `pair` to a borrowing parameter) is **A3021**, because the callee could read the moved field.</Rule>
</Rules>

## Example: the three modes

<Program
  file="modes.ara"
  code={`const Tag = struct {
    const Self = @This();
    id: u8,
    log: *u8,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + self.id;
    }
};

fn peek(t: Tag) u8 {
    return t.id;                 // R1: read-only borrow
}

fn rename(t: mut Tag, id: u8) void {
    t.id = id;                   // R1: the caller sees this
}

fn consume(t: move Tag) void {
    _ = t.id;                    // R6: t drops when this function returns
}

pub fn main() u8 {
    var log: u8 = 0;
    var t: Tag = .{ .id = 1, .log = &log };
    _ = peek(t);                 // t is still owned here
    rename(mut t, 4);            // t.id is now 4
    consume(move t);             // R2 + R6: dropped inside consume, log = 4
    if (log != 4) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: reinitializing a moved-from variable

<Program
  file="reinit.ara"
  code={`const Tag = struct {
    const Self = @This();
    id: u8,
    log: *u8,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + self.id;
    }
};

pub fn main() u8 {
    var log: u8 = 0;
    {
        var a: Tag = .{ .id = 1, .log = &log };
        var b = move a;                          // R3: a is now uninitialized
        a = .{ .id = 4, .log = &log };           // a owns a new Tag
        _ = b.id;
    };                                           // b (id 1) drops, then a (id 4)
    if (log != 14) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3021`](/docs/language-reference/diagnostics) | Value used after it was moved or dropped | Reinitialize it before use |
| [`A3022`](/docs/language-reference/diagnostics) | A resource would be copied | Write `move value` |
| [`A3066`](/docs/language-reference/diagnostics) | `move` argument passed to a borrowing parameter | Make the parameter `move`, or remove `move` at the call |
| [`A3074`](/docs/language-reference/diagnostics) | Value moved out of a `mut` or read-only borrow | Take a `move` parameter, or borrow instead of moving |
| [`A3060`](/docs/language-reference/diagnostics) | Field moved out of a type with a custom `drop fn` | Move the whole value |
| [`A3061`](/docs/language-reference/diagnostics) | Array element moved by a runtime index | Use a compile-time index or move the whole array |

<CompilerSays
  file="m3066.ara"
  code={`const Tag = struct {
    const Self = @This();
    id: u8,
    log: *u8,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + self.id;
    }
};

fn peek(t: Tag) u8 {
    return t.id;
}

pub fn main() u8 {
    var log: u8 = 0;
    var t: Tag = .{ .id = 1, .log = &log };
    return peek(move t);
}`}
  mark={18}
  error="A3066"
  message="a `move` argument cannot be transferred to a parameter that borrows; only a `move` parameter can own a drop-carrying value"
  help="declare the parameter `move` to take ownership of the value (the callee then drops it when its scope ends), or drop the `move` at the call site to pass a read-only borrow instead"
  at="m3066.ara:18:17"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/moves-and-drops">Moves, drops, parameters</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/drop">drop and drop fn</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/linear">linear</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/fn">fn</RelatedLink>
</Related>
