# Introduction to Programming: exam notes

## Memory model and assignment
- Data lives in **memory objects** (boxes). A variable is a **name tag** on a box. Two tags on one box = alias; equal contents in two boxes is different.
- Passing arguments = assignment by reference: parameter and caller's variable tag the same box.

| Start | Meaning | New box? | Python |
|---|---|---|---|
| `a -> b` | by reference: tag moves onto b's box | no | `a = b` |
| `a = b` | by value: new box with b's contents | yes | `copy.deepcopy(b)` |
| `a := b` | by copy: pour b's contents into the box `a` already uses | no | none (not the walrus) |

```start
var a is number
var b is number
a -> 1
b -> a      # b shares a's box
a := 5      # rewrites the shared box
print(a, b) # 5 5   (with b = a instead: 5 1)
```

- Watch out: `:=` changes every other tag on that box. Default to `=`; use `->` with constructors.
- Start compile + run: `python -m start_compiler.compile f.start` then `python f.py`. Edit `.start` -> compile again; never hand-edit the `.py`.
- Start basics: static typing (`var x is number`), types `number`/`char 'a'`/`string "a"`, only `if`/`else` + `while`, infix needs own parentheses `(1 + 2)` = `+(1, 2)`, `^` power, `++` join, `===` same box, true = `1`.
- Start sequences: `type t contains number[2]` (fixed), `number[*]` (grows by writing at index `len`), record `type t contains start var x is number end` accessed `r["x"]`. Constructors take arguments by reference.

## Types, mutability, copies
- Python: **dynamic typing** (tag can point at anything). Start: **static**. Index starts at 0.
- **Immutable**: `int`, `float`, `bool`, `str`, `tuple` ("changing" = new box, tag moves). **Mutable**: `list`, `dict`, `set`.
- Immutable can hold mutable: `t = ([1], 2)`; `t[0].append(9)` works, `t[1] = 3` -> `TypeError`.
- `==` equal contents, `is` same box (use `is` for `None`). Start: `==` / `===`.
- Copies: `.copy()`, `a[:]`, `list(a)` = **shallow** (inner boxes shared); `copy.deepcopy` copies inner too.

```python
import copy
inner = [1]
outer = [inner, 2]
sh, dp = outer.copy(), copy.deepcopy(outer)
inner.append(9)
print(sh, dp)                        # [[1, 9], 2] [[1], 2]
```

- Watch out: `[[0] * 2] * 2` repeats one row tag: `grid[0][0] = 5` shows in both rows; build with `[[0] * 2 for _ in range(2)]`.
- Watch out: `("only")` is a str; one-item tuple is `("only",)`. `{}` is an empty dict, empty set is `set()`.
- Watch out: `input()` is always `str`; `"3" + "4"` = `"34"`. `"-5".isdigit()` and `"2.5".isdigit()` are `False`.

## Operators and built-ins
| Python | Meaning | Example |
|---|---|---|
| `/` | always float | `7 / 2` = `3.5`, `6 / 3` = `2.0` |
| `//` | floor division (rounds down) | `-7 // 2` = `-4` |
| `%`, `**` | remainder, power | `7 % 3` = `1` |
| `+`, `*` | join / repeat on sequences | `[1] * 3` = `[1, 1, 1]` |
| `in` | membership (dict: keys) | `"Ann" in ages` |
| `and or not` | logic | Start: `& \| !` giving `0`/`1` |

- Slicing `x[start:stop:step]`: stop **never included**; omitted = start, end, 1; `-1` = last. `range` same rule; counting down needs a negative step.
- `x op= y` is `x = x op y`; `/=` always float. On a **list** `+=` mutates in place, `lst = lst + [4]` makes a new list; tuples/ints always new.
- Method return rules:

| Type | Methods | Returns |
|---|---|---|
| str (immutable) | `upper lower strip replace(old,new) split(sep)`, `"-".join(l)` | **new** value; result must be kept |
| list (mutable) | `append extend insert(i,x) remove(x) sort` | `None`, changes the list |
| list exceptions | `pop(i)` (last if no `i`), `index(x)` | a value |

- Watch out: `x = x.append(5)` / `x = x.sort()` leave `None`. `remove` missing -> `ValueError`; `pop` on empty -> `IndexError`.
- Watch out: don't shadow built-ins: `sum = 10` then `sum([1, 2])` -> `TypeError: 'int' object is not callable`.
- Start built-ins: `print print_raw len input_number input_char input_string`.

## Control flow
- `if-elif-else`: top to bottom, **first** true branch runs, rest skipped. Separate `if`s are all checked. Start has no `elif`: nest `if-else` in `else`.
- Watch out: order. `if temp > 10` before `elif temp > 25` swallows it. Strictest condition first.
- `while`: checked **before** every round (may run 0 times); body must make it false else infinite loop. `for`: each item / known count. Start: `while` + counter only.
- `for i, c in enumerate(seq)` gives index and item.
- **No block scope**: loop variables and names from `if` bodies survive; only functions/classes make a scope.

| Keyword | Effect |
|---|---|
| `pass` | placeholder, does nothing |
| `continue` | skip rest of this iteration |
| `break` | leave innermost loop only |
| loop `else` | runs only if loop ended without `break` |

- Watch out: `continue` in a `while` skips the update -> infinite loop; increment before it.
- Watch out: name assigned only in an `if` that never ran -> `NameError`. Give a default before the `if`.
- Leave nested loops: put them in a function and `return`.
- Ternary: `"Adult" if age >= 18 else "Minor"`. `match v:` with `case 1:`, `case _:` default; no fall-through, no `break`.

## Functions and scope
- **Function** = blueprint; each call builds a fresh box (arguments, locals), destroyed at the end. Doors in: arguments, return value, globals (Python only).
- Exactly **one** return object; `return a, b` = one tuple. No `return` -> `None`. `return` ends the function at once. Start: must always return (`void` + bare `return`).
- Mutate the shared object -> caller sees it. Rebind the local name -> caller doesn't. Avoid side effects: copy or return a new list.
- `items.append(x)` in a function -> caller sees it; `items = items + [y]` -> only the local tag moves. `a += 1` on an int makes a new object, `lst += [0]` extends the caller's list in place.
- Scope: locals die when the call ends; module `import math` -> `math.sqrt(4)`. Functions may **read** globals; assigning needs `global x`, else a new local hides it.
- Watch out: `count = count + 1` in a function without `global` -> `UnboundLocalError` (assigned anywhere = local for the whole function). Better: pass in, return the result.
- Watch out: `print` shows, only `return` hands back: `total = add(2, 3)` with a printing `add` gives `None`.
- Style: DRY, short functions, helpers with one job, guard clauses (early `return`). Names: variables nouns `snake_case`, functions verbs, no magic numbers. `def` needs a body: use `pass`.
- Start function: `function f is number contains start`, `arguments start var x is number end`, locals, `return`, `end`.
- Defaults: parameters with defaults go **last** in a `def`; in a call positional first, then named. Duplicate parameter -> `TypeError`.

```python
def pack(thing, bag=None):
    if bag is None:        # default is made ONCE at def time: [] would be shared
        bag = []
    bag.append(thing)
    return bag

print(pack("a"), pack("b"))    # ['a'] ['b']
```

- Test `is None`, not `if not bag` (would replace an empty list the caller passed).
- Watch out: `f(name="Bo", "Oslo")` -> `SyntaxError` (positional after keyword).

## Classes, methods, dunder
- Python class = blueprint, call builds an **instance**. `__init__` = constructor; `self` = the instance, first parameter, never passed by hand. `acc.deposit(50)` = `Account.deposit(acc, 50)`.
- Start: `type t contains start var x is number ... end`; members `v["x"]`, instance inside methods is **`this`**, call uses a dot `t.fill(5)`, methods `void` + bare `return`.
- Watch out: missing `self` in the definition -> `TypeError ... takes 0 positional arguments but 1 was given`. `level = ...` instead of `self.level = ...` makes a throw-away local. `name = name` in `__init__` sets nothing.
- Watch out: `acc.deposit` without brackets is the method object, not a call.
- Change attributes through methods (can validate, `raise ValueError`), not from outside. Getter/setter: `_name` = internal by convention; private is only a promise (`t._c = -999` works).
- **Class attribute**: in class body, one copy for all, exists with zero objects. Read: object first, then class. `Cls.attr = v` changes it for everyone; `obj.attr = v` creates a **shadow** on that object only.
- Watch out: mutable class attribute (list/dict) is shared by all objects; per-object collections go in `__init__`.
- **Dunder** methods are hooks for normal syntax; call `len(o)` not `o.__len__()`. Missing hook -> `TypeError`.

| You write | Python calls | Note |
|---|---|---|
| `print(o)`, `str(o)` | `__str__` | falls back to `__repr__` |
| `repr(o)`, inside lists | `__repr__` | must **return** a string |
| `len(o)`, `bool(o)` | `__len__`; `__bool__` else `__len__` | |
| `==`, `!=` | `__eq__`, `__ne__` | default `==` is `is`; `!=` derived |
| `< <= > >=` | `__lt__ __le__ __gt__ __ge__` | `a > b` flips to `b < a` |
| `+ - * / // % **` | `__add__ __sub__ __mul__ __truediv__ __floordiv__ __mod__ __pow__` | return a **new** object |
| `o(...)` | `__call__` | callable object |
| `o[k]`, `o[k] = v` | `__getitem__`, `__setitem__` | items |
| `for`, `iter`, `next` | `__iter__`, `__next__` | |

- Watch out: only `__eq__` + `__lt__` defined -> `V(1) <= V(1)` is `TypeError`. Defining `__eq__` makes the class unhashable unless `__hash__` too. `sorted`/`max` need only `__lt__`.
- Items `obj[key]` (collections, key chosen at run time) vs attributes `obj.name` (fixed in source). `d.damage` on a dict -> `AttributeError`. `getattr(o, "n", default)`, `setattr(o, "n", v)`.

## Inheritance
- `class Child(Parent):` takes everything, adds/overrides. Lookup: own class first, then up. Everything inherits from `object`.
- `isinstance(obj, Cls)` true for class and ancestors; `issubclass(Child, Parent)`.
- `super().__init__(args)` runs the parent's setup (not `super().m(self, ...)`).
- Multiple inheritance: **MRO**, class then parents left to right (`D.__mro__`); `super()` = next in the object's MRO, not "my parent".
- Is-a -> inherit; has-a -> **composition** (object as attribute).

```python
class A:
    def hi(self): return "A"
class B(A):
    def hi(self): return "B>" + super().hi()
class C(A):
    def hi(self): return "C>" + super().hi()
class D(B, C):
    def hi(self): return "D>" + super().hi()

print(D().hi())    # D>B>C>A
```

- Watch out: child `__init__` without `super().__init__` -> `AttributeError: 'Child' object has no attribute 'value'`.
- Watch out: `self.setup()` in an inherited `__init__` runs the child's override.
- Watch out: subclassing `list` and overriding `__setitem__`: `append` never calls it, so your check is skipped.

## Errors, testing, debugging
- Traceback: read **bottom-up**; last line = what, line above = where, the cause is often in the call above.
- `SyntaxError` found before anything runs (nothing printed; may be blamed on the line after the real one). Runtime ("semantic") errors: earlier lines already ran.
- `SyntaxError` invalid code; `TypeError` wrong type (`"Hello" + 5`); `ValueError` right type, bad value (`int("abc")`); `ZeroDivisionError`; `NameError` name not in scope; `IndexError` / `KeyError` bad index / missing key; `FileNotFoundError`; `RecursionError` no base case or too deep (~1000).
- `raise ValueError("msg")`. Always **name** the error in `except`; several: `except (ValueError, TypeError):`. First match wins -> specific before general (`except Exception` first hides `IndexError`).

| Block | Runs when |
|---|---|
| `try` | first |
| `except X` | try raised `X` |
| `else` | try raised nothing (bugs here are not caught) |
| `finally` | always; before the function returns; a `return` in it overrides |

```python
def show(text):
    try:
        print(10 / int(text))
    except ValueError:
        print("not a number")
    except ZeroDivisionError:
        print("zero")
    else:
        print("fine")
    finally:
        print("done")

show("x")     # not a number, done
show("5")     # 2.0, fine, done
try:
    check = int("x")
except ValueError as err:     # err = exception object
    print("Problem:", err)    # Problem: invalid literal for int() with base 10: 'x'
```

- Watch out: `finally: f.close()` when `open` itself failed -> `NameError`. Use `with open(...) as f:`.
- **unittest**: class extends `unittest.TestCase`, methods `test_...`, `self.assertEqual(shout("hi"), "HI!")`, `unittest.main()` under the `__name__` guard. Outcomes: `ok`; `error` = crashed; `fail` = wrong answer. Green only means these examples work.
- Debugging: `assert f(2, 3) == 5`; prints; `logging` (DEBUG < INFO < WARNING < ERROR < CRITICAL); paper trace; Python Tutor; IDE debugger: breakpoint, Step Over / Into / Out. Workflow: read last line, find line, guess cause, change **one** thing, re-run.

## Data structures, NumPy, modules
| | list | NumPy array | set | dict |
|---|---|---|---|---|
| Ordered / indexed | yes | yes | no | by key |
| Duplicates | yes | yes | no | keys no, values yes |
| Size changes | yes | no | yes | yes |
| Element types | mixed | one type | immutable only | keys immutable, values any |

- Set/dict keys must be **immutable** (hashable): `{[1, 2]: "x"}` -> `TypeError: unhashable type: 'list'`; tuple keys fine.
- Modules: `import math` (`math.pi`), `from math import pi`, `import math as m`, `from math import *` (can silently overwrite your names). Package = folder of modules.
- Set ops: `a | b` union, `a & b` intersection, `a - b` difference, `a ^ b` symmetric difference. `add`, `remove` (`KeyError` if missing), `discard` (never complains). No index; print order not guaranteed (`sorted`).
- Dict: `d[k]` (missing -> `KeyError`), `d.get(k, default)`, `d.update(...)`, `.keys() .values() .items()` (live views), `in` tests **keys**. Repeated key in a literal: later value wins.
- NumPy: `np.array`, `np.zeros((2, 3))`, `np.ones`, `np.arange(0, 10, 2)` (step, end excluded), `np.linspace(0, 1, 5)` (count, end included), `m.shape` = (rows, cols), `m.reshape(3, 2)` (count must match), `.flatten()`.
- Slice `m[rows, cols]` in one bracket pair: `m[:, 1]` = column. `np.sum/mean/max/min`; `axis=0` down the columns, `axis=1` along the rows.
- Operators are **element-wise**: `x * y` is not a dot product (`x @ y` is). **Broadcasting** stretches compatible shapes.
- Watch out: one type per array: `np.array([1, 2.5])` -> `[1.  2.5]`.
- Watch out: NumPy slice is a **view** (writes change the original); list slice is a copy. Independent: `a[1:3].copy()`.
- Previewed only: stack (LIFO), queue (FIFO), graph, tree.

## Recursion
- Function calls itself on a **smaller** input. **Base case** answers directly; **recursive case** shrinks toward it. Pending calls sit on the call stack; answers combine while unwinding.
- Trust the call on the smaller input. Steps: base case -> setup before -> recursive call(s) -> combine after -> return. Check input is strictly closer to the base case.
- Work **before** the call happens going down, **after** the call while unwinding.
- Watch out: forgetting `return` on the recursive call -> `None` -> `TypeError` on `+`.
- Count-down prints `3 2 1 go` (print before the call), count-up `1 2 3` (print after). Leaf count: non-list item -> `1`, else `sum` over items.
- Fibonacci: `F(n) = F(n-1) + F(n-2)`, two base cases (`n < 2: return n`); recomputes values, slow for big `n`.
- Merge sort: length <= 1 is sorted; split at `mid = len(arr) // 2`, sort halves, **merge** (repeatedly take smaller front; extend with leftovers). Real sorting happens in `merge` while unwinding. `arr[:mid]` and `arr[mid:]` lose nothing. Input not modified.
- Hanoi: `n` disks need `2**n - 1` moves. `hanoi(n-1, source, aux, target)`, move disk `n`, `hanoi(n-1, aux, target, source)`; rod roles rotate.
- Nested data: item not a list -> leaf (base case), else recurse into each item.

## Advanced functions
- **Lambda**: `lambda args: expression`, one expression, returned automatically. Used for `key=` in `sorted`, `max`, `min`. `sorted` is stable.
- Functions are values: pass as arguments or defaults. `sorted(names, key=lambda s: s.lower())`, `max(names, key=len)`.
- Keyword arguments: `f(city="Rome", name="Eva")` any order; `*args` (tuple) and `**kwargs` (dict) collect extras.
- Watch out: lambda cannot hold statements (`x = 1`, loops, `return`); use `def`.

## Iterators and generators
- `for x in thing` = `iter(thing)` (`__iter__`), then `next` (`__next__`) until `StopIteration` (caught quietly).
- Iterator object remembers position: used up after one loop. A list gives a fresh iterator each loop.
- Loopable class: A) `__iter__` returns `self` + `__next__` (single use, must `raise StopIteration`); B) `__iter__` returns a fresh iterator / `iter(self.data)`; C) `__iter__` as a generator (shortest B).
- **Generator function** contains `yield`: calling runs nothing, returns an iterator; each `next` runs to the next `yield` and pauses with locals intact. Lazy, single-use, fine for infinite sequences.

```python
def evens():
    n = 0
    while True:
        yield n        # pauses here, locals kept
        n += 2

g = (n * n for n in range(3))
print(list(g), list(g))      # [0, 1, 4] []
```

- Comprehensions: `[e for i in it if c]`, dict `{i: i**2 for ...}`, set `{... for ...}`, generator `(... for ...)`. The `if` filters **before** the expression.
- Watch out: `print(gen)` shows `<generator object ...>`; use `list(...)`. `next()` on exhausted generator raises `StopIteration`. Forgetting `raise StopIteration` in `__next__` -> endless loop.

## Files, `with`, plotting
- `open()` returns a **handle**, not content. `with open(p) as f:` closes the file on leaving the block, error or not (context manager: `__enter__`/`__exit__`). Keep the block small.

- Modes: `'r'` read (default; missing -> `FileNotFoundError`), `'w'` write (creates, **erases on open**), `'a'` append (creates, keeps, text at end), `'r+'` read + write (keeps).
- Add `b` for binary. File has a **position**: second `read()` returns `''`.
- `f.read()` one string; `f.readlines()` list of lines with `"\n"`; `for line in f` one line at a time. `write`/`writelines` add **no** `"\n"`; `write` takes only strings (`f.write(5)` -> `TypeError`).
- Watch out: `'w'` empties the file even if nothing is written. Windows paths: `r"C:\data\x.txt"` or `/`.
- `line.strip()` removes trailing `"\n"`. `pickle.dump(obj, f)` / `pickle.load(f)` with `'wb'`/`'rb'`; `np.save`/`np.load`. Only unpickle trusted files; portable: `json`, `csv`.
- matplotlib: `plt.plot(x, y, color=, linestyle=, marker=, label=)`, `title xlabel ylabel grid legend`, `savefig` **before** `show`.
- Plots: line `plot(x, y)`, bar `bar(x, y)` / `barh`, histogram `hist(data, bins=5)`, scatter `scatter(x, y)`, heatmap `imshow(matrix, cmap="viridis")` + `colorbar()` (origin top-left).
- Watch out: `label=` shows nothing without `plt.legend()`. Several plot calls before one `show()` share the same axes; `plt.figure()` starts a new one.

## Formatting, `__name__`, unpacking
- f-string `f"{x}"` any expression; without the `f` prefix braces are plain text. `f"{x = }"` debugging; `{{` `}}` literal braces.

| Spec | Result |
|---|---|
| `f"{3.14159:.2f}"` | `3.14` |
| `f"{42:>6}"` / `<` / `^` | right / left / centre in width 6 |
| `f"{7:05d}"` | `00007` |
| `f"{1234567:,}"` | `1,234,567` |
| `f"{0.256:.1%}"` | `25.6%` |

- Raw string `r"..."` keeps backslashes (`fr"..."` too); cannot end in a single backslash.
- `__name__` is `"__main__"` when the file is **run**, the module name when **imported**. `if __name__ == "__main__":` skips demo code on import.
- **Packing**: `return 0, 1` = tuple `(0, 1)`. **Unpacking** counts must match, else `ValueError`. Swap: `a, b = b, a`.

```python
first, *rest = [1, 2, 3, 4]      # 1, [2, 3, 4]
head, *middle, last = range(5)   # 0, [1, 2, 3], 4
*c, d = "xyz"                    # ['x', 'y'], 'z'
seq = [1, 2, 3]
print([0, *seq])                 # [0, 1, 2, 3]
print(*seq)                      # 1 2 3
```

- `*name` on the left collects the rest into a **list** (may be empty). `*seq` in an expression expands items; `f(**d)` passes a dict as keyword arguments.
- Watch out: `print(x)` prints the list, `print(*x)` its items as separate arguments.
