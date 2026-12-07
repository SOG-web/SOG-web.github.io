---
title: "std.collections.fsm"
description: "Generated API reference for std.collections.fsm."
sidebar:
  label: "std.collections.fsm"
---

# API Reference: `std.collections.fsm`

Source: `collections/fsm.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Integer-labelled finite state machine.

`StateMachine` records `(from, event) -> to` transitions and tracks one
current state. `fire` consumes an event and moves state, returning the new
state or `null` when no transition applies. Owns a heap allocation from the
captured `*const dyn Allocator`, released with `deinit`. Single-threaded.

---

## Structs

### `const Transition = struct`

A single `from --event--> to` edge. Keys are plain integers so enum
states and events work through `@intFromEnum`/`@intCast` if desired.


**Fields:**

- `from`
- `event`
- `to`

### `const StateMachine = struct`

Deterministic finite state machine over integer state and event keys.

`fire(event)` returns the new state when a transition from the current
state exists and `null` for an invalid transition, leaving the machine
untouched (the API is total; no `error.InvalidTransition` path exists by
design). When several transitions share the same `from`/`event` pair the
first one added wins.

The edge table is a flat list owned by the machine; `fire` is a linear
scan, so keep machines to their natural size rather than using them as a
general graph store.


**Fields:**

- `transitions`
- `current_state`
- `initial_state`

**Methods:**

- `fn new(...)`

  Create a machine whose current and reset state are `initial`.

- `fn addTransition(...)`

  Register `from --event--> to`. Duplicate edges are kept in insertion
  order; the first match wins at `fire` time.

- `fn fire(...)`

  Fire `event` from the current state. Returns the new current state, or
  null when no transition matches (the current state is unchanged).

- `fn current(...)`

  Current state key.

- `fn initialState(...)`

  State the machine starts in and returns to on `reset`.

- `fn transitionCount(...)`

  Number of registered edges.

- `fn hasTransition(...)`

  True when a transition exists from `from` on `event`.

- `fn reset(...)`

  Return to the initial state, keeping every transition.

- `fn clearTransitions(...)`

  Drop every transition, keeping the allocation. The current state is
  left where it was.

- `fn deinit(...)`

  Release the edge table. Safe to call twice.


