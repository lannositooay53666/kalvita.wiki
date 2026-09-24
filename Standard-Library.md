# Standard Library

Calling convention: `object.Function(args)` — e.g. `math.Sin(0)`, `str.Upper("hey")`. Module-style `alias:` prefix is only for user `declare()`d files, not for these builtins.

Array builtins return **new** arrays — reassign to keep the result:

```kal
var.xs = arr.Push(var.xs, 4)
```

Bare builtins (`selectFile`, `assert`) resolve only when no user variable of that name exists — a user-defined function takes precedence.

## con (console)

| Function | Notes |
|---|---|
| `con.Print(...)` | Variadic, prints args |
| `con.Input([prompt])` | Optional prompt; IO failures → catchable `IOError` |

## math

| Function | Notes |
|---|---|
| `math.Sin / Cos / Tan(x)` | Trig, radians |
| `math.Sqrt(x)` | Square root |
| `math.Floor / Ceil / Abs(x)` | Rounding / absolute |
| `math.Pow(a, b)` | `a` to the power `b` |
| `math.Min(...) / Max(...)` | Variadic min/max |
| `math.Clamp(x, lo, hi)` | Clamp to range |
| `math.Random(...)` | Random number |

## str (strings)

| Function | Notes |
|---|---|
| `str.Len(s)` | Character count |
| `str.Upper / Lower(s)` | Case conversion |
| `str.Split(s, sep)` | → array |
| `str.Join(arr, sep)` | Array → string |
| `str.Contains(s, sub)` | → logic |
| `str.Replace(s, old, new)` | Replacement |
| `str.Trim(s)` | Strip surrounding whitespace |
| `str.Sub(s, start[, len])` | Substring |
| `str.From(...)` | Convert to string |
| `str.ToNum(s)` | Parse number (failure → `ValueError`) |
| `str.Lines(s)` | Split on lines → array |
| `str.Chars(s)` | Split into single-char strings → array |
| `str.StartsWith / EndsWith(s, affix)` | → logic |
| `str.TrimPrefix / TrimSuffix(s, affix)` | Strip affix when present (else unchanged) |
| `str.Repeat(s, n)` | Repeat `n` times; `n < 0` or result > 10M chars → `ValueError` |
| `str.ParseInt(s)` | Strict base-10 integer → number |
| `str.ParseFloat(s)` | Strict float → number (same rules as `ToNum`) |
| `str.Match(s, pattern)` | Full-string glob → logic |

`Match` glob syntax: `*` (any run), `?` (one char), `[abc]` / `[a-c]` / `[^a]` (class), `\` escapes. Unclosed `[` or trailing `\` → `ValueError`.

```kal
con.Print(str.Match("hello.txt", "*.txt"))   // true
con.Print(str.Match("hello", "h[ae]llo"))    // true
```

## arr (arrays / objects)

| Function | Notes |
|---|---|
| `arr.Len(x)` | Array length |
| `arr.Push(arr, v)` | → new array with `v` appended |
| `arr.Pop(arr)` | → new array without last element |
| `arr.Reverse(arr)` | → reversed copy |
| `arr.Sort(arr)` | → sorted copy |
| `arr.Join(arr, sep)` | Join into string |
| `arr.Keys(obj)` | Object keys |
| `arr.Has(coll, key)` | Membership test |
| `arr.Get(arr, idx)` | Indexed get |
| `arr.Slice(arr, start[, len])` | Sub-array |

See `tests/stdlib.kal` for runnable examples.

## time

| Function | Notes |
|---|---|
| `time.Now()` | Unix time in milliseconds |
| `time.Format(ms[, pattern])` | UTC timestamp; default `"YYYY-MM-DD HH:mm:SS"`, tokens `YYYY MM DD HH mm SS`. Negative/non-finite → `ValueError` |

```kal
con.Print(time.Format(0))                        // 1970-01-01 00:00:00
con.Print(time.Format(1609459200000, "YYYY-MM-DD"))  // 2021-01-01
```

## sys (process)

| Function | Notes |
|---|---|
| `sys.Args()` | Raw process argv array: `[binary, subcommand, file, ...]` |
| `sys.Getenv(name)` | Env var value, or `null` when missing |
| `sys.Cwd()` | Current directory as string (`IOError` on failure) |

```kal
con.Print(arr.Len(sys.Args()))
con.Print(sys.Getenv("HOME"))
```

## json

| Function | Notes |
|---|---|
| `json.Parse(s)` | JSON → Kal value (objects→`object`, numbers→`number`). Bad JSON → `ValueError`; nesting > 128 → `ValueError` |
| `json.Stringify(v)` | Kal value → JSON string, object keys sorted. Functions/files/db-handles/errors → `ValueError`; non-finite numbers → `ValueError` |

Numbers cross the boundary as f64 (`3` prints as `3.0`).

```kal
var local cfg object = json.Parse("{\"name\": \"kal\", \"n\": 3}")
con.Print(var.cfg.name)            // kal
con.Print(json.Stringify(var.cfg)) // {"n":3.0,"name":"kal"}
```

## http

Blocking client, 30s timeout. Transport failures and non-2xx statuses → catchable `IOError`.

| Function | Notes |
|---|---|
| `http.Get(url)` | → response body string |
| `http.Post(url, body[, content_type])` | → response body string; default `text/plain` |

```kal
var local cfg object = json.Parse(http.Get("https://example.com/config"))
```

## db (SQLite)

`db.Open(path)` (string or `file` value; file created when missing) returns a `db` handle — declarable as `var local db db = ...`. Connections live on the runtime; `db.Close(db)` releases one (double-close → `DbError`). All failures → catchable `DbError`.

| Function | Notes |
|---|---|
| `db.Open(path)` | → `db` handle |
| `db.Exec(db, sql[, params])` | Run DDL/DML → `null`. `?` params: integers stay integers, other numbers bind as floats |
| `db.Query(db, sql[, params])` | → array of row objects (column → value; blobs arrive as strings) |
| `db.Close(db)` | → `null` |

```kal
var local db db = db.Open("./app.db")
db.Exec(var.db, "CREATE TABLE u (id INTEGER PRIMARY KEY, name TEXT)")
db.Exec(var.db, "INSERT INTO u (name) VALUES (?)", ["nova"])
var local rows array = db.Query(var.db, "SELECT * FROM u")
var local first object = var.rows[0]   // bind first: index-then-property
con.Print(var.first.name)              // chains don't parse in reads
db.Close(var.db)
```

## file + selectFile

File variables hold paths selected up front — **no I/O happens at select time**, so missing files surface later as catchable `IOError`. All builtins accept a `file` value **or** a plain path string.

| Function | Notes |
|---|---|
| `selectFile(path)` | Bare builtin → `file` value (user-defined `selectFile` wins) |
| `file.Read(f)` | → content string |
| `file.Write(f, text)` | Overwrite (create if missing) → `null` |
| `file.Append(f, text)` | Append (create if missing) → `null` |
| `file.Exists(f)` | → logic (never throws; `false` on any error) |
| `file.Remove(f)` | Delete file or empty dir → `null`; missing → `IOError` |
| `file.ListDir([dir])` | → sorted array of names; default `"."`; missing → `IOError` |
| `file.MkDir(path)` | Recursive create → `null` |

```kal
file.Write("./notes.txt", "hi")
file.Append("./notes.txt", "-there")
con.Print(file.Read("./notes.txt"))
```

## assert

Bare `assert(cond[, msg])`: passes through (`null`) when truthy, throws catchable `AssertError` otherwise. Powers assertion-style tests — a passing file prints nothing, so pair it with an empty/minimal `.expected` under `kalvita test`:

```kal
assert(arr.Len(sys.Args()) == 3, "harness passes [exe, run, file]")
assert(json.Parse("[1]")[0] == 1)
```

## gui (dialogs)

Blocking native dialogs (rfd). Headless file/folder picks yield `null` (cancel or unavailable); headless `Message` results are backend-defined, so treat bare messages as informational in portable scripts.

| Function | Notes |
|---|---|
| `gui.PickFile([filter_name, extensions])` | → path string or `null` |
| `gui.PickFolder()` | → path string or `null` |
| `gui.SaveFile([default_name])` | → path string or `null` |
| `gui.Message(title, text[, kind[, buttons]])` | → pressed button: `"ok"`/`"cancel"`/`"yes"`/`"no"`. kind: `info`/`warn`/`error`; buttons: `ok`/`okcancel`/`yesno`/`yesnocancel` |

```kal
var local picked string = gui.PickFile()
var local answer string = gui.Message("Quit?", "Really quit", "warn", "yesno")
```

## gui (widgets)

Retained widgets (eframe/egui). Declaring constructs registry data — no display touch, so everything below runs headless except `Run` (no display → catchable `IOError`).

```kal
var local mywindow window = "Window Title"
var local mybutton button = "Text"
mybutton.AttachToWindow(var.mywindow)
mybutton.SetPos(10, 20)

mywindow.OnStart {
    con.Print("opened")
}
mybutton.OnClick {
    con.Print("clicked")
    pass.SetPos(10, 40)      // `pass` = the widget, `arg`/`args` = []
}
mybutton.OnClick(var.handler)  // function values compose with blocks
mywindow.OnExit {
    con.Print("closed")
}
mywindow.Run()                 // blocks until the window closes
```

| Method / event | Notes |
|---|---|
| `AttachToWindow(win)` | Button only; reparents (moves). Non-window arg → `TypeError` |
| `SetPos(x, y)` | Logical pixels, `>= 0` else `ValueError`. Unpositioned widgets flow top-down |
| `OnClick(fn)` | Button only; appends a Kal function to the click handlers. Non-function → `TypeError` |
| `window.OnStart { }` | Runs once when `Run` opens, before the first frame |
| `window.OnExit { }` | Runs once after close, before `Run` returns (also after uncaught handler throws; fatals skip it) |
| `button.OnClick { }` | Runs per click. Blocks append in order and compose with `OnClick(fn)` |
| `window.Run()` | Blocks pumping one event loop (one draggable panel per Kal window inside one native window in v1) until close |

Assignment into a slot retitles in place (`var.mywindow = "New"`); `null` closes the widget (slot keeps its type; a later string constructs anew). Methods on closed widgets → `GuiError`. Unknown methods/events → `NameError`. Handlers read all entry locals but write locals call-locally — widgets talk to the script through `var global` slots (same rule as cross-module calls). `Run` cannot nest. Test hook: `KALVITA_GUI_TEST_FRAMES=N` auto-closes after N frames. Full demo: `examples/gui_demo.kal`.

> Signatures above are summarized from `src/interpreter.rs` and `SPEC.md` §8. Wrong arg types/arity raise catchable `TypeError`/`ValueError`.
