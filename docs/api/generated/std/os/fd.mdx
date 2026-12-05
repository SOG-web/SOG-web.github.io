---
title: "std.os.fd"
description: "Generated API reference for std.os.fd."
sidebar:
  label: "std.os.fd"
---

# API Reference: `std.os.fd`

Source: `os/fd.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Raw file-descriptor helpers shared by sockets, files, pipes, and pollers.

Everything here talks to libc / the Windows CRT directly (`fcntl.h`,
`unistd.h`, `errno.h` on POSIX; `io.h`, `fcntl.h`, `windows.h`,
`winsock2.h`, `errno.h` on Windows) and maps `errno` into one small error
set, so modules such as `std.net.socket` and `std.os.poller` do not each
re-declare the same `fcntl`/`read`/`write` plumbing.

## Non-blocking I/O in one paragraph

A descriptor is *blocking* by default: `read` waits until data arrives. Put
it in *non-blocking* mode (`setNonBlocking`) and `read`/`write` return
immediately; if nothing can be transferred right now they fail with
`error.WouldBlock` instead of waiting. A server uses this together with
`std.os.poller`: wait until a descriptor is ready, then `readSome` /
`writeSome` until you get `WouldBlock`, then go back to waiting.

Descriptors are plain `i32` values and are **not** drop-managed: whoever
opened one calls `close`.

```ara
const fd = @import("std.os.fd");

fn main() u8 {
const p = fd.pipe() catch return 1;
defer fd.close(p.read);
defer fd.close(p.write);
fd.setNonBlocking(p.read, true) catch return 2;

var buf: [8]u8 = [0];
// Nothing has been written yet, so a non-blocking read says so.
_ = fd.readSome(p.read, buf[0..]) catch |e| {
if (e != error.WouldBlock) return 3;
return 0;
};
return 4;
}
```

---

## Structs

### `const Pipe = struct`

The two ends of a pipe created by `pipe`.


**Fields:**

- `read`
- `write`

## Functions

### `fn wouldBlock(`err`)`

### `fn fromErrno(`err`)`

The one place an `errno` value becomes an `FdError`. `read`, `write`,
`send`, and anything built on them map failures here, so `WouldBlock`,
`BrokenPipe`, and `ConnectionReset` mean the same thing everywhere.
(`EINTR` is not an error: callers retry; it is reported as `Failed` here only
if a caller forgets to.)


### `fn setNonBlocking(`fd, enabled`)`

Put `fd` into (or take it out of) non-blocking mode. On Windows this
applies to Winsock socket descriptors via `ioctlsocket(FIONBIO)`.


### `fn isNonBlocking(`fd`)`

True when `fd` is in non-blocking mode (false for a bad descriptor or on
Windows, where Winsock exposes no query for `FIONBIO`).


### `fn setCloseOnExec(`fd, enabled`)`

Set or clear close-on-exec / handle inheritance, so the descriptor is not
inherited by child processes started with `exec` or `CreateProcess`.


### `fn close(`fd`)`

Close `fd`. A negative descriptor is ignored, so cleanup code can call this
unconditionally.


### `fn pipe(``)`

Create a pipe: bytes written to `write` come out of `read`. Both ends are
close-on-exec / non-inheritable. Useful for waking a poller from another
thread or a signal path, and for tests.


### `fn readSome(`fd, buffer`)`

Read up to `buffer.len` bytes from `fd`; returns how many arrived (at least
one). Retries when interrupted by a signal. Fails with `Closed` at end of
stream, `WouldBlock` on an empty non-blocking descriptor, and
`ConnectionReset` if the peer reset the connection.


### `fn writeSome(`fd, buffer`)`

Write up to `buffer.len` bytes to `fd`; returns how many were accepted,
which may be fewer than requested (a short write — send the rest later).
Retries when interrupted. Fails with `WouldBlock` when a non-blocking
descriptor cannot take any bytes right now, and `BrokenPipe` /
`ConnectionReset` when the other side is gone.


### `fn sendSome(`fd, buffer`)`

Like `writeSome`, for a **socket**: uses `send(2)` with `MSG_NOSIGNAL` on
POSIX, so writing to a connection whose peer has gone away fails with
`BrokenPipe` / `ConnectionReset` instead of killing the whole process with
`SIGPIPE` (the default action when a process writes to a closed socket). A
server must use this (or ignore `SIGPIPE` process-wide with
`std.os.signal.ignorePipe`).


