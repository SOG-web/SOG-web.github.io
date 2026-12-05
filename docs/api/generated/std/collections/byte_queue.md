---
title: "std.collections.byte_queue"
description: "Generated API reference for std.collections.byte_queue."
sidebar:
  label: "std.collections.byte_queue"
---

# API Reference: `std.collections.byte_queue`

Source: `collections/byte_queue.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

A growable first-in, first-out byte buffer for network protocols.

When you read from a socket you get arbitrary chunks: half a command, three
commands and the start of a fourth. A `ByteQueue` is the place those bytes
wait until you can parse a whole message out of them:

```text
socket ──read──►  [ consumed | readable bytes | free space ]
▲ parse here    ▲ next read lands here
consume(n) drops the front
```

The usual server loop:

1. `ensureWritable(4096)`, then read straight into `writable()` and call
`commit(n)` with the byte count: the bytes land in the queue with no
extra copy.
2. Look at `readable()`; if it holds a complete message, handle it and
`consume(len)` to drop it. If not, go back to waiting for more bytes.

Consumed space is reused: when the front has been drained, the remaining
bytes slide back to the start of the buffer instead of the buffer growing
forever.

Slices from `readable()` / `writable()` are views into the buffer and are
invalidated by `ensureWritable`, `append`, `consume`, `clear` (anything that
can move or drop bytes).

```ara
const alloc = @import("std.mem.alloc");
const byte_queue = @import("std.collections.byte_queue");

fn main() u8 {
var gpa = alloc.SmpAllocator {};
var q = byte_queue.ByteQueue.new(&gpa);
defer q.deinit();

q.append("PING\r\nPI") catch return 1;       // a chunk ends mid-message
const end = q.indexOfCrlf() orelse return 2;
if (end != 4) return 3;                       // "PING" is complete
q.consume(end + 2);                           // drop "PING\r\n"
if (q.len() != 2) return 4;                   // "PI" is still waiting
q.append("NG\r\n") catch return 5;
if (q.indexOfCrlf() != 4) return 6;
return 0;
}
```

---

## Structs

### `const ByteQueue = struct`

**Fields:**

- `allocator`
- `buf`
- `head`
- `tail`

**Methods:**

- `fn new(...)`

  An empty queue. Allocates nothing until bytes arrive.

- `fn len(...)`

  Number of readable bytes.

- `fn isEmpty(...)`
- `fn capacity(...)`

  Total bytes the queue can hold before it must grow.

- `fn readable(...)`

  The bytes waiting to be processed, oldest first.

- `fn consume(...)`

  Drop the first `count` readable bytes (clamped to `len()`).

- `fn clear(...)`

  Discard everything (the buffer is kept for reuse).

- `fn ensureWritable(...)`

  Make room so that `writable()` is at least `min` bytes long, growing or
  compacting as needed. Fails with `OutOfMemory`, leaving the queue as it
  was.

- `fn compact(...)`
- `fn writable(...)`

  The free space at the end of the buffer. Read into it, then call
  `commit` with how many bytes you wrote.

- `fn commit(...)`

  Mark the first `count` bytes of `writable()` as filled, making them
  readable. `count` is clamped to the free space.

- `fn append(...)`

  Copy `bytes` onto the end of the queue.

- `fn indexOfByte(...)`

  Offset (within `readable()`) of the first `byte`, or `null`.

- `fn indexOfCrlf(...)`

  Offset (within `readable()`) of the first `\r\n`, or `null`. The line
  ends there; the terminator takes two more bytes. Handy for
  line-oriented protocols such as RESP.

- `fn deinit(...)`

  Return the buffer to the allocator. The queue is empty and reusable
  afterwards. Also done automatically at scope exit.


