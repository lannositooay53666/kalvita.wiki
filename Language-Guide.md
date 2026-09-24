# Language Guide

Normative reference: `SPEC.md` in the main repo. This page is a readable summary.

## 1. Files

```kal
[SCRIPTTYPE KALVITA VERSION 1]
```

- Header is required; `kal.OnStart { ... }` is the entry event.
- Comments: `// line`, `.// block //.`

## 2. Variables

```kal
var local score number = 7       // file/function-private
var global share number = 53     // exported to importers
var.score = 15                   // assignment (must already exist)
var.score += 5                   // compound: += -= *= /=
var.hero.health = 50             // nested property/index assignment
var.pair[0] = 99
```

- Types: `string number logic null array object file db window button`.
- Types are enforced **at write time**: declaring, redeclaring, or assigning a mismatched value is a catchable `TypeError` (`expected number for var.n, got string`).
- Widget types construct from strings: `var local w window = "Title"` builds a widget (no display touch); assigning a string later retitles in place, `null` closes it — see [[Standard-Library]].
- `null` fits every slot. Redeclaring with a new type resets the slot; anything else as a type name is a parse error.
- Loop variables, `catch (var.err)` bindings, and function params are untyped. Array elements and object properties are unchecked (collections are unparameterized).
- Reads require the `var.` prefix; bare names are `NameError`. Redeclaring still overwrites values (redeclare-as-assign).

## 3. Functions

Functions are values stored in variables, called bare (own file only):

```kal
var local add function = (a, b) { return(arg.a + arg.b) }
var local greet function = (who = "World") { return("hey ${arg.who}") }
add(1, 2)
```

- Params bind to `arg.<name>`; all args also arrive as the `arg`/`args` array (extras allowed).
- Defaults fill missing args; missing required args are `ValueError`. No `return` → `null`.
- Max call depth: 64 (fatal, uncatchable).

## 4. Modules

```kal
declare("./math.kal")            // alias = file stem; cached; top-level only
declare("./quiet.kal", false)    // load globals, skip its kal.OnStart
declare("@/lib/x.kal")           // project-root (kal.toml) relative
con.Print(math:var.share)        // data read
con.Print(math:double(21))       // function call (no `var.`)
```

- `var global` is the export list. Reads/calls are live: module functions mutating their own globals are visible to importers.
- Plain `var.x` never falls through into imports.
- Load runs the whole file depth-first; `run=false` skips only `kal.OnStart` (a later `run=true` upgrades the cached entry).
- Alias = file stem, must match `[A-Za-z_][A-Za-z0-9_]*`. Cycles, duplicate stems, bad stems, and missing files are fatal `Module error`s. Unknown alias/name at runtime is a catchable `NameError`.

## 5. Control flow

```kal
if (a > 1) { } elseif (b) { } else { }
while (var.i < 10) { }
for (x in var.items) { }         // arrays, strings (chars), ranges
for (i in 0..5) { }              // 0..=4, end-exclusive, empty if start >= end
switch (var.v) {
    case (1) { }                 // first strict (===) match wins, no fallthrough
    default { }
}
break                            // loops only
continue
```

- `break` / `continue` / `return` misuse is fatal.
- Infinite `while` aborts after 1M iterations (fatal).
- `for-in` iterates arrays, strings (chars), and ranges. `..` outside `for-in` is a `TypeError`.

## 6. Errors

`catch` blocks nest **inside** `try`, first match wins; `var.err` (`{type, message}`) is bound per handler:

```kal
try {
    var local x number = var.arr[99]
    throw(MyErr, "boom")
    catch (IndexError) { con.Print(var.err.message) }
    catch (MyErr) { con.Print(var.err.type) }
    catch (Error) { con.Print("catch-all") }   // Error matches any type
}
```

- Built-in fault types: `IndexError`, `DivZero`, `TypeError`, `ValueError`, `NameError`, `IOError`, `DbError`, `GuiError`, `AssertError` + custom `throw` types.
- Uncaught → `Runtime error: Uncaught Type: msg`.
- Bare `assert(cond[, msg])` throws `AssertError` on falsy conditions — see [[Standard-Library]].

## 6b. Widget events

Event blocks also attach to widget handles (parsed with zero grammar changes — `Statement::Event` is generic):

```kal
mywindow.OnStart { }   // once when Run opens
mywindow.OnExit { }    // once after close (also after uncaught throws)
mybutton.OnClick { }   // per click
```

Reaching a block appends its body (as an anonymous function) to the widget's handler list — blocks compose with `OnClick(fn)` in definition order, and a block inside a function registers on every call. Handlers get `pass` (the widget) and empty `arg`/`args`; `try/catch` works inside; uncaught throws abort `Run` (after `OnExit`). See [[Standard-Library]] for the full rules.

## 7. Operators

Precedence, loose → tight:

```text
or → and → | → ^ → & → unary (not ! ~) → comparison (== === != !== > < >= <=)
→ shift (<< >>) → range (..) → additive → multiplicative
```

- `==` on strings is case-**insensitive**; `===` is strict.
- Numbers are f64; bitwise truncates toward zero to i64 (NaN/∞/out-of-range → `ValueError`; shifts need `0..64`).
- `+ - * /` and bitwise broadcast over arrays (scalar + array ↔ array recycle). `~[1,2]` maps elementwise.
- Indexing needs non-negative integers (`arr[1.9]` → `TypeError`).
- Strings interpolate: `"hi ${var.name}!"` (parsed as `+` concat).
