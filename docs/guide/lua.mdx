---
title: Embedded Lua
description: Lua 5.4 ships with Ara. Import a .lua file as a typed module with @import, or drive a Lua state yourself with std.lua, with nothing to install.
sidebar:
  label: Embedded Lua
  icon: file-code
  order: 17
---

<ChapterHeader part="Part V · Systems" minutes={10} status="lua.embedded" needs="Calling C" needsHref="/docs/guide/c-interop" />

Lua is a small scripting language that C programs embed for configuration, game
logic, plugins, and user scripts: code that changes faster than the program
around it. Ara ships with Lua 5.4 built in. The toolchain compiles Lua from
source as part of the standard library, so a program that uses Lua needs
nothing installed, on any target Ara builds for. ([RFC 0031](/docs/rfcs/0031-embedded-lua))

<Objectives>
  <li>import a `.lua` file and call its functions with Ara types</li>
  <li>annotate Lua functions so Ara knows their parameter and result types</li>
  <li>write Lua inside an Ara file with `lua { ... }`</li>
  <li>let Lua call Ara functions with `export(.lua)`</li>
  <li>run Lua code at run time with `std.lua`</li>
  <li>read the `A5031` diagnostic for broken Lua code</li>
</Objectives>

## Import a Lua file

`@import` reads a `.lua` file the way it reads a C header. The name is a path
relative to the importing file, or to the package source root:

```lua
-- game.lua
---Fibonacci number `n`.
---@param n integer
---@return integer
function fib(n)
  if n < 2 then return n end
  return fib(n - 1) + fib(n - 2)
end

---@param name string
---@return string
function greet(name) return "hello, " .. name end
```

```ara
const game = @import("game.lua");

fn main() u8 {
    const value = game.fib(10) catch return 1;   // 55
    var buffer: [32]u8 = undefined;
    const text = game.greet("ara", buffer[0..]) catch return 2;
    _ = text;                                      // "hello, ara"
    return if (value == 55) 0 else 3;
}
```

At compile time the compiler:

1. **Checks the file with Lua's own parser.** A syntax error stops the build, so
   a broken script never reaches run time.
2. **Reads the file's interface.** Every top-level `function name(...)` becomes
   a member. `local function` stays private to the Lua file.
3. **Gives each member Ara types** from the `---@param` and `---@return`
   annotations that Lua's language server (LuaLS) already uses.
4. **Generates an ordinary Ara module** that carries the Lua source inside the
   program. The program runs anywhere, even where the `.lua` file does not
   exist.

Because the result is an ordinary module, the editor completes `game.` with the
Lua functions and shows their Ara signatures, and the type checker checks every
call.

A file in a subdirectory is imported by its path, `@import("scripts/stats.lua")`.
A file that ends with `return M` exports the `function M.name(...)` members of
that table as well:

```lua
-- scripts/stats.lua
local M = {}

---@param a integer
---@param b integer
---@return integer
function M.add(a, b) return a + b end

return M
```

```ara
const stats = @import("scripts/stats.lua");
// stats.add(40, 2) catch ...
```

A literal that ends in `.lua` but names no file is an ordinary module name, so
`@import("std.lua")` still means the standard library module. When a `.lua` file
and an Ara module have the same name, the import is ambiguous and the compiler
asks you to rename one.

### How Lua types map to Ara

| Annotation | Parameter | Result |
| --- | --- | --- |
| `integer` | `i64` | `i64` |
| `number` | `f64` | `f64` |
| `boolean` | `bool` | `bool` |
| `string` | `[*c]const c_char` (a literal or `const` string works) | copied into a `result_buffer: []u8` parameter, returns `[]u8` |
| `nil`, or no `---@return` | not applicable | `void` |
| no annotation, `table`, `function`, `T?`, unions | `lua.Value` | `lua.Value` |

Every member returns `lua.LuaError!T`, because Lua code can raise an error at run
time: `error.Runtime` when it raises, `error.WrongType` when the result does not
have the annotated type. `lua.lastError()` returns the message of the last error.

A `lua.Value` is a handle to any Lua value. Read it with `.integer()`,
`.number()`, or `.boolean()`, check it with `.isNil()`, make one with
`lua.Value.fromInteger(...)` and the other `from*` functions, and release it with
`.deinit()`.

### One Lua state per program

All Lua files a program imports share one Lua state. A file's top-level code runs
once, the first time one of its functions is called, so a global set in one file
is visible to the others.

## Lua in an Ara file: `lua { ... }`

A `lua { ... }` block holds Lua code at file scope. It is checked and typed the
same way as an imported `.lua` file, and its functions are members of `lua`:

```ara
lua {
    ---@param a integer
    ---@param b integer
    ---@return integer
    function add(a, b) return a + b end
}

fn main() u8 {
    const sum = lua.add(20, 22) catch return 1;
    return @truncate(u8, sum);                     // 42
}
```

- **The body is Lua.** It is read with Lua's rules, so a `}` inside a string,
  a comment, a long bracket (`[[ ... ]]`), or a table constructor does not end
  the block.
- **All blocks in a file are one Lua chunk.** A file can have several blocks;
  a `local` in one is visible in the ones after it, and they share the program's
  Lua state with imported `.lua` files.
- **Lua line numbers are the file's.** A syntax error is **A5031** at the line
  in the `.ara` file, and a run-time error message reads `main.ara:33: boom`.
- **`lua` also carries the runtime types.** `lua.Value`, `lua.LuaError`,
  `lua.Lua`, `lua.Call`, `lua.c`, and `lua.lastError()` are `std.lua`'s, so a
  file with a block does not import `std.lua` as well. A file that binds its
  own `lua` name and has a block is a duplicate import binding (**A4003**).
- **`export(.lua)` works with blocks.** An `export(.lua)` function in the same
  file is a global the block's code can call.

`lua` is an ordinary name outside `lua {` at file scope; it is not a keyword.

## Lua calls Ara: `export(.lua)`

Mark an Ara function `export(.lua)` and it is a Lua global, set before any Lua
code runs, in the program's shared state and in every `lua.Lua` state:

```ara
const rules = @import("rules.lua");

export(.lua)
fn damage(base: i64, bonus: i64) i64 {
    return base + bonus;
}

export(.lua, name = "clamp")   // the Lua name, when it should differ
fn clampToByte(value: i64) u8 {
    if (value > 200) return 200;
    return @intCast(u8, value) orelse 0;
}
```

```lua
-- rules.lua
---@return integer
function attack() return damage(40, 2) end
```

Arguments and results cross with the same type map as imports, in the other
direction:

| Ara type | From Lua | To Lua |
| --- | --- | --- |
| `i64` | integer | integer |
| other integer types (`i32`, `u8`, `c_int`, ...) | integer, checked: a value out of range raises Lua's "bad argument" error | integer |
| `f64` | number | number |
| `bool` | Lua truth (everything but `nil` and `false` is true) | boolean |
| `[*c]const c_char` | string | string |
| `void` (result) | not applicable | no value |

A function with any other parameter or result type, a generic function, or two
`export(.lua)` functions with the same Lua name is **A5032**. Wrap such a
function in one that uses these types.

## Drive Lua yourself: `std.lua`

`std.lua` gives you a Lua state of your own: run code you build at run time, load
a `.lua` file from disk while the program runs, read and write globals, and
register Ara functions that Lua calls back.

```ara
const lua = @import("std.lua");

export(.c, name = "ara_add")
fn add(state: [*c]lua.c.lua_State) c_int {
    const call = lua.Call.of(state);
    return call.returnInteger(call.integer(1) + call.integer(2));
}

fn main() u8 {
    var vm = lua.Lua.init() catch return 1;
    defer vm.deinit();
    vm.register("add", add);
    vm.setInteger("base", 40);
    vm.run("result = add(base, 2)") catch return 2;
    const result = vm.getInteger("result") catch return 3;
    return @truncate(u8, result);                  // 42
}
```

`Lua.runFile(path)` loads a file at run time, `callInteger` and `callNumber` call
a Lua function, and `lua.c` is Lua's whole C API when you need something the
wrappers do not cover.

## When the Lua code is broken

A Lua syntax error is **A5031**, reported in the `.lua` file at the line Lua's
parser names. The editor shows it there and at the `@import` that loads the
file:

```text
error[A5031]: Lua: 'end' expected (to close 'if' at line 2) near 'return'
 --> game.lua:3:3
  |
3 |   return fib(n - 1)
  |   ^^^^^^^^^^^^^^^^^ Lua module is not valid Lua
```

An error in a `lua { ... }` block is reported at its line in the `.ara` file.

## In the editor

The language server treats Lua members like any other module's: `game.`
completes with the Lua functions and their Ara signatures, hover shows them,
and the type checker checks every call. Go-to-definition on a member opens the
Lua function: in the `.lua` file for an import, or in the `lua { ... }` block of
the same file. Editors that use the Ara tree-sitter grammar highlight the body of
a `lua { ... }` block as Lua.

## Recap

- `@import("game.lua")` turns a Lua file into a typed Ara module. Lua's parser
  checks it at compile time, and the program carries the source.
- `---@param` and `---@return` annotations give the Ara types. A value with no
  annotation is a `lua.Value`.
- `lua { ... }` puts Lua in an Ara file; its functions are members of `lua`.
- `export(.lua)` makes an Ara function a Lua global, with checked conversions.
- Every call returns `lua.LuaError!T`.
- `std.lua` is the hands-on API: your own state, run-time code and files, and
  Ara functions registered for Lua.
