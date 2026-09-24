# Getting Started

## Requirements

- Rust toolchain (`cargo`). No other dependencies (`Cargo.toml` has zero `[dependencies]`).

```sh
git clone git@github.com:lannositooay53666/kalvita.git
cargo run -- run sample.kal
```

## Quickstart commands

```sh
cargo run -- run sample.kal     # run a script
cargo run -- check file.kal     # parse only, report errors
cargo run -- fmt file.kal       # print formatted source (or --write to rewrite)
cargo run -- test tests         # golden tests (*.kal vs *.expected)
cargo run -- repl               # interactive session (:help, :clear, :quit)
cargo test                      # Rust unit tests (38+ in src/interpreter.rs)
```

After `cargo install --path .` (or `cargo build --release`), the binary is `kalvita` and `cargo run --` can be dropped:

```sh
kalvita run sample.kal
kalvita file.kal                # back-compat shorthand for run
```

## Your first script

Every file starts with a header, then the entry event:

```kal
[SCRIPTTYPE KALVITA VERSION 1]
kal.OnStart {
    var local score number = 7
    var local names array = ["nova", "kael"]
    for (name in var.names) {
        con.Print("hi ${var.name}! score=${var.score}")
    }
}
```

- Comments: `// line` and `.// block //.` are stripped by the lexer.
- `kal.OnStart { ... }` is the entry event. Modules loaded with `declare("./x.kal", false)` skip their `OnStart` (see [[Language-Guide]]).

## Project file (`kal.toml`)

```toml
[project]
name = "kalvita"
version = "0.1.0"
main = "sample.kal"
```

Bare `kalvita` / `cargo run` (no args) resolves the entry in order:

1. `kal.toml`'s `main` in the current directory, else
2. `sample.kal`

`declare("@/lib/x.kal")` paths are also resolved relative to the project root (directory containing `kal.toml`).

## Next steps

- [[Language-Guide]] for syntax, types, functions, modules
- [[CLI-Reference]] for `check` / `fmt` / `test` / `repl` details and `--debug-tokens` / `--debug-ast`
- [[Examples]] for the full `sample.kal` walkthrough
