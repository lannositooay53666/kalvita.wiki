# Kalvita Wiki

**Kalvita** is a small array-first, expression-driven scripting language, implemented in Rust as a tree-walk interpreter: `lexer → parser → interpreter`.

```kal
[SCRIPTTYPE KALVITA VERSION 1]
kal.OnStart {
    var local names array = ["nova", "kael", "lyra"]
    for (name in var.names) {
        con.Print("hi ${var.name}!")
    }
}
```

## Start here

- [[Getting-Started]] — install, first script, `kal.toml`, quickstart commands
- [[Language-Guide]] — variables, functions, modules, control flow, errors, operators
- [[Standard-Library]] — `con`, `math`, `str`, `arr`, `time`, `file`, `selectFile`
- [[CLI-Reference]] — `run`, `check`, `fmt`, `test`, `repl` + debug flags
- [[Examples]] — annotated `sample.kal` tour + golden tests in `tests/`
- [[Architecture]] — pipeline, file layout, error model, limits

## Key facts

- Every file starts with `[SCRIPTTYPE KALVITA VERSION 1]`; `kal.OnStart { ... }` is the entry event.
- Types: `string number logic null array object file db function`. Declared types are enforced at write time; `null` fits every slot.
- Reads use the `var.` prefix (`var.x`); bare names are `NameError`.
- Functions are values, called bare (`add(1, 2)`), params bind to `arg.<name>`.
- Modules: `declare("./math.kal")`, then `math:var.share` and `math:double(21)`.
- Errors are typed and catchable (`IndexError`, `DivZero`, `TypeError`, `ValueError`, `NameError`, `IOError`, `DbError`, `GuiError`, `AssertError`, custom `throw` types); `Error` catches all.
- Scripting stdlib: `sys.Args/Getenv/Cwd`, `json.Parse/Stringify`, `http.Get/Post`, `db.Open/Exec/Query/Close`, `file.*` ops, `time.Format`, `str.Match` glob, bare `assert`.
- GUI: native dialogs (`gui.PickFile/Message`) + retained widgets (`window`/`button` types, `AttachToWindow`/`SetPos`/`OnClick`, `OnStart`/`OnExit` blocks, `Run`). See `examples/gui_demo.kal`.
- CLI: `cargo run -- run sample.kal`, `check`, `fmt`, `test`, `repl`, plus `kal.toml [scripts]` shortcuts. Bare `cargo run` uses `kal.toml`'s `main`, else `sample.kal`.

## Sources of truth

- Main repo: `https://github.com/lannositooay53666/kalvita`
- Normative language reference: `SPEC.md` in the main repo
- Runnable demos: `sample.kal`, `tests/*.kal` vs `tests/*.expected`
- `src/lexer.rs`, `src/parser.rs`, `src/interpreter.rs`, `src/error.rs`, `src/main.rs`

> This wiki summarizes the sources above. If wiki and `SPEC.md`/source disagree, `SPEC.md`/source wins — please file an issue.
