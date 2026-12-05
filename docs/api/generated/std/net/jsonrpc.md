---
title: "std.net.jsonrpc"
description: "Generated API reference for std.net.jsonrpc."
sidebar:
  label: "std.net.jsonrpc"
---

# API Reference: `std.net.jsonrpc`

Source: `net/jsonrpc.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

JSON-RPC 2.0 (https://www.jsonrpc.org/specification), transport-free.

A `Server` maps method names to handlers. Each handler receives the parsed
`params` value (null when the request omitted it) and writes its result JSON
through the provided `JsonWriter`; returning false produces an
`InvalidParams` error response. `handle` takes request text and returns
response text (null when a notification — or an all-notification batch —
means no response is due). No sockets, threads, or ambient state: callers
choose the transport.

---

## Structs

### `const ErrorCode = struct`

### `const Entry = struct`

Handler: `params` is null when the request omitted `params`; the handler
writes its result JSON into `writer`. Returning false yields InvalidParams.

(The function-pointer type is spelled inline because a root-level alias is
rejected by the bootstrap compiler.)
One registered method handler. Public because `Server` exposes its fields.


**Fields:**

- `method`
- `handler`

### `const Server = struct`

**Fields:**

- `allocator`
- `entries`
- `count`
- `capacity`

**Methods:**

- `fn new(...)`
- `fn register(...)`

  Register `handler` for `method` (last registration wins).

- `fn methodCount(...)`
- `fn deinit(...)`
- `fn handle(...)`

  Handle a single request or a batch. Returns an owned response string, or
  `null` when no response is due.

- `fn findIndex(...)`

  Index of the handler for `method`, or `self.count` when unregistered.

- `fn handlerAt(...)`
- `fn handleValue(...)`

  Writes one response for `value`; returns false when `value` was a
  notification (no response due).

- `fn singleError(...)`
- `fn writeError(...)`

## Functions

### `fn writeId(`writer, id`)`

### `fn copyOut(`a, text`)`

