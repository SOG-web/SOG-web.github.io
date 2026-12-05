---
title: "std.net.uv"
description: "Generated API reference for std.net.uv."
sidebar:
  label: "std.net.uv"
---

# API Reference: `std.net.uv`

Source: `net/uv.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Native polled event loop, timers, and TCP handles for the `std.net.uv`
surface. Backed by direct non-blocking OS sockets and `poll`/`WSAPoll` —
no C shim and not libuv.

Prefer `std.net.evented` + `EventedIo` for new code. This module keeps the
historical polled API (`Loop`, `Timer`, `TcpHandle`, `TcpServer`,
`writeAll`) so existing callers keep working.

Polled model: no user callbacks. Drive the loop with `Loop.run` and observe
handles afterwards — `Timer.expiredCount`, `TcpServer.accept`,
`TcpHandle.connectState`, and `TcpHandle.read`. `TcpHandle.writeAll` pumps
the loop in non-blocking slices until the write flushes.

Hosts are numeric literals (`"127.0.0.1"`, `"::1"`, `"0.0.0.0"`); name
resolution belongs to `std.net.dns`.

---

## Structs

### `const Loop = struct`

A polled event loop. Drop-managed: `deinit` (or scope exit) closes any
handles still open and releases the loop.


**Fields:**

- `raw`

**Methods:**

- `fn new(...)`

  Allocate a loop, or fail. The caller owns it.

- `fn deinit(...)`

  Release the loop. Handles still open are closed best effort first.
  Idempotent: an explicit `deinit` plus scope exit is safe.

- `fn run(...)`

  Drive the loop. Returns true when active handles or pending requests
  remain. `.Once` blocks for one turn, `.NoWait` polls, and `.Default`
  runs until the loop is quiescent.

- `fn stop(...)`

  Ask a running loop to return as soon as possible: the next `run`
  returns even if handles remain active.

- `fn alive(...)`

  True while the loop has active handles or pending requests.

- `fn now(...)`

  Loop time in milliseconds (monotonic).


### `const Timer = struct`

A timer. Polled: after running the loop, read `expiredCount` and `active`.
Drop-managed through `close`.


**Fields:**

- `raw`

**Methods:**

- `fn new(...)`

  Create a timer on `loop`. The caller owns it.

- `fn start(...)`

  Arm the timer. The first expiry is `timeout_ms` from now; a non-zero
  `repeat_ms` reschedules it each time it fires.

- `fn stop(...)`

  Disarm the timer without releasing it.

- `fn expiredCount(...)`

  Number of expiries since the timer was created. A one-shot timer that
  already fired keeps its count; a closed timer reports 0.

- `fn active(...)`

  True while the timer is armed and waiting to fire. A one-shot timer
  disarms itself when it fires.

- `fn close(...)`

  Stop and release the timer. Idempotent; drop-after-close and double
  `close` are no-ops.

- `fn deinit(...)`

  Alias for `close`, so teardown reads like the other `std` resources.


### `const TcpHandle = struct`

A connected (or connecting) TCP handle. Drop-managed through `close`.


**Fields:**

- `raw`

**Methods:**

- `fn new(...)`

  Allocate an unconnected handle on `loop`. The caller owns it.

- `fn connect(...)`

  Start an asynchronous connect. Run the loop and poll `connectState`
  (or call `waitConnected`) for completion.

- `fn connectState(...)`

  Poll the connect started by `connect`. `Pending` means: run the loop
  and check again.

- `fn waitConnected(...)`

  Drive `loop` until the pending connect finishes. Convenience for the
  common one-loop case; poll `connectState` when other work shares the
  loop.

- `fn read(...)`

  Drain buffered bytes into `buffer`: `some(n)` with `n > 0` bytes,
  `some(0)` at end-of-stream, or `null` when nothing is buffered yet
  (run the loop, then read again).

- `fn writeAll(...)`

  Write every byte. Pumps the loop in non-blocking slices until the
  write flushes, so other pending work on the same loop can run.

- `fn port(...)`

  Local port of the handle after bind/connect, or 0 when unknown.

- `fn close(...)`

  Stop the stream and release the handle. Idempotent.

- `fn deinit(...)`

  Alias for `close`, so teardown reads like the other `std` resources.


### `const TcpServer = struct`

A listening TCP server. Drop-managed through `close`.


**Fields:**

- `raw`

**Methods:**

- `fn new(...)`

  Allocate an unbound listening handle on `loop`. The caller owns it.

- `fn bind(...)`

  Bind to a numeric `host`; port 0 picks an ephemeral port, readable
  afterwards with `port`.

- `fn listen(...)`

  Start listening. Connections queue up for `accept`.

- `fn port(...)`

  Local port after `bind`, or 0 when unknown.

- `fn accept(...)`

  Pop a completed incoming connection, or `null` when none is ready yet
  (run the loop, then accept again). The returned handle is owned by the
  caller.

- `fn close(...)`

  Stop listening and release the server (queued but uncollected
  connections are released too). Idempotent.

- `fn deinit(...)`

  Alias for `close`, so teardown reads like the other `std` resources.


### `const UvTimer = struct`

**Fields:**

- `owner`
- `closed`
- `closing`
- `active`
- `timeout_ms`
- `repeat_ms`
- `next_fire_ms`
- `expirations`
- `next`

### `const UvTcp = struct`

**Fields:**

- `owner`
- `closed`
- `closing`
- `fd`
- `listening`
- `connecting`
- `connected`
- `registered`
- `interest`
- `rx`
- `rx_len`
- `rx_cap`
- `eof`
- `read_error`
- `connect_state`
- `accept_head`
- `accept_tail`
- `accept_next`
- `next`

### `const UvLoop = struct`

**Fields:**

- `stop_requested`
- `timers`
- `tcps`

### `const UvFilledAddr = struct`

**Fields:**

- `is_v6`
- `len`

## Functions

### `fn claimAnyopaque(`pointer`)`

### `fn copyRawBytes(`dst, src, len`)`

### `fn moveRawBytes(`dst, src, len`)`

### `fn zeroRawBytes(`dst, len`)`

### `fn ptrOffset(`base, offset_bytes`)`

### `fn allocZeroed(`bytes`)`

### `fn loopSmoke(``)`

Initialize a loop, create a timer, and tear down cleanly.


### `fn uvNowMs(``)`

### `fn uvCloseFd(`tcp`)`

### `fn uvSetNonBlock(`fd`)`

### `fn uvEnsureWinsock(``)`

### `fn uvMakeSocket(`is_v6`)`

### `fn uvHtons(`port`)`

### `fn uvNtohs(`port`)`

### `fn uvFillSockaddr(`host_in, port, storage_bytes`)`

### `fn uvRxAppend(`tcp, data, len`)`

### `fn uvTcpReadReady(`tcp`)`

### `fn uvTcpWriteReady(`tcp`)`

### `fn uvFireTimersCount(`owner, now_ms`)`

### `fn uvNextTimerMs(`owner, now_ms`)`

### `fn uvLoopHasActive(`raw`)`

### `fn uvLoopTurn(`raw, mode`)`

### `fn uvLoopNew(``)`

### `fn uvLoopFree(`raw`)`

### `fn uvLoopRun(`raw, mode`)`

### `fn uvLoopStop(`raw`)`

### `fn uvTimerNew(`loop_raw`)`

### `fn uvTimerStart(`raw, timeout_ms, repeat_ms`)`

### `fn uvTimerStop(`raw`)`

### `fn uvTimerClose(`raw`)`

### `fn uvTimerFree(`raw`)`

### `fn uvTcpNew(`loop_raw`)`

### `fn uvTcpBind(`raw, host, port`)`

### `fn uvTcpListen(`raw, backlog_in`)`

### `fn uvTcpPort(`raw`)`

### `fn uvTcpAccept(`raw`)`

### `fn uvTcpConnect(`raw, host, port`)`

### `fn uvTcpRead(`raw, buffer`)`

### `fn uvTcpWriteAll(`raw, bytes`)`

### `fn uvTcpClose(`raw`)`

### `fn uvTcpFree(`raw`)`

## Enums

### `const RunMode = enum`

- `.Default`
- `.Once`
- `.NoWait`

### `const ConnectState = enum`

- `.Pending`
- `.Connected`
- `.Failed`

