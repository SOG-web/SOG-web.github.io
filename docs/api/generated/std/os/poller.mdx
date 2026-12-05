---
title: "std.os.poller"
description: "Generated API reference for std.os.poller."
sidebar:
  label: "std.os.poller"
---

# API Reference: `std.os.poller`

Source: `os/poller.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Wait for many file descriptors at once: the heart of an event-driven server.

A server that handles thousands of clients on one thread cannot call a
blocking `read` on each socket in turn. Instead it registers every socket
with a `Poller`, calls `wait`, and gets back only the sockets that are ready
*right now*. It reads or writes those, then waits again.

```text
register fds ──► wait(events, timeout) ──► for each ready event:
▲                                         read / write / accept
└─────────────────────────────────────────────┘
```

## Tokens

When you register a descriptor you also give a 64-bit `token` of your
choosing (a client id, an index, a pointer cast to an integer). `wait` hands
the same token back with each event, so you never search for "which client
does this fd belong to".

## Level-triggered

Readiness is *level-triggered*: while a descriptor still has unread data,
every `wait` reports it again. You may therefore read part of what is
available and come back later. Always put polled sockets in non-blocking
mode (`std.os.fd.setNonBlocking`) so a read or write never stalls the loop.

## Backends

| Backend | Where | Cost per `wait` |
| --- | --- | --- |
| `epoll` | Linux (default) | proportional to ready events |
| `poll` | everywhere else, and selectable on Linux for testing | proportional to registered descriptors |

Both behave identically from the caller's point of view.

```ara
const poller = @import("std.os.poller");
const fd = @import("std.os.fd");
const time = @import("std.time.time");
const alloc = @import("std.mem.alloc");

fn main() u8 {
var gpa = alloc.SmpAllocator {};
const allocator: *const dyn alloc.Allocator = &gpa;
var p = poller.Poller.new(allocator) catch return 1;
const pipe = fd.pipe() catch return 2;
defer fd.close(pipe.read);
defer fd.close(pipe.write);
p.add(pipe.read, 7, poller.Interest.read()) catch return 3;

_ = fd.writeSome(pipe.write, "x") catch return 4;

var events: [4]poller.Event = undefined;
const n = p.wait(events[0..], time.Duration.fromSecs(1)) catch return 5;
if (n != 1 or events[0].token != 7 or !events[0].readable) return 6;
return 0;
}
```

---

## Structs

### `const Interest = struct`

Which notifications you want for a descriptor.


**Fields:**

- `readable`
- `writable`

**Methods:**

- `fn read(...)`

  Tell me when there is something to read (or a connection to accept).

- `fn write(...)`

  Tell me when I can write without blocking.

- `fn both(...)`

  Both directions.


### `const Event = struct`

One ready descriptor, as returned by `Poller.wait`.

`readable`/`writable`: a read/write will not block. `hangup`: the peer
closed its end (a read will return end-of-stream once the buffered data is
gone). `failed`: the descriptor is in an error state (a read will report
it). A hangup or failure also sets `readable`, so a loop that simply reads
whenever `readable` is set will discover the close or error on its own.


**Fields:**

- `token`
- `readable`
- `writable`
- `hangup`
- `failed`

### `const PollEntry = struct`

A set of registered descriptors that can be waited on together.

Not thread-safe: use one poller per thread, or guard it. (`Waker.wake` is
the one operation designed to be called from another thread.) Closing is
automatic when the poller goes out of scope.


**Fields:**

- `fd`
- `events`
- `revents`

### `const Poller = struct`

**Fields:**

- `backend`
- `epfd`
- `entries`
- `tokens`
- `registered`

**Methods:**

- `fn new(...)`

  A poller using the best backend for this OS (`epoll` on Linux, `poll`
  elsewhere). `allocator` is used only by the `poll` backend.

- `fn newWithBackend(...)`

  A poller using a specific backend. Fails with `Unsupported` for
  `epoll` on an OS without it.

- `fn backendName(...)`

  `"epoll"` or `"poll"`.

- `fn len(...)`

  Number of registered descriptors.

- `fn add(...)`

  Start watching `fd`. `token` comes back in every `Event` for it.

- `fn modify(...)`

  Change what is watched for `fd` (and optionally its token).

- `fn remove(...)`

  Stop watching `fd`. Do this *before* closing the descriptor.

- `fn findEntry(...)`
- `fn wait(...)`

  Wait until at least one registered descriptor is ready or `timeout`
  passes, and fill `events` with up to `events.len` ready descriptors.
  Returns how many were filled.

  `timeout`: `null` waits forever, a zero duration checks and returns
  immediately. Returns `0` on timeout, and also when a signal interrupts
  the wait, so a loop can check its shutdown flag
  (`std.os.signal.takeInterrupted`) each time around.

- `fn pollWait(...)`

### `const Waker = struct`

A way to wake a `Poller` that is blocked in `wait`, from another thread or
from a place that must not run your event code (for example "a background
save finished").

A waker owns a pipe. Its read end is registered with the poller under the
token you choose; `wake` writes one byte to the other end. When the event
with that token arrives, call `drain` to empty the pipe.


**Fields:**

- `read_fd`
- `write_fd`
- `token`

**Methods:**

- `fn new(...)`

  Create a waker and register it with `poller` under `token`.

- `fn wake(...)`

  Make the poller's `wait` return an event with this waker's token.
  Safe to call from any thread. If the pipe is already full the poller is
  already going to wake, so that is not an error.

- `fn drain(...)`

  Empty the pipe after seeing the waker's event.


## Functions

### `fn timeoutMillis(`timeout`)`

### `fn makePollfd(`fd, interest`)`

### `fn epollCreate(``)`

### `fn epollCtl(`epfd, op, fd, token, interest`)`

### `fn epollWait(`epfd, events, timeout_ms`)`

## Enums

### `const Backend = enum`

- `.epoll`
- `.poll`

