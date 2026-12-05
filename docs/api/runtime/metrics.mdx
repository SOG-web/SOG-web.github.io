---
title: Metrics
description: Count events and track current values with named counters and gauges in a registry you own.
sidebar:
  label: Metrics
  icon: activity
  order: 6
---

`runtime.metrics` is a small registry of named numbers, such as "requests served" or "connections open", that you can read back or snapshot for logging.

<Status id="runtime.hosted" />

Reach for it when a long-running program should report its own health. It has no global state and no output format; you decide where the numbers go.

```ara
const metrics = @import("runtime.metrics");
```

## Words you need

- A *counter* only goes up (requests served, bytes sent).
- A *gauge* goes up and down, and you usually overwrite it (connections open, queue length).
- A *handle* is the small integer `counter` or `gauge` returns. You record against the handle, which avoids a name lookup on every update.

## A first example

```ara
const process = @import("runtime.process");
const metrics = @import("runtime.metrics");

pub fn main(app: *process.App) u8 {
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

Prints `requests` then `in_flight` and exits `0`. Each `Sample` also carries `kind` (`Counter` or `Gauge`) and `value`.

## Key types and functions

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `Registry.new(allocator)` | empty registry | no | nothing yet; the allocator is borrowed and must outlive the registry |
| `counter(name)` / `gauge(name)` | register a metric and return its handle; registering a name twice returns the first handle | `OutOfMemory` | the registry owns its entry array; `name` is borrowed, not copied |
| `addValue(handle, delta)` | add `delta` (an `i64`) | no; a stale handle is ignored | no |
| `set(handle, value)` | overwrite the value | no; a stale handle is ignored | no |
| `get(handle)` | current value, or `0` for an unknown handle | no | no |
| `find(name)` | handle for a name, or `null` | no | no |
| `metricCount()` | number of metrics; valid handles are `0` to `metricCount() - 1` | no | no |
| `snapshot(allocator)` | owned `[]Sample` in handle order | `OutOfMemory` | yes; free with `allocator.free(metrics.Sample, samples)` |
| `deinit()` | free the entry array | no | releases it |

## Common patterns

- Create one `Registry` near the top of `main`, register every metric once, and pass the handles to the code that records.
- Snapshot on a timer or on a signal (see [Lifecycle](/docs/api/runtime/lifecycle)) and print each sample through your logger.
- Use string literals for names: they live for the whole program.

## Pitfalls

- Metric names are borrowed. A name built in a temporary buffer dangles once the buffer goes away.
- `Sample.name` points into the registry, so a snapshot must not outlive it.
- Do not copy a live `Registry`: the copy shares the entry array and both would free it. Pass a pointer.
- There is no locking. Recording from several threads needs your own lock, or one registry per thread whose snapshots you merge.
- `get` returns `0` both for "zero" and "no such handle". Use `find` when the difference matters.

## Full API

[runtime.metrics](/docs/api/generated/runtime/metrics).

Related: [Lifecycle](/docs/api/runtime/lifecycle), [Logging](/docs/api/std/log).
