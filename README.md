# code-style-MD-files

A collection of MD files for different languages that makes LLMs able to have a decent, readable and maintainable code style. I will keep improving it every time I find something outrageous in my generated code.

## How to use

Pick the file matching your project's language, drop it into the project (e.g. as `STYLE.md` or in `doc/style.md`), and tell your LLM to follow it. Each file ports the same language-agnostic style to that language's own abstractions, with examples. Every file states the most recent stable language version it targets in a `**Target language version:**` line near the top.

The shared rules every file enforces:

1. **Documentation** — native doc convention on every file/type/function, inline comments only for *why*, no stale docs.
2. **Decomposition and naming** — small single-responsibility helpers, minimal public API, intention-revealing names, max two nesting levels.
3. **Functional style** — immutable values and declarative collection transforms when they express intent; plain loops when clearer.
4. **Branching** — exhaustive match/switch/dispatch, no silent wildcards, explicit rejection of unknown values at boundaries.
5. **Finite states and data boundaries** — closed sets as enums/sealed types/unions, parse+validate at the boundary, invalid states unrepresentable.
6. **Object-oriented style: composition over inheritance** — the modern trait-like style: compose small units (traits, mixins, protocols, type classes, strategy objects) instead of deep inheritance. When OOP is used, the patterns applied are listed in the file's header comment.

## Languages

| File | Language |
| --- | --- |
| [python.md](python.md) | Python |
| [typescript.md](typescript.md) | TypeScript |
| [javascript.md](javascript.md) | JavaScript |
| [rust.md](rust.md) | Rust |
| [go.md](go.md) | Go |
| [java.md](java.md) | Java |
| [csharp.md](csharp.md) | C# |
| [cpp.md](cpp.md) | C++ |
| [c.md](c.md) | C |
| [kotlin.md](kotlin.md) | Kotlin |
| [swift.md](swift.md) | Swift |
| [ruby.md](ruby.md) | Ruby |
| [php.md](php.md) | PHP |
| [dart.md](dart.md) | Dart |
| [scala.md](scala.md) | Scala |
| [haskell.md](haskell.md) | Haskell |
| [elixir.md](elixir.md) | Elixir |
| [lua.md](lua.md) | Lua |
| [ocaml.md](ocaml.md) | OCaml |
| [tcl.md](tcl.md) | Tcl |
| [bash.md](bash.md) | Bash |
| [julia.md](julia.md) | Julia |
| [zig.md](zig.md) | Zig |
