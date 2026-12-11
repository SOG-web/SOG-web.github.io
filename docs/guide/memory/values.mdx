---
title: Plain, resource, linear
description: "The three kinds of value in Ara: plain values copy, resources move and clean up once, linear values must be used up. How a type picks its kind, and the attributes that tune it."
sidebar:
  label: Plain, resource, linear
---

<ChapterHeader part="Part II · Memory" minutes={14} status="language.provenance" needs="Memory, the map" needsHref="/docs/guide/memory" />

Every type in Ara belongs to one of three kinds. The kind is decided by the type's
declaration, never by how you use it, and it controls two things: what `=` does,
and what has to happen before a scope ends.

<Objectives>
  <li>tell at a glance whether a type is plain, resource or linear</li>
  <li>move a resource and predict exactly when its `drop fn` runs</li>
  <li>design a linear type whose misuse is a compile error</li>
  <li>pick the right attribute: `@(resource)`, `@(discardable)`, `linear`</li>
</Objectives>

## All three in one program

<Trace
  title="three kinds, one main"
  file="kinds.ara"
  code={`fn main() u8 {
    const a: Point = .{ .x = 1, .y = 2 };
    var b = a; // plain: a copy
    b.x = 40;

    var hits: u8 = 0;
    {
        var c: Counter = .{ .hits = &hits };
        var d = move c; // resource: ownership moves
        _ = d.hits;
    }; // d drops: hits = 1

    const sock: Socket = .{ .fd = 1 };
    const closed = sock.close(); // linear: used up

    return @truncate(u8, a.x + b.x) + hits + closed;
}`}
  lanes={[
    { id: "a", label: "a", note: "Point · plain" },
    { id: "b", label: "b", note: "Point · plain" },
    { id: "c", label: "c", note: "Counter · resource" },
    { id: "d", label: "d", note: "Counter · resource" },
    { id: "sock", label: "sock", note: "Socket · linear" },
  ]}
  steps={[
    { line: 2, title: "A plain value", note: "a is a Point: two integers, no cleanup. It can be copied as often as you like." },
    { line: 3, title: "= copies a plain value", note: "b gets its own copy. Changing b.x on the next line leaves a untouched." },
    { line: 8, title: "A resource is born", note: "Counter has a drop fn, so c is a resource with exactly one owner." },
    { line: 9, title: "move hands it over", note: "d becomes the owner. c is now moved-from: reading it is error A3021, and nothing will drop it." },
    { line: 11, title: "The owner's scope ends", note: "d goes out of scope and Counter's drop fn runs once, setting hits to 1.", tone: "drop" },
    { line: 13, title: "A linear value", note: "Socket is a linear struct. Unlike a resource, it may not simply fall out of scope.", tone: "warn" },
    { line: 14, title: "Used up by a move self method", note: "close takes self by move, which consumes sock. Delete this line and the build fails with A3047." },
    { line: 16, title: "1 + 40 + 1 + 1 = 43", note: "a.x is still 1, b.x is 40, one drop happened, and close returned the fd.", tone: "drop" },
  ]}
  segments={[
    { lane: "a", from: 0, to: 7, kind: "own" },
    { lane: "b", from: 1, to: 7, kind: "own" },
    { lane: "c", from: 2, to: 3, kind: "own" },
    { lane: "c", from: 3, to: 4, kind: "moved" },
    { lane: "d", from: 3, to: 4, kind: "own" },
    { lane: "sock", from: 5, to: 6, kind: "linear" },
  ]}
  links={[
    { from: "a", to: "b", at: 1, kind: "copy", label: "copy" },
    { from: "c", to: "d", at: 3, kind: "move", label: "move" },
  ]}
  marks={[
    { lane: "a", at: 0, kind: "start" },
    { lane: "b", at: 1, kind: "start" },
    { lane: "c", at: 2, kind: "start" },
    { lane: "d", at: 4, kind: "drop", label: "drop fn" },
    { lane: "sock", at: 5, kind: "start" },
    { lane: "sock", at: 6, kind: "end", label: "consumed" },
    { lane: "a", at: 7, kind: "check", label: "43" },
  ]}
/>

The whole file, with the three type declarations:

<Program
  file="kinds.ara"
  code={`const Point = struct {
    x: i32,
    y: i32,
};

const Counter = struct {
    const Self = @This();

    hits: *u8,

    drop fn(self: *Self) void {
        self.hits.* += 1;
    }
};

const Socket = linear struct {
    const Self = @This();

    fd: i32,

    fn close(self: move Self) u8 {
        const fd = self.fd;
        trust { @forget(self) };
        return @truncate(u8, fd);
    }
};

fn main() u8 {
    const a: Point = .{ .x = 1, .y = 2 };
    var b = a; // plain: a copy
    b.x = 40;

    var hits: u8 = 0;
    {
        var c: Counter = .{ .hits = &hits };
        var d = move c; // resource: ownership moves
        _ = d.hits;
    }; // d drops: hits = 1

    const sock: Socket = .{ .fd = 1 };
    const closed = sock.close(); // linear: used up

    return @truncate(u8, a.x + b.x) + hits + closed;
}`}
  output=""
  exit={43}
/>

`close` ends with `trust { @forget(self) }`. That is how a consuming method tells
the compiler "I have taken care of this value, do not clean it up again". It is
covered properly in [Trust and raw pointers](/docs/guide/memory/trust-and-raw);
for now, read it as "used up".

## The rule table

| Kind | How a type gets it | `var b = a;` | At scope end | Leaves a scope by |
| --- | --- | --- | --- | --- |
| **Plain** | the default: numbers, `bool`, pointers, slices, function values, and structs, arrays, tuples and unions made only of plain parts | copies; both stay usable | nothing happens | copy, return, store |
| **Resource** | declares a `drop fn`, **or** contains a field, element or base that is a resource, **or** is marked `@(resource)` | error **A3022**; write `move a` | its `drop fn` (if any) runs once, for the current owner only | `move` into a binding, a `move` parameter, or a return |
| **Linear** | declared `linear struct` (also `linear enum`, `linear union`) | error **A3022**; write `move a` | error **A3047** if still owned, **A3048** if only some paths used it | being consumed (see below) |

Two consequences of "or contains a resource" are worth spelling out:

- A plain-looking struct with a resource field is a resource. You cannot copy it,
  and when it is dropped every field's `drop fn` runs once.
- A pointer *to* a resource is plain. `*Counter` copies freely; what it points at
  still has exactly one owner. Whether that pointer may outlive the owner is the
  subject of [Pointers and views](/docs/guide/memory/views).

<Program
  file="contains.ara"
  code={`const Counter = struct {
    const Self = @This();

    hits: *u8,

    drop fn(self: *Self) void {
        self.hits.* += 1;
    }
};

// No drop fn of its own, but both fields are resources,
// so Holder is a resource too.
const Holder = struct {
    first: Counter,
    second: Counter,
};

fn main() u8 {
    var hits: u8 = 0;
    {
        var h: Holder = .{
            .first = .{ .hits = &hits },
            .second = .{ .hits = &hits },
        };
        var moved = move h;
        _ = moved.first.hits;
    };
    return hits; // each field dropped exactly once
}`}
  output=""
  exit={2}
/>

## Resources: one owner, one cleanup

Copying a resource would create a second owner, and the `drop fn` would run twice.
Ara refuses, and it never moves for you behind your back either:

<CompilerSays
  file="copy.ara"
  code={`fn main() u8 {
    var hits: u8 = 0;
    {
        var c: Counter = .{ .hits = &hits };
        var d = c;
        _ = d.hits;
    };
    return hits;
}`}
  mark={5}
  error="A3022"
  message="resource value cannot be copied implicitly"
  help="write `move value` to transfer it, take a pointer to view it, or call a type-defined duplication method"
  at="copy.ara:5:17"
/>

The help line lists your three real options:

| You want | Write | What happens |
| --- | --- | --- |
| a new owner | `var d = move c;` | `c` is moved-from; only `d` drops |
| to look at it | `const p = &c;` or pass it to an unmarked parameter | `c` stays the owner; the view must not outlive it |
| a second, independent value | call a method the type provides, such as `c.clone()` | the type decides what duplication means |

### `@(resource)`: move-only, no cleanup code

Some values need one owner but no cleanup: a capability token, a ticket, an ID
that must not be duplicated. Mark the type `@(resource)` and it becomes
move-only without a `drop fn`:

```ara
@(resource)
const Ticket = struct { id: u64 };

fn main() u8 {
    var t: Ticket = .{ .id = 42 };
    var u = move t; // var u = t; would be A3022
    _ = u.id;
    return 0;
}
```

A resource that reaches the end of its scope is dropped silently. That is the
right default for memory and handles whose cleanup cannot fail. When silently
dropping a value would hide a bug, you want the third kind.

## Linear: the value must be used up

A linear value is a resource that may **never** be silently dropped. Every path
through the code must consume it. Use one where losing the value is a bug: a
transaction that must be committed or rolled back, a socket whose `close` can
fail, a request that must get exactly one reply.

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

    fn commit(self: move Self) !void {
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

fn main() u8 {
    var log: u8 = 0;
    transfer(&log, 30) catch {};
    transfer(&log, 200) catch {}; // rolled back
    transfer(&log, 12) catch {};
    return log;
}`}
  output=""
  exit={42}
  note="30 + 12. The 200 transfer was rolled back, and the compiler made sure nobody could forget to finish a Tx."
/>

`commit` returns `!void`. That is the point: a `drop fn` cannot report an
error, but a consuming method can, and the caller has to deal with it.

### Ways to consume a linear value

| Consumed by | Example |
| --- | --- |
| a method that takes `self: move Self` | `try tx.commit();` |
| passing it to any `move` parameter | `finish(move tx);` |
| returning it | `return move tx;` |
| destructuring it by move | `const { fd } = move sock;` |
| an explicit steal | `trust { @forget(tx) };` |

Destructuring a fresh result (`const { fd } = open();`) consumes it the same
way. Discarding a linear field inside a destructure (`..` or `_`) does not
consume that field, so the build still stops with A3047.

Reading a field (`tx.pending`), taking its address (`&tx`), or passing it to an
unmarked or `mut` parameter only *borrows*. None of those consume it.

### What the compiler checks

| State when the scope ends | Resource (`drop fn` / `@(resource)`) | Linear |
| --- | --- | --- |
| still owned | `drop fn` runs | **error A3047** |
| owned on some paths, moved on others | a hidden drop flag decides at run time | **error A3048** |
| moved on every path | nothing to do | fine, zero runtime cost |

Leave a linear value alone and the build stops:

<CompilerSays
  file="leak.ara"
  code={`fn main() u8 {
    const sock: Socket = .{ .fd = 3 };
    _ = sock.fd;
    return 0;
}`}
  mark={2}
  error="A3047"
  message="linear resource was not consumed before end of scope"
  help="consume the linear resource with a consuming method, transfer with 'move', or suppress with 'trust { forget(...) }'"
  at="leak.ara:2:11"
/>

Consume it on only one branch and the build also stops. Step through the two
paths:

<Trace
  title="consumed on one path only"
  file="finish.ara"
  code={`fn finish(sock: move Socket, fast: bool) void {
    if (fast) {
        sock.close();
    }
}`}
  lanes={[
    { id: "fast", label: "fast path", note: "fast == true" },
    { id: "slow", label: "slow path", note: "fast == false" },
  ]}
  steps={[
    { line: 1, title: "finish owns sock", note: "A move parameter makes the callee the owner, and with it the duty to consume the value." },
    { line: 2, title: "The paths split", note: "From here the compiler follows each branch separately." },
    { line: 3, title: "Fast path: consumed", note: "close takes self by move, so on this path sock is used up." },
    { line: 5, title: "Slow path: still owned at the end", note: "On the other path sock reaches the end of the function untouched. That is A3048.", tone: "bad" },
  ]}
  segments={[
    { lane: "fast", from: 0, to: 2, kind: "linear" },
    { lane: "slow", from: 0, to: 3, kind: "linear" },
  ]}
  marks={[
    { lane: "fast", at: 0, kind: "start" },
    { lane: "slow", at: 0, kind: "start" },
    { lane: "fast", at: 2, kind: "end", label: "close()" },
    { lane: "slow", at: 3, kind: "error", label: "A3048" },
  ]}
/>

<CompilerSays
  file="finish.ara"
  code={`fn finish(sock: move Socket, fast: bool) void {
    if (fast) {
        sock.close();
    }
}`}
  mark={1}
  error="A3048"
  message="linear resource is not consumed on all execution branches"
  help="ensure the linear resource is consumed on all execution branches"
  at="finish.ara:1:11"
/>

The fix is to decide what the slow path does: add `else { sock.close(); }`, hand
it on with `else { park(move sock); }`, or return it to the caller.

### Where `linear` can appear

`linear` is a modifier on the container that a `const` binds directly:

```ara
const Tx = linear struct { ... };
const Packet = linear extern struct { ... }; // combines with extern, packed, open
const Phase = linear enum { ... };
const Reply = linear union(enum) { ... };
```

- The consumption check covers `linear struct`. `linear enum` and `linear union`
  are accepted and are move-only, but their consumption is not enforced yet.
- `linear` must be the whole initializer of a `const`. A type factory that does
  `return linear struct { ... };` is rejected with A2001 rather than silently
  losing the check. Put the `const Name = linear struct` in the factory's caller.

## Attributes that tune a type

Attributes are declarations the compiler enforces, not comments.

| Attribute | On | Meaning | Taught in |
| --- | --- | --- | --- |
| `@(resource)` | type | move-only; silently dropped at scope end | this page |
| `linear` (modifier) | type | must be consumed on every path (A3047, A3048); implies resource | this page |
| `@(discardable)` | resource type | a function result of this type may be ignored; conflicts with `linear` | below |
| `@(stable_address)` | type | element addresses stay put while the owner lives | [The heap](/docs/guide/memory/heap) |
| `@(may_reallocate)` | function | calling it may invalidate live views into its storage (A3037) | [The heap](/docs/guide/memory/heap) |
| `@(secret)` | field or type | redacted when formatted or logged | [Trust and raw](/docs/guide/memory/trust-and-raw) |
| `@(c_handle(destructor))` | type | a move-only C handle whose drop calls `destructor` | [C interop](/docs/guide/c-interop) |

A resource returned from a call has to go somewhere. Ignoring it with a bare
`lease();` is error A3023 ("resource result must be bound, moved, returned, or
explicitly dropped"). `@(discardable)` says that for this type, ignoring is
fine. Attributes combine in one list:

```ara
@(resource, discardable)
const Lease = struct { slot: u8 };

fn lease() Lease {
    return .{ .slot = 5 };
}

fn main() u8 {
    lease(); // fine: a discardable result may be ignored
    return 0;
}
```

## Choosing a kind

<Compare>
  <CompareCard title="Plain" tag="data">
    Coordinates, sizes, IDs you are happy to duplicate, views and pointers. If
    there is nothing to clean up and duplicates are harmless, stay plain.
  </CompareCard>
  <CompareCard title="Resource" tone="violet" tag="ownership + cleanup">
    Heap buffers, file handles, lock guards: cleanup that cannot fail goes in a
    `drop fn`. Move-only tokens with no cleanup get `@(resource)`.
  </CompareCard>
  <CompareCard title="Linear" tone="rust" tag="must be finished">
    Transactions, sockets whose close can fail, protocol states, replies that
    must be sent. If forgetting it is a bug, make forgetting it a compile error.
  </CompareCard>
</Compare>

<ComingFrom
  rust="A resource is like a type that is `Drop` but not `Copy` or `Clone`, except that every move is spelled `move`. Linear types go further than Rust can: the compiler rejects a value that is merely dropped, so `#[must_use]` becomes a hard guarantee."
  zig="Where Zig relies on you to write `defer x.deinit()`, a resource's `drop fn` runs automatically at the end of its owner's scope. A linear type is the `deinit` you are not allowed to forget."
  c="A struct with a `drop fn` is a struct whose cleanup function the compiler calls for you, exactly once. You cannot memcpy it into a second owner by accident: `=` on a resource is a compile error."
  cpp="`drop fn` is a destructor and `move` is a destructive move: the source is not left in a valid-but-unspecified state, it is simply gone, and no destructor runs for it. There is no implicit copy constructor; a type offers duplication as an ordinary method if it wants to."
/>

<QuickCheck
  question="`const Pair = struct { a: Counter, b: u8 };` where `Counter` has a `drop fn`. Which kind is `Pair`?"
  options={[
    "Plain, because Pair has no drop fn of its own",
    "*Resource, because it contains a resource field",
    "Linear, because it must drop its field",
  ]}
  explain="Kinds propagate outward: any field, element or base that is a resource makes the containing type a resource. Dropping a Pair drops its Counter once."
  hint="Ask: could copying a Pair duplicate something that has one owner?"
/>

<Recap>
- Plain values copy. Resources move. Linear values move *and* must be consumed.
- A type is a resource if it has a `drop fn`, contains a resource, or is `@(resource)`.
- `var b = a;` on a resource is A3022: write `move a`, take a pointer, or call a duplication method.
- A linear value left alive is A3047; consumed on only some paths is A3048.
- Consume a linear value with a `move self` method, a `move` parameter, a return, or `trust { @forget(x) }`.
</Recap>

<NextUp prev="Memory, the map" prevHref="/docs/guide/memory" next="Moves, drops, parameters" nextHref="/docs/guide/memory/moves-and-drops" />
