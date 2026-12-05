---
title: "std.fs.append_log"
description: "Generated API reference for std.fs.append_log."
sidebar:
  label: "std.fs.append_log"
---

# API Reference: `std.fs.append_log`

Source: `fs/append_log.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

An append-only file with a durability policy: the building block of a
write-ahead log or a Redis-style append-only file (AOF).

Every change is appended to the end of the file; the file is only ever added
to, never edited in place, so after a crash everything up to the last
complete record is still there. The question is *when* the bytes are forced
onto the disk, because the operating system keeps writes in memory for a
while. `SyncPolicy` makes that trade-off explicit:

| Policy | Forces to disk | A crash can lose |
| --- | --- | --- |
| `always` | after every `append` | nothing that `append` returned for (slowest) |
| `every_second` | when `tick` runs and a second has passed | up to about one second of writes |
| `never` | only when you call `sync` | whatever the OS had not flushed yet (fastest) |

With `every_second`, call `tick(clock)` regularly from your event loop (for
example each time the poller wakes or times out); it is cheap when there is
nothing to do. The clock is passed in so tests can control time.

```ara
const append_log = @import("std.fs.append_log");
const clock_mod = @import("std.time.clock");

fn main() u8 {
var system = clock_mod.SystemClock {};
const clock: *const dyn clock_mod.Clock = &system;
var log = append_log.AppendLog.open("/tmp/doc_example.log", .always, clock) catch return 1;
const before = log.size() catch return 2;
log.append("SET a 1\n") catch return 3;
log.append("SET b 2\n") catch return 4;
const after = log.size() catch return 5;
if (after - before != 16) return 6;
return 0;
}
```

---

## Structs

### `const AppendLog = struct`

**Fields:**

- `file`
- `policy`
- `unsynced`
- `last_sync`
- `syncs`

**Methods:**

- `fn open(...)`

  Open `path` for appending, creating it if needed. Existing contents are
  kept; new records go after them.

- `fn append(...)`

  Add `bytes` to the end of the file. With `SyncPolicy.always` the data is
  on disk when this returns.

- `fn sync(...)`

  Force everything appended so far onto disk, whatever the policy.

- `fn syncNow(...)`
- `fn tick(...)`

  Housekeeping for `every_second`: if there is unsynced data and at least a
  second has passed since the last sync, sync now. Does nothing for the
  other policies. Returns true when it synced.

- `fn unsyncedBytes(...)`

  Bytes appended since the last sync (what a crash right now could lose).

- `fn syncCount(...)`

  How many times the file has been forced to disk.

- `fn size(...)`

  Current file length in bytes (including unsynced data).

- `fn close(...)`

  Sync anything pending and close the file. Also done on scope exit, but
  call it explicitly to see a final sync error.


## Enums

### `const SyncPolicy = enum`

- `.always`
- `.every_second`
- `.never`

