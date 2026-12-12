---
title: "std.net.sse"
description: "Generated API reference for std.net.sse."
sidebar:
  label: "std.net.sse"
---

# API Reference: `std.net.sse`

Source: `net/sse.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Server-Sent Events (`text/event-stream`) formatting and parsing
(WHATWG HTML Standard, server-sent events section).

`formatEvent` renders one event into a caller buffer.
`Parser` consumes a complete received stream (or any prefix of it)
into caller-owned event/data buffers: event `data` lines are joined
with `\n` into the data buffer, comments (`:` lines) and unknown
fields are ignored, `retry` is parsed when numeric, and `id`
persists across events (`lastEventId` semantics). No allocation.

---

## Structs

### `const Event = struct`

One dispatched event. `data` borrows the parser's data buffer.


**Fields:**

- `event`
- `id`
- `data`
- `retry_ms`

### `const Parser = struct`

Incremental SSE parser over a complete (or prefix) stream.

Feed the whole received buffer with `parse`, which fills
`events_out` and copies joined `data:` payloads into `data_buf`.
Returns the number of dispatched events. Incomplete trailing lines
are ignored (call again with more input once the rest arrives);
state that must survive across calls (current event buffers) lives
in the parser slices, so re-feeding requires re-feeding from the
last event boundary — the common case is one-shot parsing of a
buffered response body.


**Fields:**

- `data_buf`
- `data_pos`
- `data_start`
- `has_data`
- `event_buf`
- `event_pos`
- `event_start`
- `has_event`
- `id_buf`
- `id_pos`
- `id_start`
- `has_id`
- `retry_ms`

**Methods:**

- `fn init(...)`

  Creates a parser writing joined data payloads into `data_buf`
  and event-name/id bytes into `event_buf`/`id_buf`. Buffers are
  append-only across `parse` calls: dispatched events slice their
  own segment, so earlier events are never overwritten. Size them
  for the whole stream.

- `fn parse(...)`

  Parses `input`, dispatching into `events_out`. Returns the event
  count, or `null` when `events_out` or a scratch buffer is too small.

- `fn dispatch(...)`

## Functions

### `fn indexOfByte(`haystack, needle`)`

### `fn appendBytes(`dest, pos, bytes`)`

### `fn formatEvent(`dest, event`)`

Renders `event` into `dest` per the wire format: optional `id:` and
`event:` lines, one `data:` line per line of `data` (split on `\n`),
optional `retry:` line, then the blank dispatch line. Returns bytes
written, or `null` when `dest` is too small.


### `fn findLineEnd(`input, from`)`

### `fn stripCr(`line`)`

### `fn stripOneSpace(`value`)`

### `fn parseU64(`text`)`

