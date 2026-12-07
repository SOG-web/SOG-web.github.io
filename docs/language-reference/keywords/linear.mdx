---
title: "linear"
description: Declare a type whose values must be consumed exactly once and can never be silently dropped.
sidebar:
  label: linear
---

<RefHeader kind="Keyword · Modifier" status="language.provenance" />

## Syntax

```ara
const Tx = linear struct { ... };
const Packet = linear extern struct { ... };    // combines with extern, packed, open
const Phase = linear enum { ... };
const Shape = linear union(enum) { ... };

fn commit(self: move Self) !void { ... }        // a consuming method
```

## Rules

<Rules>
  <Rule n="R1">A *linear* value must be used up. Every path through the code must consume it. It is a resource that may never be silently dropped.</Rule>
  <Rule n="R2">`linear` is a modifier on the container that a `const` binds directly: `const Name = linear struct { ... };`. It also implies `@(resource)`, so the value moves instead of copying.</Rule>
  <Rule n="R3">A value is consumed by a method that takes `self: move Self`, by passing it to any `move` parameter, by returning it, or by `trust { @forget(x) };`. Reading a field, taking its address, or passing it to an unmarked or `mut` parameter only borrows.</Rule>
  <Rule n="R4">A linear value still owned at the end of its scope is **A3047**. One consumed on some paths but not others is **A3048**. There is no drop flag for a linear value. The check also runs at every early exit (`return`, `return error.X`, `try`, `break`, `continue`), reported at the exit.</Rule>
  <Rule n="R5">A consuming method can return an error, which a `drop fn` cannot. That is the reason to choose `linear` for a transaction, a socket whose close can fail, or a request that must get one reply.</Rule>
  <Rule n="R6">`@(discardable)` conflicts with `linear`. A linear value can never be ignored.</Rule>
  <Rule n="R7">`@(must_use)` was removed. Write `linear struct`, `linear enum`, or `linear union` instead.</Rule>
  <Rule n="R8">`linear` is still an ordinary identifier outside this position, so a field can be named `linear`.</Rule>
</Rules>

## Example: a transaction that must finish

<Program
  file="tx.ara"
  code={`const Tx = linear struct {
    const Self = @This();
    log: *u8,
    pending: u8,

    fn begin(log: *u8) Self {
        return .{ .log = log, .pending = 0 };
    }

    fn write(self: mut Self, value: u8) void {
        self.pending += value;
    }

    fn commit(self: move Self) !void {          // R3 + R5: consumes self
        if (self.pending > 100) {
            self.rollback();
            return error.TooLarge;
        }
        self.log.* += self.pending;
        trust { @forget(self) };
    }

    fn rollback(self: move Self) void {
        trust { @forget(self) };
    }
};

fn transfer(log: *u8, amount: u8) !void {
    var tx = Tx.begin(log);
    tx.write(amount);
    try tx.commit();
}

pub fn main() u8 {
    var log: u8 = 0;
    transfer(&log, 30) catch {};
    transfer(&log, 200) catch {};              // rolled back
    transfer(&log, 12) catch {};
    if (log != 42) return 1;                  // 30 + 12
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3047`](/docs/language-reference/diagnostics) | Linear value not consumed before the end of its scope | Consume it with a `move self` method, a `move` parameter, a return, or `trust { @forget(x) };` |
| [`A3048`](/docs/language-reference/diagnostics) | Linear value consumed on some paths only | Consume it on every path |
| [`A3028`](/docs/language-reference/diagnostics) | `forget` used outside `trust` | Wrap it in `trust { ... }` |

<CompilerSays
  file="leak.ara"
  code={`const Token = linear struct {
    id: u64,
};

pub fn main() u8 {
    const tok = Token { .id = 1 };
    return 0;
}`}
  mark={6}
  error="A3047"
  message="linear resource was not consumed before end of scope"
  help="consume the linear resource with a consuming method, transfer with 'move', or suppress with 'trust { forget(...) }'"
  at="leak.ara:6:11"
/>

<CompilerSays
  file="finish.ara"
  code={`const Token = linear struct {
    id: u64,
};

fn consume(tok: move Token) void {
    trust { forget(tok) };
}

pub fn main() u8 {
    const tok = Token { .id = 1 };
    if (true) {
        consume(move tok);
    } else {
        _ = 1;
    }
    return 0;
}`}
  mark={10}
  error="A3048"
  message="linear resource is not consumed on all execution branches"
  help="ensure the linear resource is consumed on all execution branches"
  at="finish.ara:10:11"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/values">Plain, resource, linear</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/forget">forget</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/move">move and mut</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/resource">@(resource)</RelatedLink>
</Related>
