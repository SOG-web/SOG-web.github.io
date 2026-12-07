---
title: "std.lua"
description: "Generated API reference for std.lua."
sidebar:
  label: "std.lua"
---

# API Reference: `std.lua`

Source: `lua.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Embedded Lua 5.4.

Lua is built into the standard library from source (`std/vendor/lua`), so
every Ara program can run Lua with nothing installed. `Lua` owns one Lua
state: run code, load `.lua` files, read and write globals, call Lua
functions, and register Ara functions that Lua calls back.

The whole C API stays reachable as `c` (`c.lua_pushinteger`, ...).

---

## Structs

### `const Lua = struct`

One Lua state with the standard Lua libraries open.


**Fields:**

- `state`

**Methods:**

- `fn init(...)`

  A new Lua state with the standard libraries (`print`, `string`,
  `table`, `math`, `io`, `os`, ...) open.

- `fn deinit(...)`

  Closes the state and frees everything Lua allocated.

- `fn run(...)`

  Runs a chunk of Lua code.

- `fn runFile(...)`

  Loads and runs a `.lua` file from `path` at run time.

- `fn errorMessage(...)`

  The message of the last failed `run`, `runFile`, or call, while it is
  on the stack; `null` when there is none.

- `fn register(...)`

  Makes the Ara function `function` callable from Lua as the global `name`.
  It receives the Lua state; `Call` reads its arguments and pushes results.

- `fn setInteger(...)`
- `fn setNumber(...)`
- `fn setBoolean(...)`
- `fn setString(...)`
- `fn getInteger(...)`
- `fn getNumber(...)`
- `fn getBoolean(...)`
- `fn getString(...)`

  Copies the string global `name` into `buffer` and returns the copied
  bytes; `error.WrongType` when it is not a string or does not fit.

- `fn callInteger(...)`

  Calls the global Lua function `name` with integer arguments and
  returns its integer result.

- `fn callNumber(...)`

  Calls the global Lua function `name` with number arguments and returns
  its number result.


### `const Call = struct`

The arguments and results of one call from Lua into an Ara function
registered with `Lua.register`.


**Fields:**

- `state`

**Methods:**

- `fn of(...)`
- `fn count(...)`

  How many arguments Lua passed.

- `fn integer(...)`

  Argument `index` (1-based) as an integer; raises a Lua error naming the
  argument when it is not one.

- `fn number(...)`
- `fn string(...)`
- `fn boolean(...)`

  Argument `index` as a boolean, with Lua's truth rule: everything but
  `nil` and `false` is true.

- `fn argumentError(...)`

  Raises Lua's "bad argument #index" error with `message`; Lua does not
  return to the caller.

- `fn raise(...)`

  Raises a Lua error with `message`; Lua does not return to the caller.

- `fn returnNothing(...)`

  Ends a call that returns no value to Lua.

- `fn returnInteger(...)`
- `fn returnNumber(...)`
- `fn returnString(...)`
- `fn returnBoolean(...)`

### `const Frame = struct`

One call from Ara into a function of an imported Lua module.


**Fields:**

- `state`
- `base`
- `arguments`

**Methods:**

- `fn begin(...)`

  Loads the module on first use and pushes its function `function`:
  from the module's returned table when `in_table`, else the global.

- `fn pushInteger(...)`
- `fn pushNumber(...)`
- `fn pushBoolean(...)`
- `fn pushString(...)`
- `fn pushValue(...)`
- `fn call(...)`

  Calls the function with the pushed arguments, keeping one result.

- `fn finish(...)`

  Ends a call whose result is ignored.

- `fn resultInteger(...)`
- `fn resultNumber(...)`
- `fn resultBoolean(...)`
- `fn resultString(...)`

  Copies a string result into `buffer` and returns the copied bytes;
  `error.WrongType` when it is not a string or does not fit.

- `fn resultValue(...)`

### `const Value = struct`

A Lua value of any type held by the program's Lua state: a table, a
function, or a result whose type a `.lua` file does not annotate. Convert
it with `integer`/`number`/`boolean`; `deinit` releases it.


**Fields:**

- `ref`

**Methods:**

- `fn hold(...)`
- `fn fromInteger(...)`
- `fn fromNumber(...)`
- `fn fromBoolean(...)`
- `fn fromString(...)`
- `fn isNil(...)`
- `fn integer(...)`
- `fn number(...)`
- `fn boolean(...)`
- `fn deinit(...)`

  Releases the value; Lua may then collect it.


## Functions

### `fn flag(`value`)`

Lua's C boolean for `value`.


### `fn statusError(`status`)`

### `fn programState(``)`

The program's shared Lua state, created with the standard libraries open
the first time any Lua module or `Value` needs it.


### `fn lastError(``)`

The message of the last Lua error raised by a call through an imported Lua
module, or `null` when no call has failed.


### `fn keepError(`state, status`)`

### `fn loadModule(`loaded, name, source, length`)`

Runs a Lua module's chunk once, keeping the table it returns (if any) in
the registry under `name`.


