# Examples

## sample.kal tour

`sample.kal` (140 lines) is the main demo. Run it with `cargo run -- run sample.kal`:

1. **Setup** — typed locals: `score`/`level`/`bonus` numbers, `ready` logic, `label` string, `empty` null, `names`/`numbers`/`args`/`matrix`/`nested` arrays, `hero`/`enemy`/`world` objects.
2. **Function variables** — `add`, `greet`, `readHero`, `applyBonus`, `makeSummary` show `arg.<name>` params, `arg` bundle printing, and `return(...)`.
3. **Prints & expressions** — scalar math, array broadcast (`var.numbers + 10`, `var.numbers * 2`), nested indexing (`var.matrix[1][2]`), object fields (`var.hero.health`).
4. **Array-first args** — `captureArgs(["hello", var.score, 3, ["nested", "array"]])` shows the whole argument bundle arriving as `arg`.
5. **Logic & control flow** — `if/elseif/else`, `and`/`or`/`not`.
6. **Math** — `math.Sin/Cos/Tan`.
7. **Redeclare-as-assign** — `var local score number = 15` overwrites the earlier `7`.

## Golden tests (`tests/`)

Run with `cargo run -- test tests`. Each `*.kal` must print exactly its `*.expected`:

| File | What it covers |
|---|---|
| `assign.kal` | Declaration, assignment, compound `+= -= *= /=`, nested/index targets |
| `bitwise.kal` | `& \| ^ ~ << >>`, precedence, array broadcast |
| `interp_defaults.kal` | Default params (`(who = "World")`), missing-arg `ValueError` |
| `modules.kal` (+ `helpers/`) | `declare()`, `alias:var` / `alias:fn()`, `run=false`, live globals |
| `range_switch.kal` | `0..N` ranges, `for-in`, `switch/case/default` strict matching |
| `stdlib.kal` | `str`/`arr`/`math` builtins, `===` vs `==` |
| `stdlib2.kal` | New `str` fns, `time.Format`, `json.*`, error cases |
| `sys.kal` | `sys.Args` count, `Getenv` missing → `null`, `assert` usage |
| `assert_pass.kal` | Assertion style + catchable `AssertError` |
| `fileops.kal` | `MkDir/Write/Append/Read/Exists/ListDir/Remove` with cleanup |

Minimal golden-test shape:

```kal
[SCRIPTTYPE KALVITA VERSION 1]
kal.OnStart {
    con.Print(str.Upper("hey"))
    con.Print(arr.Join(arr.Sort([3, 1, 2]), "-"))
    con.Print(math.Sqrt(16))
}
```

Add a new test by dropping `mytest.kal` + `mytest.expected` into `tests/` — no registry to update. GUI `Run`/dialogs can't run headless-deterministic, so they stay out of `tests/` — except `tests/gui_errors.kal`, which covers the catchable widget faults (`NameError`/`TypeError`/`ValueError`/`GuiError`) via `try/catch` prints.

## GUI demo (`examples/`)

`examples/gui_demo.kal` — window + two buttons (absolute positions), `OnStart`/`OnClick`/`OnExit` blocks, a click counter through a `var global`, quit-by-null-close, `Run` to pump:

```sh
cargo run -- run examples/gui_demo.kal        # needs a display
cargo run -- check examples/gui_demo.kal      # headless-safe
KALVITA_GUI_TEST_FRAMES=5 cargo run -- run examples/gui_demo.kal
```
