---
title: Tutorial
description: Build real Ara programs end to end — the code, the ownership decisions, and the trade-offs behind them.
sidebar:
  label: Tutorial overview
  icon: graduation-cap
  order: 1
---

Tutorials are build-along pages. Each one starts from a working question, makes
one design decision explicit, and ends with a complete program you can compile.
They do not replace the [language guide](/docs/guide); they show the guide's
rules paying rent in a real program.

## Start here

<CardGroup cols={1}>
  <Card title="A store's KEYS command" href="/tutorial/store-keys" icon="list">
    Return an owned, sorted snapshot of a hash map's keys — and settle who
    allocates, who frees, why `mapKeys` exists, and why freeing each key is the
    wrong shape.
  </Card>
</CardGroup>

## What a tutorial assumes

- `araba` on your `PATH`. If it is not, start with
  [First Program](/docs/guide/quickstart).
- Enough Ara to read `const`, `var`, `fn`, `move`, and `*const T`. Chapters 1–3
  of the guide cover that ground.
- No package setup: each **Complete program** compiles as a single `.ara` file
  with `araba <file.ara> <out>`.

## How the pages are written

Examples marked **Complete program** are exactly that: save the block as one
`.ara` file, compile it, run it. Other blocks are focused fragments that isolate
one declaration or expression; they are not compile tests. Examples use the
committed Ara 1.0 syntax and explicit allocator passing; there is no hidden
ambient allocator in library-shaped code.
