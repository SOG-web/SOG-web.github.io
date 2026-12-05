---
title: "std.sync.closure"
description: "Generated API reference for std.sync.closure."
sidebar:
  label: "std.sync.closure"
---

# API Reference: `std.sync.closure`

Source: `sync/closure.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Heap-boxed closures and type-erased callables.

`Box`/`box` allocate a concrete closure on the heap. `BoxFn(Args, R)` is the
single arity-independent erased callable: `Args` is a tuple pack (`()`,
`(A,)`, `(A, B)`, …). `erase` type-erases a closure with caller-supplied
invoke and drop trampolines. Arity-specific `BoxFn0/1/2` remain as thin
deprecated wrappers that keep the legacy call shapes.

---

## Structs

### `const Box = struct`

A closure moved onto the heap so it can outlive its defining scope.
Concrete per boxed closure. Prefer `BoxFn(Args, R)` / `erase` when different closures must share
one homogeneous collection type.


**Fields:**

- `allocator`
- `env`

### `const BoxFn = struct`

Type-erased boxed callable for an arbitrary finite argument pack.
`Args` is a tuple pack: `()` (arity 0), `(A,)` (arity 1), `(A, B)`, …


**Fields:**

- `allocator`
- `env`
- `invoke`
- `drop_env`
- `env_align`

**Methods:**

- `fn call(...)`

### `const BoxFn0 = struct`

Deprecated arity-0 wrapper. Prefer `BoxFn((), R)` / `erase`.


**Fields:**

- `allocator`
- `env`
- `invoke`
- `drop_env`
- `env_align`

**Methods:**

- `fn call(...)`

### `const BoxFn1 = struct`

Deprecated arity-1 wrapper. Prefer `BoxFn((A,), R)` / `erase`.


**Fields:**

- `allocator`
- `env`
- `invoke`
- `drop_env`
- `env_align`

**Methods:**

- `fn call(...)`

### `const BoxFn2 = struct`

Deprecated arity-2 wrapper. Prefer `BoxFn((A1, A2), R)` / `erase`.


**Fields:**

- `allocator`
- `env`
- `invoke`
- `drop_env`
- `env_align`

**Methods:**

- `fn call(...)`

## Functions

### `fn box(`allocator, closure`)`

Moves `closure` onto the heap via `allocator`, returning a `Box` that owns it.


### `fn dropEnvNoop(`env`)`

### `fn erase(`allocator, closure, invoke, drop_env`)`

Heap-allocate `closure` and erase it to `BoxFn(Args, R)`.
`invoke` casts `env` to `*C` and forwards to `call`; `drop_env` casts and
drops the concrete closure so nested resources are released exactly once.


### `fn erase0(`allocator, closure, invoke`)`

### `fn erase1(`allocator, closure, invoke`)`

### `fn erase2(`allocator, closure, invoke`)`

