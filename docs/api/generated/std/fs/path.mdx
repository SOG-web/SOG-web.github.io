---
title: "std.fs.path"
description: "Generated API reference for std.fs.path."
sidebar:
  label: "std.fs.path"
---

# API Reference: `std.fs.path`

Source: `fs/path.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Pure path-string manipulation.

No filesystem access, no allocation in the fixed-buffer entry points: each
function borrows its input and either returns a sub-slice (`basename`,
`dirname`, `extension`, `split`) or writes into a caller destination and
returns the length (`clean`, `join`, `rel`, `abs`). The `*Alloc` variants
(`joinAlloc`, `cleanAlloc`, `glob`) allocate with the caller's allocator.

## Separators and platforms

Both `/` and `\` count as separators. Normalized output from `clean` /
`join` / `rel` / `abs` always uses `/`, so the same helpers work on
Windows-style spellings without assuming a POSIX-only host. Absolute
recognition covers a leading separator and a Windows drive form
(`C:\…` / `C:/…`). Paths remain **byte** slices: they are not
validated as UTF-8 text; callers that need Unicode should run
`unicode.validate` first.

Ownership: every helper borrows its inputs. Buffer writers never allocate;
`*Alloc` variants use the caller allocator and may allocate once.
Blocking / cancellation / Send-Sync: pure computation — no I/O, no
threads, no cancellation points.

---

## Functions

### `fn isSep(`c`)`

Path helpers over UTF-8 **byte** slices (not provenance-carrying `str`).

Separators are `/` (47) and `\` (92). Prefer these over hand-rolled
splits so Windows and POSIX spellings share one code path.


### `fn isAbsolute(`path`)`

True when `path` is absolute: leading `/` or `\`, or a Windows drive
letter followed by a separator (`C:\`, `D:/`).


### `fn endWithoutTrailingSeps(`path`)`

Index after trailing separators are skipped, or 0 when the whole path is separators.


### `fn basename(`path`)`

Final component of `path` (after the last `/`). Trailing separators are
ignored. `"/"` and `""` yield `""`; `"/a/"` yields `"a"`.


### `fn dirname(`path`)`

Parent directory of `path`. Trailing separators are ignored.
`"a/b"` → `"a"`; `"a"` → `"."`; `"/a"` → `"/"`; `"/"` → `"/"`.


### `fn split(`path`)`

Split `path` at its final separator. The directory result keeps that
separator: `"a/b"` becomes `("a/", "b")` and `"file"` becomes `("", "file")`.


### `fn isDot(`part`)`

### `fn isDotDot(`part`)`

### `fn lastIsDotDot(`path, end, root`)`

### `fn popSegment(`path, end, root`)`

### `fn clean(`dest, path`)`

Normalize a path into `dest`. Accepts `/` and `\` separators; emits `/`
only. Removes repeated separators and `.` components, and resolves `..`
without walking above the root (`/` or `C:/`).


### `fn componentEnd(`path, start`)`

### `fn equalParts(`a, b`)`

### `fn rel(`dest, scratch, base, target`)`

Write the relative path from `base` to `target`. `scratch` must be large
enough to hold the cleaned base path; `dest` must hold the result.
Returns `null` when one path is absolute and the other is relative.


### `fn join(`dest, a, b`)`

Write `a` joined with `b` into `dest` using `/`. Returns bytes written, or
`null` if `dest` is too small. Empty components are skipped; an absolute `b`
replaces `a`.


### `fn abs(`dest, scratch, path`)`

Absolute, cleaned form of `path`: `path` itself when already absolute,
otherwise `path` joined onto the process's current working directory.
`scratch` must be large enough to hold the cwd; `dest` receives the result.


### `fn hasPrefix(`path, prefix`)`

True when `path` starts with `prefix` as a path prefix (boundary-aware).


### `fn extension(`path`)`

File name extension after the final `.` in the basename, or `""` when none.
`".bashrc"` and `"Makefile"` yield `""`; `"a.tar.gz"` yields `"gz"`.


### `fn withoutExtension(`path`)`

File path with the final extension and its leading `.` stripped from the basename.
If there is no extension, returns `path` unchanged.
`".bashrc"` and `"Makefile"` yield `path` unchanged; `"a.tar.gz"` yields `"a.tar"`.


### `fn joinZ(`dest, a, b`)`

Join `a`/`b` into a NUL-terminated buffer for libc open paths.
Writes bytes plus a trailing `0`. Returns the length excluding NUL, or
`null` if `dest` is too small (needs join length + 1).


### `fn joinAlloc(`allocator, parts`)`

Joins `parts` with `/` separators into a newly allocated string.


### `fn cleanAlloc(`allocator, path`)`

Normalizes `path` into a newly allocated string.


### `fn glob(`allocator, pattern`)`

Finds all pathname patterns matching `pattern` according to the POSIX glob rules.


