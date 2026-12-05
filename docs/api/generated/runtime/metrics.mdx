---
title: "runtime.metrics"
description: "Generated API reference for runtime.metrics."
sidebar:
  label: "runtime.metrics"
---

# API Reference: `runtime.metrics`

Source: `metrics.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Allocation-explicit metrics registry: named counters and gauges with
snapshot support.

No ambient state: construct a `Registry` where it is needed (typically once
per application) and pass it to the components that record metrics. A
`Registry` is a plain value with one owned entry array; it is not
`@(resource)`, so call `deinit` explicitly and do not copy a live registry
(the copy would share the entry pointer and double-free).

## Concurrency

The registry has no locking. Recording from multiple threads requires the
caller to hold a `std.sync.Mutex` around `addValue`/`set`, or to give each
thread its own registry and merge snapshots. This is deliberate: a metrics
path should not silently add a lock to every counter.

## Complete example

```ara
const process = @import("runtime.process");
const metrics = @import("runtime.metrics");

fn main(app: *process.App) u8 {
var registry = metrics.Registry.new(app.allocator);
defer registry.deinit();
const requests = registry.counter("requests") catch return 1;
const in_flight = registry.gauge("in_flight") catch return 2;
registry.addValue(requests, 1);
registry.set(in_flight, 3);
const samples = registry.snapshot(app.allocator) catch return 3;
defer app.allocator.free(metrics.Sample, samples);
for (samples) |sample| {
process.print(sample.name);
process.print("\n");
}
return 0;
}
```

Prints `requests` then `in_flight` and exits with status `0`.

---

## Structs

### `const Sample = struct`

One entry in a snapshot.

`name` is borrowed from the registry and stays valid until the registry is
deinitialized or the entry is mutated; `kind` records how the metric was
registered; `value` is the current `i64`. A `Sample` is a plain value, so it
is safe to copy, but its `name` must not outlive the registry.


**Fields:**

- `name`
- `kind`
- `value`

### `const Entry = struct`

One live registry slot.

Internal storage shape exposed because `Registry.entries` is a raw pointer.
`name` is borrowed from the registration call; `kind` is the registered
kind; `value` is the current `i64`. Callers normally go through
`snapshot`/`get` rather than reading slots.


**Fields:**

- `name`
- `kind`
- `value`

### `const Registry = struct`

A growable, allocator-explicit set of named counters and gauges.

Create one with `new`, register handles with `counter`/`gauge`, record with
`addValue`/`set`, read with `get`/`snapshot`, and release with `deinit`.
There is no locking; see the module preamble.


**Fields:**

- `allocator`
- `entries`
- `count`
- `capacity`

**Methods:**

- `fn new(...)`

  Create an empty registry backed by `allocator`.

  `allocator` is a borrowed `*const dyn Allocator` that must outlive the
  registry and is used for every later growth and `deinit`. Returns a
  `Registry` by value with no entries and no allocation yet (the first
  registration allocates). Never fails.

- `fn deinit(...)`

  Free the entry array and reset the registry to empty.

  `self` is a mutable `*Self`; after the call the registry may be reused
  (it behaves as if freshly `new`). Safe to call on a never-grown
  registry (no allocation). No return value; `Sample`s taken earlier keep
  their borrowed names only until this runs.

- `fn counter(...)`

  Register a counter (monotonic by convention) and return its handle.

  `name` is a borrowed `[]const u8` retained by the registry (not copied),
  so it must outlive the registry. Returns a `usize` handle. Idempotent:
  re-registering an existing name returns the original handle without
  changing its kind. Fails only with `error.OutOfMemory` while growing.

- `fn gauge(...)`

  Register a gauge (last-write-wins) and return its handle.

  Same contract as `counter`: `name` is borrowed and must outlive the
  registry; returns a stable `usize` handle; re-registering an existing
  name (of either kind) returns the original handle. Fails only with
  `error.OutOfMemory`.

- `fn add(...)`
- `fn find(...)`

  Look up the handle for `name`.

  `self` is read-only; `name` is a borrowed `[]const u8` compared byte for
  byte. Returns `?usize`: the handle, or `null` when the name was never
  registered. Linear scan (fine for the tens-to-hundreds of metrics a
  process usually has); no allocation.

- `fn addValue(...)`

  Add `delta` to the metric at `handle`.

  `handle` is a borrowed `usize` from `counter`/`gauge`/`find`; `delta` is
  added to the current value (counters normally use positive deltas, but
  nothing enforces that). Out-of-range handles are ignored, so a stale
  handle is a silent no-op rather than a trap. No allocation, no return
  value, no locking — synchronize externally for shared access.

- `fn set(...)`

  Overwrite the metric at `handle`.

  `handle` is a borrowed `usize`; `value` replaces the current value. This
  is the natural setter for gauges. Out-of-range handles are ignored
  (silent no-op). No allocation, no return value, no locking.

- `fn get(...)`

  Current value at `handle`, or `0` when `handle` is out of range.

  `self` is read-only; `handle` is a borrowed `usize`. Because a
  legitimate metric may also be `0`, use `find`/`metricCount` when the
  difference between "absent" and "zero" matters. No allocation.

- `fn metricCount(...)`

  Number of registered metrics.

  Takes a read-only `self` and returns the occupied-slot count; because
  handles are dense indices, the valid handle range is
  `0 .. metricCount()`. No allocation.

- `fn snapshot(...)`

  Copy every metric into a caller-allocated array.

  `allocator` is a borrowed `*const dyn Allocator` that owns the result
  and must be the same allocator that owns the entries. Returns an owned
  `[]Sample` in handle order; free it with
  `allocator.free(Sample, samples)`. The `name` fields are borrowed from
  the registry, so the snapshot must not outlive it (or its entries).
  Fails only with `error.OutOfMemory`.


## Functions

### `fn kindName(`kind`)`

Case name of `kind` for structured logs (`Counter`/`Gauge`).


## Enums

### `const MetricKind = enum`

- `.Counter`
- `.Gauge`

