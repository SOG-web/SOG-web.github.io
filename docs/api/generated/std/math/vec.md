---
title: "std.math.vec"
description: "Generated API reference for std.math.vec."
sidebar:
  label: "std.math.vec"
---

# API Reference: `std.math.vec`

Source: `math/vec.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Small f64 vector types (Vec2/Vec3/Vec4) with the usual linear-algebra
operations. Concrete `f64` keeps the surface usable without generic
factories; promotion helpers convert between widths.

---

## Structs

### `const Vec2 = struct`

**Fields:**

- `x`
- `y`

**Methods:**

- `fn new(...)`
- `fn zero(...)`
- `fn one(...)`
- `fn add(...)`
- `fn sub(...)`
- `fn scale(...)`
- `fn neg(...)`
- `fn dot(...)`
- `fn lengthSquared(...)`
- `fn length(...)`
- `fn perp(...)`

  Rotate 90 degrees counter-clockwise.

- `fn distance(...)`
- `fn normalize(...)`
- `fn lerp(...)`
- `fn approxEql(...)`
- `fn toVec3(...)`

### `const Vec3 = struct`

**Fields:**

- `x`
- `y`
- `z`

**Methods:**

- `fn new(...)`
- `fn zero(...)`
- `fn one(...)`
- `fn add(...)`
- `fn sub(...)`
- `fn scale(...)`
- `fn neg(...)`
- `fn dot(...)`
- `fn cross(...)`

  Right-handed cross product.

- `fn lengthSquared(...)`
- `fn length(...)`
- `fn distance(...)`
- `fn normalize(...)`
- `fn lerp(...)`
- `fn approxEql(...)`
- `fn toVec2(...)`

  Vec2 of the (x, y) components.

- `fn toVec4(...)`

  Homogeneous Vec4 with the given w (1.0 for points, 0.0 for directions).


### `const Vec4 = struct`

**Fields:**

- `x`
- `y`
- `z`
- `w`

**Methods:**

- `fn new(...)`
- `fn zero(...)`
- `fn one(...)`
- `fn add(...)`
- `fn sub(...)`
- `fn scale(...)`
- `fn neg(...)`
- `fn dot(...)`
- `fn lengthSquared(...)`
- `fn length(...)`
- `fn distance(...)`
- `fn normalize(...)`
- `fn lerp(...)`
- `fn approxEql(...)`
- `fn toVec3(...)`

  Vec3 of the (x, y, z) components.


