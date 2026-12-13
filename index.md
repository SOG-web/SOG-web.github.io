# Ara

> A compiled, strongly typed systems language for predictable performance and explicit resource management.

## Docs

- [Documentation](https://sog-web.github.io/docs): Learn Àrà, a native systems language with explicit ownership, exhaustive switch, compile-time generics and first-class C interop. Pick a way in.

- [Feature status](https://sog-web.github.io/docs/status): Every language, tooling, runtime, and target capability with its stable, preview, or experimental status, the CI gates that back it, and its known limits.

### Start

- [Install & first program](https://sog-web.github.io/docs/guide/quickstart): Build the araba compiler from source, compile and run one Ara program, then start a package with araba pkg init.
- [A 15-minute tour of Àrà](https://sog-web.github.io/docs/start/tour): Eight small programs that cover values, functions, structs, tagged unions, errors, ownership, generics and C imports in Àrà.
- [Àrà for Zig programmers](https://sog-web.github.io/docs/start/from-zig): What carries over from Zig to Àrà, a side-by-side table of common constructs, and the differences that matter most, with examples.
- [Àrà for Rust programmers](https://sog-web.github.io/docs/start/from-rust): What carries over from Rust to Àrà, a side-by-side table of common constructs, and the differences that matter most: explicit moves, no lifetimes, and explicit narrowing.
- [Àrà for C programmers](https://sog-web.github.io/docs/start/from-c): How C habits map onto Àrà: header imports instead of #include, typed integers, optional pointers instead of NULL, tagged unions, and cleanup that runs by itself.
- [Àrà for Go programmers](https://sog-web.github.io/docs/start/from-go): What carries over from Go to Àrà, a side-by-side table of common constructs, and the differences that matter most: no garbage collector, errors as types, methods inside structs, and value-first loops.
- [Language Overview](https://sog-web.github.io/docs/overview): A non-normative, comprehensive tour of Ara's language surface, memory model, contracts, native strings, concurrency, C interop, and toolchain map.

### Learn

- [Language Guide](https://sog-web.github.io/docs/guide): A course in the Ara programming language, from your first program to memory, abstraction, concurrency, C interop, and tooling.

#### I · Basics

- [Values and types](https://sog-web.github.io/docs/guide/basics): How a program starts and ends, how to name values with var and const, and the basic kinds of value you will use every day - numbers, text, and tuples.
- [Structs & methods](https://sog-web.github.io/docs/guide/structs-and-methods): Group fields and methods into one type with a struct. Constructors, receivers, field defaults, packed and extern layouts, arrays and slices, and a first look at reflection.
- [Switch, patterns & destructuring](https://sog-web.github.io/docs/guide/pattern-matching): Choose a branch with one exhaustive switch, take structs, tuples, and tagged unions apart with patterns, and add guards and ranges to an arm.
- [Loops & iterators](https://sog-web.github.io/docs/guide/iterators-and-loops): Loop over ranges, arrays, and slices with for, write your own iterator, and use while continue expressions and labeled break and continue.
- [Errors and Cleanup](https://sog-web.github.io/docs/guide/errors-and-cleanup): Return and handle errors with error unions, try, and catch, express absence with optionals, and guarantee cleanup with defer and errdefer.

#### II · Memory

- [Memory in Àrà](https://sog-web.github.io/docs/guide/memory): How Ara manages memory without a garbage collector or lifetime annotations — one owner per value, cleanup exactly once, views that cannot outlive what they look into — and how to choose how much checking you want.
- [Plain, resource, linear](https://sog-web.github.io/docs/guide/memory/values): The three kinds of value in Ara: plain values copy, resources move and clean up once, linear values must be used up. How a type picks its kind, and the attributes that tune it.
- [Moves, drops, parameters](https://sog-web.github.io/docs/guide/memory/moves-and-drops): How ownership moves in Ara: the move keyword, when drop fn runs and in what order, partial moves, and the three parameter modes (borrow, mut, move) that decide who owns a value during a call.
- [Pointers and views](https://sog-web.github.io/docs/guide/memory/views): How Ara checks pointers and slices without lifetime annotations: a view is live until its last use, and while it is live the owner it points into cannot be moved, dropped, or changed behind its back.
- [Heap memory](https://sog-web.github.io/docs/guide/memory/heap): When to put data on the heap, how Ara's allocators work (alloc, free, defer), arenas for freeing many things at once, and how the view rules keep heap memory from dangling.
- [Shared mutable state](https://sog-web.github.io/docs/guide/memory/interior-mutability): When the compile-time view rules are too strict: Cell, RefCell and Mutex move the 'one writer or many readers' check to run time, while moves and drops stay checked at compile time.
- [trust and raw pointers](https://sog-web.github.io/docs/guide/memory/trust-and-raw): The unchecked side of Ara: raw pointer types, what the compiler stops checking for them, the few operations that need a trust block, and how to hand a raw pointer back to checked code with a trust fn claim.
- [Memory cookbook](https://sog-web.github.io/docs/guide/memory/cookbook): Short recipes for everyday memory tasks in Ara: reading, changing and handing over values, runtime-size buffers, returning heap data, keeping positions across growth, shared counters, must-use values and C pointers.
- [Memory errors, explained](https://sog-web.github.io/docs/guide/memory/diagnostics): Every memory and ownership error code in plain words: what the compiler saw, why it matters, and the usual fix, from A3021 use-after-move to A3073 redundant reallocation.
- [Strings](https://sog-web.github.io/docs/guide/strings): Text in Ara is UTF-8 by default. Learn str for borrowed text, String for owned text, contextual literals, char, and CStr for C boundaries.

#### III · Abstraction

- [Generics & Struct Inheritance](https://sog-web.github.io/docs/guide/generics-and-inheritance): Generic type factories and inferred generic functions, multiple struct inheritance with open structs, explicit base initialization, virtual methods, checked downcasting, and reverse drop order.
- [Interfaces, Traits & Polymorphism](https://sog-web.github.io/docs/guide/interfaces): Static-only trait contracts with associated types and constants, nominal dynamic interfaces (dyn), interface inheritance, witness tables, dynamic casting, and the Pod structural bound.
- [Closures and Callables](https://sog-web.github.io/docs/guide/closures-and-callables): Explicit closure captures, static callable contracts, concrete heap boxes, tuple packs, and one homogeneous BoxFn erased type.
- [Type Extensions](https://sog-web.github.io/docs/guide/extensions): Extending types with new methods via inherent and trait-bounded extend blocks.

#### IV · Advanced

- [Compile time](https://sog-web.github.io/docs/guide/comptime): Compile-time parameters, type factories that return a new struct, comptime if and comptime for, and the reflection queries that inspect a type while the program is built.
- [Effects](https://sog-web.github.io/docs/guide/effects): What an effect is, how the compiler infers each function's effects, how an @effects(...) ceiling limits them, and how trust shows up as unsafe.
- [Contracts & refinements](https://sog-web.github.io/docs/guide/contracts): Conditions on a parameter that the compiler checks at each call, fallible blocks that return an error instead of trapping, and named refinement types that carry their own validator.
- [Concurrency](https://sog-web.github.io/docs/guide/concurrency): The Send and Sync checks on values that cross a task boundary, structured tasks with futures and task groups, and the queue and mutex types for sharing work between tasks.

#### V · Systems

- [Calling C](https://sog-web.github.io/docs/guide/c-interop): Import a C header with @import and call its functions, pass pointers and strings across the boundary, check printf formats at compile time, and build your own C code into a package.
- [C++ interop](https://sog-web.github.io/docs/guide/cpp-interop): Reach a C++ library through a generated or hand-written extern "C" shim, or import a header that is already within the C-compatible subset. Classes, exceptions, templates and ABI policy.
- [Embedded Lua](https://sog-web.github.io/docs/guide/lua): Lua 5.4 ships with Ara. Import a .lua file as a typed module with @import, or drive a Lua state yourself with std.lua, with nothing to install.
- [Targets & cross-compiling](https://sog-web.github.io/docs/guide/targets): Build the same Ara program for another CPU or operating system with --target, know which targets run what, and use freestanding and wasm builds for code with no hosted runtime.
- [Standard library tour](https://sog-web.github.io/docs/guide/standard-library): A friendly map of Ara's standard library - memory, text, collections, files and streams, encodings, compression, hashing, and concurrency - with the direct-import rule and links to the API reference.
- [Native plugins](https://sog-web.github.io/docs/guide/native-plugins): Load native shared libraries from Ara with std.os.dl, build an Ara shared library, check a plugin's ABI version at load time, and keep ownership clear across the boundary.

### Build

- [Packages and araba.aon](https://sog-web.github.io/docs/build/packages): Create a package, write its araba.aon manifest, depend on another package by path or version, and lock the versions so every build resolves the same way.
- [Build scripts with build.ara](https://sog-web.github.io/docs/build/build-scripts): Declare executables, modules, C code, tests, options and generated files in a typed build.ara program, and learn when a package does not need one at all.
- [Testing with test blocks](https://sog-web.github.io/docs/build/testing): Write test blocks beside your code, run one file or a whole package with araba test, pick tests with --filter and --list, and check that bad code fails to compile.
- [Formatting with araba fmt](https://sog-web.github.io/docs/build/formatting): Format Ara source and araba.aon manifests with one command, check formatting in CI, and know what the formatter changes and what it always keeps.
- [Debugging programs](https://sog-web.github.io/docs/build/debugging): Build a program with debug info, start the araba-dap debug adapter from your editor or a DAP client, pick the debugger engine for your host, and know what the debugger can and cannot show.
- [Editor setup](https://sog-web.github.io/docs/guide/editor-setup): Set up araba-lsp, formatting, and Tree-sitter highlighting in Zed, VS Code, and Cursor, and learn how the editor settings, inlay hints, and build-on-save behave.
- [CLI reference](https://sog-web.github.io/docs/guide/cli-reference): Every araba command and global flag, checked against the driver's own usage text, with exit codes.
- [Developer tools](https://sog-web.github.io/docs/guide/developer-tools): Create a package, build and test it, understand build.ara and the sandbox, and use the language server and debugger.
- [Upgrade and Migration](https://sog-web.github.io/docs/guide/migration): How to move source, packages, and tooling across Ara releases — editions, hard cutovers, and where to look for migration notes.

### Reference

- [Language Reference](https://sog-web.github.io/docs/language-reference): Normative language reference for the committed Ara 1.0 surface, plus pointers to the overview and guide.
- [Ambient Context (`context`)](https://sog-web.github.io/docs/language-reference/ambient-context): How hosted programs implicitly propagate read-only `process.App` capabilities (`context.allocator`, `context.console`, `context.clock`, `context.io`, and friends) without manual parameter threading.
- [Concurrency Safety — Send, Sync, and localAsync](https://sog-web.github.io/docs/language-reference/concurrency-safety): Compiler-known auto traits Send and Sync, negative and trusted implementations, scoped task borrows, and same-thread localAsync.
- [Contracts and Refinements](https://sog-web.github.io/docs/language-reference/contracts-and-refinements): Parameter constraints, named refinements with fallible validators, the canonical R.new constructor, and contextual construction.
- [Effects and Capabilities](https://sog-web.github.io/docs/language-reference/effects): Effect rows and the @effects(...) attribute — direction, opt-in status, and the interaction with capability checks.
- [Runtime-Checked Exclusivity](https://sog-web.github.io/docs/language-reference/exclusivity): Runtime-checked exclusivity containers — direction, opt-in status, and the guard/lifetime contract.
- [Native Strings](https://sog-web.github.io/docs/language-reference/native-strings): Ara 1.0 text, bytes, ownership, and C-string types — str, String, char, CStr, and CString.
- [Operators](https://sog-web.github.io/docs/language-reference/operators): Every operator, its precedence, and how it groups, from the parser's own table.
- [Recursive value types](https://sog-web.github.io/docs/language-reference/recursive-types): Owning recursive slices are the sanctioned owner-coupled form for DOM-style trees; intrusive self-referential pointers stay rejected.
- [Compile-Time Reflection (`reflect`)](https://sog-web.github.io/docs/language-reference/reflect): Inspect types, fields, enum/union cases, contract conformance, secrets, and tuple elements at compile time.
- [Language Surface](https://sog-web.github.io/docs/language-reference/surface): The committed Ara 1.0 lexical surface — keywords, declaration attributes, and the forms the parser accepts.
- [Syntax overview](https://sog-web.github.io/docs/language-reference/syntax-overview): The canonical Ara 1.0 surface and the normative semantic rules behind it, on one page.
- [Diagnostics Reference](https://sog-web.github.io/docs/language-reference/diagnostics): Stable diagnostic codes generated from the compiler Code registry.
- [Editor Support & Tooling](https://sog-web.github.io/docs/editor-support): Inventory of features provided by araba-lsp, tree-sitter-araba, araba-dap, and CLI tools.

### Std library

- [Std library](https://sog-web.github.io/docs/api): Orientation to std, runtime, and packages, how a program starts, and where allocators come from.
- [Generated reference](https://sog-web.github.io/docs/api/generated): Compiler-generated declaration reference for Ara source roots, and how it complements the curated API pages.

#### std

- [Standard Library](https://sog-web.github.io/docs/api/std): A guided map of the Ara standard library, grouped by what you want to do, with how allocators, errors, and ownership work across it.
- [Command Line](https://sog-web.github.io/docs/api/std/cli): std.cli — describe a program's flags, positionals, and subcommands as data, then parse argv into typed values and generated help.
- [Collections](https://sog-web.github.io/docs/api/std/collections): std.collections — growable lists, hash maps and sets, queues, heaps, bit sets, sorted sets, iterators, and slice algorithms.
- [Printing with console.log](https://sog-web.github.io/docs/api/std/console): std.console — print any values with no format string, like console.log in JavaScript.
- [Cryptography](https://sog-web.github.io/docs/api/std/crypto): std.crypto — hashes, HMAC and key derivation, authenticated encryption, signatures, key exchange, secure random numbers, and identifiers.
- [Debug & diagnostics](https://sog-web.github.io/docs/api/std/debug): std.debug — assertions, placeholders for unfinished code, bounded stack capture with symbol names, and read-only ELF/Mach-O/PE object readers.
- [Encoding](https://sog-web.github.io/docs/api/std/encoding): std.encoding — hex, base64, base32, base58, LEB128 and big-endian binary helpers, CSV, JSON, TOML, YAML, XML, HTML escaping, CBOR, AON, UTF-16/32, INI, Punycode, Ascii85, and Protobuf wire helpers.
- [Filesystem](https://sog-web.github.io/docs/api/std/fs): std.fs — read and write files, work with directories, update files atomically, keep append-only logs, and manipulate paths.
- [Hashes](https://sog-web.github.io/docs/api/std/hash): std.hash — fast non-cryptographic checksums and hashes (CRC, Adler-32, FNV, xxHash, Wyhash, Murmur3, SipHash) with streaming and one-shot forms.
- [I/O](https://sog-web.github.io/docs/api/std/io): std.io — Reader and Writer interfaces for byte streams, buffered and in-memory adapters, the Console capability, and compile-time-checked formatted printing.
- [Logging](https://sog-web.github.io/docs/api/std/log): std.log — leveled and structured log lines written through a Console you pass in, with human, JSON, and test-capture sinks, plus POSIX syslog.
- [Math](https://sog-web.github.io/docs/api/std/math): std.math — integer and float helpers, plus separate modules for vectors, complex numbers, exact fractions, and big integers.
- [Memory & Allocators](https://sog-web.github.io/docs/api/std/memory): std.mem — how to get heap memory, which allocator to pick, who frees what, plus slice algorithms, byte buffers, and C bridging.
- [Meta & build APIs](https://sog-web.github.io/docs/api/std/meta): std.meta — the typed build graph for build.ara, SemVer versions and ranges, a small flag parser, identifier scanning, and enum decoding by name.
- [Networking](https://sog-web.github.io/docs/api/std/net): std.net — TCP, UDP, and Unix sockets, IP addresses, DNS, TLS, URLs, an HTTP client, and readiness waits for event-driven servers.
- [Operating system capabilities](https://sog-web.github.io/docs/api/std/os): std.os — environment variables, child processes, signals, terminals, dynamic loading, file-descriptor helpers, and a poller for event-driven servers.
- [Platform detection](https://sog-web.github.io/docs/api/std/platform): std.platform — facts about the compile target and the selector that picks the matching platform package.
- [Synchronization](https://sog-web.github.io/docs/api/std/sync): std.sync — atomics, mutexes, read/write locks, condition variables, once, wait groups, semaphores, cells, tasks, futures, channels, and boxed closures.
- [Terminal](https://sog-web.github.io/docs/api/std/term): std.term — declarative ANSI styling and terminal progress reporting with a non-TTY fallback.
- [Text](https://sog-web.github.io/docs/api/std/text): std.text — byte strings, number conversion, owned UTF-8 strings, regular expressions, glob patterns, and formatting.
- [Time](https://sog-web.github.io/docs/api/std/time): std.time — measure elapsed time, work with durations, read and format dates, sleep, and keep tests deterministic with a fake clock.
- [Tooling](https://sog-web.github.io/docs/api/std/tooling): Testing assertions and allocator doubles, benchmarks, heaps and other data structures, compression and archives, object pools, random numbers, the event bus, and the line editor.

#### runtime

- [Runtime](https://sog-web.github.io/docs/api/runtime): The hosted runtime that starts your program and gives it a console, clock, heap, files, threads, and a way to report panics.
- [Async & concurrency](https://sog-web.github.io/docs/api/runtime/async): Run work on other threads and wait for the result with futures, spawn and wait, raw host threads, and task groups.
- [Lifecycle](https://sog-web.github.io/docs/api/runtime/lifecycle): Let a long-running program notice Ctrl+C, SIGTERM, and reload requests and shut down cleanly.
- [Metrics](https://sog-web.github.io/docs/api/runtime/metrics): Count events and track current values with named counters and gauges in a registry you own.
- [Panic & diagnostics](https://sog-web.github.io/docs/api/runtime/panic): What happens when a program must stop at once, how to report it with a message and backtrace, and how to hook into it.
- [Paths](https://sog-web.github.io/docs/api/runtime/paths): Where an application keeps its config, cache, and data, and where the running executable lives.
- [Process: App, console, args, env, exit codes](https://sog-web.github.io/docs/api/runtime/process): How a hosted program starts and talks to its operating system: process.App, printing, command-line arguments, environment variables, exit codes, child processes, and shutdown hooks.
- [Streams](https://sog-web.github.io/docs/api/runtime/streams): Read and write the standard streams through the Reader and Writer interfaces, and read one line at a time.

#### packages

- [Packages](https://sog-web.github.io/docs/api/packages): Optional libraries for the operating system and for databases, separate from std, added through araba.aon.
- [Database clients](https://sog-web.github.io/docs/api/packages/databases): Talk to SQLite, PostgreSQL, and Redis from Ara with the sqlite, pg, and redis packages.
- [Platform packages](https://sog-web.github.io/docs/api/packages/platform): Raw access to the operating system with the posix, linux, macos, and win32 packages.

### Internals

- [Design notes](https://sog-web.github.io/docs/design): Contributor-facing notes on how Ara's compiler, standard library, and release process are designed, grouped by area.
- [Compression and archive layout](https://sog-web.github.io/docs/design/archive-compress): Which compression codecs and archive formats the standard library provides, and which parts are Ara versus vendored C.
- [Exporting C Symbols](https://sog-web.github.io/docs/design/c-export): Design and implementation of export(.c) for exporting Araba functions and variadics to C.
- [C-standard / libc boundary](https://sog-web.github.io/docs/design/c-standard-boundary): Which araba_runtime entry points stay C, which become syscalls/headers, and which platform package owns each (POSIX and Windows).
- [Continuous Integration](https://sog-web.github.io/docs/design/ci): Linux/macOS CI gates for the Araba bootstrap compiler and the release-gate dashboard (OLA-28, OLA-455).
- [Compatibility & Editions](https://sog-web.github.io/docs/design/compatibility): The accepted Ara source, schema, protocol, and ABI compatibility contract, and how each change is signalled.
- [Compile-Time & Optimizer Baseline](https://sog-web.github.io/docs/design/compile-time-baseline): Ara 1.0 required compile-time evaluation and typed-MIR optimization baseline (OLA-474, OLA-462).
- [Compiler Extensibility — Research Plan](https://sog-web.github.io/docs/design/compiler-extensibility): An exploratory program on user-defined compiler effects, a compiler plugin host, user-declared optimizer licenses, and the other extension points Ara's effects, provenance, comptime, and identity machinery make possible — with the guardrails any such system must respect.
- [Crypto backends](https://sog-web.github.io/docs/design/crypto-primitives): Which standard-library crypto primitives are pure Ara and which still call vendored C, with the tests that pin them.
- [Debugging and runtime observability](https://sog-web.github.io/docs/design/debugging): The contract between the compiler, the debug adapter, and the runtime for debugging Ara programs.
- [Documentation Sync Gate](https://sog-web.github.io/docs/design/doc-sync): How language-visible changes are kept in sync with docs — the doc-sync gate, the declaration ledger, and the reviewer checklist (OLA-963).
- [E2E Fixture Consolidation](https://sog-web.github.io/docs/design/e2e-fixture-consolidation): How positive e2e fixtures are merged into multi-assert suites and batched through a positive-run manifest.
- [Fn trait objects](https://sog-web.github.io/docs/design/fn-trait-objects): How type-erased callables work now that tuple packs exist, and what is still not a dyn Fn.
- [Freestanding and Wasm std profile](https://sog-web.github.io/docs/design/freestanding): How to build Ara without a hosted OS, and which parts of std are available there.
- [Inline assembly operands](https://sog-web.github.io/docs/design/inline-asm): GCC-style extended asm syntax for Ara (OLA-429 / OLA-387).
- [Local Resource-View Safety](https://sog-web.github.io/docs/design/local-resource-view-safety): Superseded exploratory note — see RFC 0012 Stage 2 for drop/move-while-view-live.
- [Formatting and Structured Logging (Design)](https://sog-web.github.io/docs/design/logging): One comptime template whose destination selects the sink, reflection-derived rendering, typed log records, and injection-safe sinks.
- [Native Plugins](https://sog-web.github.io/docs/design/native-plugins): Design space for Ara native plugins — shared-library artifacts, typed plugin ABIs, host capability tables, and ergonomic loading.
- [Design decisions](https://sog-web.github.io/docs/design/open-decisions): The language and library design decisions that are settled, and the questions still open, each with the issue that tracks it.
- [Platform packages](https://sog-web.github.io/docs/design/platform-packages): Layout and naming for win32 / macos / linux / posix packages (OLA-116).
- [Code-generation profiles](https://sog-web.github.io/docs/design/profiles): The four build profiles (debug, release-safe, release-fast, release-small) and the axes each one sets.
- [Regular Expressions (Design)](https://sog-web.github.io/docs/design/regexp): std.text.regexp — PCRE2 via direct .h binding; subset-engine option recorded.
- [Registry Trust Model](https://sog-web.github.io/docs/design/registry-trust): The threat model, selection semantics, and trust/operations requirements for Ara registry dependencies — the local content-hash contract plus the remote-registry requirements that must be specified before a public registry launches.
- [Release Gates & Known Limitations](https://sog-web.github.io/docs/design/release-gates): The Ara 1.0 release-gate dashboard and known limitations, linked to the authoritative capability and target matrices.
- [Release Process](https://sog-web.github.io/docs/design/release-process): How Ara release artifacts are built, verified, checksummed, signed, attested, and published immutably.
- [Resource View Escape Analysis](https://sog-web.github.io/docs/design/resource-view-escape): Design and implementation of the local resource-view escape check (A3029).
- [Signals](https://sog-web.github.io/docs/design/signals): How std.os.signal catches POSIX signals safely, what Windows supports, and the design rule that keeps handlers async-signal-safe.
- [Source Location Builtin (`@src`)](https://sog-web.github.io/docs/design/src-location): Compile-time file/line/column via `@src()` for tests and diagnostics.
- [Stdlib Internals & Raw-Pointer Idioms](https://sog-web.github.io/docs/design/stdlib-internals): Implementation patterns behind the standard library's raw pointers and trust claims — why empty collections point at address 1 and other low-level idioms.
- [String Capabilities](https://sog-web.github.io/docs/design/string-capabilities): Status, roadmap, and capabilities for strings, sentinel slices, UTF-8 text, and formatting.
- [Sync & Atomics](https://sog-web.github.io/docs/design/sync-atomics): std.sync / std.atomic — C11 atomics and OS mutexes after thread-backed tasks.
- [Tier-0 C retention](https://sog-web.github.io/docs/design/tier0-c): Pin, audit, bump, and SBOM policy for the C libraries Ara intentionally keeps.
- [Unicode grapheme clusters and terminal width](https://sog-web.github.io/docs/design/unicode-graphemes): How std.text segments user-perceived characters and measures terminal display width.
- [Repository architecture](https://sog-web.github.io/docs/repository-plan): How the Ara compiler repository is laid out, how the compiler phases depend on each other, and what evidence each area needs before it counts as done.

## Tutorial

- [Tutorial](https://sog-web.github.io/tutorial): Build real Ara programs end to end — the code, the ownership decisions, and the trade-offs behind them.

- [A store's KEYS command: ownership, allocation, and sorting](https://sog-web.github.io/tutorial/store-keys): Implement Store.getkeys with an explicit allocator, return a sorted key snapshot, and get the free-once rule right.

## Other

- [Compiler Architecture: Identity, Incrementality, Cost, and Backends](https://sog-web.github.io/blog/compiler-architecture): Ara keys every semantic fact on stable identity, rebuilds around memoized queries instead of lazy loading, owns its proofs in typed MIR — including the compile-time evaluator and the passes that prune constant branches and elide proven bounds checks — separates optimization level from safety policy, runs a fast baseline backend beside LLVM, and bootstraps a self-hosted compiler against the Zig one as the semantic oracle.
- [The Core Language: One Model from Files to Compile Time](https://sog-web.github.io/blog/core-language): Ara builds abstraction, control flow, failure, effects, concurrency, and metaprogramming from one small model: every file is a container, named types are values, generics are functions, sums are tagged unions checked by one exhaustive switch, and a type-erased callable is one type at every arity. What a function may do is an inferred effect set the compiler enforces, tasks are scoped values on an inline, threaded, or evented executor, and compile-time execution is ordinary code run under purity — with reflection intrinsics built to fold and adopted across the library.
- [Introducing Ara: Safety You Can Enforce, Performance You Can Measure](https://sog-web.github.io/blog/introducing-ara): Why we are building Ara — deterministic ownership without lifetime annotations, checked effects that make 'no hidden allocation, I/O, or panic' a compiler fact, and a provenance-aware optimizer that turns the safety proof into faster code.
- [Memory and Ownership: Inferred, Explicit, and Guaranteed](https://sog-web.github.io/blog/memory-and-ownership): Ara infers pointer provenance instead of asking for lifetime parameters — across reconstructed views, heap owners, recursive owning slices, and package boundaries — tracks initialization per field so a resource can move one field at a time, narrows the escape hatch to raw types with runtime-checked containers as the middle ground, makes cleanup affine or linear by declaration, routes every allocation through an explicit allocator with an arena as the everyday default, and carries the resulting proofs into the optimizer.
- [Optimized Observability: Traces, Types, Ownership, and the Heap](https://sog-web.github.io/blog/optimized-observability): Ara's crash traces symbolize optimized and stripped builds through embedded DWARF, the debug adapter steps the desugared forms and reads real composite types, ownership is recorded and read back from a versioned table, allocation sites and a bounded stack walk make a checking allocator possible — that checker now ships as std.mem.safe, and the large-object heap path is measurably 13× faster.
- [Packages and Builds: One Package Model, From Identity to Binary](https://sog-web.github.io/blog/packages-and-builds): Ara's package system separates identity (literal-data .aon files and the araba.aon manifest) from logic (an optional per-package build.ara over a typed, category-safe graph whose generated outputs are importable modules), enforces one version per package, writes and verifies a crash-safe lockfile, publishes exactly what the manifest declares, confines every step with the OS's own sandbox, extends programs with typed native plugins, and derives a signed, inventoried release from one version identity.
- [Ara, Rust, Zig, and C++: The Axes We Optimized For](https://sog-web.github.io/blog/positioning): A fair comparison on the axes that actually differ — the safety model, explicit cost, C and C++ interop, compile-time behavior, and abstraction — rather than a scoreboard.
- [Ara Swallows C — and the Native Surface Beneath It](https://sog-web.github.io/blog/swallowing-c-ergonomics): How Ara treats C as a compiler-supported input — .h-dispatched @import containers configured in build.ara, zero-cost coercions with a one-way boundary, honest layout and ABI at the edge — and how Ara's own primitives retire C shims for Unicode width, TOML, crypto, and atomics, up through the targets it promoted from unsupported, the C it keeps on purpose, generated C ABI shims for C++, and Lua 5.4 built in as the embedded scripting language.
- [Verification Is Part of the Language](https://sog-web.github.io/blog/testing-and-verification): Ara treats tests, codegen proofs, fuzzing, and sanitizers as first-class gates — in-language test blocks, a differential optimizer harness, IR-shape assertions, hermetic end-to-end cases, coverage-guided fuzzing on the pinned toolchain, UBSan over Ara-generated code, dogfood applications in CI, and a release signing path that runs before it is needed.
- [Tooling and Docs: Identity All the Way to the Editor](https://sog-web.github.io/blog/tooling-and-docs): Stable diagnostic codes, identity-based navigation and completion on incomplete buffers, layered editor configuration with exact invalidation, one format template that selects its sink and is verified by the compiler before it runs, typed log records, secrets that stay redacted through every sink, a make executor that runs custom steps and promoted outputs, and a reference manual generated from typed HIR — one model, applied across the whole toolchain.
- [Generated module reference](https://sog-web.github.io/docs/api/generated/packages): Complete compiler-generated module reference for Ara libraries.
- [linux](https://sog-web.github.io/docs/api/generated/packages/linux): Generated API reference for linux.
- [macos](https://sog-web.github.io/docs/api/generated/packages/macos): Generated API reference for macos.
- [macos.cf](https://sog-web.github.io/docs/api/generated/packages/macos/cf): Generated API reference for macos.cf.
- [macos.dispatch](https://sog-web.github.io/docs/api/generated/packages/macos/dispatch): Generated API reference for macos.dispatch.
- [macos.lock](https://sog-web.github.io/docs/api/generated/packages/macos/lock): Generated API reference for macos.lock.
- [macos.mach](https://sog-web.github.io/docs/api/generated/packages/macos/mach): Generated API reference for macos.mach.
- [macos.notify](https://sog-web.github.io/docs/api/generated/packages/macos/notify): Generated API reference for macos.notify.
- [macos.pthread](https://sog-web.github.io/docs/api/generated/packages/macos/pthread): Generated API reference for macos.pthread.
- [macos.sysctl](https://sog-web.github.io/docs/api/generated/packages/macos/sysctl): Generated API reference for macos.sysctl.
- [pg](https://sog-web.github.io/docs/api/generated/packages/pg): Generated API reference for pg.
- [pg.saslprep_profile](https://sog-web.github.io/docs/api/generated/packages/pg/saslprep_profile): Generated API reference for pg.saslprep_profile.
- [posix](https://sog-web.github.io/docs/api/generated/packages/posix): Generated API reference for posix.
- [posix.dl](https://sog-web.github.io/docs/api/generated/packages/posix/dl): Generated API reference for posix.dl.
- [posix.mman](https://sog-web.github.io/docs/api/generated/packages/posix/mman): Generated API reference for posix.mman.
- [posix.socket](https://sog-web.github.io/docs/api/generated/packages/posix/socket): Generated API reference for posix.socket.
- [redis](https://sog-web.github.io/docs/api/generated/packages/redis): Generated API reference for redis.
- [sqlite](https://sog-web.github.io/docs/api/generated/packages/sqlite): Generated API reference for sqlite.
- [win32](https://sog-web.github.io/docs/api/generated/packages/win32): Generated API reference for win32.
- [win32.dl](https://sog-web.github.io/docs/api/generated/packages/win32/dl): Generated API reference for win32.dl.
- [win32.environment](https://sog-web.github.io/docs/api/generated/packages/win32/environment): Generated API reference for win32.environment.
- [win32.file](https://sog-web.github.io/docs/api/generated/packages/win32/file): Generated API reference for win32.file.
- [win32.mem](https://sog-web.github.io/docs/api/generated/packages/win32/mem): Generated API reference for win32.mem.
- [win32.nt](https://sog-web.github.io/docs/api/generated/packages/win32/nt): Generated API reference for win32.nt.
- [win32.process](https://sog-web.github.io/docs/api/generated/packages/win32/process): Generated API reference for win32.process.
- [win32.registry](https://sog-web.github.io/docs/api/generated/packages/win32/registry): Generated API reference for win32.registry.
- [win32.socket](https://sog-web.github.io/docs/api/generated/packages/win32/socket): Generated API reference for win32.socket.
- [win32.sync](https://sog-web.github.io/docs/api/generated/packages/win32/sync): Generated API reference for win32.sync.
- [win32.time](https://sog-web.github.io/docs/api/generated/packages/win32/time): Generated API reference for win32.time.
- [runtime](https://sog-web.github.io/docs/api/generated/runtime): Generated API reference for runtime.
- [runtime.async](https://sog-web.github.io/docs/api/generated/runtime/async): Generated API reference for runtime.async.
- [runtime.async.future](https://sog-web.github.io/docs/api/generated/runtime/async/future): Generated API reference for runtime.async.future.
- [runtime.async.task_group](https://sog-web.github.io/docs/api/generated/runtime/async/task_group): Generated API reference for runtime.async.task_group.
- [runtime.async.thread](https://sog-web.github.io/docs/api/generated/runtime/async/thread): Generated API reference for runtime.async.thread.
- [runtime.lifecycle](https://sog-web.github.io/docs/api/generated/runtime/lifecycle): Generated API reference for runtime.lifecycle.
- [runtime.metrics](https://sog-web.github.io/docs/api/generated/runtime/metrics): Generated API reference for runtime.metrics.
- [runtime.panic](https://sog-web.github.io/docs/api/generated/runtime/panic): Generated API reference for runtime.panic.
- [runtime.paths](https://sog-web.github.io/docs/api/generated/runtime/paths): Generated API reference for runtime.paths.
- [runtime.process](https://sog-web.github.io/docs/api/generated/runtime/process): Generated API reference for runtime.process.
- [runtime.streams](https://sog-web.github.io/docs/api/generated/runtime/streams): Generated API reference for runtime.streams.
- [std](https://sog-web.github.io/docs/api/generated/std): Generated API reference for std.
- [std.atomic](https://sog-web.github.io/docs/api/generated/std/atomic): Generated API reference for std.atomic.
- [std.cli](https://sog-web.github.io/docs/api/generated/std/cli): Generated API reference for std.cli.
- [std.collections](https://sog-web.github.io/docs/api/generated/std/collections): Generated API reference for std.collections.
- [std.collections.array_hash_map](https://sog-web.github.io/docs/api/generated/std/collections/array_hash_map): Generated API reference for std.collections.array_hash_map.
- [std.collections.array_list](https://sog-web.github.io/docs/api/generated/std/collections/array_list): Generated API reference for std.collections.array_list.
- [std.collections.bit_set](https://sog-web.github.io/docs/api/generated/std/collections/bit_set): Generated API reference for std.collections.bit_set.
- [std.collections.bloom_filter](https://sog-web.github.io/docs/api/generated/std/collections/bloom_filter): Generated API reference for std.collections.bloom_filter.
- [std.collections.bstree](https://sog-web.github.io/docs/api/generated/std/collections/bstree): Generated API reference for std.collections.bstree.
- [std.collections.byte_queue](https://sog-web.github.io/docs/api/generated/std/collections/byte_queue): Generated API reference for std.collections.byte_queue.
- [std.collections.cmp](https://sog-web.github.io/docs/api/generated/std/collections/cmp): Generated API reference for std.collections.cmp.
- [std.collections.deque](https://sog-web.github.io/docs/api/generated/std/collections/deque): Generated API reference for std.collections.deque.
- [std.collections.fsm](https://sog-web.github.io/docs/api/generated/std/collections/fsm): Generated API reference for std.collections.fsm.
- [std.collections.hash_map](https://sog-web.github.io/docs/api/generated/std/collections/hash_map): Generated API reference for std.collections.hash_map.
- [std.collections.hash_set](https://sog-web.github.io/docs/api/generated/std/collections/hash_set): Generated API reference for std.collections.hash_set.
- [std.collections.iter](https://sog-web.github.io/docs/api/generated/std/collections/iter): Generated API reference for std.collections.iter.
- [std.collections.linked_list](https://sog-web.github.io/docs/api/generated/std/collections/linked_list): Generated API reference for std.collections.linked_list.
- [std.collections.option](https://sog-web.github.io/docs/api/generated/std/collections/option): Generated API reference for std.collections.option.
- [std.collections.pool](https://sog-web.github.io/docs/api/generated/std/collections/pool): Generated API reference for std.collections.pool.
- [std.collections.priority_queue](https://sog-web.github.io/docs/api/generated/std/collections/priority_queue): Generated API reference for std.collections.priority_queue.
- [std.collections.quadtree](https://sog-web.github.io/docs/api/generated/std/collections/quadtree): Generated API reference for std.collections.quadtree.
- [std.collections.ring_buffer](https://sog-web.github.io/docs/api/generated/std/collections/ring_buffer): Generated API reference for std.collections.ring_buffer.
- [std.collections.slice](https://sog-web.github.io/docs/api/generated/std/collections/slice): Generated API reference for std.collections.slice.
- [std.collections.sorted_set](https://sog-web.github.io/docs/api/generated/std/collections/sorted_set): Generated API reference for std.collections.sorted_set.
- [std.compress](https://sog-web.github.io/docs/api/generated/std/compress): Generated API reference for std.compress.
- [std.compress.archive](https://sog-web.github.io/docs/api/generated/std/compress/archive): Generated API reference for std.compress.archive.
- [std.compress.deflate](https://sog-web.github.io/docs/api/generated/std/compress/deflate): Generated API reference for std.compress.deflate.
- [std.compress.inflate](https://sog-web.github.io/docs/api/generated/std/compress/inflate): Generated API reference for std.compress.inflate.
- [std.compress.tar](https://sog-web.github.io/docs/api/generated/std/compress/tar): Generated API reference for std.compress.tar.
- [std.compress.zip](https://sog-web.github.io/docs/api/generated/std/compress/zip): Generated API reference for std.compress.zip.
- [std.console](https://sog-web.github.io/docs/api/generated/std/console): Generated API reference for std.console.
- [std.crypto](https://sog-web.github.io/docs/api/generated/std/crypto): Generated API reference for std.crypto.
- [std.crypto.curve25519](https://sog-web.github.io/docs/api/generated/std/crypto/curve25519): Generated API reference for std.crypto.curve25519.
- [std.crypto.ecdsa](https://sog-web.github.io/docs/api/generated/std/crypto/ecdsa): Generated API reference for std.crypto.ecdsa.
- [std.crypto.hash](https://sog-web.github.io/docs/api/generated/std/crypto/hash): Generated API reference for std.crypto.hash.
- [std.crypto.random](https://sog-web.github.io/docs/api/generated/std/crypto/random): Generated API reference for std.crypto.random.
- [std.crypto.uuid](https://sog-web.github.io/docs/api/generated/std/crypto/uuid): Generated API reference for std.crypto.uuid.
- [std.crypto.x509](https://sog-web.github.io/docs/api/generated/std/crypto/x509): Generated API reference for std.crypto.x509.
- [std.debug](https://sog-web.github.io/docs/api/generated/std/debug): Generated API reference for std.debug.
- [std.debug_dwarf](https://sog-web.github.io/docs/api/generated/std/debug_dwarf): Generated API reference for std.debug_dwarf.
- [std.debug.elf](https://sog-web.github.io/docs/api/generated/std/debug/elf): Generated API reference for std.debug.elf.
- [std.debug.macho](https://sog-web.github.io/docs/api/generated/std/debug/macho): Generated API reference for std.debug.macho.
- [std.debug.pe](https://sog-web.github.io/docs/api/generated/std/debug/pe): Generated API reference for std.debug.pe.
- [std.encoding](https://sog-web.github.io/docs/api/generated/std/encoding): Generated API reference for std.encoding.
- [std.encoding.aon](https://sog-web.github.io/docs/api/generated/std/encoding/aon): Generated API reference for std.encoding.aon.
- [std.encoding.ascii85](https://sog-web.github.io/docs/api/generated/std/encoding/ascii85): Generated API reference for std.encoding.ascii85.
- [std.encoding.base32](https://sog-web.github.io/docs/api/generated/std/encoding/base32): Generated API reference for std.encoding.base32.
- [std.encoding.base58](https://sog-web.github.io/docs/api/generated/std/encoding/base58): Generated API reference for std.encoding.base58.
- [std.encoding.base64](https://sog-web.github.io/docs/api/generated/std/encoding/base64): Generated API reference for std.encoding.base64.
- [std.encoding.binary](https://sog-web.github.io/docs/api/generated/std/encoding/binary): Generated API reference for std.encoding.binary.
- [std.encoding.cbor](https://sog-web.github.io/docs/api/generated/std/encoding/cbor): Generated API reference for std.encoding.cbor.
- [std.encoding.csv](https://sog-web.github.io/docs/api/generated/std/encoding/csv): Generated API reference for std.encoding.csv.
- [std.encoding.hex](https://sog-web.github.io/docs/api/generated/std/encoding/hex): Generated API reference for std.encoding.hex.
- [std.encoding.html](https://sog-web.github.io/docs/api/generated/std/encoding/html): Generated API reference for std.encoding.html.
- [std.encoding.ini](https://sog-web.github.io/docs/api/generated/std/encoding/ini): Generated API reference for std.encoding.ini.
- [std.encoding.json](https://sog-web.github.io/docs/api/generated/std/encoding/json): Generated API reference for std.encoding.json.
- [std.encoding.leb128](https://sog-web.github.io/docs/api/generated/std/encoding/leb128): Generated API reference for std.encoding.leb128.
- [std.encoding.protobuf](https://sog-web.github.io/docs/api/generated/std/encoding/protobuf): Generated API reference for std.encoding.protobuf.
- [std.encoding.punycode](https://sog-web.github.io/docs/api/generated/std/encoding/punycode): Generated API reference for std.encoding.punycode.
- [std.encoding.toml](https://sog-web.github.io/docs/api/generated/std/encoding/toml): Generated API reference for std.encoding.toml.
- [std.encoding.toml_float](https://sog-web.github.io/docs/api/generated/std/encoding/toml_float): Generated API reference for std.encoding.toml_float.
- [std.encoding.utf](https://sog-web.github.io/docs/api/generated/std/encoding/utf): Generated API reference for std.encoding.utf.
- [std.encoding.xml](https://sog-web.github.io/docs/api/generated/std/encoding/xml): Generated API reference for std.encoding.xml.
- [std.encoding.yaml](https://sog-web.github.io/docs/api/generated/std/encoding/yaml): Generated API reference for std.encoding.yaml.
- [std.eventbus](https://sog-web.github.io/docs/api/generated/std/eventbus): Generated API reference for std.eventbus.
- [std.fs](https://sog-web.github.io/docs/api/generated/std/fs): Generated API reference for std.fs.
- [std.fs.append_log](https://sog-web.github.io/docs/api/generated/std/fs/append_log): Generated API reference for std.fs.append_log.
- [std.fs.path](https://sog-web.github.io/docs/api/generated/std/fs/path): Generated API reference for std.fs.path.
- [std.hash](https://sog-web.github.io/docs/api/generated/std/hash): Generated API reference for std.hash.
- [std.hash.adler32](https://sog-web.github.io/docs/api/generated/std/hash/adler32): Generated API reference for std.hash.adler32.
- [std.hash.crc](https://sog-web.github.io/docs/api/generated/std/hash/crc): Generated API reference for std.hash.crc.
- [std.hash.fnv](https://sog-web.github.io/docs/api/generated/std/hash/fnv): Generated API reference for std.hash.fnv.
- [std.hash.murmur](https://sog-web.github.io/docs/api/generated/std/hash/murmur): Generated API reference for std.hash.murmur.
- [std.hash.siphash](https://sog-web.github.io/docs/api/generated/std/hash/siphash): Generated API reference for std.hash.siphash.
- [std.hash.wyhash](https://sog-web.github.io/docs/api/generated/std/hash/wyhash): Generated API reference for std.hash.wyhash.
- [std.hash.xxhash](https://sog-web.github.io/docs/api/generated/std/hash/xxhash): Generated API reference for std.hash.xxhash.
- [std.io](https://sog-web.github.io/docs/api/generated/std/io): Generated API reference for std.io.
- [std.io.bufio](https://sog-web.github.io/docs/api/generated/std/io/bufio): Generated API reference for std.io.bufio.
- [std.io.printf](https://sog-web.github.io/docs/api/generated/std/io/printf): Generated API reference for std.io.printf.
- [std.io.stdio_raw](https://sog-web.github.io/docs/api/generated/std/io/stdio_raw): Generated API reference for std.io.stdio_raw.
- [std.log](https://sog-web.github.io/docs/api/generated/std/log): Generated API reference for std.log.
- [std.log.syslog](https://sog-web.github.io/docs/api/generated/std/log/syslog): Generated API reference for std.log.syslog.
- [std.lua](https://sog-web.github.io/docs/api/generated/std/lua): Generated API reference for std.lua.
- [std.math](https://sog-web.github.io/docs/api/generated/std/math): Generated API reference for std.math.
- [std.math.big](https://sog-web.github.io/docs/api/generated/std/math/big): Generated API reference for std.math.big.
- [std.math.complex](https://sog-web.github.io/docs/api/generated/std/math/complex): Generated API reference for std.math.complex.
- [std.math.decimal](https://sog-web.github.io/docs/api/generated/std/math/decimal): Generated API reference for std.math.decimal.
- [std.math.fractions](https://sog-web.github.io/docs/api/generated/std/math/fractions): Generated API reference for std.math.fractions.
- [std.math.simd](https://sog-web.github.io/docs/api/generated/std/math/simd): Generated API reference for std.math.simd.
- [std.math.stats](https://sog-web.github.io/docs/api/generated/std/math/stats): Generated API reference for std.math.stats.
- [std.math.vec](https://sog-web.github.io/docs/api/generated/std/math/vec): Generated API reference for std.math.vec.
- [std.mem](https://sog-web.github.io/docs/api/generated/std/mem): Generated API reference for std.mem.
- [std.mem.alloc](https://sog-web.github.io/docs/api/generated/std/mem/alloc): Generated API reference for std.mem.alloc.
- [std.mem.alloc_api](https://sog-web.github.io/docs/api/generated/std/mem/alloc_api): Generated API reference for std.mem.alloc_api.
- [std.mem.arena](https://sog-web.github.io/docs/api/generated/std/mem/arena): Generated API reference for std.mem.arena.
- [std.mem.brk](https://sog-web.github.io/docs/api/generated/std/mem/brk): Generated API reference for std.mem.brk.
- [std.mem.buffer_first](https://sog-web.github.io/docs/api/generated/std/mem/buffer_first): Generated API reference for std.mem.buffer_first.
- [std.mem.bytes](https://sog-web.github.io/docs/api/generated/std/mem/bytes): Generated API reference for std.mem.bytes.
- [std.mem.c](https://sog-web.github.io/docs/api/generated/std/mem/c): Generated API reference for std.mem.c.
- [std.mem.c_allocator](https://sog-web.github.io/docs/api/generated/std/mem/c_allocator): Generated API reference for std.mem.c_allocator.
- [std.mem.counting](https://sog-web.github.io/docs/api/generated/std/mem/counting): Generated API reference for std.mem.counting.
- [std.mem.cstr](https://sog-web.github.io/docs/api/generated/std/mem/cstr): Generated API reference for std.mem.cstr.
- [std.mem.endian](https://sog-web.github.io/docs/api/generated/std/mem/endian): Generated API reference for std.mem.endian.
- [std.mem.handle_pool](https://sog-web.github.io/docs/api/generated/std/mem/handle_pool): Generated API reference for std.mem.handle_pool.
- [std.mem.heap](https://sog-web.github.io/docs/api/generated/std/mem/heap): Generated API reference for std.mem.heap.
- [std.mem.large_cache](https://sog-web.github.io/docs/api/generated/std/mem/large_cache): Generated API reference for std.mem.large_cache.
- [std.mem.page](https://sog-web.github.io/docs/api/generated/std/mem/page): Generated API reference for std.mem.page.
- [std.mem.page_posix](https://sog-web.github.io/docs/api/generated/std/mem/page_posix): Generated API reference for std.mem.page_posix.
- [std.mem.page_static](https://sog-web.github.io/docs/api/generated/std/mem/page_static): Generated API reference for std.mem.page_static.
- [std.mem.page_win32](https://sog-web.github.io/docs/api/generated/std/mem/page_win32): Generated API reference for std.mem.page_win32.
- [std.mem.pool](https://sog-web.github.io/docs/api/generated/std/mem/pool): Generated API reference for std.mem.pool.
- [std.mem.safe](https://sog-web.github.io/docs/api/generated/std/mem/safe): Generated API reference for std.mem.safe.
- [std.mem.slab](https://sog-web.github.io/docs/api/generated/std/mem/slab): Generated API reference for std.mem.slab.
- [std.mem.smp](https://sog-web.github.io/docs/api/generated/std/mem/smp): Generated API reference for std.mem.smp.
- [std.mem.trace](https://sog-web.github.io/docs/api/generated/std/mem/trace): Generated API reference for std.mem.trace.
- [std.meta](https://sog-web.github.io/docs/api/generated/std/meta): Generated API reference for std.meta.
- [std.meta.build](https://sog-web.github.io/docs/api/generated/std/meta/build): Generated API reference for std.meta.build.
- [std.meta.enums](https://sog-web.github.io/docs/api/generated/std/meta/enums): Generated API reference for std.meta.enums.
- [std.meta.flag](https://sog-web.github.io/docs/api/generated/std/meta/flag): Generated API reference for std.meta.flag.
- [std.meta.lex](https://sog-web.github.io/docs/api/generated/std/meta/lex): Generated API reference for std.meta.lex.
- [std.meta.semver](https://sog-web.github.io/docs/api/generated/std/meta/semver): Generated API reference for std.meta.semver.
- [std.net](https://sog-web.github.io/docs/api/generated/std/net): Generated API reference for std.net.
- [std.net.dns](https://sog-web.github.io/docs/api/generated/std/net/dns): Generated API reference for std.net.dns.
- [std.net.evented](https://sog-web.github.io/docs/api/generated/std/net/evented): Generated API reference for std.net.evented.
- [std.net.ftp](https://sog-web.github.io/docs/api/generated/std/net/ftp): Generated API reference for std.net.ftp.
- [std.net.http](https://sog-web.github.io/docs/api/generated/std/net/http): Generated API reference for std.net.http.
- [std.net.http2](https://sog-web.github.io/docs/api/generated/std/net/http2): Generated API reference for std.net.http2.
- [std.net.ip](https://sog-web.github.io/docs/api/generated/std/net/ip): Generated API reference for std.net.ip.
- [std.net.jsonrpc](https://sog-web.github.io/docs/api/generated/std/net/jsonrpc): Generated API reference for std.net.jsonrpc.
- [std.net.multipart](https://sog-web.github.io/docs/api/generated/std/net/multipart): Generated API reference for std.net.multipart.
- [std.net.smtp](https://sog-web.github.io/docs/api/generated/std/net/smtp): Generated API reference for std.net.smtp.
- [std.net.socket](https://sog-web.github.io/docs/api/generated/std/net/socket): Generated API reference for std.net.socket.
- [std.net.socks](https://sog-web.github.io/docs/api/generated/std/net/socks): Generated API reference for std.net.socks.
- [std.net.sse](https://sog-web.github.io/docs/api/generated/std/net/sse): Generated API reference for std.net.sse.
- [std.net.tls](https://sog-web.github.io/docs/api/generated/std/net/tls): Generated API reference for std.net.tls.
- [std.net.url](https://sog-web.github.io/docs/api/generated/std/net/url): Generated API reference for std.net.url.
- [std.net.websocket](https://sog-web.github.io/docs/api/generated/std/net/websocket): Generated API reference for std.net.websocket.
- [std.os](https://sog-web.github.io/docs/api/generated/std/os): Generated API reference for std.os.
- [std.os.dl](https://sog-web.github.io/docs/api/generated/std/os/dl): Generated API reference for std.os.dl.
- [std.os.environment](https://sog-web.github.io/docs/api/generated/std/os/environment): Generated API reference for std.os.environment.
- [std.os.fd](https://sog-web.github.io/docs/api/generated/std/os/fd): Generated API reference for std.os.fd.
- [std.os.poller](https://sog-web.github.io/docs/api/generated/std/os/poller): Generated API reference for std.os.poller.
- [std.os.process_spawn](https://sog-web.github.io/docs/api/generated/std/os/process_spawn): Generated API reference for std.os.process_spawn.
- [std.os.signal](https://sog-web.github.io/docs/api/generated/std/os/signal): Generated API reference for std.os.signal.
- [std.os.tty](https://sog-web.github.io/docs/api/generated/std/os/tty): Generated API reference for std.os.tty.
- [std.platform](https://sog-web.github.io/docs/api/generated/std/platform): Generated API reference for std.platform.
- [std.process](https://sog-web.github.io/docs/api/generated/std/process): Generated API reference for std.process.
- [std.rand](https://sog-web.github.io/docs/api/generated/std/rand): Generated API reference for std.rand.
- [std.rand.xoshiro](https://sog-web.github.io/docs/api/generated/std/rand/xoshiro): Generated API reference for std.rand.xoshiro.
- [std.readline](https://sog-web.github.io/docs/api/generated/std/readline): Generated API reference for std.readline.
- [std.sync](https://sog-web.github.io/docs/api/generated/std/sync): Generated API reference for std.sync.
- [std.sync.atomic](https://sog-web.github.io/docs/api/generated/std/sync/atomic): Generated API reference for std.sync.atomic.
- [std.sync.cell](https://sog-web.github.io/docs/api/generated/std/sync/cell): Generated API reference for std.sync.cell.
- [std.sync.closure](https://sog-web.github.io/docs/api/generated/std/sync/closure): Generated API reference for std.sync.closure.
- [std.sync.concurrency](https://sog-web.github.io/docs/api/generated/std/sync/concurrency): Generated API reference for std.sync.concurrency.
- [std.sync.epoch](https://sog-web.github.io/docs/api/generated/std/sync/epoch): Generated API reference for std.sync.epoch.
- [std.sync.hazard](https://sog-web.github.io/docs/api/generated/std/sync/hazard): Generated API reference for std.sync.hazard.
- [std.term](https://sog-web.github.io/docs/api/generated/std/term): Generated API reference for std.term.
- [std.testing](https://sog-web.github.io/docs/api/generated/std/testing): Generated API reference for std.testing.
- [std.testing.bench](https://sog-web.github.io/docs/api/generated/std/testing/bench): Generated API reference for std.testing.bench.
- [std.text](https://sog-web.github.io/docs/api/generated/std/text): Generated API reference for std.text.
- [std.text.fmt](https://sog-web.github.io/docs/api/generated/std/text/fmt): Generated API reference for std.text.fmt.
- [std.text.glob](https://sog-web.github.io/docs/api/generated/std/text/glob): Generated API reference for std.text.glob.
- [std.text.mime](https://sog-web.github.io/docs/api/generated/std/text/mime): Generated API reference for std.text.mime.
- [std.text.regexp](https://sog-web.github.io/docs/api/generated/std/text/regexp): Generated API reference for std.text.regexp.
- [std.text.render](https://sog-web.github.io/docs/api/generated/std/text/render): Generated API reference for std.text.render.
- [std.text.secret](https://sog-web.github.io/docs/api/generated/std/text/secret): Generated API reference for std.text.secret.
- [std.text.str](https://sog-web.github.io/docs/api/generated/std/text/str): Generated API reference for std.text.str.
- [std.text.strconv](https://sog-web.github.io/docs/api/generated/std/text/strconv): Generated API reference for std.text.strconv.
- [std.text.string](https://sog-web.github.io/docs/api/generated/std/text/string): Generated API reference for std.text.string.
- [std.text.template](https://sog-web.github.io/docs/api/generated/std/text/template): Generated API reference for std.text.template.
- [std.text.unicode](https://sog-web.github.io/docs/api/generated/std/text/unicode): Generated API reference for std.text.unicode.
- [std.text.unicode_grapheme_data](https://sog-web.github.io/docs/api/generated/std/text/unicode_grapheme_data): Generated API reference for std.text.unicode_grapheme_data.
- [std.text.unicode_normalize_data](https://sog-web.github.io/docs/api/generated/std/text/unicode_normalize_data): Generated API reference for std.text.unicode_normalize_data.
- [std.text.unicode_width_data](https://sog-web.github.io/docs/api/generated/std/text/unicode_width_data): Generated API reference for std.text.unicode_width_data.
- [std.time](https://sog-web.github.io/docs/api/generated/std/time): Generated API reference for std.time.
- [std.time.clock](https://sog-web.github.io/docs/api/generated/std/time/clock): Generated API reference for std.time.clock.
- [std.time.epoch](https://sog-web.github.io/docs/api/generated/std/time/epoch): Generated API reference for std.time.epoch.
- [std.time.ratelimit](https://sog-web.github.io/docs/api/generated/std/time/ratelimit): Generated API reference for std.time.ratelimit.
- [std.time.stopwatch](https://sog-web.github.io/docs/api/generated/std/time/stopwatch): Generated API reference for std.time.stopwatch.
- [std.time.timer](https://sog-web.github.io/docs/api/generated/std/time/timer): Generated API reference for std.time.timer.
- [std.time.tzdata](https://sog-web.github.io/docs/api/generated/std/time/tzdata): Generated API reference for std.time.tzdata.
- [Control flow](https://sog-web.github.io/docs/guide/basics-control-flow): Choose between paths with if, repeat work with while, loop, and for, and produce a value from a block with a label.
- [Functions](https://sog-web.github.io/docs/guide/basics-functions): Declare and call functions, return a value on every path, use default arguments, and write small closures that capture what they need.
- [Exporting to C](https://sog-web.github.io/docs/guide/c-interop-exporting): Make Ara functions callable from C with export(.c), take variable arguments, pass Ara functions to C as callbacks, and generate a C header.
- [C types, layout and ABI](https://sog-web.github.io/docs/guide/c-interop-layout): How C scalars and structs are laid out in memory, how aggregates are passed by value under a target's calling convention, and how headers resolve when you cross compile.
- [@(c_handle)](https://sog-web.github.io/docs/language-reference/attributes/c-handle): Turn a struct that wraps a C handle into a resource whose C destructor runs automatically.
- [@effects(...)](https://sog-web.github.io/docs/language-reference/attributes/effects): State what a function is allowed to do, and have the compiler check it.
- [@(may_reallocate)](https://sog-web.github.io/docs/language-reference/attributes/may-reallocate): Declare that a function can invalidate live views into the storage it changes.
- [@(plugin_export)](https://sog-web.github.io/docs/language-reference/attributes/plugin-export): Generate a versioned native-plugin descriptor from an interface and its single implementation.
- [@(resource) / @(discardable)](https://sog-web.github.io/docs/language-reference/attributes/resource): Make a type move-only without writing cleanup code, and allow its results to be ignored.
- [@(resource_interior_escape)](https://sog-web.github.io/docs/language-reference/attributes/resource-interior-escape): Silence the interior-view warning on a function whose API deliberately hands out a view tied to its resource.
- [@(secret)](https://sog-web.github.io/docs/language-reference/attributes/secret): Mark a type or a field so it prints as [redacted] in formatting, logs, and panics.
- [@(stable_address)](https://sog-web.github.io/docs/language-reference/attributes/stable-address): Declare that a type's storage keeps its address when the owner moves.
- [@atomicRmw / @atomicLoad / @atomicStore / @cmpxchgStrong / @cmpxchgWeak / @fence](https://sog-web.github.io/docs/language-reference/builtins/atomicrmw): Raw atomic memory operations with an explicit memory ordering.
- [@branchHint](https://sog-web.github.io/docs/language-reference/builtins/branchhint): Mark a function or branch path as likely, unlikely, cold, or unpredictable.
- [@clz / @ctz / @popCount / @bitReverse / @byteSwap](https://sog-web.github.io/docs/language-reference/builtins/clz): Count and rearrange the bits of an integer.
- [@compileError / @compileLog / @embedFile](https://sog-web.github.io/docs/language-reference/builtins/compileerror): Fail the build with your own message, print values at compile time, or embed a file's bytes.
- [@comptimeBudget](https://sog-web.github.io/docs/language-reference/builtins/comptimebudget): Raise the resource budgets of one compile-time evaluation — more instructions, deeper recursion, more calls — without editing the compiler.
- [@forget / @init](https://sog-web.github.io/docs/language-reference/builtins/forget): Take a value out of cleanup tracking, and store into memory that holds no live value.
- [@import](https://sog-web.github.io/docs/language-reference/builtins/import): Bring a module or a C header into scope by a literal name.
- [@intCast / @truncate / @saturate / @bitCast / @as](https://sog-web.github.io/docs/language-reference/builtins/intcast): Convert between number types, naming what happens to a value that does not fit.
- [@memset / @memcpy / @memmove](https://sog-web.github.io/docs/language-reference/builtins/memset): Fill or copy bytes in bulk, over slices or over a pointer and a length.
- [@prefetch](https://sog-web.github.io/docs/language-reference/builtins/prefetch): Cache prefetch hint — ask the hardware to bring a cache line in early, without dereferencing it.
- [@ptrAdd / @ptrSlice](https://sog-web.github.io/docs/language-reference/builtins/ptradd): Move a raw pointer by elements, or view raw memory as a slice.
- [@ptrCast / @ptrFromInt / @intFromPtr / @alignCast](https://sog-web.github.io/docs/language-reference/builtins/ptrcast): Reinterpret a pointer, turn it into an address and back, or assert its alignment.
- [@returnAddress / @frameAddress / @wasmMemoryGrow](https://sog-web.github.io/docs/language-reference/builtins/returnaddress): Platform primitives for stack inspection and WebAssembly memory.
- [@sizeOf / @alignOf / @offsetOf / @typeName / @typeInfo](https://sog-web.github.io/docs/language-reference/builtins/sizeof): Ask the compiler about a type at compile time.
- [@src](https://sog-web.github.io/docs/language-reference/builtins/src): Capture the file path, line, and column of a source location at compile time.
- [@tagName / @activeTag / @payload / @enumFromInt](https://sog-web.github.io/docs/language-reference/builtins/tagname): Read the active case of an enum or tagged union, and build an enum from its tag.
- [@This](https://sog-web.github.io/docs/language-reference/builtins/this): Name the innermost enclosing container type.
- [@TypeOf / @field](https://sog-web.github.io/docs/language-reference/builtins/typeof): Get the type of an expression, and read a struct field by a compile-time name.
- [@vaStart / @vaArg / @vaCopy / @vaEnd](https://sog-web.github.io/docs/language-reference/builtins/vaarg): Read the extra arguments of a C variadic function.
- [@validateTemplate / @renderStaticTemplate / @captureTemplate / @formatPlan](https://sog-web.github.io/docs/language-reference/builtins/validatetemplate): Check and prepare format templates at compile time.
- [@volatileLoad / @volatileStore](https://sog-web.github.io/docs/language-reference/builtins/volatile): Volatile memory access for MMIO and device registers — never elided, never reordered with other volatile accesses.
- [and / or](https://sog-web.github.io/docs/language-reference/keywords/and): Combine two bool conditions, evaluating the right side only when it is needed.
- [as](https://sog-web.github.io/docs/language-reference/keywords/as): Convert a value to another type when nothing can be lost.
- [asm](https://sog-web.github.io/docs/language-reference/keywords/asm): Embed machine instructions in a function, inside a trust block.
- [break / continue](https://sog-web.github.io/docs/language-reference/keywords/break): Leave a loop or a labeled block early, skip to the next pass, and hand a value out of a labeled block.
- [comptime](https://sog-web.github.io/docs/language-reference/keywords/comptime): Run code, pick branches, and unroll loops while the program is built.
- [const / var](https://sog-web.github.io/docs/language-reference/keywords/const): Bind a name to a value that cannot change (const) or can change (var).
- [defer / errdefer](https://sog-web.github.io/docs/language-reference/keywords/defer): Schedule a cleanup expression to run when the enclosing scope exits.
- [drop / drop fn](https://sog-web.github.io/docs/language-reference/keywords/drop): Run a value's cleanup now with drop, or declare the cleanup a type runs with drop fn.
- [dyn](https://sog-web.github.io/docs/language-reference/keywords/dyn): Opt into explicit runtime erasure through an interface fat pointer.
- [enum](https://sog-web.github.io/docs/language-reference/keywords/enum): Declare a type whose values are one of a fixed list of named cases.
- [error](https://sog-web.github.io/docs/language-reference/keywords/error): Declare a named set of failure cases, and combine sets from other sets.
- [extend](https://sog-web.github.io/docs/language-reference/keywords/extend): Add methods to an existing type, or to every type that satisfies a contract.
- [extern](https://sog-web.github.io/docs/language-reference/keywords/extern): Declare a struct with guaranteed C-ABI field layout.
- [fn](https://sog-web.github.io/docs/language-reference/keywords/fn): Declare a function, a method, or a compile-time type factory.
- [for](https://sog-web.github.io/docs/language-reference/keywords/for): Visit every item of a range, array, slice, or iterator.
- [forget](https://sog-web.github.io/docs/language-reference/keywords/forget): Take a value out of the compiler's cleanup tracking, so its drop never runs.
- [guard](https://sog-web.github.io/docs/language-reference/keywords/guard): Check a condition and leave the current scope early if it fails.
- [if / else](https://sog-web.github.io/docs/language-reference/keywords/if): Run code only when a condition holds, or unwrap an optional or error union.
- [impl](https://sog-web.github.io/docs/language-reference/keywords/impl): Declare that a type satisfies a trait or interface, and supply its methods.
- [interface / dyn](https://sog-web.github.io/docs/language-reference/keywords/interface): Declare a contract that is dispatched at run time, and write the erasure explicitly with dyn.
- [linear](https://sog-web.github.io/docs/language-reference/keywords/linear): Declare a type whose values must be consumed exactly once and can never be silently dropped.
- [true / false / null](https://sog-web.github.io/docs/language-reference/keywords/literals): The boolean literals and the absent value of an optional.
- [loop](https://sog-web.github.io/docs/language-reference/keywords/loop): Repeat a block until a break, and optionally hand a value out of the loop.
- [move / mut](https://sog-web.github.io/docs/language-reference/keywords/move): Hand over ownership with move, or lend a value for writing with mut.
- [open](https://sog-web.github.io/docs/language-reference/keywords/open): Allow a struct to be inherited from by derived structs.
- [orelse](https://sog-web.github.io/docs/language-reference/keywords/orelse): Use a fallback when an optional is null.
- [packed](https://sog-web.github.io/docs/language-reference/keywords/packed): Byte-packed struct layout with alignment 1 and no interior or tail padding.
- [private](https://sog-web.github.io/docs/language-reference/keywords/private): Restrict a declaration to its owning module.
- [pub / private](https://sog-web.github.io/docs/language-reference/keywords/pub): Control which declarations other modules can see.
- [refine](https://sog-web.github.io/docs/language-reference/keywords/refine): Declare a named type that is a base type plus a validated condition, built through a fallible constructor.
- [return](https://sog-web.github.io/docs/language-reference/keywords/return): Leave the current function, giving back a value if the function has one.
- [select](https://sog-web.github.io/docs/language-reference/keywords/select): Wait on several queue, send, or future operations and run the arm of whichever is ready first.
- [struct](https://sog-web.github.io/docs/language-reference/keywords/struct): Declare a record type, choose its memory layout, and compose it from base structs.
- [switch](https://sog-web.github.io/docs/language-reference/keywords/switch): Choose a branch by matching a value against patterns, and require that every case is covered.
- [test](https://sog-web.github.io/docs/language-reference/keywords/test): Declare a named test next to the code it checks, and run it with araba test.
- [trait](https://sog-web.github.io/docs/language-reference/keywords/trait): Declare a compile-time contract that generic functions can require of a type.
- [trust / unchecked](https://sog-web.github.io/docs/language-reference/keywords/trust): Take responsibility for code the compiler cannot prove safe, and opt a pointer out of provenance checks.
- [try / catch](https://sog-web.github.io/docs/language-reference/keywords/try): Forward an error to your caller with try, or handle it on the spot with catch.
- [type](https://sog-web.github.io/docs/language-reference/keywords/type): The type of types. Use it for compile-time parameters, inline binders, and bound sets.
- [unchecked](https://sog-web.github.io/docs/language-reference/keywords/unchecked): Explicit keyword reserved for unchecked low-level operations.
- [union](https://sog-web.github.io/docs/language-reference/keywords/union): Declare a type whose value is one of several cases, each with its own payload.
- [virtual / override / final](https://sog-web.github.io/docs/language-reference/keywords/virtual): Declare methods that a derived struct can replace, and call them through a base pointer.
- [where](https://sog-web.github.io/docs/language-reference/keywords/where): Attach a condition to a parameter or a type, checked at the call or at construction.
- [while](https://sog-web.github.io/docs/language-reference/keywords/while): Repeat a block while a condition holds, or while an iterator keeps producing values.
- [Arrays](https://sog-web.github.io/docs/language-reference/types/arrays): Fixed-length sequences whose length is part of the type.
- [bool](https://sog-web.github.io/docs/language-reference/types/bool): The true/false type produced by comparisons and consumed by conditions.
- [E!T error unions](https://sog-web.github.io/docs/language-reference/types/error-unions): A value that is either a result of type T or an error from a named error set.
- [Floats](https://sog-web.github.io/docs/language-reference/types/floats): IEEE floating-point types f16, f32, f64, and f128, and how their literals and operators behave.
- [Function types](https://sog-web.github.io/docs/language-reference/types/functions): The type of a function value, including parameter passing modes.
- [Integers](https://sog-web.github.io/docs/language-reference/types/integers): Signed and unsigned whole-number types at any bit width, their literals, overflow rules, and conversions.
- [?T optionals](https://sog-web.github.io/docs/language-reference/types/optionals): A value that is either present or null, and the forms that unwrap it.
- [Pointers](https://sog-web.github.io/docs/language-reference/types/pointers): Checked single-item pointers, raw many-item pointers, C pointers, and the opaque pointer.
- [Slices](https://sog-web.github.io/docs/language-reference/types/slices): A pointer plus a length, including sentinel slices, and how to take a slice of an array.
- [Strings](https://sog-web.github.io/docs/language-reference/types/strings): How a string literal gets its type, and how text, bytes, and C strings differ.
- [Tuples](https://sog-web.github.io/docs/language-reference/types/tuples): Fixed groups of values of different types, and multi-value returns.
- [void / noreturn / anyopaque](https://sog-web.github.io/docs/language-reference/types/void): The empty result type, the never-returns type, and the opaque pointee used for foreign handles.

## RSS Feeds

- [Ara — Blog](https://sog-web.github.io/blog/rss.xml)
