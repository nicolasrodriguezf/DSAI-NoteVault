# Week 8: Modules and containers (list, array, set, dict)

## Modules
- **Module** = a `.py` file you `import` (functions, variables, classes). Own **namespace** -> names don't collide unless pulled in.
- **Package** = folder of modules; `numpy.random.randint` = package, sub-module, function.
- Own module: save `my_module.py`, `import my_module` from a file in the same folder, call `my_module.shout("hi")`.

| Form | Result | Use |
|---|---|---|
| `import math` | module, names stay inside | `math.pi` |
| `from math import pi` | that name copied into your namespace | `pi` |
| `import math as m` | alias | `m.pi` |
| `from math import *` | everything dumped into your namespace | `pi` |

- Watch out: `import *` silently overwrites a variable of yours called `sin` (or the other way round). No error, weird behaviour.

## Choosing a container
- **Data structure** = way of organising data so the needed operations are easy and fast.

| | list | NumPy array | set | dict |
|---|---|---|---|---|
| Ordered / indexed | yes | yes | no | by key |
| Duplicates | yes | yes | no | keys no, values yes |
| Size can change | yes | no (fixed) | yes | yes |
| Element types | mixed | one type | immutable only | values any, keys immutable |
| Good for | general purpose | fast number crunching | uniqueness, `in`, set maths | key -> value lookup |

- Course picture: list = chain of nodes (linked list), easy insert/remove; array access faster than list access. (CPython's `list` is really a dynamic array, so `lst[i]` is fast too; learn the course version for the exam.)
- Only previewed: **stack** (last in, first out), **queue** (first in, first out), **graph** (nodes + edges), **tree** (nodes with parent/children).

## NumPy arrays
- **Array** = elements of **one type**, contiguous block, **fixed size** -> fast numeric work. Build with `np.array`, not `ndarray` directly.

```python
import numpy as np
a = np.array([1, 2, 3, 4])                 # 1D, from a list
m = np.array([[1, 2, 3], [4, 5, 6]])       # 2D, from a list of lists
print(m.shape)                              # -> (2, 3)  rows, columns
print(np.zeros((2, 3)), np.ones((2, 4)))    # filled with 0.0 / 1.0
print(np.arange(0, 10, 2))                  # -> [0 2 4 6 8]  start, stop (excluded), step
print(np.linspace(0, 1, 5))                 # -> [0.   0.25 0.5  0.75 1.  ]  start, stop (included), count
```

- `arange` takes a step, excludes the end. `linspace` takes a count, includes the end.
- Slicing is `[rows, cols]` in **one** pair of brackets: `m[:, 1]` = second column `[2 5]`; `m[0:2, 1:3]` = `[[2 3] [5 6]]`. Assignment works: `a[1:3] = [20, 30]`.
- `m.reshape(3, 2)`: same numbers, new shape (total count must match, else error). `.flatten()` -> 1D.
- `np.sum / mean / max / min` summarise; `axis=0` goes down the columns, `axis=1` along the rows.
- Watch out: one type per array. `np.array([1, 2.5])` -> `[1.  2.5]` (all float); `np.array([1, "x"])` -> `['1' 'x']` (all text). Silent conversion.

### Element-wise operators
```python
x = np.array([1, 2, 3]); y = np.array([4, 5, 6])
print(x + y, x * y, x * 2)      # -> [5 7 9] [ 4 10 18] [2 4 6]
print(x @ y)                     # -> 32   dot product has its own operator
```
- `x * y` is not a dot product. Lists differ: `[1, 2, 3] * 2` repeats, `[1, 2] + [3]` concatenates. Same symbols, different meaning per container.
- **Broadcasting**: smaller array is stretched to fit; only works if shapes are compatible. A row of 3 is added to every row; a column of 2 is added to every column.
- A basic NumPy slice is a **view** (same data, writes change the original); a list slice is a **copy**. Independent array: `a[1:3].copy()`.

```python
a = np.array([1, 2, 3, 4]); s = a[1:3]; s[0] = 99
print(a)                     # -> [ 1 99  3  4]
l = [1, 2, 3, 4]; t = l[1:3]; t[0] = 99
print(l)                     # -> [1, 2, 3, 4]
```

## Sets
- **Set**: each element once, no index (`s[0]` is an error). Use: drop duplicates, fast membership, set maths.

```python
s = {1, 2, 3}
s.add(4); s.add(4)       # second add changes nothing
s.remove(2)              # KeyError if missing
s.discard(99)            # never complains
print(len(set("banana")), sorted(set("banana")))   # -> 3 ['a', 'b', 'n']
```

| Operation | Operator | Method |
|---|---|---|
| union | `a \| b` | `a.union(b)` |
| intersection | `a & b` | `a.intersection(b)` |
| difference (in a, not b) | `a - b` | `a.difference(b)` |
| symmetric difference (exactly one) | `a ^ b` | `a.symmetric_difference(b)` |

- `a = {1, 2, 3}`, `b = {3, 4, 5}`: `a | b` = `{1, 2, 3, 4, 5}`, `a & b` = `{3}`, `a - b` = `{1, 2}`, `b - a` = `{4, 5}`, `a ^ b` = `{1, 2, 4, 5}`.
- Watch out: print order not guaranteed (small ints often look sorted, strings vary per run). Use `sorted(s)`. `{1, 2, 3} == {3, 2, 1}` is `True`.
- Watch out: `{}` is an empty **dict**; empty set is `set()`. `seen = {}` then `seen.add(5)` -> `AttributeError`.

## Dictionaries
- **Dict**: key-value pairs; keys unique, values may repeat; fast lookup by key.

```python
ages = {"Ann": 20, "Bo": 22}
print(ages["Ann"])               # -> 20
print(ages.get("Cy"))            # -> None  (missing key, no crash)
print(ages.get("Cy", 0))         # -> 0     (own fallback)
ages["Cy"] = 19                  # new key
ages["Bo"] = 23                  # existing key: overwritten
ages.update({"Bo": 30, "Di": 1})
for name, age in ages.items():   # also .keys(), .values()
    print(name, age)
```

- `ages["Zed"]` on a missing key -> `KeyError`; `.get` is the safe version.
- `.keys()`, `.values()`, `.items()` return live **views**; wrap in `list(...)` for a real list.
- `in` on a dict tests **keys**: `"Ann" in ages` True, `20 in ages` False, `20 in ages.values()` True.
- Repeated key in a literal is no error, later value wins: `{"a": 1, "b": 2, "a": 3}` -> `{'a': 3, 'b': 2}`, length 2.
- Counter pattern:

```python
votes = ["a", "b", "a", "c", "b", "a"]
tally = {}
for v in votes:
    tally[v] = tally.get(v, 0) + 1
print(tally)      # -> {'a': 3, 'b': 2, 'c': 1}
```

### Allowed keys
- Set elements and dict **keys** must be **immutable** (hashable): if a list could change after insertion, "no duplicates" could silently break. Numbers, strings, tuples of immutables OK; dict values can be anything.

```python
ok = {(1, 2): "point"}       # tuple key works
bad = {[1, 2]: "point"}      # TypeError: unhashable type: 'list'
```

## Practice

??? question "Write `length_histogram(text)`: dict from word length to number of words with that length."
    ??? success "Answer"
        ```python
        def length_histogram(text):
            hist = {}
            for word in text.split():
                n = len(word)
                hist[n] = hist.get(n, 0) + 1
            return hist

        print(length_histogram("a bb cc d eee ff"))   # -> {1: 2, 2: 3, 3: 1}
        ```

??? question "Walker starts at (0, 0), moves U/D/L/R (y+1, y-1, x-1, x+1). Write `visits(path)`: dict position -> times visited, start included."
    ??? success "Answer"
        Tuples are hashable, so they work as keys.
        ```python
        def visits(path):
            pos = (0, 0)
            seen = {pos: 1}
            moves = {"U": (0, 1), "D": (0, -1), "L": (-1, 0), "R": (1, 0)}
            for step in path:
                dx, dy = moves[step]
                pos = (pos[0] + dx, pos[1] + dy)
                seen[pos] = seen.get(pos, 0) + 1
            return seen

        print(visits("URDL"))   # -> {(0, 0): 2, (0, 1): 1, (1, 1): 1, (1, 0): 1}
        print(visits("UDUD"))   # -> {(0, 0): 3, (0, 1): 2}
        ```
