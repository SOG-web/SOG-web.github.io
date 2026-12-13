---
title: "std.math.stats"
description: "Generated API reference for std.math.stats."
sidebar:
  label: "std.math.stats"
---

# API Reference: `std.math.stats`

Source: `math/stats.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Descriptive statistics over `f64` samples (V `math.stats` shape).

Order statistics (`median`, `quantile`, `mode`, `summarize`) sort a
copy of the input in caller-provided scratch, so the caller's slice is
never mutated and nothing allocates. Percentiles use the nearest-rank
method (same as `std.testing.bench`). Empty inputs yield 0 (mean,
median, mode) or NaN-free zeros per function below; correlation with
zero variance or mismatched lengths yields NaN.

---

## Structs

### `const Summary = struct`

One-shot descriptive summary. `median`/`mode` sort `scratch`
(must hold `values.len` elements), like `median`/`mode`.


**Fields:**

- `count`
- `mean`
- `median`
- `mode`
- `min`
- `max`
- `variance`
- `stddev`

## Functions

### `fn sum(`values`)`

Sum of all values (0 for empty input).


### `fn mean(`values`)`

Arithmetic mean (0 for empty input).


### `fn sortedCopy(`values, scratch`)`

### `fn median(`values, scratch`)`

Median of `values`, sorted in `scratch` (must hold `values.len`
elements). Even counts average the two middle values. 0 for empty.


### `fn quantile(`values, scratch, q`)`

Nearest-rank quantile: `q` in [0, 1] selects the element at rank
`ceil(q * n)` (1-based), clamped into range. `q == 0` yields the
minimum, `q == 1` the maximum. 0 for empty input.


### `fn percentile(`values, scratch, p`)`

Percentile `p` in [0, 100] (nearest-rank, via `quantile`).


### `fn mode(`values, scratch`)`

Most frequent value (smallest such value on ties), sorted in
`scratch`. `null` for empty input.


### `fn variance(`values`)`

Population variance (0 for empty input).


### `fn sampleVariance(`values`)`

Sample variance with Bessel correction (0 when fewer than 2 values).


### `fn stddev(`values`)`

Population standard deviation (0 for empty input).


### `fn sampleStddev(`values`)`

Sample standard deviation (0 when fewer than 2 values).


### `fn nanValue(``)`

### `fn covariance(`xs, ys`)`

Population covariance of `xs` and `ys` (requires equal lengths;
shorter length wins if they differ, NaN when either is empty).


### `fn correlation(`xs, ys`)`

Pearson correlation coefficient in [-1, 1]. NaN when lengths differ
in the empty case or either side has zero variance.


### `fn summarize(`values, scratch`)`

Compute the full summary (all zeros for empty input, mode 0).


