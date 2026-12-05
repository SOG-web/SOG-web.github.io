---
title: Filesystem
description: std.fs — read and write files, work with directories, update files atomically, keep append-only logs, and manipulate paths.
sidebar:
  label: Filesystem
  icon: folder
  order: 6
---

`std.fs` reads and writes files and directories through the operating system, and
`std.fs.path` manipulates path strings without touching the disk.

## When to reach for it

Use it whenever the program needs data from, or must leave data on, the disk.

| You need | Use instead |
| --- | --- |
| A generic byte stream that could be a file or a socket | [`std.io`](/docs/api/std/io): `FileStream` wraps a `File` |
| Separating a path into pieces with no disk access | `std.fs.path` (the second half of this page) |
| Talking over the network | [`std.net`](/docs/api/std/net) |
| Environment variables, child processes | [OS capabilities](/docs/api/std/os) |
| Code that tests must run against a fake disk | the `Fs` capability interface: `OsFs` is the real one |

The module has two halves. `std.fs.fs` does anything that needs the operating
system. `std.fs.path` is pure string work.

## Import

```ara
const fs = @import("std.fs.fs");
const path = @import("std.fs.path");
const append_log = @import("std.fs.append_log");
```

## A first example

This program writes a file, reads it back, and removes it. It exits with `0` when
every step works.

```ara
const fs = @import("std.fs.fs");
const str = @import("std.text.str");

fn main() u8 {
    const file_path = "araba_doc_fs_example.txt";
    fs.writeFile(file_path, "hello, filesystem") catch return 1;

    var buffer: [64]u8 = [0];
    const n = fs.readFile(file_path, buffer[0..]) catch return 2;
    if (!str.eql(buffer[0..n], "hello, filesystem")) return 3;

    fs.unlink("araba_doc_fs_example.txt") catch return 4;
    return 0;
}
```

`readFile` fills a buffer you supply and returns how many bytes it read, so the
file must fit in the buffer. For a file of unknown size, use `File.readAllAlloc`
(below).

## Key types and functions

A *file descriptor* is the small number the operating system hands you to refer to
an open file. A `File` wraps one, so it is a *resource*: something that must be
released exactly once.

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `readFile(path, buffer)` | Read a whole file into your buffer, return the length | `IoError` | no |
| `writeFile(path, data)` | Create or replace a file with `data` | `IoError` | no |
| `writeFileAtomic(path, data, mode)` | Write a sibling temporary file, then rename it over the target | `IoError` | no |
| `File.openRead`, `openWrite`, `openAppend`, `openFile(path, mode)` | Open a file | `IoError` | you call `close` |
| `File.read(buffer)`, `File.write(data)` | Best-effort byte transfer; return a count | no (see Pitfalls) | no |
| `File.writeAll`, `seekTo`, `seekBy`, `getPos`, `getEndPos`, `setLength`, `stat`, `sync`, `lock`, `tryLock` | Position, size, and durability | `IoError` | no |
| `File.readAllAlloc(allocator, max)`, `readToEndAlloc(allocator)` | Read the rest of the file into new memory | `ReadAllError` | the caller frees the bytes |
| `File.readLine(buffer)` | Read one line | `IoError`; `null` at end | no |
| `File.close()` | Release the descriptor | no | frees the handle |
| `OwnedFile`, `OwnedDir` | The same, but they close themselves on drop | as above | drop-managed |
| `Dir.open(path)`, `Dir.cwd()`, `iterate()`, `close()` | Open a directory and list entries | `IoError` | you call `close` |
| `mkdir`, `mkdirAll`, `rmdir`, `unlink`, `rename`, `copyFile`, `removeTree`, `chmod` | Change the tree | `IoError` | no |
| `exists`, `isDir`, `isFile`, `isSymlink` | Ask about an entry | no (`false` on error) | no |
| `stat`, `lstat`, `fileSize` | Metadata (`FileStat`) | `IoError` | no |
| `realPathAlloc`, `realPathFileAlloc` | Resolve to an absolute path | `RealPathError` | the caller frees the bytes |
| `walk(root, options, visit)`, `walkDir(path, visit)` | Visit entries, recursively or not | `IoError`, including `Cycle` | no |
| `createTempFile`, `createTempDir` | Make a unique temporary entry | `IoError` | you remove it |
| `lastPlatformCode()` | The raw `errno` of the last failure | no | no |

Errors are plain enums. `IoError` covers `NotFound`, `AccessDenied`, `AlreadyExists`,
`IsDir`, `NotDir`, `InvalidPath`, `Interrupted`, `WouldBlock`, `NoSpace`,
`NameTooLong`, `ReadOnlyFileSystem`, `Busy`, `TimedOut`, `BrokenPipe`, `NotEmpty`,
`CrossDevice`, `Cycle`, and `Failed`. `ReadAllError` is `OutOfMemory`,
`StreamTooLong`, `Failed`. `RealPathError` is a smaller set of the same causes plus
`OutOfMemory`. Call `lastPlatformCode()` right after a failure when you need the
exact `errno`.

Paths are bytes, not C strings. A `[]const u8` path need not end in a zero byte;
the module copies it into a bounded buffer first. A path with an embedded zero is
`InvalidPath`, and a path that is too long is `NameTooLong`. Several directory
functions take `[:0]const u8`, a slice that ends in a zero byte; a string literal
already qualifies.

## Common patterns

### Read a file of any size

`readAllAlloc` reads into new memory, stopping with `StreamTooLong` if the file
exceeds the limit you set. That limit protects you from a huge or endless file.

```ara
const fs = @import("std.fs.fs");
const alloc = @import("std.mem.alloc");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    fs.writeFile("araba_doc_read.txt", "line one\nline two\n") catch return 1;

    var file = fs.File.openRead("araba_doc_read.txt") catch return 2;
    defer file.close();

    const bytes = file.readAllAlloc(allocator, 4096) catch return 3;
    defer allocator.free(u8, bytes);
    if (bytes.len != 18) return 4;

    fs.unlink("araba_doc_read.txt") catch return 5;
    return 0;
}
```

### Create a directory, list it, remove it

```ara
const fs = @import("std.fs.fs");

fn main() u8 {
    fs.mkdirAll("araba_doc_dir") catch return 1;
    fs.writeFile("araba_doc_dir/a.txt", "a") catch return 2;

    var dir = fs.Dir.open("araba_doc_dir") catch return 3;
    defer dir.close();
    var entries = dir.iterate();

    var count: usize = 0;
    while (true) {
        const next = entries.next() catch return 4;
        const entry = next orelse break;
        if (entry.kind == .file) {
            count = count + 1;
        }
    }
    if (count != 1) return 5;

    fs.removeTree("araba_doc_dir") catch return 6;
    return 0;
}
```

`entry.name` points into the iterator's buffer and is valid only until the next
call to `next`. Copy it if you keep it.

### Replace a file without leaving it half-written

`writeFileAtomic(path, data, mode)` writes a sibling temporary file and renames it
over the target. A reader sees the old file or the new file, never a torn mix.
Use it for configuration and state files.

### Append-only logs

`std.fs.append_log.AppendLog` is a file you only ever add to, like a write-ahead
log. After a crash, everything up to the last complete record is still there. The
question is *when* the bytes are forced onto the disk, because the operating system
holds writes in memory for a while. `SyncPolicy` makes the trade-off explicit:

| Policy | Forced to disk | A crash can lose |
| --- | --- | --- |
| `.always` | after every `append` | nothing `append` returned for (slowest) |
| `.every_second` | when `tick` runs and a second has passed | about a second of writes |
| `.never` | only when you call `sync` | whatever the OS had not flushed |

| Method | What it does |
| --- | --- |
| `AppendLog.open(path, policy, clock)` | Open (creating if needed); existing records are kept |
| `append(bytes)` | Add bytes to the end |
| `tick(clock)` | For `.every_second`: sync if data is pending and a second passed. Returns whether it synced |
| `sync(clock)` | Force everything to disk now |
| `size()`, `unsyncedBytes()`, `syncCount()` | Length, bytes a crash could lose, and number of syncs |
| `close()` | Sync anything pending, then close |

The clock is a parameter so a test can use a fake clock and check the policy
without waiting a real second.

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

### Paths

`std.fs.path` never touches the disk. Three groups:

- **Borrowing** helpers return a sub-slice of the input: `isAbsolute`, `basename`,
  `dirname`, `extension`, `withoutExtension`, `hasPrefix`, and `split`
  (which returns the directory part, with its trailing separator, and the base
  name, as a pair).
- **Buffer** helpers write into your destination and return the length, or `null`
  when it is too small: `clean`, `join`, `rel`, `abs`, `joinZ`.
- **Allocating** helpers take an allocator: `joinAlloc`, `cleanAlloc`, `glob`.

```ara
const path = @import("std.fs.path");
const str = @import("std.text.str");

fn main() u8 {
    var buf: [64]u8 = [0];
    const n = path.join(buf[0..], "src", "main.ara") orelse return 1;
    if (!str.eql(buf[0..n], "src/main.ara")) return 2;

    if (!str.eql(path.basename("src/main.ara"), "main.ara")) return 3;
    if (!str.eql(path.extension("src/main.ara"), "ara")) return 4;
    if (!str.eql(path.withoutExtension("src/main.ara"), "src/main")) return 5;
    return 0;
}
```

Output paths always use `/`. Input accepts both `/` and `\`, and a Windows drive
form such as `C:\dir` counts as absolute. `extension` returns the text after the
final dot with no dot (`"gz"` for `a.tar.gz`), and `""` for `Makefile` or
`.bashrc`.

## Pitfalls

- **Close what you open.** A `File` or `Dir` is not freed automatically, so write
  `defer file.close()` straight after the open succeeds. `OwnedFile` closes itself
  when it goes out of scope. See [moves and drops](/docs/guide/memory/moves-and-drops).
- **`File.read` and `File.write` hide errors.** They return a byte count, where `0`
  can mean end of file, no progress, or a hard failure. Prefer `writeAll` and
  `readAllAlloc`, which report errors.
- **`readFile` needs a big enough buffer.** It reads into the slice you give it,
  so size it for the largest file you accept, or use `readAllAlloc`.
- **You free what `*Alloc` returns.** `readAllAlloc`, `realPathAlloc`, and `joinAlloc`
  return memory from your allocator. Free it with `allocator.free(u8, bytes)` and the
  same allocator.
- **Check before you trust a name.** `exists` followed by `open` can race with
  another process. Open and handle `NotFound` instead.
- **Relative paths depend on the working directory.** The examples create files in
  the current directory. Use a directory you control.
- **Blocking.** Every call here blocks the thread until the operating system answers.
- **Handles are not thread-safe.** Do not share one `File` between threads without
  a lock from [`std.sync`](/docs/api/std/sync).

## Status

<Status id="std.core" />

## Full API

[std.fs](/docs/api/generated/std/fs), with the leaves
[fs](/docs/api/generated/std/fs/fs),
[path](/docs/api/generated/std/fs/path), and
[append_log](/docs/api/generated/std/fs/append_log).
