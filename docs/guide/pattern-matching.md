---
title: Switch, patterns & destructuring
description: Choose a branch with one exhaustive switch, take structs, tuples, and tagged unions apart with patterns, and add guards and ranges to an arm.
sidebar:
  label: switch & patterns
---

<ChapterHeader part="Part I · Basics" minutes={10} status="language.control-flow" needs="Structs & methods" needsHref="/docs/guide/structs-and-methods" />

Ara chooses a branch with one construct, `switch`. It is an expression, and it is
exhaustive: the compiler rejects a `switch` that misses a case. The same pattern
language also takes apart structs, tuples, and tagged unions, and it binds names
in a `const` or `var` declaration. This chapter shows each use. The complete rules for the
keyword are on the [`switch`](/docs/language-reference/keywords/switch) reference page.

<Objectives>
  <li>write an exhaustive `switch` expression that returns a value</li>
  <li>destructure structs and tuples in a `switch` or a declaration</li>
  <li>read a tagged-union payload with `=> |name|`</li>
  <li>add a guard, or a range of values, to an arm</li>
</Objectives>

## One `switch` for every choice

A `switch` takes a parenthesized value and checks it against each arm in order. The
`_` arm catches everything that no earlier arm matched:

<Program
  file="grades.ara"
  code={`fn classify(score: u8) []const u8 {
    return switch (score) {
        90..=100 => "Grade A",
        80..=89 => "Grade B",
        70..=79 => "Grade C",
        _ => "Needs Improvement",
    };
}

fn main() u8 {
    const grade = classify(85);
    if (grade.len != 7) return 1;
    return 42;
}`}
  exit={42}
  note="`classify(85)` returns Grade B, which has 7 bytes."
/>

The value being tested, the *scrutinee*, is in parentheses: `switch (status) { ... }`. Ara
has no `match`. `switch` does that job.

A switch that leaves a case out is rejected with `A3016`. Add the missing arm, or add
a `_` fallback:

<CompilerSays
  code={`const Color = enum { red, green, blue };

fn name(c: Color) []const u8 {
    return switch (c) {
        .red => "red",
        .green => "green",
    };
}

fn main() u8 {
    return @truncate(u8, name(.red).len);
}`}
  mark={4}
  error="A3016"
  message="switch does not cover every case"
  help="add arms for every missing case or add a `_` fallback arm"
  at="main.ara:4:12"
/>

## Struct and tuple patterns

Destructuring uses one unified pattern syntax, `{ ... }` (OLA-2796), in `switch`
arms, declarations, parameters, and loop captures. In a struct pattern each entry
names a field — `{ x, y }` binds `x` and `y`, `{ x: px }` renames the binding, and
`{ x: 0 }` tests a literal. Every field must be named unless the pattern ends with
`..`, which ignores the rest (so a linear field is never dropped silently); write `_`
for one field to ignore it without binding. In a tuple or fixed-size array pattern
the entries are positional: `{ a, _, c }` binds the first and third positions. An arm
can also carry a guard, `if condition`, that must hold for the arm to match. Note this
is pattern-only syntax: in expression position `.{ }` is still an
[inferred struct literal](/docs/guide/structs-and-methods) and `{ }` is a block.

<Program
  file="destructure.ara"
  code={`const Point = struct {
    x: i32,
    y: i32,
};

fn describe_point(p: Point) i32 {
    return switch (p) {
        { x: 0, y: 0 } => 0,
        { x, y } if x == y => x * 2,
        { x, y: _ } => x,
    };
}

fn classify_pair(pair: (i32, i32)) []const u8 {
    return switch (pair) {
        { 0, 0 } => "Origin",
        { x, 0 } => "On X axis",
        { 0, y } => "On Y axis",
        { x, y } => "In quadrant",
    };
}

fn main() u8 {
    if (classify_pair((0, 5)).len != 9) return 1;
    return @truncate(u8, describe_point(.{ .x = 3, .y = 3 }));
}`}
  exit={6}
  note="`describe_point` takes the guarded arm (x == y), so it returns 3 * 2."
/>

A struct has no tag to switch on. So a struct pattern counts as a catch-all when
every field is a binding or `_`, with no literal condition. A bare `_` arm also
works.

## Declarations use the same patterns

The pattern language also binds a `const` or `var`. A declaration pattern always
matches, because it names every position or skips it with `_`. So it has no
exhaustiveness rule to satisfy. Like any other binding, it is written inside a
function body, not at module scope.

<Program
  file="declare.ara"
  code={`fn pair(key: []const u8, generation: u32) ([]const u8, u32) {
    return (key, generation);
}

pub fn main() u8 {
    const { a, b } = pair("t1", 7);
    const { c, d } = pair("t2", 9);
    const { _, current } = pair("t3", 11);
    if (a.len != c.len) return 1;
    if (b + d + current != 27) return 2;
    return 42;
}`}
  exit={42}
  note="`const { c, d } = ...` destructures positionally, exactly like the tuple pattern in a `switch` arm."
/>

`return key, generation;` is accepted as the same thing as `return (key, generation);`:
both build one tuple, which a `{ ... }` pattern then binds.

Mutability belongs to the binding: `var { a, b } = ...` makes both names mutable. A
single entry may also be written `var`, as in `{ var reg, auth, .. }: mut ctx` in a
parameter, which binds just that name mutable.

Patterns nest. A struct pattern destructures a named aggregate. A `var` pattern
makes every name it binds mutable:

<Program
  file="nested.ara"
  code={`const Position = struct { x: i32, y: i32 };

fn pair(key: []const u8, generation: u32) ([]const u8, u32) {
    return (key, generation);
}

pub fn main() u8 {
    const { { low, high }, top } = ((1, 2), 3);
    const pos = Position { .x = 1, .y = 2 };
    const { x, y } = pos;
    if (low != 1) return 1;
    if (high != 2) return 2;
    if (top != 3) return 3;
    if (x != y - 1) return 4;
    var { left, right } = pair("t5", 13);
    right = right + 1;
    if (right != 14) return 5;
    _ = left;
    return 42;
}`}
  exit={42}
/>

A `const` pattern binds read-only names. In the example above, `left` and `right`
are both mutable, because the `var` pattern binds them.

## Tagged unions and payloads

A `union(enum)` is a tagged union. Each case has a name, and a case can carry a
payload. A `switch` on a tagged union binds the payload with `=> |name|`, or
destructures a struct/tuple/array payload inline with `.Connected({ fd, port })`
(and `some({ ... })` for optionals):

<Program
  file="status.ara"
  code={`const NetworkStatus = union(enum) {
    Connected: u32,
    Disconnected,
    Reconnecting: u8,
};

fn status_code(status: NetworkStatus) u8 {
    return switch (status) {
        .Connected => |ip| if (ip == 0x7F000001) 1 else 2,
        .Disconnected => 3,
        .Reconnecting => |attempt| attempt,
    };
}

fn main() u8 {
    const a = NetworkStatus { .Connected = 0x7F000001 };
    const b = NetworkStatus { .Disconnected };
    const c = NetworkStatus { .Reconnecting = 37 };
    return status_code(a) + status_code(b) + status_code(c);
}`}
  exit={41}
  note="1 for the loopback address, 3 for `Disconnected`, and 37 from the payload. A case with no payload is written as a bare name."
/>

### Choosing a container

| Container | Use |
| --- | --- |
| `const Color = enum { red, green, blue };` | Unit tags with a scalar discriminant layout |
| `const Status = union(enum) { connected: u32, disconnected };` | Tagged alternatives with payload storage |
| `const Bits = union { integer: i64, float: f64 };` | Untagged overlapping storage, when an outside invariant decides which field is active |

`union(enum)` supplies the tag for exhaustiveness checks and for `=> |capture|`
payload binding. A plain `union` is the untagged container for overlapping storage.
It is not a second spelling of a tagged sum type. The names of variants are a style
choice. Guards and capture binding follow Ara's rules either way.

### How a tagged union is stored

This is background. Skip it on a first read.

A `union(enum)` takes one discriminant plus one payload area. The payload area is
sized and aligned for the largest case. It does not reserve space for every case.
A union of `u8`, `u64`, and `u16` is therefore 16 bytes. That is a 1-byte tag, padding
up to the 8-byte payload alignment, then the 8-byte payload. A layout that stored
every case inline would need at least 11 bytes before rounding.

Cases overlap in the same storage. Only the active case is initialized, and the
discriminant says which one it is. Building a value writes only the chosen case.
A `switch` reads the tag and reads the active payload from the shared area.

The discriminant is the smallest integer that names every case. That is 8 bits up to
256 cases, 16 bits up to 65 536, and 32 bits beyond that. A union whose cases are all
unit cases is just a discriminant. `@sizeOf` and `@alignOf` report this storage.

This representation is private to the compiler. It is not a stable ABI. Ordinary
Ara aggregates are deterministic for a given compiler version and target, but not
across versions or targets. A type that asks for a fixed representation, such as an
`extern struct`, a `packed struct`, or a C raw union, keeps its C layout. Nullable
pointer types do not yet use the null pointer as a niche, so `?*T` still carries a
discriminant.

## Range alternatives

Put several values or ranges in one arm, separated by `|`:

<Program
  file="ranges.ara"
  code={`fn is_small_or_mid(n: u8) bool {
    return switch (n) {
        0..=9 | 20..=25 => true,
        _ => false,
    };
}

fn main() u8 {
    if (!is_small_or_mid(3)) return 1;
    if (is_small_or_mid(15)) return 2;
    return 42;
}`}
  exit={42}
/>

## Resource safety in patterns

A `switch` over an enum or tagged union can carry a resource, meaning a value with
a `drop fn`, an `@(resource)` type, or a `linear` type. The rules are:

- Capturing a payload with `=> |name|` moves a resource payload's ownership into that arm.
- An arm that discards a resource runs its destructor. This prevents leaks of memory or handles.
- For a `linear` resource, every arm must consume the payload the same way. Otherwise the compiler reports `A3048` (branch-inconsistent consumption).

```ara
const Session = linear struct {
    const Self = @This();

    id: u32,
    pub fn close(self: move Self) void {}
};

const MaybeSession = union(enum) {
    Active: Session,
    Closed,
};

fn drain(s: MaybeSession) void {
    switch (s) {
        .Active => |sess| sess.close(), // capture consumes Session
        .Closed => {},
    }
}
```

:::note[Read this with ownership]
The full rules for moves, drops, and linear values are in [Memory](/docs/guide/memory),
and the cleanup rules are in [Errors & cleanup](/docs/guide/errors-and-cleanup). The keyword
pages are [`enum`](/docs/language-reference/keywords/enum),
[`union`](/docs/language-reference/keywords/union), and
[`linear`](/docs/language-reference/keywords/linear).
:::

<QuickCheck
  question="A `switch` over a `Color` enum handles `.red` and `.green` only, with no `_` arm. What does the compiler do?"
  options={[
    "It compiles, and the missing case returns 0",
    "*It rejects the switch with A3016",
    "It compiles, and the missing case is an error at runtime",
  ]}
  explain="A `switch` expression must cover every case. Add the missing arm, or a `_` fallback arm."
  hint="Exhaustive means the compiler checks the cases at build time, so there is no silent default."
/>

<Recap>
- One `switch` chooses the branch. It is exhaustive, so every case must be covered or have a `_` arm.
- `{ ... }` patterns destructure structs (by field name), tuples, and arrays (by position). A guard adds a condition to an arm.
- A declaration pattern binds several names at once, and `var` makes them mutable.
- A tagged union's payload is read with `=> |name|`. Its storage is shared by all cases.
</Recap>

<NextUp prev="Structs & methods" prevHref="/docs/guide/structs-and-methods" next="Loops & iterators" nextHref="/docs/guide/iterators-and-loops" />
