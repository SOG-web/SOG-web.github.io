---
title: "std.fs"
description: "Generated API reference for std.fs."
sidebar:
  label: "std.fs"
---

# API Reference: `std.fs`

Source: `fs.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Filesystem access: files, directories, and atomic writes.

`File` owns an OS file descriptor and is a resource: call `close` (or use
`OwnedFile`, which closes itself on drop). `Dir` owns a directory handle.
Free functions cover whole-file `readFile`/`writeFile`, atomic
`writeFileAtomic`, recursive `walk` with symlink/cycle policy, and
metadata helpers. Errors are mapped from `errno` into `IoError`; the raw
platform code from the last failed call is available via
`lastPlatformCode()`.

## API contract

- Ownership: `File`/`Dir` own OS handles; path arguments are borrowed
byte slices (not UTF-8 `str`). Child entry names from iterators borrow
the iterator buffer.
- **Paths are bounded bytes, never assumed terminated.** A `[]const u8`
path is *not* NUL-terminated, and a `[:0]const u8` proves only that its
last byte is. Every path is copied into a `MaxPathLen + 1` byte stack
buffer with a terminator written at exactly `path.len` before it reaches
libc, so a sub-slice (`buf[0..n]`, `full[0..full.len - 4]`, a field split
out of a config line) names precisely the bytes it holds. A path with an
embedded NUL is rejected with `InvalidPath` instead of silently opening
the prefix, and one at or over `MaxPathLen` is rejected with
`NameTooLong` instead of being cut short.
- Allocation: most entry points allocate nothing; `*Alloc` /
`readAllAlloc` / `walk` cycle bookkeeping use the caller allocator or
a fixed stack table. The path copy is a fixed stack buffer.
- Blocking: every syscall here is blocking OS I/O. Cancellation is not
observed mid-call; poll `io.check_cancel()` between operations.
- Thread safety: handles are same-thread-only unless the caller
synchronizes. `IoError` values are plain enums (`Send`/`Sync`).
- Trust: libc calls sit behind `...` inside this module; public
APIs never require call-site trust.

---

## Structs

### `const Entry = struct`

One directory entry. `name` is a borrowed view into the iterator's buffer;
see `DirIterator.next` for its lifetime.


**Fields:**

- `name`
- `kind`

### `const FileStat = struct`

Metadata for a filesystem entry (`stat`/`lstat`).


**Fields:**

- `size`
- `mode`
- `kind`
- `device`
- `inode`
- `nlink`
- `uid`
- `gid`
- `atime`
- `mtime`
- `ctime`
- `blocks`
- `isDir`
- `isFile`
- `isSymlink`

### `const OsFs = struct`

Default `Fs` implementation backed by the OS. Zero-sized; construct inline.


### `const File = struct`

An open file.

Owns its OS descriptor, so it is a resource: call `close` (or use
`OwnedFile`). Blocking reads/writes; not synchronized.


**Fields:**

- `handle`

**Methods:**

- `fn openFile(...)`

  Open `path` with an explicit mode.

  `path` is a borrowed byte slice and is **not** required to be
  NUL-terminated: it is copied into a NUL-terminated stack buffer before
  it reaches `fopen`, so a sub-slice names exactly the bytes it holds and
  never reads past `path.len`. See `pathZ`.

- `fn openRead(...)`

  Open an existing file for reading.

- `fn openWrite(...)`

  Create or truncate for writing.

- `fn openAppend(...)`

  Open a file for appending, creating it if it does not exist.

- `fn read(...)`

  Best-effort read into `buffer`; returns the bytes read (0 at EOF). Not fallible — use `readResult` when an error must be distinguished.

- `fn write(...)`

  Best-effort write of `buffer`; may write fewer bytes. Prefer `writeAll`.

- `fn writeAll(...)`

  Write every byte of `buffer`, or return `Failed` on a short write.

- `fn seekTo(...)`

  Seek to an absolute byte `offset` from the start of the file.

- `fn seekBy(...)`

  Seek `delta` bytes relative to the current offset (negative allowed).

- `fn getPos(...)`

  Current byte offset from the start of the file.

- `fn getEndPos(...)`

  Byte length of the file. The current offset is left unchanged.

- `fn setLength(...)`

  Truncate (or zero-extend) the file to `len` bytes. Buffered writes are
  flushed first so no data is lost.

- `fn stat(...)`

  Metadata for the open file (`fstat`). The descriptor always refers to
  the resolved target, so symlinks are followed.

- `fn sync(...)`

  Flush stdio buffers and `fsync(2)` the underlying descriptor.

- `fn lock(...)`

  Take an advisory whole-file lock with BSD `flock(2)` (Linux and macOS):
  `.shared`, `.exclusive`, or `.none` to release. Blocking; retries on
  `EINTR`. Locks belong to the open file description and are released
  when the file is closed. Advisory, and not reliable over NFS.

- `fn tryLock(...)`

  Non-blocking `flock(2)`: `true` when the lock was granted, `false` when
  an incompatible lock is held by another open file description.

- `fn unlock(...)`

  Release a lock taken with `lock` / `tryLock`. Never fails.

- `fn readAllAlloc(...)`

  Read from the current offset to end-of-file into a newly allocated
  buffer (free with `allocator.free(u8, result)`). Reads at most `max`
  bytes; when the stream holds more, returns `StreamTooLong` and frees
  the partial buffer.

- `fn readToEndAlloc(...)`

  Read from the current offset to end-of-file with no size cap.

- `fn readLine(...)`

  Read one line into `buffer` (no terminator). Returns length, or `null` at EOF.
  Returns `error.Failed` if `buffer` is too small.

- `fn close(...)`

### `const OwnedFile = struct`

A `File` that closes itself on drop (`drop fn`).


### `const Dir = struct`

Directory handle for listing entry names (POSIX via hosted runtime).


**Fields:**

- `handle`

**Methods:**

- `fn open(...)`

  Open `path` for reading. Path must be NUL-terminated (string literals ok).

- `fn readName(...)`

  Read the next entry name into `buffer` (NUL-terminated). Returns the
  byte length excluding NUL, or `null` at end-of-stream.

- `fn iterate(...)`

  Begin iterating over the entries of this directory. Ownership of the
  directory stream moves into the returned iterator (`self` becomes a
  closed handle) and the iterator's `drop fn` closes it. `.` and `..`
  are skipped; each `kind` comes from the filesystem's `d_type` when it
  reports one.

- `fn cwd(...)`

  Open the process working directory as an iteration stream. The caller
  owns the returned `Dir` and must close it (or hold it in `OwnedDir`).

- `fn realPathAlloc(...)`

  Canonicalize `path` with POSIX `realpath(3)` and return a newly
  allocated absolute path (release with `allocator.free(u8, result)`).
  Relative paths resolve against the process working directory, so the
  handle itself is not consulted; the method mirrors the free function
  of the same name for call-site symmetry.

- `fn realPathFileAlloc(...)`

  File-path counterpart of `realPathAlloc`: the final component is
  resolved through symbolic links, matching `realpath(3)`.

- `fn close(...)`

### `const OwnedDir = struct`

A `Dir` that closes itself on drop (`drop fn`).


### `const DirIterator = struct`

Directory entry iterator produced by `Dir.iterate`. Owns the underlying
directory stream and closes it on `drop`; call `close` to release it
earlier. Safe to close twice.


**Fields:**

- `dir`
- `name_buf`

**Methods:**

- `fn next(...)`

  Advance to the next entry. Skips `.` and `..`. `entry.name` is a view
  into this iterator's buffer and stays valid only until the next call
  to `next` (or `close`); copy it to keep it for longer.
  The yielded `Entry.name` borrows `DirIterator`'s internal scratch buffer;
  it remains valid only until the next `next()` call or `deinit()` on `self`.

- `fn close(...)`

  Close the directory stream. Idempotent.


### `const StatTimeOffsets = struct`

Offsets of the access/modify/change timestamps inside the host's
translated `struct stat`.


**Fields:**

- `atime`
- `mtime`
- `ctime`

### `const WalkOptions = struct`

Options for recursive directory walk.


**Fields:**

- `symlinks`
- `max_depth`

### `const WalkIdentity = struct`

**Fields:**

- `device`
- `inode`

### `const BufWriter = struct`

Small fixed buffer that batches writes to an underlying `File`.


**Fields:**

- `file`
- `buffer`
- `length`

**Methods:**

- `fn init(...)`

  Wrap `file` with caller-owned `buffer` to batch writes. Borrows both; call `flush` (or let it drop) to push buffered bytes.

- `fn write(...)`

  Append `data` to the buffer, flushing to the file when the buffer fills.

- `fn flush(...)`

  Write any buffered bytes out to the file and clear the buffer.


## Traits & Interfaces

### `const Fs = interface`

## Functions

### `fn claimAnyopaque(`pointer`)`

Claim manufactured/FFI `*anyopaque` as checked.


### `fn lastPlatformCode(``)`

Platform code from the last failed filesystem call in this thread.
Call immediately after catching an `IoError` — subsequent syscalls
overwrite it.


### `fn recordPlatformCode(`code`)`

### `fn checkErrno(``)`

### `fn checkPathZ(`path`)`

Reject a path that cannot be handed to C faithfully.

A C entry point reads a path as bytes up to the first NUL, so a path with
an embedded NUL would silently name the *prefix* instead — `openRead`
would open a different file than the caller named. `[:0]const u8` proves
only that the **last** byte is a terminator, so this check is not implied
by the parameter type. `InvalidPath` names the problem instead.


### `fn copyPathZ(`path, buf`)`

Copy `path` into `buf` and NUL-terminate it, returning the byte length
excluding the terminator.

This is the **only** way a `[]const u8` path reaches libc in this module.
An Ara slice is not required to be NUL-terminated, so handing `path.ptr`
to `fopen`/`open`/`stat` and friends makes C keep reading past `path.len`
until it happens to find a zero byte: a sub-slice such as
`full[0 .. full.len - 4]` (stripping an extension) or
`buf[0..n]` (a path builder) then opens whatever follows in the caller's
storage — a different file, or a heap over-read. Copying into a buffer this
function owns writes the terminator at exactly `path.len`, so the C side
cannot read a byte the caller did not pass.

`buf` must be at least `MaxPathLen + 1` bytes; every call site uses a
fixed `[MaxPathLen + 1]u8` stack buffer. The path is validated first
(`checkPath`), so the copy is always exact and never truncates.


### `fn zView(`buf, len`)`

`[:0]const u8` view of the first `len` bytes of `buf`, which must already
carry a NUL at `buf[len]`. The result borrows `buf`, so it is only valid
while that buffer lives — every call site keeps it on the stack across the
C call.


### `fn pathZ(`path, buf`)`

`copyPathZ` plus the `[:0]const u8` view libc wants. The result borrows
`buf`, so it is only valid while the caller's buffer lives.


### `fn rawHandle(`handle`)`

Reinterpret the opaque `FILE*` / `DIR*` handle stored by `File` and `Dir`
as the raw C pointer libc entry points expect. The actual FFI call still
happens inside `trust` at each call site.


### `fn syncFd(`fd`)`

`fsync(2)` a descriptor, retrying on `EINTR`.


### `fn writeAllFd(`fd, data`)`

Write every byte of `data` to `fd`, retrying short writes and `EINTR`.


### `fn writeFile(`path, data`)`

Create/truncate `path` and write `data` in one shot.


### `fn fsyncParentDir(`path`)`

Best-effort `fsync` of the directory containing `path`. Failures (for
example a filesystem that refuses to fsync directories, or a path this
module already rejected) are ignored. See `writeFileAtomic` for the
durability contract this supports.


### `fn writeFileAtomic(`path, data, mode`)`

Atomically replace `path` with `data`.

A uniquely named temporary file (`mkstemp`) is created in the same
directory, written, `fsync`ed, chmodded to `mode`, then `rename`d over
`path`, so concurrent readers observe either the old file or the complete
new file -- never a partial write. The temporary file is removed on every
failure path. The parent directory is `fsync`ed best-effort after the
rename (failure ignored), which is what makes the rename itself durable
across power loss; without that step the file contents are durable but the
name may revert to the old file. `mode` is applied verbatim; the umask is
not consulted.


### `fn removeTempFile(`fd, fd_open, tmpl`)`

Remove a partially written atomic temp file, optionally closing its fd.


### `fn readFile(`path, buffer`)`

Read up to `buffer.len` bytes from `path` into `buffer`; returns the count.


### `fn readAllImpl(`file, allocator, max`)`

Growable read behind `File.readAllAlloc` / `readToEndAlloc`. Reads from the
current offset; `max` bounds the accepted size. The allocated buffer is
freed on every error path.


### `fn isDotEntry(`name`)`

`.` / `..` components, which `readdir` always yields and `DirIterator`
filters out.


### `fn entryKind(`d_type`)`

Map `dirent.d_type` to the coarse kind. Unrecognized values -- including
`DT_UNKNOWN` on filesystems that do not fill in `d_type` -- become
`other`.


### `fn modeKind(`ifmt`)`

Map the `S_IFMT` format field of `st_mode` to the coarse kind. Device
files, sockets, and FIFOs become `other`.


### `fn mkdir(`path`)`

Create a single directory (`0755`). Succeeds if it already exists as a dir.


### `fn mkdirAll(`path`)`

Create `path` and every missing parent (POSIX `/` separators).


### `fn rmdir(`path`)`

Remove an empty directory.


### `fn unlink(`path`)`

Unlink a file.


### `fn rename(`from, to`)`

Rename / move a path.


### `fn exists(`path`)`

True when `path` exists on the filesystem (POSIX `access(F_OK)`).


### `fn statTimeOffsets(``)`

Locate the three timestamp members by name. POSIX and the BSDs spell the
`timespec` members differently (`st_atim` vs `st_atimespec`, ...), and the
translated C struct only carries the host spelling, so the offset is
discovered from `reflect` instead of naming a platform field in source.
Offsets that are not found stay `0`; `readStatSeconds` then reports `0`.


### `fn readStatSeconds(`st, offset`)`

Seconds field of the 16-byte `struct timespec` (a signed 64-bit seconds
value followed by a 64-bit nanosecond count on every supported 64-bit
host) stored in `st` at `offset`.


### `fn makeFileStat(`st`)`

### `fn stat(`path`)`

Retrieve file status (following symlinks).


### `fn lstat(`path`)`

Retrieve file status (without following symlinks).


### `fn isDir(`path`)`

True when `path` exists and is a directory.


### `fn isFile(`path`)`

True when `path` exists and is a regular file.


### `fn isSymlink(`path`)`

True when `path` exists and is a symbolic link.


### `fn fileSize(`path`)`

Byte length of the file at `path`.


### `fn realPathAlloc(`allocator, path`)`

Canonicalize `path` with POSIX `realpath(3)` and return a newly allocated
absolute path (release with `allocator.free(u8, result)`). The final
component and every parent are resolved through symbolic links; relative
paths resolve against the process working directory.

`realpath` is inherently racy against concurrent directory changes, so
prefer handle-relative operations when that matters.


### `fn realPathFileAlloc(`allocator, path`)`

File-path counterpart of `realPathAlloc`. Identical resolution: POSIX
`realpath` always follows the final symlink.


### `fn resolveRealPathAlloc(`allocator, path`)`

Shared `realpath(3)` + allocation. `realpath` needs a NUL-terminated path
and writes into a `PATH_MAX` buffer, so both sides are copied through
fixed buffers; paths at or over 4096 bytes fail with `NameTooLong`.


### `fn chmod(`path, mode`)`

Change file mode permissions (POSIX `chmod`).


### `fn createSymlink(`target, linkpath`)`

Create a symbolic link pointing to `target`.


### `fn readLink(`path, buffer`)`

Read the target of a symbolic link into `buffer`.

Returns the byte length on success, or `null` if the buffer is empty. A
target that does not fit is reported as `error.NameTooLong` rather than
being handed back silently truncated: `readlink(2)` fills the buffer and
returns its length without saying whether that was the whole target, so
`n == buffer.len` is the only signal of a short read.


### `fn copyFile(`src, dst`)`

Copy the contents of `src` to `dst`. Overwrites `dst` if it exists.


### `fn removeTree(`path`)`

Recursively remove a file or directory tree (equivalent to `rm -rf`).


### `fn tempTemplate(`tmpl`)`

Validate a caller-supplied `mkstemp`/`mkdtemp` template and return the
NUL-terminated view of its path bytes.

The template slice is a mutable buffer the callee rewrites, so the caller
must already have written the terminator as its last byte; this checks
that, rejects an interior NUL (which would name a different path), and
checks the documented `XXXXXX` tail. `mkstemp`/`mkdtemp` are undefined
when the last six characters are not `XXXXXX`, so the suffix check is part
of the contract rather than a nicety.


### `fn createTempFile(`tmpl`)`

Create a unique temp file. `tmpl` must be a mutable, NUL-terminated buffer
ending in `XXXXXX`; on success libc rewrites it in place with the chosen
path. Returns an open `File` (caller closes).


### `fn createTempDir(`tmpl`)`

Create a unique temp directory. `tmpl` follows the `createTempFile` rules.


### `fn walkOptionsDefault(``)`

Default walk: do not follow directory symlinks; depth unlimited (cap 256).


### `fn walkStackContains(`stack, len, id`)`

### `fn walkJoinChild(`dest, parent, name`)`

### `fn walkRecurse(`path_z, depth, options, stack, stack_len, visit`)`

### `fn walk(`root, options, visit`)`

Recursively visit `root` and its descendants.

- `visit` receives the full path (NUL-terminated view into walk scratch
for children; the root path is the caller's) and the entry kind from
`lstat`.
- With `WalkSymlinks.no_follow` (default), directory symlinks are reported
but not descended.
- With `WalkSymlinks.follow`, directory symlinks are followed; revisiting
the same `(device, inode)` returns `error.Cycle`.
- Blocking OS I/O; no allocation beyond the fixed walk stack.


### `fn walkDir(`path, visit`)`

Visit immediate children of `path` (non-recursive). Skips `.` and `..`.
`visit` receives each entry name (without directory prefix).


## Enums

### `const OpenMode = enum`

- `.read`
- `.write`
- `.append`

### `const EntryKind = enum`

- `.file`
- `.dir`
- `.symlink`
- `.other`

### `const Lock = enum`

- `.none`
- `.shared`
- `.exclusive`

### `const WalkSymlinks = enum`

- `.no_follow`
- `.follow`

## Submodules

- [`std.fs.append_log`](/docs/api/generated/std/fs/append_log)
- [`std.fs.path`](/docs/api/generated/std/fs/path)

