# Standard Library

Calling convention: `object.Function(args)` — e.g. `math.Sin(0)`, `str.Upper("hey")`. Module-style `alias:` prefix is only for user `declare()`d files, not for these builtins.

Array builtins return **new** arrays — reassign to keep the result:

```kal
var.xs = arr.Push(var.xs, 4)
```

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

See `tests/stdlib.kal` for runnable examples:

```kal
con.Print(str.Upper("hey"))
con.Print(str.Join(str.Split("x,y", ","), "-"))
con.Print(arr.Join(arr.Sort([3, 1, 2]), "-"))
con.Print(math.Clamp(99, 0, 10))
```

## time

| Function | Notes |
|---|---|
| `time.Now()` | Unix time in milliseconds |

## file + selectFile

File variables hold paths selected up front — **no I/O happens at select time**, so missing files surface later as catchable `IOError`:

```kal
var local myfile file = selectFile("/tmp/notes.txt")
file.Write(var.myfile, "hello file")
con.Print(file.Read(var.myfile))
```

| Function | Notes |
|---|---|
| `selectFile(path)` | Bare builtin → `file` value. Empty path / wrong arity / non-string → `ValueError`. A user-defined `selectFile` function takes precedence over the builtin. |
| `file.Read(f)` | Accepts a `file` value **or** a plain path string |
| `file.Write(f, text)` | Accepts a `file` value **or** a plain path string |

> Signatures above are summarized from `src/interpreter.rs` (`invoke_math` / `invoke_str` / `invoke_arr`, `con`/`time`/`file` dispatch) and `SPEC.md` §8. Wrong arg types/arity raise catchable `TypeError`/`ValueError`.
