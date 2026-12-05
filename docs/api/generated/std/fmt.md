---
title: "std.fmt"
description: "Generated API reference for std.fmt."
sidebar:
  label: "std.fmt"
---

# API Reference: `std.fmt`

Source: `fmt.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

The public formatting surface.

`template` is the comptime template engine with named and positional fields
(`text.template`) — the public entry point for checked formatting.
`render` is reflection-derived default rendering plus the log-safe escaping
helpers (`text.render`). `fmt` is the low-level spec engine (`text.fmt`):
integer/float helpers and sinks. The legacy `Formatter`-slice constructors
are gone from the public surface; build arguments with `template.Arg`.

---

