---
title: Fn trait objects
description: How type-erased callables work now that tuple packs exist, and what is still not a dyn Fn.
sidebar:
  label: Fn trait objects
---

**Status:** resolved by the tuple-pack design (OLA-461, closed). A single `dyn Fn(Args) -> R` trait object is still not a language feature; `BoxFn` is the supported erased callable. Source: `std/src/sync/closure.ara`.

## What changed

The original plan (OLA-424 Phase C) waited for variadic type packs, because a single erased `call` could not cover every arity. [RFC 0023](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0023-tuple-packs-and-callables.mdx) settled that. A pack is a tuple type: `()` for no arguments, `(A,)` for one, `(A, B)` for two. `type<A, B>` stays a constraint set and is never a pack.

With packs, one generic wrapper replaces the per-arity structs:

```ara
// std/src/sync/closure.ara (signature)
pub fn BoxFn(comptime Args: type, comptime R: type) type
```

`BoxFn((), R)`, `BoxFn((A,), R)`, and `BoxFn((A, B), R)` are the same factory applied to different packs. The old `BoxFn0`, `BoxFn1`, and `BoxFn2` wrappers remain only as deprecated aliases in the same file.

## Using it

`erase` heap-allocates a closure and returns the `BoxFn` for the pack you ask for. Call it with `boxed.call(args)`. Dropping the box frees the closure environment through its allocator.

## What is still open

- There is no `dyn Fn` or `dyn FnMut` type in source. Erased callables go through `BoxFn`.
- Do not invent a second callable ABI in `std` ahead of language work. Changes to the erased-callable shape go through an RFC.
