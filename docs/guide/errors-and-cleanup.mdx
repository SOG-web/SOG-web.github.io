---
title: Errors and Cleanup
description: Return and handle errors with error unions, try, and catch, express absence with optionals, and guarantee cleanup with defer and errdefer.
sidebar:
  label: Errors & cleanup
---

<ChapterHeader part="Part I · Basics" minutes={12} needs="Loops & iterators" needsHref="/docs/guide/iterators-and-loops" />

Things go wrong: a file is missing, a number does not parse, a lookup finds nothing. Ara
treats failure and cleanup as ordinary control flow. An **error union** is a value that is
either a result or an error. `try` forwards an error to your caller, `catch` handles it, and
cleanup is registered right where a resource is acquired. Nothing unwinds the stack behind
your back.

<Objectives>
  <li>return an error union and handle it with `catch` or `switch`</li>
  <li>forward errors with `try` or the postfix `?`</li>
  <li>combine error sets and read their effective cases</li>
  <li>choose between `?T` and an error union</li>
  <li>guarantee cleanup with `defer` and `errdefer`</li>
</Objectives>

<ComingFrom
  rust="`Result<T, E>` with `?` is the same idea. Ara's `E!T` works the same way, but error sets are declared by name and `try` accepts only the cases its callee can return. `anyerror` is an explicit, open set, never the default."
  zig="Error sets, `try`, and `catch` look the same. `errdefer` also works as it does in Zig: it runs only when the scope exits with an error. Ara also lets a type carry its cleanup in a `drop fn`, so callers do not repeat a `defer` line at each use."
  c="C returns error codes by convention and cleans up with `goto cleanup`. In Ara the error is part of the function's type, `try` and `catch` make each handling step visible, and `defer` runs cleanup on every exit, so there is no `goto`."
  go="Go returns `(T, error)` and checks `err != nil` after every call. In Ara the error is part of the type, `try` forwards it, and `catch` handles it inline. `defer` works the same way as in Go, in reverse order on every exit. `errdefer` adds cleanup that runs only on error."
/>

## Error unions and sets

An error set names the failure cases a function can return. `E!T` means the
function returns either a value of type `T` or an error from the set `E`:

<Program
  file="main.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn main() u8 {
    return parse_digit('7') catch 1;
}`}
  exit={7}
  note="'7' is byte 55, so parse_digit returns 7. The catch fallback is used only on an error."
/>

### Composite error sets

Declared error sets can inherit cases from other sets and add their own. This
is composition, not `anyerror`: `try` accepts an error-set subset of the
callee's declared set.

<Program
  file="main.ara"
  code={`const AllocError = error { OutOfMemory };
const DecodeError = error { BadDigit, Empty };

const CodecError = error(AllocError, DecodeError) {
    BadMagic,
};

fn decode(bytes: []const u8) CodecError!u8 {
    if (bytes.len == 0) return error.Empty;
    if (bytes[0] != 0xA5) return error.BadMagic;
    if (bytes[0] < 48 or bytes[0] > 57) return error.BadDigit;
    return bytes[0] - '0';
}

fn main() u8 {
    const bytes = [0xA5];
    return decode(bytes[0..]) catch |err| switch (err) {
        error.OutOfMemory => 1,
        error.BadDigit => 3,
        error.Empty => 4,
        error.BadMagic => 5,
    };
}`}
  exit={3}
  note="The magic byte matches, but 0xA5 is outside the digit range, so decode returns BadDigit."
/>

The effective set is the union of `OutOfMemory`, `BadDigit`, `Empty`, and
`BadMagic`. Duplicate inherited names remain one case, so the `switch` above
must list each case exactly once. Public functions should name their error set
explicitly. `!T` is convenient for a private function whose cases can be
inferred from its body; see [Details](#details) for the rule on `pub`.

### Forwarding with `try` and `?`

`try expr` returns the error from the current function when `expr` fails.
Otherwise it yields the value:

<Program
  file="main.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn read_value(byte: u8) ParseError!u8 {
    return try parse_digit(byte);
    // Equivalent, postfix form: return parse_digit(byte)?;
}

fn main() u8 {
    return read_value('x') catch |err| switch (err) {
        error.Empty => 1,
        error.BadDigit => 2,
    };
}`}
  exit={2}
/>

`expr?` is postfix sugar for `try expr`. Pick whichever reads better at the
call site. It chains like any other postfix operator: `db.find(id)?.name()?`.

An error union is never discarded silently. A bare call statement `f();` whose
result is `E!T` is **A3075**; handle it with `try` or `catch`, or write
`_ = f();` to say the discard is deliberate. `try` and an early `return` also
exit the function, so a `linear` value still owned at that point is **A3047**.

A bound error value also supports `==` and `!=` against an `error.Case`
literal, which is a quick check for a single case. Use `switch (err) { ... }`
when you need every case.

<Program
  file="main.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn main() u8 {
    return parse_digit('x') catch |err| {
        if (err == error.BadDigit) {
            return 5;
        }
        return 6;
    };
}`}
  exit={5}
/>

Comparing the whole union is a common mistake. The `==` must go on the
captured error value, not on the union:

<CompilerSays
  file="main.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn main() u8 {
    const r = parse_digit('x');
    if (r == error.BadDigit) {
        return 5;
    }
    return 0;
}`}
  mark={12}
  error="A3009"
  message="operator requires integers, floats, or bools"
  help="make both sides use the same type or apply an explicit conversion"
  at="main.ara:12:9"
/>

## Optionals and `orelse`

`?T` expresses optionality without error values. Use it when a missing value
is a normal result, not a failure:

<Program
  file="main.ara"
  code={`fn maybe_value(found: bool) ?u8 {
    if (found) return 42;
    return null;
}

fn main() u8 {
    const value = maybe_value(false) orelse 0;
    return value;
}`}
  exit={0}
  note="maybe_value returned null, so orelse supplied 0."
/>

`orelse` supplies a fallback when the optional is `null`. The fallback must
have the payload type, or it must diverge. See [Details](#details).

### Testing for null

Test whether an optional is set with `== null` and `!= null`. This works on
any optional type, not only optional pointers:

<Program
  file="main.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn maybe_value(found: bool) ?u8 {
    if (found) return 42;
    return null;
}

const Limits = struct {
    max: ?u32 = null,
};

fn check(cfg: Limits) bool {
    if (cfg.max == null) {
        return true;
    }
    if (cfg.max != null) {
        // ...
    }
    return false;
}

fn main() u8 {
    var total: u8 = maybe_value(false) orelse 0;
    const absent: ?u8 = parse_digit('x') catch null;
    const present: ?u8 = parse_digit('7') catch null;
    if (absent == null) {
        total += 1;
    }
    if (present != null) {
        total += 10;
    }
    if (check(.{ .max = 5 })) {
        total += 100;
    }
    return total;
}`}
  exit={11}
  note="absent is null, so total gets 1. present is set, so total gets 10. check returns false for max = 5."
/>

Comparing two optionals with each other (`a == b` where both are `?T`) is
not supported. Use `switch` for that. Only comparisons against the `null`
literal work.

### Converting an error union to an optional

`expr catch null`, where `expr` has type `E!T`, discards the specific error and
produces `?T`. A success wraps in a value, and any error becomes `null`. The
`catch null` lines in the program above use it.

```ara
const absent: ?u8 = parse_digit('x') catch null; // BadDigit -> null
const present: ?u8 = parse_digit('7') catch null; // -> some(7)
```

### Captures in `if` and `while`

`if (x) |v| { }` and `while (x) |v| { }` bind an optional's or error union's
payload to `v`, scoped to the body. An error union can also bind the error in
the `else` branch:

<Program
  file="main.ara"
  code={`const FileError = error { Failed };

fn maybe_value(found: bool) ?u8 {
    if (found) return 42;
    return null;
}

fn risky(flag: bool) FileError!u8 {
    if (flag) return 9;
    return error.Failed;
}

fn main() u8 {
    var total: u8 = 0;
    if (maybe_value(true)) |v| {
        total += v;
    }
    if (risky(true)) |v| {
        total += v;
    } else |err| {
        total += 100;
    }
    const (payload, ok) = risky(false).?;
    if (!ok) {
        total += 1;
    }
    return total + payload;
}`}
  exit={52}
  note="42 from the optional, 9 from the error union, 1 because risky(false) failed. The zeroed payload adds nothing."
/>

In the `else |err|` branch, `err` holds the failure. Drop the `|err|` to discard
it.

`while` works the same way. The loop continues while the condition stays
non-null and non-error. A captured `while` may take only an `else |err|`,
never a plain `else`, because an optional loop simply ends on `null`:

```ara
while (iterator.next()) |item| {
    process(item);
}
```

### Safe unwrap with `.?`

`expr.?` on an optional or error union returns a `(payload, ok: bool)` tuple
without propagating. When the value is absent or an error, `ok` is `false` and
the payload is zeroed. The program above uses it on `risky(false)`.

```ara
const (val, ok) = maybe_value(true).?;
if (ok) {
    // val: u8
}
```

## Scope cleanup with `defer` and `errdefer`

`defer` schedules code to run when the current scope ends, however it ends. Put the
cleanup next to the acquisition and you cannot forget it. The full rules are on the
[`defer`](/docs/language-reference/keywords/defer) reference page.

- `defer expression` runs on every exit from its scope, in reverse order of registration.
- `errdefer expression` runs only when the scope exits through an error return.
- `defer drop value;` (or `errdefer drop value;`) schedules the value's cleanup
  for scope exit instead of running it now; it is shorthand for the block form
  `defer { drop value; };`.

An assignment is not a cleanup expression. Wrap it in a block and end the
statement with `;`: `errdefer { x = 1; };` or `defer { x = 0; };`.

<Program
  file="main.ara"
  code={`const WorkError = error { Failed };

fn append_digit(value: *u8, digit: u8) void {
    value.* = value.* * 10 + digit;
}

fn work(value: *u8, fail: bool) WorkError!void {
    defer append_digit(value, 1);
    errdefer append_digit(value, 2);
    if (fail) return error.Failed;
}

fn main() u8 {
    var v: u8 = 0;
    work(&v, false) catch {};
    var w: u8 = 0;
    work(&w, true) catch {};
    return v + w;
}`}
  exit={22}
  note="The successful call runs only the defer: v = 1. The failing call runs errdefer first, then defer, so w = 2, then 21. Total 22."
/>

Cleanup runs in reverse order: the `errdefer` above is registered after the
`defer`, so it runs first. Only `errdefer` runs on the failing call.

<CompilerSays
  file="main.ara"
  code={`fn work(value: *u8) void {
    errdefer value.* = 2;
}`}
  mark={2}
  error="A2714"
  message="`errdefer` takes an expression or block"
  help="wrap assignments in a cleanup block: `errdefer { x = 1; };`"
  at="main.ara:2:22"
/>

### Transactional resources and guards

Register cleanup right after acquisition, before the next fallible operation.
`defer` runs on every exit, and `errdefer` rolls back only a partly finished operation.
This function allocates a copy, and frees it only when it fails (the example needs an
allocator, so it is shown without running it):

```ara
const alloc = @import("std.mem.alloc");

const CopyError = error { InvalidByte };

fn copyChecked(
    allocator: *const dyn alloc.Allocator,
    source: []const u8,
) CopyError![]u8 {
    const copy = try allocator.alloc(u8, source.len);
    errdefer allocator.free(u8, copy);

    var i: usize = 0;
    while (i < source.len) {
        if (source[i] > 127) return error.InvalidByte;
        copy[i] = source[i];
        i = i + 1;
    }
    return copy; // ownership leaves the function; errdefer does not run
}
```

The caller frees the successful result. Any error after `alloc` returns through
`errdefer`, so the temporary allocation is not leaked. For infallible cleanup,
wrap a pointer or handle in a type with a `drop fn`. For fallible teardown use a
`linear struct`. Both are taught in [Plain, resource, linear](/docs/guide/memory/values).

## Fallbacks that do not return

`catch` in expression position has the payload type of the error union. Its
fallback must produce that payload or diverge. A call to a function that
returns `void` is not a valid fallback for a value:

<CompilerSays
  file="main.ara"
  code={`const ParseError = error { Empty };

fn get(x: bool) ParseError!u8 {
    if (x) return 3;
    return error.Empty;
}

fn bad_void() void {}

fn main() u8 {
    var v = get(true) catch bad_void();
    return v;
}`}
  mark={11}
  error="A3009"
  message="expression has the wrong type"
  help="make both sides use the same type or apply an explicit conversion"
  at="main.ara:11:29"
/>

Three ways to write a valid fallback follow. The fragments assume
`text = @import("std.text.string")`, `process = @import("runtime.process")`, and
an `allocator` in scope.

**Explicit divergence (keeps the message):**

```ara
var owned = text.String.from(allocator, "Ara") catch {
    process.fatal("string unable to create");
    return;
};
```

**Return the error (`main` is `anyerror!void`):**

```ara
var owned = text.String.from(allocator, "Ara") catch |err| {
    process.fatal("string unable to create");
    return err;
};
```

**Forward without a message:**

```ara
var owned = try text.String.from(allocator, "Ara");
```

`runtime.process.fatal` prints a message and exits. Its declared type is `void`,
so a bare `fatal` call is a `void` fallback and cannot stand in for a `String`.

When the payload is `void`, a `void` fallback is well typed and reads naturally
as a statement:

```ara
store.set("t1", move owned) catch process.fatal("store rejected the value");
// set is AllocError!void, so both branches are void.
```

## Errors in concurrent code

Errors and cleanup follow the same rules when work runs on other tasks: a task returns an error
union, `await` hands it back, and `defer` cleans up when a task is cancelled. Futures, task
groups, queues, `select`, and `Send` and `Sync` are taught in
[Concurrency](/docs/guide/concurrency).

## Contract Violations vs Errors

A boolean or range `where` clause is a **static** contract, not an error union.
When the compiler can prove the predicate false at a call site, it reports
`A4020` (or `A4022` for a range conversion) and refuses to compile. There is no
`catch` for it. Undecidable predicates are assumed by default. Mark the clause
`@(checked)` when you want an explicit runtime trap instead of silent undefined
behavior.

A fallible clause is different. A named refinement (`refine B { fn validate ... }`,
`B where validator`, or `B where { ... }`) validates through a pure `E!void`
function. A failure is an ordinary error value. Construct one explicitly with
`try R.new(value)`, or let a typed context insert the same call. A fallible
parameter block (`x: T where { ... }`) checks at the start of the callee and
returns its error to the caller. Validation failure is never a trap. See
[Contracts and Refinements](/docs/language-reference/contracts-and-refinements)
for the full rules and diagnostics.

## Failure Modes as Effects

Whether a function can fail is also an **effect**. `@effects(no_panic)` asserts
that a function neither traps nor aborts. That is stronger than a typed error
union. It lets a C caller rely on a value, and it lets the optimizer drop
unwind edges. `panic` is inferred from `unreachable`, from known aborting
primitives, and transitively from callees. A `pure` function also refuses
`alloc`, `io`, `unsafe`, and the other effects.

```ara
/// A fallible parse that promises never to trap.
@effects(no_panic)
fn parse(message: []const u8) ParseError!Message { ... }
```

A body that performs a forbidden effect is `A4010`, reported at the offending
call. The same `@effects(...)` surface covers `no_alloc`, `no_io`, `no_block`,
and `no_nondet`. See [Checked effects](/docs/language-reference#checked-effects-effects)
and [Pointers & Memory](/docs/guide/memory/views).

## Summary

| Goal | Mechanism |
| --- | --- |
| Return a result or a named error | `E!T`, `try`, `catch` |
| Express absence | `?T`, `orelse`, `switch`, `== null` / `!= null` |
| Reject a violated static contract | `where` / refinement (`A4020` / `A4022`) |
| Guarantee cleanup on any exit | `defer` |
| Undo operations on failure only | `errdefer` |
| Automatic lifetime cleanup | A struct with `drop fn` |

<QuickCheck
  question="What does `errdefer x = 1;` do?"
  options={[
    "It runs only on error, and `x` gets 1",
    "*It is a compile error (A2714). Write `errdefer { x = 1; };`",
    "It runs on every exit, like defer",
  ]}
  explain="A bare assignment is not a cleanup expression. Wrap it in a block, `errdefer { x = 1; };`, to run it on error."
  hint="The compiler reports A2714 for the bare form. The block form is the only way to write the assignment."
/>

## Details

These rules matter when you write them, but you can skip them on a first read.

### Public functions and inferred errors

Inferred error unions (`!T`) may appear only on internal or private functions.
A `pub` function must declare its concrete error set, such as `FileError!void`,
or use `anyerror!void`:

<CompilerSays
  file="main.ara"
  code={`pub fn risky() !u8 {
    return 1;
}`}
  mark={1}
  error="A3014"
  message="public functions must name an error set or use anyerror!T"
  at="main.ara:1:16"
/>

### Fallback rules

- A block fallback used as an expression must diverge on every path. Dropping the `return` from `catch { process.fatal(...); }` reports `error[A3009]: catch block used as an expression must return, break, or continue on every path`.
- The rule is about the fallback's type, not about whether it can exit. A `void` fallback is well typed when the payload is `void`.
- `orelse` follows the same rule: its fallback must be the optional's payload type, or it must diverge.

### Optional comparisons

`== null` and `!= null` work on any optional type. A comparison between two
optionals is not supported. Use `switch` to compare their payloads.

<Recap>
- `E!T` returns a value or an error. `try` and `?` forward the error. `catch` handles it.
- `?T` expresses absence without an error. `orelse` supplies a fallback. `.?` unwraps safely.
- `defer` runs on every exit and `errdefer` only on error. Assignments need a block.
- A labeled block can produce a value from several exits; see [Control flow](/docs/guide/basics-control-flow).
</Recap>

<NextUp prev="Loops & iterators" prevHref="/docs/guide/iterators-and-loops" next="Memory, the map" nextHref="/docs/guide/memory" />
