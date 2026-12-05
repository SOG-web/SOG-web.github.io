---
title: Generics & Struct Inheritance
description: Generic type factories and inferred generic functions, multiple struct inheritance with open structs, explicit base initialization, virtual methods, checked downcasting, and reverse drop order.
sidebar:
  label: Generics & inheritance
---

<ChapterHeader part="Part III · Abstraction" minutes={12} status="language.generics" needs="Structs & methods" needsHref="/docs/guide/structs-and-methods" />

Ara gives you two ways to reuse code across types. **Generics** are filled in at compile time, so they cost nothing at run time. **Struct inheritance** lets one struct carry the fields and methods of several others. This page covers both, then virtual methods, downcasts, and the order in which cleanup runs.

<Objectives>
  <li>write a generic type factory and a generic function with an inferred type binder</li>
  <li>build a struct from several `open struct` bases</li>
  <li>override a virtual method and make a checked downcast with `.as(T)`</li>
  <li>predict the order in which base and field destructors run</li>
</Objectives>

<ComingFrom
  rust="Generics work like Rust generics: each use is compiled for its concrete types. Ara has no `impl` blocks for inheritance. Use `struct(Base1, Base2)` to combine state from several bases, and `virtual` / `override` for dynamic dispatch."
  zig="A type factory is a function that returns `type`, the same idea as Zig's `comptime` type functions. Ara adds inferred binders (`a: T: type`) so the first use of `T` names the type for you."
  cpp="`open struct` bases and `struct(Base1, Base2)` look like C++ multiple inheritance. The difference: bases are named subobjects you initialize explicitly, and destructors run in a fixed reverse order that you can test."
/>

## 1. Generic Type Factories and Functions

Generics in Ara are monomorphized at compile time. Each concrete use gets its own copy of the code, so there is no run-time dispatch. A generic container is an ordinary compile-time function that returns `type`. `Pair(u8, u16)` is a type, and the `{ ... }` after it builds a value of that type:

<Program
  file="pair.ara"
  code={`fn Pair(comptime T: type, comptime U: type) type {
    return struct {
        const Self = @This();

        first: T,
        second: U,

        fn get_first(self: *const Self) T {
            return self.first;
        }
    };
}

fn main() u8 {
    const p = Pair(u8, u16) { .first = 40, .second = 2 };
    return p.get_first() + @truncate(u8, p.second);
}`}
  exit={42}
  note="40 from the first field, plus 2 from the second. The factory ran at compile time."
/>

### Inferred type binders

An inferred generic function introduces its type at the first `T: Constraint` it sees. Every later `T` in the signature and body reuses that same type:

<Program
  file="swap.ara"
  code={`fn main() u8 {
    var x: u8 = 1;
    var y: u8 = 2;
    swap(&x, &y);
    return x;
}

fn swap(a: *T: type, b: *T) void {
    const temp = a.*;
    a.* = b.*;
    b.* = temp;
}`}
  exit={2}
  note="The binder T is introduced by a: *T: type. b: *T reuses it, so both pointers must point at the same type."
/>

The binder is implicit and compile-time. Here are the forms you will read most often:

| Form | Meaning |
| --- | --- |
| `a: T: type` | any type; the first use of `T` names it |
| `a: T: Ordered` | `T` must satisfy the contract `Ordered` |
| `value: *const T: Drawable + Split` | `T` must satisfy both contracts; bounds use `+`, not commas |
| `const Renderable = type<Drawable, Split>;` | a reusable bound set, written once |

```ara
fn maximum(a: T: Ordered, b: T) T {
    return if (a < b) b else a;
}

fn redraw(value: *const T: Drawable + Split, canvas: *Canvas) void {
    value.draw(canvas);
}

const Renderable = type<Drawable, Split>;

fn redrawReusable(value: *const T: Renderable, canvas: *Canvas) void {
    value.draw(canvas);
}
```

`T: Constraint` is static and monomorphized. Runtime erasure is never inferred. When you want one function to accept many types at run time, write the erasure yourself as `*const dyn Drawable`. See [Interfaces & traits](/docs/guide/interfaces) for the dynamic form.

### Value contracts

Value-level contracts go on the parameter type. A predicate the compiler can decide is false is error `A4020` at the call site. A value outside its range is error `A4022`:

<Program
  file="refine.ara"
  code={`fn requirePositive(value: i32 where value > 0) i32 {
    return value;
}

fn digit(value: u8 where 0..=9) u8 {
    return value;
}

fn main() u8 {
    const checked_value = requirePositive(7);
    const checked_digit = digit(3);
    return @truncate(u8, checked_value) +% checked_digit;
}`}
  exit={10}
  note="7 + 3. Named refinements and fallible parameter blocks are covered in Contracts and Refinements."
/>

Named refinements and fallible parameter blocks are covered in [Contracts and Refinements](/docs/language-reference/contracts-and-refinements). Edge cases for undecidable predicates are in [Details](#details).

A blanket implementation (`impl Trait for T: Bound { ... }`) can sit next to a concrete `impl Trait for Type` for the same trait. The compiler picks the concrete one for `Type`. See [Interfaces & traits, Specialization](/docs/guide/interfaces#specialization).

---

## 2. Multiple Struct Inheritance

Any struct that you plan to inherit from must be declared `open struct`. Pass the base types to `struct(Base1, Base2)` to inherit from them:

<Program
  file="sprite.ara"
  code={`const Named = open struct {
    const Self = @This();

    id: u8,

    fn get_id(self: *const Self) u8 {
        return self.id;
    }
};

const Positioned = open struct {
    const Self = @This();

    x: u8,
    y: u8,

    fn position(self: *const Self) u8 {
        return self.x + self.y;
    }
};

const Sprite = struct(Named, Positioned) {
    const Self = @This();

    bonus: u8,

    fn total(self: *const Self) u8 {
        return self.id + self.x + self.y + self.get_id() + self.position() + self.bonus;
    }
};

fn make_sprite() Sprite {
    return .{
        .Named = .{ .id = 5 },
        .Positioned = .{ .x = 10, .y = 20 },
        .bonus = 12,
    };
}

fn main() u8 {
    const s = make_sprite();
    return s.total();
}`}
  exit={82}
  note="id 5 + x 10 + y 20 + get_id() 5 + position() 30 + bonus 12. Every base field and method is reached directly."
/>

Each base is a named subobject. `make_sprite` sets them with `.Named = ...` and `.Positioned = ...`. The order in which you declare the bases is part of the memory layout, so reordering `struct(Named, Positioned)` changes the layout.

---

## 3. Field & Method Resolution

Three rules decide how a name is found on an inherited struct:

| Rule | What happens | Example |
| --- | --- | --- |
| 1. Direct promotion | Base fields and methods are reached on the derived value. | `sprite.id`, `sprite.position()` |
| 2. Explicit disambiguation | When two bases declare the same name, qualify it with the base name. | `sprite.Named.id` |
| 3. Implicit pointer upcast | The address of a derived value coerces to a pointer to any base. | `print_id(&sprite)` |

<Program
  file="upcast.ara"
  code={`const Named = open struct {
    const Self = @This();

    id: u8,

    fn get_id(self: *const Self) u8 {
        return self.id;
    }
};

const Positioned = open struct {
    const Self = @This();

    x: u8,
    y: u8,

    fn position(self: *const Self) u8 {
        return self.x + self.y;
    }
};

const Sprite = struct(Named, Positioned) {
    const Self = @This();

    bonus: u8,
};

fn print_id(item: *const Named) u8 {
    return item.id;
}

fn main() u8 {
    var s: Sprite = .{ .Named = .{ .id = 5 }, .Positioned = .{ .x = 10, .y = 20 }, .bonus = 0 };
    return print_id(&s) + s.Positioned.x;
}`}
  exit={15}
  note="print_id(&s) upcasts the Sprite to a Named, which gives 5. Then 10 from Positioned.x."
/>

Rule 3 applies to the address of a value, written `&s`. Passing a pointer you already hold, such as a `*Sprite` parameter, is a type mismatch in this build. Write `&` at the call site with a value you own.

When two bases share a name, you must qualify it. Leaving the qualifier off is an error:

<CompilerSays
  code={`const Named = open struct {
    id: u8,
};

const Labeled = open struct {
    id: u8,
};

const Sprite = struct(Named, Labeled) {
    bonus: u8,
};

fn main() u8 {
    const s: Sprite = .{ .Named = .{ .id = 5 }, .Labeled = .{ .id = 7 }, .bonus = 0 };
    return s.id;
}`}
  mark={15}
  error="A3027"
  message="field is inherited from more than one direct base"
  help="qualify the base member or add a forwarding member on the derived struct"
  at="main.ara:15:12"
/>

The fix is `s.Named.id` or `s.Labeled.id`. Either names the base you mean.

---

## 4. Virtual Methods & Dynamic Overrides

A base struct declares a method with `virtual fn`. A derived struct replaces it with `override fn`. A call through a base pointer runs the derived method:

<Program
  file="virtual.ara"
  code={`const Base = open struct {
    const Self = @This();

    virtual fn compute(self: *const Self) u8 {
        return 20;
    }
};

const Derived = struct(Base) {
    const Self = @This();

    override final fn compute(self: *const Self) u8 {
        return 42;
    }
};

fn execute(b: *const Base) u8 {
    return b.compute();
}

fn main() u8 {
    const d: Derived = .{ .Base = .{} };
    return execute(&d);
}`}
  exit={42}
  note="execute holds a *const Base, but compute is dispatched to Derived at run time."
/>

---

## 5. Checked & Unchecked Downcasts

Prefer `.as(T)` when the concrete type may be absent. It returns an optional pointer, so you handle the `null` case in a `switch`. The same call also crosscasts to a sibling base:

<Program
  file="downcast.ara"
  code={`const Prefix = open struct { prefix: u8 };

const Right = open struct {
    const Self = @This();

    virtual fn right(self: *const Self) u8 { return 1; }
};

const Secondary = struct(Prefix, Right) {
    const Self = @This();

    override fn right(self: *const Self) u8 { return 22; }
};

fn inspect_right(r: *const Right) u8 {
    var result: u8 = 0;
    switch (r.as(Secondary)) {
        some => |sec| {
            result = sec.prefix;
        },
        null => {},
    }
    switch (r.as(Prefix)) {
        some => |p| {
            result = result + p.prefix;
        },
        null => {},
    }
    return result;
}

fn main() u8 {
    const sec: Secondary = .{ .Prefix = .{ .prefix = 9 }, .Right = .{} };
    return inspect_right(&sec);
}`}
  exit={18}
  note="r.as(Secondary) succeeds and gives 9. r.as(Prefix) crosscasts to the sibling base and gives 9 more."
/>

`.as_unchecked(T)` is the other form. It needs no `trust` block. It is an ordinary operation, and you assert that the points-to relationship is correct. It still rejects a cast that is impossible or ambiguous, so the name does not bypass the inheritance model:

<Program
  file="unchecked.ara"
  code={`const Prefix = open struct { prefix: u8 };

const Right = open struct {
    const Self = @This();

    virtual fn right(self: *const Self) u8 { return 1; }
};

const Secondary = struct(Prefix, Right) {
    const Self = @This();

    override fn right(self: *const Self) u8 { return 22; }
};

fn main() u8 {
    const sec: Secondary = .{ .Prefix = .{ .prefix = 9 }, .Right = .{} };
    const r: *const Right = &sec;
    const raw: *const Secondary = r.as_unchecked(Secondary);
    return raw.prefix + 33;
}`}
  exit={42}
  note="No trust block. The cast is still checked for impossible or ambiguous targets."
/>

---

## 6. Generic Base Classes

A base can be a generic instance. Build it with `Slot(u8)`, then name each base with its type in the literal:

<Program
  file="generic_base.ara"
  code={`fn Slot(comptime T: type) type {
    return open struct {
        value: T,
    };
}

const Empty = open struct {};
const ByteSlot = Slot(u8);

const Pair = struct(ByteSlot, Empty) {
    extra: u8,
};

fn main() u8 {
    const pair = Pair { ByteSlot { .value = 20 }, Empty {}, .extra = 22 };
    return pair.value + pair.extra;
}`}
  exit={42}
  note="20 from the Slot(u8) base, plus 22 from extra."
/>

Use the typed literal for generic bases. The dot form does not work for them in this build:

<CompilerSays
  code={`fn Slot(comptime T: type) type {
    return open struct {
        value: T,
    };
}

const ByteSlot = Slot(u8);

const Pair = struct(ByteSlot) {
    extra: u8,
};

fn demo_generic_base() u8 {
    const pair: Pair = .{
        .ByteSlot = .{ .value = 20 },
        .extra = 22,
    };
    return pair.value + pair.extra;
}

fn main() u8 {
    return demo_generic_base();
}`}
  mark={14}
  error="A3009"
  message="struct literal has too many field initializers"
  at="main.ara:14:24"
/>

Write `Pair { ByteSlot { .value = 20 }, .extra = 22 }` instead.

---

## 7. Deterministic Reverse Drop Order

When a derived struct is dropped, its destructors run in a fixed reverse order:

1. **Derived destructor**: the derived struct's own `drop fn` runs first.
2. **Derived fields**: fields declared on the derived struct drop in reverse declaration order.
3. **Base structs**: bases drop in the reverse order of their inheritance declaration. With `struct(Left, Right)`, `Right` drops, then `Left`.

The program below writes each destructor's digit into one number, so the exit status shows the order:

<Program
  file="drop_order.ara"
  code={`const Tracker = struct {
    const Self = @This();

    log: *u32,
    digit: u32,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + self.digit;
    }
};

const Left = open struct {
    const Self = @This();

    log: *u32,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + 4;
    }
};

const Right = open struct {
    const Self = @This();

    log: *u32,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + 3;
    }
};

const Derived = struct(Left, Right) {
    const Self = @This();

    field: Tracker,

    drop fn(self: *Self) void {
        self.field.log.* = self.field.log.* * 10 + 1;
    }
};

fn main() u8 {
    var trace: u32 = 0;
    {
        var d: Derived = .{
            .Left = .{ .log = &trace },
            .Right = .{ .log = &trace },
            .field = .{ .log = &trace, .digit = 2 },
        };
    };
    return if (trace == 1234) 42 else 1;
}`}
  exit={42}
  note="Derived's drop writes 1, the field writes 2, Right writes 3, Left writes 4. Status 42 means the trace is 1234, the order above."
/>

---

<QuickCheck
  question="A struct is `struct(Left, Right)` and has a `drop fn` of its own plus a `Tracker` field. Which destructor runs first when it goes out of scope?"
  options={[
    "Left, because it is the first base",
    "*The derived struct's own drop fn",
    "The Tracker field, because fields are dropped first in every case"
  ]}
  explain="The derived struct's own drop fn runs first. Then its fields drop in reverse declaration order, then the bases in reverse inheritance order (Right, then Left)."
  hint="Count the steps in the list in section 7."
/>

## Details

These rules matter when you hit an edge case. You do not need them for the examples above.

**Compile-time evaluation is bounded.** A type factory or `comptime` block runs on a deterministic, resource-bounded typed-MIR interpreter. It is not a macro expander. A factory that loops, recurses, or allocates stops at an instruction, call-depth, call-count, or allocation budget and reports `A3041`, so the build does not hang. It has no I/O, clock, randomness, or environment access (`A3040`). A result whose inputs are all semantic (function identity, canonical arguments, target, profile, limits, and declared `@embedFile` digests) is content-addressed and can be reused safely.

**Binder mistakes.** Rebinding `T` is `A3062`. Shadowing an existing type name is `A3063`. Commas between bounds are an error; use `+`.

**Undecidable predicates.** A boolean predicate that the compiler cannot decide is assumed by default. Add `@(checked)` to make the boundary emit an explicit run-time check. A fallible block (`where { ... }`) is never assumed. Its validator returns an error to the caller.

**Blanket impl rules.** A concrete `impl Trait for Type` beats a blanket `impl Trait for T: Bound`. A stricter blanket (`T: A + B`) beats a looser one (`T: A`). Two unrelated overlapping blankets are rejected when the impls are declared. See [Interfaces & traits](/docs/guide/interfaces#specialization).

**Duplicate inherent names.** Two inherent methods with the same name in one struct are a genuine duplicate, error `A3011`.

<Recap>
- A type factory is a compile-time function that returns `type`. Call it as `Pair(u8, u16) { ... }`.
- An inferred binder (`T: type`, `T: Constraint`) is named at its first use. Bounds use `+`.
- `open struct` bases compose with `struct(Base1, Base2)`. Each base is a named subobject you initialize.
- Use `.as(T)` for a checked downcast. `.as_unchecked(T)` skips the `trust` block but is still checked for impossible casts.
- Destructors run derived first, then fields, then bases in reverse inheritance order.
</Recap>

<NextUp prev="Memory" prevHref="/docs/guide/memory" next="Traits & interfaces" nextHref="/docs/guide/interfaces" />
