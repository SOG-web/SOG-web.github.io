---
title: "Memory and Ownership: Inferred, Explicit, and Guaranteed"
description: "Ara infers pointer provenance instead of asking for lifetime parameters — across reconstructed views, heap owners, recursive owning slices, and package boundaries — tracks initialization per field so a resource can move one field at a time, narrows the escape hatch to raw types with runtime-checked containers as the middle ground, makes cleanup affine or linear by declaration, routes every allocation through an explicit allocator with an arena as the everyday default, and carries the resulting proofs into the optimizer."
date: 2026-09-17
type: blog
authors: ["The Ara Team"]
---

A systems language has to answer two questions that memory-safe languages tend to hide: how long is this pointer valid, and who cleans it up. Ara answers the first by inference rather than annotation, the second by deterministic drop with an opt-in stricter mode, and both under a small escape surface that is a type you can grep for. The proofs the compiler builds for safety are not discarded either — they flow into the backend as optimizer facts. This dispatch is the whole memory model in one place.

## No lifetimes, still safe

The defining ergonomic choice in Rust is that the compiler cannot always infer how long a reference is valid, so you write lifetimes to tell it. Ara makes the opposite bet: infer provenance, and give the programmer a *local* escape when inference fails — never a global annotation burden.

Ara tracks where each pointer or slice came from and what storage validates it. For every checked view, the compiler proves that it does not outlive its provenance roots, and that overlapping shared and exclusive access cannot happen. Return values get **provenance summaries**: the compiler records whether a result depends on a parameter, a receiver, a global, or fresh allocation — even across calls, and eventually across package boundaries.

The payoff is that functions compose without annotations:

```ara
fn firstWord(line: []const u8) []const u8 {
    for (line, 0..) |c, i| {
        if (c == ' ') return line[0..i];
    }
    return line;
}

fn use(line: []const u8) void {
    const w = firstWord(line);
    consume(line, w); // `w` is proven to borrow from `line`
}
```

`firstWord` returns a view into its argument, and the compiler carries that fact to the caller. No lifetime parameter appears anywhere.

Inference is not free. When the proof is genuinely unavailable, a sound analysis must reject the *safe* program too. Those conservative rejections are the price of not asking you for lifetimes, and they are a **permissiveness** cost, not a safety weakness: the guarantee never shrinks. The design target is narrow: reject when the missing fact is genuinely unknowable, and when you do, make the repair local and visible — each rejection names the analysis gap behind it and points at the fix.

Two things keep that cost from becoming a tax:

- **Local escapes.** A raw type marks an unproved pointer at the use site, so you can cross a boundary you know is fine without refactoring the program. The claim is local and visible:

  ```ara
  fn adopt(handle: raw *Device) *Device { ... } // the claim is local and visible
  ```

- **Runtime-checked containers.** Where the aliasing is dynamic — a callback that borrows a value also borrowed elsewhere — an explicit container checks exclusivity at runtime instead of forcing a whole-program rewrite, the way a reference cell does in Rust. The static lifetime rules still hold around it; only the *aliasing* check moves to runtime.

Neither escape is implicit, so “no hidden costs” is preserved. And because every escape is visible in a type or a named operation, an audit can still find every place the proof was suspended.

Lifetime parameters were rejected as the default because they leak into every signature that touches a view, complicate self-referential and cyclic structures, and turn API evolution into a signature-rewriting exercise. Ara’s claim is that ownership plus inference plus a small, explicit escape surface gives you the same guarantees for a larger fraction of real programs — and that when inference falls short, the fix should be *here*, at this call, not everywhere.

## Closing the provenance gaps

Inference is only trustworthy if it is sound on every path a value can travel. Three families of programs that could build a dangling view slipped through the early analysis. They are now rejected — not by weakening the guarantee, and not by asking you to write lifetime parameters, but by carrying provenance through the paths that used to drop it.

### Reconstructed views

A common systems pattern stores a pointer and a length in an owner, then rebuilds a slice from the address:

```ara
@(stable_address)
pub const Buf = struct {
    items: [*]u32,
    length: usize,
};

fn reconstructedView(buf: *const Buf) []u32 {
    const address = @intFromPtr(buf.items);
    const start: [*]u32 = @ptrFromInt([*]u32, address);
    return @ptrSlice(start, buf.length);
}
```

This used to report `A3038` — "public checked return has no inferable provenance summary" — because `buf.items` was read out of storage that recorded no view, so the reconstruction looked like a fresh, unowned address. Now a pointer or slice **field** reached through `p.*`/`self.*` is attributed to the dereferenced pointer's formal roots whenever the pointee aggregate declares [`@(stable_address)`](/docs/language-reference/surface). The declaration is the exact fact the analysis needed: this aggregate owns address-stable storage, so its descriptor is a view into that storage. The accessor summarizes as parameter-dependent, and the caller loans the owner — dropping the owner while the reconstructed view is still live is `A3032`.

The distinction is deliberate. An ordinary struct's descriptor field may point at wholly external storage — an arena buffer held by a handle — where a receiver loan would be a false dependency. Those fields stay owned, so growable-buffer accessors across the standard library keep compiling. The `A3038` repair list names the `@(stable_address)` spelling directly.

### Error unions, fallbacks, and aggregates

Provenance is a property of a value's *origin*, and wrapping or unwrapping a value must not erase it. Several paths used to rebuild a value without carrying its provenance:

- `try` propagates the success payload, so `fn outer(v: *T) !*T { return try inner(v); }` now loans `v` instead of summarizing as returning owned storage.
- `catch` and `orelse` yield either the success payload or the fallback, so both sides contribute roots.
- optional and error-union **return payloads** are summarized like bare checked results: `fn borrow(v: *u8) !*u8 { return v; }` is parameter-dependent, not owned.
- an array literal that stores checked views keeps their roots, so a local view cannot be laundered into a global through an index.

### Function values

An indirect call through a `fn`-pointer has no body to inspect, so the compiler uses a conservative contract: every checked pointer or slice parameter may be borrowed. That contract cannot *under*-promise, but a function value could still promise less than it is. A function that manufactures a view from an untracked integer address has an `unknown_result` summary; assigning it to a function-pointer whose type was inferred from an owned-result callee would let the later indirect call treat the result as owned — no loan, no error.

A function type now carries an advisory return summary, and the assignment is rejected (`A3009`) when the value demands more than the type can express. The model also distinguishes an address into program-lifetime global storage (a `global` root, dependency-free) from an untracked address, so a legitimate freestanding allocator no longer looks ambiguous.

### There is no by-value parameter, and now the error says so

A resource parameter is the case where getting ownership wrong costs a double free rather than a wrong answer, so it is worth being exact about what the three parameter modes mean. An **unmarked** parameter is a read-only **borrow**. `mut` is an exclusive borrow. `move` is the only owning form.

So `fn readTag(value: Owned)` does not take ownership and was never meant to. It is lowered to a read-only pointer at the caller's storage: the callee may read *through* it, nothing is copied, and the caller keeps both its value and its drop. That form is correct, and it stays accepted. What was missing was any way to tell that from an error, because every ownership mismatch produced the same sentence — *argument passing mode does not match parameter* — which says nothing at all about who owns what.

Ownership mismatches now say which way they fail. Handing an owned resource to a `move` parameter without writing `move` is `A3022`, *resource value cannot be copied implicitly*, with the fix in the message. Handing a `move` argument to a parameter that only borrows is a new `A3066`, *ownership transfer needs a `move` parameter*, naming the parameter that would accept it and offering the other way out. Plain types still get `A3009`, because no ownership is at stake and the old sentence was accurate for them. The accepted spelling did not change; only the accuracy of the refusal did, which is what makes this a diagnostics fix rather than a semantic one.

The model is pinned by drop counts rather than asserted. On heap-owned storage with a drop function that counts: a read-only borrow leaves nothing outstanding after the call and one drop after the owner's scope ends; an exclusive borrow likewise, and the write is visible to the caller; a `move` parameter drops at the end of the callee's scope, drops on an early return too, and forwards onward when it is returned rather than dropped. A five-transfer sequence is checked after each step, and a deliberately wrong total makes the fixture exit 30 instead of 42, so the counts cannot pass by being vacuous.

**Both limits that followed from how function types and `trust` were recorded are now closed.** A function *type* records a passing mode per parameter, so `fn(move A) void` is an ordinary type: an indirect call through it requires `move` at the call site, transfers the argument, and the callee's parameter scope drops it. A borrowing `fn(A) void` still accepts a bare argument and still rejects `move` with `A3066`, so the diagnostic contract above did not regress; `callconv_c` types ignore modes because C has no ownership. The runtime now has the API that limit was blocking: `runtime.async.TaskGroup(A)` grows `spawnMove`, which takes `fn(move A) void` and `args: move A`, parks the value in a per-task box, and hands ownership to the task. `tests/bootstrap/taskgroup_owned.ara` runs four owning tasks on real host threads and checks that every drop cell reads exactly `1` after the join and still `1` after the boxes are freed.

`trust` no longer turns off ownership. It waives provenance checks — adopting a raw address, `forget`, calling into C — and nothing else, so the implicit-resource-copy check is live inside a `trust` block. Storing a `move` parameter into a struct with `trust { @init(...) }` and a bare field is `A3022`, the same as outside `trust`; the spelling is `.field = move value`. That closes the two-owners-of-one-block hole at its source rather than relying on the runtime never reaching it. Both sides are pinned on heap storage: `tests/compile_fail/trust_resource_copy_rejected.ara` for the rejection, `tests/bootstrap/trust_move_init.ara` for the accepted `move` with exact drop counts across the parameter, the box, and the box's release. The remaining trust question is only how many sites still need the keyword, which is a readability problem, not a soundness one.

## Owner-coupled views on the heap

A checked view stored in ordinary heap storage still needs its owner relationship represented and proven — otherwise `heap[i]` or `p.*` is `A3035`, a rejection with no positive form. There is now one: an aggregate declared `@(stable_address)` owns address-stable storage, its descriptor fields are views into that storage, and its accessors summarize as owner-dependent rather than as returning owned storage.

```ara
@(stable_address)
pub const InlineBuf = struct {
    const Self = @This();

    items: [3]u32,

    pub fn view(self: *Self) []u32 {
        return self.items[..];
    }
};
```

A view taken **through a slice or pointer** of such aggregates — `&binding[i]` or `binding[i].view()` — loans the binding that holds the allocation. The same rule already covered inline locals; now it covers the heap, where the owner has no lexical scope to fall back on:

```ara
const allocator = std.mem.SmpAllocator{};
const slot = allocator.alloc(InlineBuf, 1) catch return 1;
slot[0] = InlineBuf { .items = [10, 20, 12] };

const values = slot[0].view(); // loans `slot`
if (values[2] != 12) return 2;

allocator.free(InlineBuf, slot); // after the view's last use
```

Dropping or moving the heap owner while the view is live is rejected — `A3032` and `A3031` respectively — and the message names both the owner and the view (`cannot drop \`slot\` while \`values\` still points into it`).

The form is deliberately narrow. An ordinary aggregate keeps the inherited (possibly empty) roots, so arena-backed buffers and intrusive self-referential structures are unaffected — a binding loan there would be a false dependency. And `@(stable_address)` is not a way to smuggle a *foreign* view into heap storage: storing `&local` through heap indirection is still `A3035`, with the owner named and the repairs listed. Container-element, global, nested-aggregate, closure-environment, task, and interface-object owner relationships remain deliberate `A3035`/`A3029` rejections rather than tracked forms. Uncertainty may reject a safe program; it must never accept a dangling view.

Provenance summaries cross package boundaries the same careful way. Within one compile the summary is enforced across every module; across a precompiled boundary it now travels with the package. A package-root `araba.iface` artifact carries the result→parameter summaries in a versioned, checksummed container, keyed by the callee's resolved symbol rather than its source spelling, and written by `araba pkg emit-interface` beside the manifest. On import the driver loads every package-root interface, rejects a stale or corrupt table rather than reading it as an owned result, and seeds body-less declarations from it. A caller then loans arguments exactly as if the callee body were in the same graph — an early `drop` of a loaned owner is `A3032`, and a public checked return with no serializable summary stays `A3038` instead of silently becoming owned storage:

```ara
// Interface stub: no body. The summary arrives from araba.iface.
pub fn pick(a: *Box, b: *Box, first: bool) *Box {}

const view = lib.pick(&left, &right, true);
drop left; // A3032 — view still points into left
```

The payload is compile-time metadata only: it changes no pointer ABI, object layout, or calling convention. Full body-less imports — every parameter and return type, passing modes, and effect rows without a `.ara` stub — are the next cut on the same artifact.

## Recursive values that own their children

A document object model wants a value that contains a sequence of the same
value type:

```ara
const Value = struct {
    const Self = @This();

    kind: u8,
    items: []Value, // owning child sequence
};
```

That shape used to be rejected as a self-referential checked view, so every
JSON-, YAML- and CBOR-style module reached for `[*]Value` plus a length or
`[]*Value` instead — forms that push bounds and lifetime bookkeeping onto each
consumer and sit badly next to provenance rules. The line is now drawn where the
storage model actually differs:

- **Allowed:** an owning recursive *slice*. `[]Value` inside `Value` is a
  bounded heap view that moves with its owner, accessors return checked views
  into that storage, and `deinit` walks the tree.
- **Still rejected:** an intrusive checked *pointer*, `next: ?*Node`. A graph
  node that holds a view of its own arena does not become move-safe by
  declaration; those structures stay arena-indexed, or `raw` behind a
  `trust fn` at the boundary.

The distinction is the same one the heap-owner section above makes. A slice is
storage the value owns, so the compiler can reason about it; a self-referential
pointer is a claim about addresses it cannot. Recursive value types are
documented in the [language reference](/docs/language-reference/recursive-types),
and the split is pinned by a positive tree fixture and a compile-fail fixture
for the pointer form.

## Unsafety is a type, not a mode

Every language with a safety proof needs an escape hatch. Ours was a keyword, `trust`, wrapped around the operations the compiler could not prove. The problem was that it became bookkeeping: safe code was littered with `trust { ... }` around pointer arithmetic, and the annotation did not itself prevent any mistake. So we changed the design: an unproven pointer now simply *has a raw type*. The marker lives at the use site, in the type system, where it can be seen, passed, and audited.

```ara
fn readFirst(raw: raw *u8, length: usize) ?u8 {
    if (length == 0) return null;
    const bytes: raw []u8 = @ptrSlice(raw, length); // the type carries the escape
    return bytes[0];
}
```

There is no surrounding block and no hidden mode. A raw value tells you exactly what it is, the same way `[*c]T` marks a C pointer. Manufacturing one from an integer or copying one into a slice does not need a blessing keyword; it needs a raw type.

Two things cannot be expressed in a type, so `trust` stays for them, and only them:

```ara
// Skipping cleanup is a deliberate claim: the value will not be used again,
// and its resource is handled elsewhere.
fn handOff(buf: move Buffer) void {
    trust { forget(buf) };
}

// Asserting a checked result from an unproved source is a claim about a contract
// the type system cannot see.
trust fn adopt(handle: raw *Device) *Device { ... }
```

Both are rare, both are greppable, and both say something a comment cannot: *I am supplying a fact the compiler lacks.* There is deliberately no `assumeChecked` that silently upgrades a raw value to a checked one — if the compiler cannot prove it, you either keep it raw or make the claim explicitly.

Narrowing the keyword to those two claims meant removing it from the operations a type already describes:

| Operation | Before | Now |
| --- | --- | --- |
| Manufacture or cast into a raw pointer | `trust { @ptrFromInt([*]u8, a) }` | `@ptrFromInt([*]u8, a)` — the result is raw |
| `@intFromPtr` | required a claim | ordinary integer expression |
| `@ptrSlice` from an unbounded base | wrapped in a claim | ordinary; annotate `raw []T` when the base is raw |
| Steal / skip cleanup | `trust { forget(x) }` | unchanged |
| Checked claim out of raw | `trust fn adopt(p: raw *u8) *u8` | unchanged |
| `trust { @ptrCast(...) }` | accepted | **rejected** — the wrapper proves nothing |

Wrapping every cast in a claim was bookkeeping: the type already said the
pointer was unproved. Removing it makes the two surviving uses mean something a
reviewer can search for. Build-wide settings such as `disable_trust` and
`require_unchecked` still govern the surviving uses; they do not reintroduce the
per-cast wrappers.

Under the old design, a reviewer grepping for `trust` found a mix of routine casts and genuine contracts. Now the split is clean:

- **Where is unproven data?** Grep for `raw` and `[*c]`. Those are the unproved values.
- **Where is a contract being asserted?** Grep for `trust`. Those are the claims.
- **Where is cleanup being suppressed?** `forget`.

The unsafe surface is smaller, visible at every use, and typed, so it composes: a raw pointer passed across a function boundary is still visibly raw at the other side. “Checked by default” stops meaning “checked except where a keyword hid the exception.” A safety model is only as strong as its escape hatch is legible; by moving the routine cases into the type system and reserving the keyword for genuine claims, Ara keeps the interesting part of the program — the part where a human asserted something the compiler could not — small enough to actually review.

## Containers that check aliasing at runtime

Inference fails on a *safe* dynamic pattern — a callback that borrows a value
also borrowed elsewhere — and the only repairs were a whole-program rejection or
a raw escape. Both overreact. The third option is a container that says exactly
what it does: keep the lifetime guarantee static, check the *aliasing* decision
at runtime. `std.sync.cell` ships those three, opt-in by type:

| Type | Role | `Send` / `Sync` |
| --- | --- | --- |
| `Cell(T)` | plain-value get/set | `Send` when `T: Send`; **not `Sync`** |
| `RefCell(T)` | shared/exclusive borrows with affine guards | `Send` when `T: Send`; **not `Sync`** |
| `SyncRefCell(T: Send)` | the same borrow API behind a reader/writer lock | `Send`/`Sync` when `T: Send` |

```ara
const cell = @import("std.sync.cell");

fn bump(counter: *cell.RefCell(u64)) void {
    var g = counter.borrowExclusive();
    g.get().* = g.get().* + 1;
    g.release();
}

fn tryBump(counter: *cell.RefCell(u64)) cell.BorrowError!void {
    var g = try counter.tryBorrowExclusive();
    g.get().* = g.get().* + 1;
    g.release();
}
```

The guards are affine: `Ref`/`RefMut` and `SyncRef`/`SyncRefMut` release on
`drop` or on `release()`. Overlapping access traps through the runtime panic,
while `tryBorrow*` returns `BorrowError.AlreadyBorrowed` for the caller that
wants to handle it. What the flag does *not* do is detect a dangling view:
moving or dropping the owner while a guard is live stays a static `A3031`/
`A3032`. That is the whole point of the split — the runtime check covers the one
question the compiler cannot answer statically, and the guarantee it does not
take over is still enforced at compile time.

Prefer these containers over a raw escape wherever the aliasing is dynamic but
container-mediated. `raw` and `trust fn` stay for FFI and storage the language
does not model. The rules are written up under
[exclusivity](/docs/language-reference/exclusivity).

### A container that holds a drop-carrying value

Aliasing is not the only thing a container can get wrong. The harder question is
what happens when the *element type* has a destructor and the container moves that
element between slots — during a reallocation, an insert's shift, a sift, or an
overwrite that evicts something. Get that wrong and the value is dropped once per
move, or dropped while still reachable, and the symptom is a double free or a use
of freed heap memory from code that passed every check.

This is now specified per container rather than left to each implementation. The
rule that decides it is subtle, and the first attempt at it was wrong in a way
worth recording:

> A store into a slot only risks dropping garbage when the **source is already
> owned**. A by-value entry point takes a copy, and a drop-carrying type cannot be
> copied at all — the compiler rejects the call before any code is generated, so
> there is no destination destructor to emit. A `move` entry point, a value just
> read out of another slot, or a moved-out field is a genuinely owned source, and
> *that* is the case that needs a destructing initialisation.

Rewriting every store into a dead slot with the destructing form "to be safe" made
`ArrayList.append` silently become an ownership transfer, because that form
*moves* its argument. Nothing in the type checker objected, because the signature
still looked right. What caught it was a compile-fail fixture in the repository
that was pinned to the copy rejection years earlier and had **stopped failing to
compile** — a test written for a different reason, doing its job. The by-value form
stays rejected, per container, on real heap storage.

The evidence is an exact drop *count* rather than the absence of a crash, because
absence of a crash is what a double-free bug looks like on a host where the
allocator happens not to notice. A refused push that consumes its argument, an
overwrite that hands the evicted element back to the caller, a reallocation, a
tombstone write, a shrink, and a final teardown are each asserted to leave a
specific number of destructions outstanding, and the whole set runs under
AddressSanitizer.

## Cleanup that cannot be skipped

Garbage collection makes cleanup nondeterministic. Manual close makes it optional. Ara makes it **guaranteed** — and lets a type choose how strict that guarantee should be.

A struct that declares `drop fn`, or holds a resource field, is cleaned up when it leaves scope. The compiler injects the destructor at every exit path, including errors and early returns:

```ara
pub const FileHandle = struct {
    const Self = @This();
    fd: i32,

    drop fn(self: *Self) void {
        if (self.fd >= 0) _ = std.os.close(self.fd);
    }
};

fn use() !void {
    var f = try FileHandle.open("data.txt");
    _ = f.fd;
} // drop runs here, and on the error return above
```

Resource types are **affine** by default: move-only, so ownership transfer is explicit and double-free is impossible.

Some types are move-only but need no cleanup — a capability ticket, a unique id, a borrow guard that only unlocks a flag. Forcing an empty `drop fn` would be a lie. `@(resource)` says exactly what is true: affine, no automatic action.

```ara
@(resource) // move-only; dropping is a no-op
pub const CapabilityTicket = struct { id: u64 };
```

A destructor returns nothing, so it cannot report an error. A socket that fails to close, a writer that fails to flush, or a transaction that fails to commit cannot be represented by a silent drop — swallowing that error is data loss. `linear struct` makes the type **linear**: it must be consumed on every path, through an operation of the author’s choosing.

```ara
pub const Socket = linear struct {
    const Self = @This();
    fd: i32;

    pub fn close(self: move Self) !void {
        if (std.os.close(self.fd) != 0) return error.IoError;
    }
};
```

Forgetting it is a compile error, not a leak. The compiler tracks each local through `Uninitialized`, `Initialized`, and `Moved` states; leaving a linear value `Initialized` at scope end is a diagnostic, and consuming it on one branch but not another is a branch diagnostic.

Sometimes ownership leaves the language — a handle is passed to a foreign runtime that will manage it. That intent is expressed, not implied:

```ara
fn handOff(sock: move Socket) void {
    registerWithRuntime(sock.fd);
    trust { forget(sock) }; // no auto-drop; the runtime owns it now
}
```

The suppression is visible, greppable, and rare. The split is simple: choose **affine** when silent cleanup is correct and infallible (file handles whose close cannot meaningfully fail, guards, tokens), and **linear** when the API must be acknowledged (sockets, transactions, buffered writers whose flush can fail). The result is a cleanup story with no runtime bookkeeping and no leaked errors: the compiler knows which values must be released, which must be *acknowledged*, and which can be forgotten only on purpose.

## Moving one field of an aggregate

Affine tracking started out whole-value: move `pair.left` and the compiler still
dropped the parent, so the safe programs were the ones that restructured
themselves into whole moves. The tracker now follows initialization per *field
path*, over a bounded place tree keyed by semantic paths rather than source
spelling:

```ara
@(resource)
const Ticket = struct { id: u64 };

const Pair = struct {
    left: Ticket,
    right: Ticket,
};

fn demo() void {
    var pair = Pair {
        .left = Ticket { .id = 1 },
        .right = Ticket { .id = 2 },
    };
    const left = move pair.left;
    _ = pair.right.id;              // the disjoint field is still initialized
    pair.left = Ticket { .id = 3 }; // replacement initializes without dropping
    _ = move pair;                  // whole-parent use is legal again
}
```

Disjoint fields stay usable; a parent read, move, or borrow that needs the
missing field is rejected with `A3021` and a secondary span on the original
move, so the message names the assignment that emptied the field. Scope cleanup
drops only the fields still initialized, and the field-level drop flags appear
only where a field is actually moved somewhere in the function — a whole-value
move compiles exactly as before.

Two carve-offs keep the destructor honest:

- A type with a custom `drop fn` still forbids partial moves (`A3060`). That
  destructor is written against a complete `Self`, and letting it run after a
  field was stolen is precisely the miscompile this removes. Move the whole
  value, destructure before the aggregate exists, or expose a type-defined
  extraction that leaves the object valid.
- Dynamic indexes are deferred (`A3061`) until element initialization state is
  representable; a constant index is tracked today.

A branch join that leaves different fields initialized on each side must repair
the missing ones before whole-parent use or scope exit — the same conservative
rule as every other ownership state in the language: an unknown may reject a
safe program, but it never accepts a leak or a double free.

## No global allocator, one interface, arena-first

In a language with a garbage collector, memory management is invisible. In a systems language, the interesting question is not *whether* you manage memory but *who decides*, *when it is released*, and *whether the caller can predict the cost*. Ara’s answer is a small allocator interface, allocation as an explicit capability, and an arena as the everyday default.

There is no ambient allocator that a library quietly reaches for. Allocation happens through a value you were given — a parameter, a field, or a capability — so a function’s allocation behavior is part of its interface and, with effects, part of its checkable contract:

```ara
@effects(no_alloc)
fn checksum(data: []const u8) u32 { ... }

fn readAll(a: *const dyn Allocator, path: str) AllocError![]u8 { ... }
```

A `@effects(no_alloc)` function cannot call `readAll`, because `readAll` allocates. The compiler enforces the boundary; it is not a review convention.

Every allocator — the general-purpose heap, an arena, a fixed buffer, a failing allocator used in tests — implements the same interface, so generic code takes `*const dyn Allocator` and works with all of them:

```ara
pub const Allocator = interface {
    fn rawAlloc(self: *const Self, size: usize, alignment: usize) AllocError![*]void;
    fn rawFree(self: *const Self, pointer: [*]void, alignment: usize) void;
    fn rawRealloc(self: *const Self, pointer: [*]void, old_size: usize, size: usize, alignment: usize) AllocError![*]void;
    fn rawResize(self: *const Self, pointer: [*]void, old_size: usize, new_size: usize, alignment: usize) bool;
};
```

Because the interface is small, it is easy to implement an allocator that counts, fails on the *n*-th allocation, is backed by a fixed buffer, or is the process-wide heap. The standard library ships the usual set: a page-backed general-purpose allocator, an arena, a fixed-buffer allocator, and a failing allocator for tests.

The common shape of a systems task is “allocate a lot, then release it all at once.” An arena matches that exactly: bump allocation is a pointer increment, individual frees are no-ops, and the whole arena is released when its lifetime ends.

```ara
fn render(ctx: *Context, arena: *Arena) !Document {
    var nodes = NodeList.init(arena.allocator());
    for (ctx.inputs) |input| {
        try nodes.push(try parseNode(arena.allocator(), input));
    }
    return Document.from(nodes);
} // the arena is reset by its owner; every node is released at once
```

There is no per-node free bookkeeping and no fragmentation puzzle. The cost model is obvious: allocation is cheap, freeing is bulk, and the arena’s owner decides when.

Arena-scoped values are dropped deterministically when their scope ends, so resources nested in arenas (file handles, locks) are released on schedule. Because drop is deterministic and allocators are explicit, there are no finalizers, no collection pauses, and no hidden heap traffic — the same properties that make Ara suitable for real-time and embedded code, where `@effects(no_alloc)` can forbid allocation on the hot path entirely.

Underneath, the default heap is Ara’s own: a size-class allocator over an OS page backend, with a large-object path that uses a bounded, size-bucketed cache, `rawResize` for in-place shrink, and `rawRealloc` for relocation. It replaced a vendored C allocator as the root, so a hosted Ara program has no C allocator on its hot path. Freestanding builds can supply their own backend, or none.

### A debug allocator that catches its own bug

Explicit allocators make ownership visible, but a use-after-free or a double-free is still a runtime event no static rule can always see — the pointer is type-correct, the storage is simply gone. `std.mem.SafeAllocator` is the check for that gap: it wraps any allocator, records every live allocation in a size-bucketed table, and on each `free`/lookup confirms the pointer is one it handed out and still owes. A repurposed or repeated free is detected and counted rather than released into the heap.

The interesting part is how it was verified. Growing the live-allocation table repeatedly exercises the bucket index — a hash of the pointer that folds to the table length — and the original shift folded one bit too few for a power-of-two size, so roughly half the pointers mapped past the end of the bucket array. On a small table that is silent; on a growth-and-churn sequence it drops live entries and a real double-free stops being reported. The regression fixture allocates 400 blocks interleaved across every reallocation, confirms each one is still tracked after the table has grown, and then frees all 400 a second time and asserts the counts report 400 double-frees. That suite is what turned "the allocator detects double-free" from a claim into a gate, and it is the suite that found the folding was wrong before a user did.

## A refusal is a value, and a check that can be deleted is not a check

The standard library had four places where a guard existed in name only, and
they shared one shape: the check ran *after* the operation, or ran in a form the
optimizer was free to remove. Every one of them turned a refusal — “no, I cannot
do that” — into something worse. Each was measured failing before and passing
after, with the cache disabled on every compile so a warm object could not answer
for a deliberately reverted source.

`page_static.reserve` was not total. A requested length larger than the remaining
capacity was caught by an arithmetic guard *after* the cursor had already been
advanced, so the denial of service the caller was entitled to became a trap —
exit 132, an illegal instruction, rather than a refused reservation. It is total
now: the length is compared against what actually remains, the cursor is
advanced under a compare-and-swap, and **a refused reservation consumes nothing**.

The random helpers had a bias as well as an abort. `intRangeU64`, `intRange` and
`shuffleU8` now draw by rejection sampling and are total for every
`min <= max`, so the skew went with the panic rather than being traded for it.

A null test applied after a checked conversion is not a null test. `std.sync`
tested the C pointer only once the checked conversion had already happened, in
one call site, behind a `requireRaw` helper with no optimizer barrier. The C
pointer is now tested before any checked conversion, every method takes an
optional raw pointer with an unconditional `orelse panic`, and the deletable
helper is gone.

The sharpest one is a refusal that came back as a handle. `thread.spawn` had a
single spelling, so when the platform refused to create a thread, the failure was
still returned as a thread value — and joining it was a category error against
something that did not exist. There is now `spawnChecked` and `spawnWith`, which
return a spawn error rather than a handle; the threaded I/O adapter maps refusal
to `error.ConcurrencyUnavailable`; and the concurrent executor frees the task box
on that path, which it previously retained. A caller that is told no now has
something to hold.

`expandEnv` was partial over the length of a name and carried two different
policies for a `$` that begins no valid reference. It is total over name length
now, with one policy: such a `$` is verbatim.

**The concurrency case is not closed, and the reason is a deeper defect rather
than a missed test.** Driving thirty-two workers released from an atomic barrier
at the shutdown registration, each recording its own outcome: thirty-two
registered, nineteen were told *accepted*, the table read sixteen, and the hook
ran sixteen times. A caller is told yes and the table does not contain it. Two
explanations fit — the worker's ambient context is not the spawning application,
or the write is genuinely lost — and they were not separated, so the case is
filed with the numbers, the discriminator that would separate them, and a
fixture. That fixture is deliberately **not** registered: a red registered
regression is worse than an absent one, and registering it would have meant
asserting a weaker property than the one that is actually broken. The
registration table itself is now a test-and-set under a lock, with hooks invoked
outside it.

These four are a gate rather than a story, with named classes — a wraparound test
placed after checked arithmetic, a null test on an already-checked pointer, a
checked handle returned from a call whose failure is never tested — and a
self-test wired as a dependency of the gate, so a guard that stops detecting its
own class is a red build rather than a false sense of coverage. One known
instance is tracked by name rather than deleted, because a gate that is
temporarily satisfied by hiding its finding is the same defect wearing a
different hat.

### A failed check says what failed

A check that fires should be as readable as a compile error. A hosted program
that indexed out of bounds or overflowed a checked `u8` used to die with a bare
`Illegal instruction`, unless it happened to import `runtime.panic`, and any
output it had buffered was lost. Every hosted safety check now flushes stdio
and reports the failing values before it traps:

```text
panic: index out of bounds: index 5, len 3
panic: integer overflow: 250 + 10 does not fit in u8
```

With `runtime.panic` linked, the same message goes through its handler, which
adds the backtrace. The message does not carry a source location yet; that, and
symbolized frames for programs that do not import `runtime.panic`, are tracked
work rather than claims.

## From safety proofs to optimizer facts

The same pointer model that answers "how long is this view valid?" also answers questions C, C++, and even Rust’s LLVM lowering cannot always answer. Ara knows when a `*T` is an *exclusive* view of its storage and a `*const T` is shared. It knows when a returned pointer is a fresh owned allocation rather than a borrow of an argument. It knows the storage an owner-coupled aggregate points into is address-stable.

For a while, those answers were used for diagnostics and then thrown away at the boundary between typed HIR and MIR. Now they become first-class optimizer facts: carried on MIR, checked by the compiler, and lowered to LLVM attributes and metadata.

The point of the substrate is that a later pass never re-derives a weaker version of what semantic analysis already proved. A typed fact set is computed once, after every function — including monomorphized generic instances — exists:

| Fact | What proves it |
| --- | --- |
| `noalias` | an exclusive (`*T`/`[]T`/`[*]T`) parameter or call argument, gated on the function reaching no global or manufactured pointer; and an owned-result return |
| `readonly` | a shared (`*const T`) parameter, or a function that writes no memory and cannot trap |
| `readnone` | a function that touches no memory and cannot trap |
| `nounwind` | no inline assembly, and every direct callee `nounwind` (a greatest fixpoint over the call graph) |
| `willreturn` | an acyclic CFG, no call/trap/checked arithmetic, and a non-`noreturn` return |
| `alias_scope` / `noalias(scope)` | a load or store rooted at a non-escaping local |

Facts are monotone and conservative. A fact is attached only when a proof establishes it; ambiguity attaches nothing; a control-flow join keeps the intersection. The MIR verifier rejects an inconsistent fact — a non-power-of-two alignment, a `noalias`/`alias.scope` pair for the same scope, a pointer fact on a non-pointer — as a compiler error, so a bad fact can never reach the backend.

The LLVM backend lowers those facts deterministically: parameter and return attributes (`noalias`, `nonnull`, `align N`, `dereferenceable(N)`, `readonly`, `readnone`), function attributes (`nounwind`, `willreturn`, `readonly`, `readnone`), call-site attributes copied from the direct callee, and `!alias.scope`/`!noalias` metadata for accesses rooted at non-escaping locals. Deterministic means byte-for-byte: facts carry no addresses, only small integer identities and byte counts, and are canonicalized before they are encoded or emitted. Two compiles of the same input produce identical IR.

You can see the result for yourself:

```text
araba --emit-facts main.ara out        # human-readable, writes out.dump
araba --emit-facts=json main.ara out   # the same data as JSON
```

The part that matters most: nothing observable changes. Facts are metadata — they may remove work, but they may not add allocation, locking, I/O, failure modes, or change evaluation order. So the compiler ships a switch that strips every fact before codegen:

```text
araba --no-facts main.ara out   # the pre-fact baseline
```

Programs compiled with and without facts must behave identically — the same exit status, the same output — and a differential test enforces exactly that: a fixture is compiled both ways, both binaries run, and their results are compared, while the fact build is checked to carry the documented annotations and the baseline to carry none. This is the discipline that makes the safety model pay for itself: the proof is the justification for the optimization, and the differential test is the proof that the justification was sound.

The consuming transformations — escape analysis with stack promotion, devirtualization from receiver points-to facts, bounds and overflow elimination from length and range facts — each land with their own correctness checks on top of this shared foundation. The compiler can already show you the facts it proved.

## Why this shape

- **Explicit** — allocation is a parameter or capability, never ambient.
- **Checkable** — effects let a caller require `no_alloc` and prove it.
- **Predictable** — arenas make bulk release O(lifetime), not O(allocations); drop is deterministic and exactly-once.
- **Portable** — one interface spans the heap, arenas, fixed buffers, and test allocators.
- **Auditable** — the escape surface is a set of types (`raw`, `[*c]`) plus two named claims (`trust`), not a mode you cannot see; where the missing fact is dynamic aliasing, a container says so in its type.
- **Granular** — initialization is tracked per field path, so an aggregate can lose one field and keep working, and drop glue covers exactly what is still there.
- **Complete** — provenance survives reconstruction, `try`/`catch`, function values, heap owners, recursive owning slices, and the import edge of a package boundary; uncertainty rejects, but never accepts a dangling view.
- **Rewarding** — the safety proof doubles as optimizer input, verified, deterministic, and differentially tested.

That is the model: provenance inferred rather than annotated, cleanup guaranteed rather than hoped for, memory acquired through a value you chose, and every proof reused as a fact the backend can spend. The part where a human overrides the compiler is small, typed, and greppable — and the compiler retains everything else.

## Further reading

- 📖 [Pointers and Memory](/docs/guide/memory/views) · [Memory Behavior — Affine & Linear](/docs/guide/memory) · [Errors and Cleanup](/docs/guide/errors-and-cleanup)
- 🧭 [Language Surface](/docs/language-reference/surface) · [Exclusivity](/docs/language-reference/exclusivity) · [Recursive Value Types](/docs/language-reference/recursive-types)
- 💻 [Contribute on GitHub](https://github.com/SOG-web/araba)
