# Architecture

## Pipeline

```text
source (.kal) → lexer → parser → interpreter (tree-walk) → stdout / errors
                  ↑         ↑              ↑
             src/lexer.rs src/parser.rs  src/interpreter.rs
                          src/error.rs   src/main.rs (CLI)
```

- **Lexer** (`src/lexer.rs`, ~488 lines): tokens — keywords, numbers (f64), strings (with `${...}` interpolation), comments (`//`, `.// //.`) stripped here.
- **Parser** (`src/parser.rs`, ~1373 lines): AST + precedence-climbing parser, desugaring (interpolation → `+` concat), validation (bad type names, `declare` placement, `break`/`continue`/`return` misuse).
- **Interpreter** (`src/interpreter.rs`, ~3525 lines, 38 unit tests): tree-walk runtime — scopes, typed variable slots, functions (`arg`/`args`), modules (cached, depth-first load), builtins (`con`/`math`/`str`/`arr`/`time`/`file`), `try/catch/throw`.
- **Errors** (`src/error.rs`, ~36 lines): `RuntimeFault::{Fatal, Throw}` — `Fatal` aborts with `Runtime error: ...`; `Throw` carries a `Value::Error{error_type, message}` the nearest enclosing `try` can catch.
- **CLI** (`src/main.rs`, ~410 lines): `run` / `check` / `fmt` / `test` / `repl`, `kal.toml` resolution, `--debug-tokens` / `--debug-ast`.

## Project layout

```text
src/lexer.rs         tokens (keywords, numbers, strings, comments)
src/parser.rs        AST + parser (precedence, desugar, validation)
src/interpreter.rs   tree-walk runtime (modules, builtins, 38 unit tests)
src/error.rs         RuntimeFault: fatal vs catchable errors
src/main.rs          CLI: run/check/fmt/test/repl
tests/               golden scripts (*.kal vs *.expected)
SPEC.md              normative language reference
kal.toml             project file (name, version, main)
sample.kal           demo script
```

## Error model

Catchable (typed, via `try/catch`): `IndexError`, `DivZero`, `TypeError`, `ValueError`, `NameError`, `IOError`, custom `throw(T, msg)` types. `catch (Error)` matches any type; `var.err` is `{type, message}` per handler.

Fatal (uncatchable): parse errors, `Module error`s (cycles, duplicate stems, bad stems, missing files), call depth > 64, `while` > 1M iterations, `break`/`continue`/`return` misuse.

## Dependencies (new in the scripting expansion)

`Cargo.toml` is no longer dependency-free: `serde_json` (JSON),
`ureq` (blocking HTTP, 30s timeout), `rusqlite/bundled` (SQLite,
needs a C compiler at build time), `rfd` (native dialogs),
`eframe`/`egui` (GUI event loop + widgets, ~200 crates).

## GUI runtime notes

- Widget state is a plain registry on `ModuleRuntime` (`Value::Gui{kind,id}` handles); declaration/attach/position/events never touch the display.
- `Run` moves the runtime into an eframe app through shared ownership and syncs the tables back after. Handlers run on the UI thread against a clone of the ambient scope (module-call semantics: locals call-local, globals live).
- Constraints: eframe/winit needs the **main thread** (the `Run` unit test therefore spawns a child process); `KALVITA_GUI_TEST_FRAMES=N` auto-closes after N frames for smoke tests; v1 renders one draggable `egui::Window` per Kal window inside a single native window (true multi-viewport is follow-up).

## Limits & gotchas

- Call depth 64; `while` 1M iterations — both fatal by design (recursion/loop guards).
- Array builtins return new arrays (`var.xs = arr.Push(var.xs, 4)`).
- `file` values are lazy paths — missing files surface at `Read`/`Write`, not at `selectFile`.
- `fmt` is brace-depth re-indentation, not a full pretty-printer; it validates before writing.
- REPL continuation is brace-balance based; strings/comments are handled heuristically.
