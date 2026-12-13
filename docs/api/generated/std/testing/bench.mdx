---
title: "std.testing.bench"
description: "Generated API reference for std.testing.bench."
sidebar:
  label: "std.testing.bench"
---

# API Reference: `std.testing.bench`

Source: `testing/bench.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Benchmark helpers: warmup plus a timed batch, distribution statistics for
a single measurement, and a fixed-buffer report formatter.

Timing uses the monotonic clock capability, so measurements never go
backwards when the wall clock is adjusted. Nothing here allocates: the
sampled distribution keeps at most `max_samples` entries on the stack, and
`formatStats` writes into a caller-owned buffer.

---

## Structs

### `const Result = struct`

One measured batch. `nanos` is the total wall time of `iterations` body
calls; `name` is borrowed from the caller.


**Fields:**

- `name`
- `iterations`
- `nanos`

### `const Stats = struct`

Summary statistics for one measurement. Every `_ns` field is nanoseconds
per operation; `total_ns` is the wall time of the whole batch and
`iterations` the number of body calls it covers.


**Fields:**

- `min_ns`
- `max_ns`
- `mean_ns`
- `median_ns`
- `stddev_ns`
- `p50_ns`
- `p90_ns`
- `p99_ns`
- `iterations`
- `total_ns`

### `const AllocationStats = struct`

Allocation counts collected by `measureAllocations` over one `body` run
through a `TrackingAllocator`. `bytes_allocated` is cumulative requested
bytes; `peak_bytes` is the high-water mark of live bytes.


**Fields:**

- `name`
- `allocs`
- `frees`
- `bytes_allocated`
- `bytes_in_use`
- `peak_bytes`

## Functions

### `fn zeroStats(``)`

### `fn measure(`clock, name, warmup, iters, body`)`

Run `iters` iterations of `body` after `warmup` discarded runs, timing the
timed batch as a whole with the monotonic clock. `body` is a no-arg
function pointer for simplicity.


### `fn run(`clock, name, warmup, iters, body`)`

Alias for `measure`, kept for existing callers.


### `fn stats(`result`)`

Aggregate statistics implied by a batch total. `Result` retains only the
total, so the distribution fields all carry the mean and `stddev_ns` is 0;
use `sampleStats` when the per-iteration spread matters. A `Result` with
zero iterations (or a non-positive total) keeps its `iterations`/`total_ns`
and zeroes every distribution field.


### `fn percentile(`sorted, fraction`)`

Nearest-rank percentile of an ascending-sorted slice, with `fraction` in
`0.0..1.0`. Empty input yields 0.


### `fn stddev(`samples, mean`)`

Population standard deviation of `samples` around `mean`.


### `fn sampleStats(`clock, warmup, iters, body`)`

Measure with a real distribution: warmup, then time each iteration. When
`iters > max_samples`, each sample instead times a contiguous chunk of
roughly `iters / max_samples` iterations and divides by the chunk size, so
every sample is still a per-operation figure. Percentiles use the
nearest-rank method over the sorted samples; `mean_ns` is
`total_ns / iters`, and `stddev_ns` is the population standard deviation
of the retained samples around `mean_ns`. Zero iterations yields zeroed
statistics with `iterations = 0`.


### `fn nsPerOp(`result`)`

Nanoseconds per operation (`nanos / iterations`). Zero when there is no
measurement: zero iterations or a non-positive total.


### `fn opsPerSec(`result`)`

Operations per second (`iterations * 1e9 / nanos`). Zero when there is no
measurement: zero iterations or a non-positive total.


### `fn formatResult(`dest, name, iterations, nanos`)`

Format `name  N  ns/op` into `dest`.


### `fn padTo(`dest, pos, target`)`

### `fn writeField(`dest, pos, text, width, align_right`)`

Write `text` into the `width`-wide field starting at `pos`, padding with
spaces. Right-aligned fields clip text on the right. Returns the position
after the field, or `null` when `dest` is too small.


### `fn writeCount(`dest, pos, value, width`)`

### `fn writeNanos(`dest, pos, value, width`)`

### `fn writeNewline(`dest, pos`)`

### `fn formatStats(`dest, name, stats`)`

Format a compact aligned table into `dest` — a header row naming the
columns (name, iters, ns/op, min, p50, p99, max) followed by one data row
for `stats` — and return the bytes written, or `null` when `dest` is too
small. Nanosecond columns are truncated to whole nanoseconds; names longer
than the 20-byte name column are clipped.


### `fn measureAllocations(`parent, name, body`)`

Run `body` once with a `TrackingAllocator` over `parent` and snapshot
the counters. `body` must not retain the allocator past the call.


### `fn formatAllocations(`dest, stats`)`

Format one allocation row (`name allocs frees bytes peak`) into `dest`,
or `null` when `dest` is too small. `bytes` is cumulative allocated
bytes; `peak` is the live-bytes high-water mark.


