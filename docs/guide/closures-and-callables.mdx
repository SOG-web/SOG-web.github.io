---
title: Closures and Callables
description: Explicit closure captures, static callable contracts, concrete heap boxes, tuple packs, and one homogeneous BoxFn erased type.
sidebar:
  label: Closures & callables
---

<ChapterHeader part="Part III · Abstraction" minutes={10} needs="Traits & interfaces" needsHref="/docs/guide/interfaces" />

A closure is a concrete callable struct. Nothing is captured implicitly. A name that a closure body uses is one of three things: a parameter, a name in its capture list, or a root item. A closure that does not escape stays on the stack. When ownership moves into a closure, the move is visible in the closure's type and in its diagnostics.

<Objectives>
  <li>write a closure literal and call it</li>
  <li>capture a value, a pointer, and a resource with `move`</li>
  <li>pass a callable to a generic function</li>
  <li>choose between a static callable, a heap box, and an erased `BoxFn`</li>
</Objectives>

<ComingFrom
  rust="Rust closures capture implicitly, and `Fn`, `FnMut`, and `FnOnce` are the contracts. Ara's capture list is explicit, and the contract is a plain method (`call`) that you can read in the signature. There are no lifetime parameters on a capture."
  zig="Zig has no closures. You pass a context pointer and a function pointer yourself. Ara's `closure.erase` does the same job with explicit invoke and drop trampolines, and the closure type stays visible."
  cpp="A capture list `|total; x| ...` plays the role of C++'s `[total]`. The difference is that a pointer capture is written out, and a resource capture needs `move`. A name you forgot to capture is an error, not a silent reference."
/>

## Basic closures

A closure literal has parameters, then either one expression or a block:

<Program
  file="add.ara"
  code={`fn main() u8 {
    const add = |x: i32, y: i32| x + y;
    const result = add(20, 22);
    return @truncate(u8, result);
}`}
  exit={42}
  note="The closure is a value of its own concrete type. Calling it is a direct call."
/>

A captureless closure is an ordinary function value. It coerces to a plain `fn(...)` parameter:

<Program
  file="apply_fn.ara"
  code={`fn apply(f: fn(i32) i32, x: i32) i32 {
    return f(x);
}

fn main() u8 {
    const result = apply(|x: i32| x + 1, 41);
    return @truncate(u8, result);
}`}
  exit={42}
  note="The closure literal is passed straight in. It captures nothing, so it is a function value."
/>

Integers do not narrow with `as`. The mistake is easy to make, because the closure returns an `i32`:

<CompilerSays
  code={`fn scale(x: i32) i32 {
    return x * 10;
}

fn main() u8 {
    const result = scale(4);
    return result as u8;
}`}
  mark={7}
  error="A3015"
  message="'as' requires a lossless conversion; use @truncate for deliberate narrowing"
  at="main.ara:7:12"
/>

Use `@truncate(u8, result)` for deliberate narrowing, as the programs on this page do.

## Callable contracts

A generic function can take any callable type that has a `call` method. The method's shape is the contract. An `Fn`-style contract says `call(self: *const Self, args: Args) R`, and `FnMut` takes `*Self`. `Args` is a **tuple pack**: `()` for no arguments, `(T,)` for one, or `(A, B)` for two. A tuple pack is not the same as a constraint value, `type<A, B>`.

The example passes a named struct with a `call` method to a `comptime F: type` binder:

<Program
  file="callable.ara"
  code={`pub const Inc = struct {
    const Self = @This();

    pub fn call(self: *const Self, args: (i32,)) i32 {
        return args.0 + 1;
    }
};

fn apply(comptime F: type, f: F, args: (i32,)) i32 {
    return f.call(args);
}

fn main() u8 {
    const inc: Inc = .{};
    return @truncate(u8, apply(Inc, inc, (41,)));
}`}
  exit={42}
  note="call receives the tuple (41,) as one argument and returns 41 + 1."
/>

## Capture lists

A capture list goes before the parameters and is separated from them by `;`. Three forms cover most code:

- **Value capture.** Spelling a name copies its current value into the closure.
- **Pointer capture.** Capture an explicit pointer to read or write an outer place.
- **Resource move capture.** A resource cannot be copied, so capture it with `move`.

### Value capture

<Program
  file="value_capture.ara"
  code={`fn main() u8 {
    const multiplier: i32 = 10;
    const scale = |multiplier; x: i32| x * multiplier;
    const result = scale(4);
    return @truncate(u8, result);
}`}
  exit={40}
/>

### Pointer capture

<Program
  file="pointer_capture.ara"
  code={`fn main() u8 {
    var total: i32 = 0;
    const total_ptr = &total;
    const add_to_total = |total_ptr; x: i32| {
        total_ptr.* = total_ptr.* + x;
    };
    add_to_total(5);
    return @truncate(u8, total);
}`}
  exit={5}
  note="The closure writes through the pointer, so the outer total changes."
/>

### Resource move capture

<Program
  file="move_capture.ara"
  code={`const OwnedHandle = struct {
    const Self = @This();
    code: u8,

    drop fn(self: *Self) void {
        _ = self;
    }
};

fn main() u8 {
    var handle = OwnedHandle { .code = 42 };
    const consume = |move handle;| { drop handle; };
    consume();
    return 42;
}`}
  exit={42}
  note="move hands the handle to the closure. Calling consume() drops it once."
/>

A closure that captures a name without listing it gets an error. Nothing is captured implicitly:

<CompilerSays
  code={`fn main() u8 {
    const multiplier: i32 = 10;
    const scale = |x: i32| x * multiplier;
    return @truncate(u8, scale(4));
}`}
  mark={3}
  error="A3006"
  message="unknown identifier"
  help="declare the name in this scope or correct its spelling"
  at="main.ara:3:32"
/>

Add `multiplier` to the capture list: `|multiplier; x: i32|`.

## Concrete heap boxes

By default a closure cannot escape the stack scope that defines it. `closure.box` moves one concrete callable value to the heap and returns `Box(C)`, where `C` is that value's type. The box remembers the allocator and runs the drop glue of the concrete value when you drop it.

<Program
  file="box.ara"
  command="araba --target=x86_64-linux-gnu box.ara box"
  code={`const alloc = @import("std.mem.alloc");
const closure = @import("std.sync.closure");

pub const Inc = struct {
    const Self = @This();

    pub fn call(self: *const Self, amount: i32) i32 {
        return amount + 1;
    }
};

fn store(allocator: *const dyn alloc.Allocator) !i32 {
    var boxed = try closure.box(allocator, move Inc {});
    const total = boxed.env.call(41);
    drop boxed;
    return total;
}

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &gpa;
    const total = store(allocator) catch {
        return 1;
    };
    return @truncate(u8, total);
}`}
  exit={42}
  note="This program imports std.mem.alloc, which does not link on a macOS host. It compiles for x86_64-linux-gnu. Run it on Linux to see status 42."
/>

`Box(C)` is type-erased only enough to remove the static type of one closure. It fits a single stored callable. It is not the element type for a collection of different callables. Use `BoxFn` for that.

The boxed value needs a named struct, here `Inc`, because you call a method on it. An anonymous closure type has no methods to call.

## Tuple packs and `BoxFn`

Two different closure types cannot be fields of one ordinary array. Use `BoxFn(Args, R)` when you need a homogeneous collection of erased callables. `Args` is a tuple pack. `call` receives that tuple as one argument.

`erase` allocates through the allocator you pass and uses explicit invoke and drop trampolines. It has no implicit allocator and does not synthesize thunks for you.

<Program
  file="boxfn.ara"
  command="araba --target=x86_64-linux-gnu boxfn.ara boxfn"
  code={`const alloc = @import("std.mem.alloc");
const closure = @import("std.sync.closure");

pub const AddBias = struct {
    const Self = @This();
    bias: i32,

    pub fn call(self: *const Self, args: (i32,)) i32 {
        return args.0 + self.bias;
    }
};

fn invoke(env: *void, args: (i32,)) i32 {
    const callable: *const AddBias = @ptrCast(*const AddBias, env);
    return callable.call(args);
}

fn drop_noop(env: *void) void {
    _ = env;
}

fn main() u8 {
    const allocator = alloc.SmpAllocator{};
    const callable: AddBias = .{ .bias = 1 };
    var boxed = closure.erase(
        AddBias,
        (i32,),
        i32,
        &allocator,
        move callable,
        invoke,
        drop_noop,
    ) catch {
        return 1;
    };

    if (boxed.call((41,)) != 42) {
        return 2;
    }
    return 42;
}`}
  exit={42}
  note="Imports std.mem.alloc, so it compiles for x86_64-linux-gnu. On Linux the call returns 41 + 1 and the program exits 42."
/>

`BoxFn` is move-only, and it runs its drop at scope exit. If the erased environment owns a resource, `drop_env` must cast `env` back to the concrete type and run its drop glue. That happens before the allocation is freed. `BoxFn0`, `BoxFn1`, and `BoxFn2` still exist as deprecated, arity-specific wrappers. New code should use the pack form above.

## Choosing static, dynamic, or erased callables

| Need | Use | Cost |
| --- | --- | --- |
| One statically known operation | concrete closure or function value | direct call |
| A field with one fixed signature | `Fn(Args, R)` / `FnMut(Args, R)` | monomorphized |
| Heterogeneous owned collection | `BoxFn(Args, R)` + `erase` | allocation + indirect call |
| Optional homogeneous contract without ownership | `dyn Fn(...)` where object-safe | witness table |

## Details

**Views cannot outlive their owner.** The checked provenance analyzer stops a captured view from outliving the value it looks into. The error is `A3039`.

**Tasks and threads.** If a closure crosses a task boundary, the transferred capture and its result must satisfy `Send`. Use `Io.localAsync` for work that must stay on one thread. `localAsync` accepts closures that are not `Send`, and it returns a `LocalFuture` that cannot be transferred to another thread.

**Erased callables across threads.** Compose the callable type with `Send`, and with `Sync` when the callable is shared: `dyn (Fn(Args, R) + Send)`.

<Recap>
- A closure literal is a concrete callable. Nothing is captured implicitly.
- Capture by spelling for a copy, by pointer to write an outer place, and with `move` for a resource.
- `Args` is a tuple pack: `()`, `(T,)`, or `(A, B)`.
- `Box(C)` holds one concrete callable on the heap. `BoxFn(Args, R)` with `erase` holds many different callables in one collection.
</Recap>

<NextUp prev="Traits & interfaces" prevHref="/docs/guide/interfaces" next="Extensions" nextHref="/docs/guide/extensions" />
