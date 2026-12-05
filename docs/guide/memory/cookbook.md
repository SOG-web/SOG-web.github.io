---
title: Memory cookbook
description: "Short recipes for everyday memory tasks in Ara: reading, changing and handing over values, runtime-size buffers, returning heap data, keeping positions across growth, shared counters, must-use values and C pointers."
sidebar:
  label: Memory cookbook
---

<ChapterHeader part="Part II · Memory" minutes={8} status="language.provenance" needs="trust and raw pointers" needsHref="/docs/guide/memory/trust-and-raw" />

Each recipe is a task, the shape that solves it, and a link to the page that
explains why. Skim the headings and copy the one you need.

## Read a value without taking it

Use an unmarked parameter. It is a read-only borrow; the caller keeps
ownership.

```ara
fn describe(user: User) u8 {
    return user.age;
}

const age = describe(user);   // user is still usable afterwards
```

Why: [Moves, drops, parameters](/docs/guide/memory/moves-and-drops).

## Change the caller's value

Mark the parameter `mut`, and repeat `mut` at the call site.

```ara
fn birthday(user: mut User) void {
    user.age = user.age + 1;
}

birthday(mut user);
```

## Hand a value over for good

Mark the parameter `move`, and write `move` at the call site. The callee now
owns it and drops it.

```ara
fn archive(file: move LogFile) void { ... }

archive(move log);   // log cannot be used after this
```

## Return a pointer into an argument

Take one view parameter and return a view into it. The result stays valid as
long as the caller's value does.

```ara
fn largest(items: []const u8) *const u8 { ... }

const top = largest(scores[..]);
const value = top.*;    // use it before changing scores
```

Why: [Pointers and views](/docs/guide/memory/views#views-returned-from-functions).

## Keep a position across `append`

Store the **index**, not a pointer. A pointer into a growing list is rejected
(A3037); an index survives the reallocation.

```ara
const first_index: usize = 0;
try list.append(2);
const first = list.items[first_index];
```

## A buffer whose size you learn at run time

Allocate it, and free it with `defer` on the very next line.

```ara
const buf = try allocator.alloc(u8, size);
defer allocator.free(u8, buf);
```

Why: [Heap memory](/docs/guide/memory/heap).

## Free only if something fails later

Use `errdefer` when the memory should go to the caller on success but be
freed if a later step fails.

```ara
fn load(a: *const dyn alloc.Allocator, n: usize) alloc.AllocError![]u8 {
    const out = try a.alloc(u8, n);
    errdefer a.free(u8, out);
    try fill(out);          // if this fails, out is freed
    return out;             // on success, the caller owns out
}
```

## Return data the caller must free

Take an allocator parameter, allocate with it, return the slice, and say
"caller owns the result" in the doc comment.

```ara
/// Caller owns the returned slice; free it with the same allocator.
fn repeat(a: *const dyn alloc.Allocator, byte: u8, n: usize) alloc.AllocError![]u8 { ... }

const stars = try repeat(a, 42, 5);
defer a.free(u8, stars);
```

## Lots of short-lived allocations

Allocate from an arena and free everything with one `deinit`.

```ara
var arena = alloc.ArenaAllocator.init(a, 64) catch return 1;
defer arena.deinit();
const scratch = arena.allocator();
```

## A counter several parts of the program update

One thread: `Cell` for plain values, `RefCell` when you need a pointer
inside. Several threads: `Mutex`.

```ara
var hits = cell.Cell(u64).init(0);
hits.set(hits.get() + 1);

var guard = total.lock();
defer guard.unlock();
guard.get().* = guard.get().* + 1;
```

Why: [Shared mutable state](/docs/guide/memory/interior-mutability).

## A value that must not be forgotten

Make it `linear`. Every path must consume it, or the program does not
compile (A3047, A3048).

```ara
const Transaction = linear struct { id: u64 };

fn commit(tx: move Transaction) void { ... }
```

Why: [Plain, resource, linear](/docs/guide/memory/values).

## Cleanup that runs automatically

Give the type a `drop fn`. It runs once, when the owner's scope ends or when
you write `drop value;`.

```ara
const Connection = struct {
    const Self = @This();
    fd: i32,
    drop fn(self: *Self) void { close(self.fd); }
};
```

## A pointer from C

Check it at the edge and turn it into a slice once. The rest of your code
only sees checked types.

```ara
const cstr = @import("std.mem.cstr");

fn name(raw_name: [*c]const c_char) [:0]const u8 {
    return cstr.fromNullTerminated(raw_name);
}
```

Why: [trust and raw pointers](/docs/guide/memory/trust-and-raw) and
[C interop](/docs/guide/c-interop).

## Pick the right tool

| You need | Use |
| --- | --- |
| to read | an unmarked parameter, `*const T`, `[]const T` |
| to change in place | a `mut` parameter, `*T`, `[]T` |
| to transfer ownership | `move` |
| cleanup | a `drop fn`, or `defer` for one-off cleanup |
| a value that must be used | `linear` |
| runtime size or a longer life | the heap, through an allocator |
| a position that survives growth | an index |
| several writers | `Cell` / `RefCell` (one thread), `Mutex` (threads) |
| memory the compiler cannot prove | raw pointers, adopted with a `trust fn` |

<NextUp prev="trust and raw pointers" prevHref="/docs/guide/memory/trust-and-raw" next="Memory errors, explained" nextHref="/docs/guide/memory/diagnostics" />
