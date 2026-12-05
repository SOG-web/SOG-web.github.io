---
title: "std.cli"
description: "Generated API reference for std.cli."
sidebar:
  label: "std.cli"
---

# API Reference: `std.cli`

Source: `cli/mod.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Command-line parsing.

Re-exports `cli.cli`, which provides explicit flag registration (`Set`,
`newSet`, `defBool`/`defString`/`defInt`), positional capture, generated
`--help`, and errors that name the offending flag. There is no reflection:
every flag is registered before `parse`.

See `std.cli.cli` for the full API and `docs/api/std/cli`.

---

## Submodules

- [`std.cli.cli`](/docs/api/generated/std/cli/cli)

