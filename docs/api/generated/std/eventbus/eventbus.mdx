---
title: "std.eventbus.eventbus"
description: "Generated API reference for std.eventbus.eventbus."
sidebar:
  label: "std.eventbus.eventbus"
---

# API Reference: `std.eventbus.eventbus`

Source: `eventbus/eventbus.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

In-process publish/subscribe bus.

`subscribe(topic, handler)` registers a function value (a named function or
any captureless closure literal) and returns a `Token`
used to `unsubscribe`; `publish` invokes every handler registered for the
topic synchronously. The bus owns its subscriber table from the captured
`*const dyn Allocator` and releases it in `deinit`. Handlers run on the
publishing thread; no locking is performed, so publishing from multiple
threads requires external synchronization.

---

## Structs

### `const Token = struct`

Subscription handle returned by `subscribe`. Opaque to callers: the `id`
field is an internal sequence number, and the zero token is invalid.


**Fields:**

- `id`

**Methods:**

- `fn isValid(...)`

### `const Subscription = struct`

One subscription record. Exposed because the dispatch table is a public
field, but treat it as an implementation detail of `EventBus`.


**Fields:**

- `id`
- `topic`
- `handler`
- `active`

### `const EventBus = struct`

Allocator-explicit, topic-indexed publish/subscribe bus for opaque byte
payloads.

Topics are compared byte-for-byte and are borrowed, not copied: keep every
topic alive for as long as its subscriptions exist (string literals are
ideal). Payloads are passed through untouched; subscribers interpret them.

`publish` performs no allocation and calls handlers in registration order.
Handlers are function values (`fn ([]const u8) void`): a named function or
any captureless closure literal coerces directly, while a closure that
captures values stays a struct carrying its captures and is rejected with
`A3009`. The supported function-pointer spelling names the parameter types
only, since the parser rejects `*const fn` type expressions.

Reentrancy:
- A handler may publish nested events; subscribers registered before the
outermost publish receive those events with stable ordering.
- `unsubscribe` takes effect immediately, including for a subscription not
yet reached in the current dispatch; removal is compacted only after the
outermost publish returns, so publish stays allocation-free.
- `subscribe` during a dispatch appends to the end and starts receiving on
the next outermost publish, never during the current one.
- `clear` during a dispatch drops every subscription; handlers not yet
reached are skipped.

The bus owns its subscription table and must be released with `deinit`;
it deliberately has no `drop fn` so handlers can hold its address while a
dispatch is in flight. Do not `deinit` a bus while a dispatch is running.


**Fields:**

- `subs`
- `next_id`
- `depth`
- `pending_removals`

**Methods:**

- `fn new(...)`

  Create an empty bus using `allocator` for the subscription table.

- `fn subscribe(...)`

  Register `handler` for `topic` and return its token. Handlers run in
  registration order.

- `fn unsubscribe(...)`

  Remove the subscription named by `token`. Returns false for an invalid
  or already-removed token.

- `fn publish(...)`

  Deliver `payload` to every active subscriber of `topic`, in
  registration order. Never allocates.

- `fn hasSubscriber(...)`

  True when at least one active subscription exists for `topic`.

- `fn subscriberCount(...)`

  Number of active subscriptions, across all topics.

- `fn clear(...)`

  Remove every subscription, keeping the allocation. Tokens issued
  before the call stop working.

- `fn deinit(...)`

  Release the subscription table. Safe to call twice.

- `fn compact(...)`

  Shift active subscriptions down and drop the inactive tail without
  allocating.


## Functions

### `fn sameBytes(`a, b`)`

