# CLI Reference

Source: `src/main.rs`. After `cargo install --path .`, replace `cargo run --` with `kalvita`.

```text
kalvita — a small array-first scripting language

Usage:
  kalvita [run] <file.kal> [--debug-tokens] [--debug-ast]
  kalvita run [file.kal]      run a script (kal.toml main, else sample.kal)
  kalvita check <file.kal>    parse only, report errors
  kalvita fmt <file.kal> [--write]  print (or rewrite) formatted source
  kalvita test [dir]          run golden tests (default: tests/)
  kalvita repl                interactive session
  kalvita <script> [args...]  run a kal.toml [scripts] shortcut
```

## run

```sh
cargo run -- run sample.kal
cargo run -- file.kal              # shorthand, same as run
cargo run --                      # uses kal.toml main, else sample.kal
```

- Runs the file through lexer → parser → interpreter.
- Debug flags (work with both `run` forms):
  - `--debug-tokens` — print token stream before running
  - `--debug-ast` — print parsed AST before running
- Errors: `Parse error in '<file>': ...`, `Module error ...`, or `Runtime error: ...` (exit 1).

## check

```sh
cargo run -- check file.kal
```

Parse only. Prints `<file>: OK` or a parse error (exit 1).

## fmt

```sh
cargo run -- fmt file.kal           # print formatted source to stdout
cargo run -- fmt file.kal --write   # rewrite file in place
```

- Line-based formatter: re-indents by brace depth (string- and comment-aware), trims trailing whitespace.
- Validates by parsing first — broken code is never reformatted silently.
- Comments survive because formatting never re-lexes the code.

## test

```sh
cargo run -- test tests
cargo run -- test [dir]             # any dir of *.kal files
```

- Golden tests: every `<name>.kal` runs in a child process; stdout must equal `<name>.expected` byte-for-byte.
- Missing `.expected` → `SKIP`. Prints `ok` / `FAIL` per file + `N passed, M failed` (exit 1 on any failure).
- Assertion-style tests: use bare `assert(cond[, msg])` — a passing file prints nothing, so pair it with an empty/minimal `.expected` (see `tests/sys.kal`, `tests/assert_pass.kal`). A failing assert aborts with `Runtime error: Uncaught AssertError: <msg>`.

## scripts

`kal.toml` may define shortcuts:

```toml
[scripts]
demo = "run sample.kal"
```

`kalvita demo` expands to the listed command (extra CLI args appended). Scripts cannot chain into other scripts; unknown names fall back to the `file.kal` shorthand, so projects without `[scripts]` behave as before.

## repl

```sh
cargo run -- repl
```

- Interactive session: `kal> ` prompt, `... ` continuation until braces balance.
- Commands: `:help`, `:clear` (reset all variables), `:quit` / `:exit`.
- Statements run immediately; runtime errors print without killing the session.

## help

`kalvita help`, `kalvita --help`, `kalvita -h` print usage. Unknown `-flags` print usage (exit 2).
