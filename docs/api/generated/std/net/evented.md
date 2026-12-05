---
title: "std.net.evented"
description: "Generated API reference for std.net.evented."
sidebar:
  label: "std.net.evented"
---

# API Reference: `std.net.evented`

Source: `net/evented.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Evented network helpers over `EventedIo`.

These APIs register sockets with the native epoll/kqueue/IOCP backend and
wait without dedicating one OS thread per connection. Blocking DNS/file
work should go through `WorkerPool` instead of the evented lane.

---

## Functions

### `fn waitReadable(`io, fd, deadline`)`

Wait until `fd` is readable (or the deadline/cancel fires), pumping `io`.


### `fn waitWritable(`io, fd, deadline`)`

Wait until `fd` is writable.


### `fn accept(`io, listen_fd, deadline`)`

Non-blocking accept: wait for a connection on `listen_fd`, then accept.
Returns the accepted fd, or a mapped error. One OS thread is never held
per pending accept — the EventedIo lane is pumped instead.


