# Week 2: Variables, Types, Aliasing

## Objects and variables
- Data lives in **memory objects** (boxes, each with a type). A **variable** is a name tag on a box, never the box itself.
- Two tags can sit on one box (alias). Equal contents in two boxes is a different situation: `a`, `b` on one `[1, 2]`, `c` on another `[1, 2]`.
- Reading code: how many boxes exist, which tags sit on which?

## Three assignments
Start has all three; Python only the first.

| Start | Meaning | New box? |
|---|---|---|
| `a -> b` by **reference** | tag `a` moves onto b's box | no |
| `a = b` by **value** | new box with b's contents, `a` goes on it | yes |
| `a := b` by **copy** | b's contents poured into the box `a` already sits on | no |

```start
var x is number
var y is number
x -> 7
y -> x        # y shares x's box
x := 9        # pour 9 into that box
print(x, y)   # 9 9   (with y = x instead of y -> x: 9 7)
```

- Watch out: `:=` changes a box other tags may sit on. Not Python's walrus `:=`.
- Python: `=` is always "move the tag onto that box". New box with equal contents -> copy explicitly (`.copy()`, `copy.deepcopy`).

## Types
- **Type** = what a box holds and what can be done with it.
- Python: **dynamic typing** (checked while running; the box has a type, a tag can point at anything). Start: **static typing** (`var x is number`; `x = 'a'` is a compile error). Dynamic = quicker to write, static = mistakes caught earlier.

| | Start | Python |
|---|---|---|
| numbers | `number` (no int/decimal split) | `int`, `float` (`2.` is a float), `bool` |
| text | `char` (single quotes), `string` (double quotes) | `str` (no char type: `'h'` is a str of length 1) |
| complex | define yourself | `tuple`, `list` |

- A declared Start variable already holds a "zero" box.
- **Simple** types (numbers, booleans) vs **complex** (built from other boxes: `str`, `tuple`, `list`); built-in or custom. Start has no built-in complex types:

```start
type coordinate contains number[2]     # exactly 2 numbers
type guesses contains number[*]        # any number, grows like a Python list

var point is coordinate
point -> coordinate(3, 4)
```

- **Sequence** = ordered row of boxes; **index starts at 0**.
- Watch out: `("only")` is a string in brackets. One-item tuple: `("only",)`.

## Immutable vs mutable
- **Immutable**: never changes after creation; "changing" builds a new box and moves your tag. Python: `int`, `float`, `bool`, `str`, `tuple`. Mutable: `list`. Start has no immutable objects, so `:=` always works.
- String = printed page (print a new one to change it); list = whiteboard (everybody sees the latest scribble).

```python
a = "hello "
b = a                # two tags, one box
a += "world"         # NEW box, tag a moves; b untouched
print(a, b)          # hello world hello

x = [1, 2]
y = x
y.append(3)
print(x)             # [1, 2, 3]  (shared box)
```

- Watch out: immutable can hold mutable. `t = ([1], 2)`: `t[0].append(9)` works, `t[1] = 3` raises `TypeError`.

## Copies
- `b = a.copy()` (or `a[:]`, `list(a)`) = **shallow copy**: new outer box, items are the *same* boxes. `copy.deepcopy` copies inner boxes too.
- Watch out: `[x] * n` copies the tag, not the box. Repeating numbers/strings is safe, repeating lists is not.

```python
import copy
inner = [1]
outer = [inner, 2]
sh, dp = outer.copy(), copy.deepcopy(outer)
inner.append(9)
print(sh, dp)                        # [[1, 9], 2] [[1], 2]

grid = [[0] * 2] * 2
grid[0][0] = 5
print(grid)                          # [[5, 0], [5, 0]]
rows = [[0] * 2 for _ in range(2)]   # fresh row each time
rows[0][0] = 5
print(rows)                          # [[5, 0], [0, 0]]
```

### `==` vs `is`
- `==` equal contents; `is` the very same box. `[1, 2] == [1, 2]` True, `[1, 2] is [1, 2]` False. Compare values with `==`; use `is` for `None`. Start's pair: `==` / `===`.

## Operators and built-ins
- **Operator** = function written with symbols. **Method** = function belonging to an object: `obj.method(args)`.
- Start: every operator/function returns a new box; infix operators need own parentheses: `(1 + 3)` = `+(1, 3)`.

```start
var grade is number
grade -> 6.5
print(((grade > 6) & (grade < 7)))  # infix; true is 1, false is 0 -> 1
print(&(>(grade, 6), <(grade, 7)))  # prefix, same -> 1
```

- Start operators: `! & |`, `== < <= > >= ===`, `+ - * / % ^` (`^` = power), `++` (join strings), `[]`.
- Start built-ins: `input_number()`, `input_char()`, `input_string()`, `print`, `print_raw`, `len`.

### Python numbers and sequences
- `/` **always** float. `//` floor division, rounds **down** (`-7 // 2` = `-4`). `%` remainder. `**` power.
- `x[start:stop:step]`: stop never included; omitted = beginning, end, 1. `range` follows the same rule. `-1` = last. `+` joins, `*` repeats, `in` tests membership.

```python
print(7 / 2, 7 // 2, -7 // 2, 7 % 3, 6 / 3)    # 3.5 3 -4 1 2.0
grades = [4, 6, 8, 6, 7]
print(grades[0], grades[-1], grades[:2], grades[::2])   # 4 7 [4, 6] [4, 8, 7]
print(list(range(1, 13, 5)))                   # [1, 6, 11]
```

- Watch out: `input()` is always `str`; `"3" + "4"` = `"34"`. Convert: `int(...)`, `float(...)`.
- Watch out: `"-5".isdigit()` and `"2.5".isdigit()` are `False` -> bad check for negative/decimal input.

### Methods: who returns what
- Strings immutable -> methods return a **new** string: `upper`, `lower`, `strip`, `replace(old, new)`, `split(sep)`, `"-".join(list)`.
- List methods **mutate** and return `None`: `append`, `extend`, `insert(i, x)`, `remove(x)`. Exceptions: `pop`, `index`.

```python
nums = [3, 1, 2]
r = nums.sort()
print(r, nums)             # None [1, 2, 3]
print(sorted([3, 1, 2]))   # [1, 2, 3]  (new list, input untouched)
```

- Watch out: `scores = scores.append(5)` leaves `None`.

## Planning
- Work one example by hand, list steps, try to break the plan ("what if they type `six`?"), steps as comments, then code. When it misbehaves: write every variable's value after every line.

## Practice

??? question "Start: what does this print? Change one line so it prints `10 10 10`. (`a -> 4`, `b -> a`, `c = a`, `a := 10`, `print(a, b, c)`, all three declared `number`)"
    ??? success "Answer"
        `10 10 4`: `b` shares `a`'s box so `:=` changes both; `c = a` built its own box holding 4. Change `c = a` to `c -> a`.

??? question "Python: predict the output, then change one line so `a` stays `[1, 2, 3]` while `b` and `c` still grow. (`a = [1, 2, 3]`, `b = a`, `c = a[:]`, `b.append(4)`, `c.append(5)`, `print(a, b, c, a is b, a is c)`)"
    ??? success "Answer"
        `[1, 2, 3, 4] [1, 2, 3, 4] [1, 2, 3, 5] True False`. With `b = a.copy()`: `[1, 2, 3] [1, 2, 3, 4] [1, 2, 3, 5] False False`.
