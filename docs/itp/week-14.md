# Week 14: Python shortcuts (f-strings, match, comprehensions, `__name__`, unpacking)

## f-strings
- `f"..."` with expressions in braces; any expression works.

```python
name, age = "Alice", 25
print(f"My name is {name} and I am {age}.")   # -> My name is Alice and I am 25.
print(f"Next year I will be {age + 1}.")      # -> Next year I will be 26.
```

- After `:` comes the **format spec**:

| Spec | Example | Result |
|---|---|---|
| `.2f` | `f"{3.14159:.2f}"` | `3.14` |
| `>6` / `<5` / `^6` | `f"{42:>6}"` | `'    42'` (right / left / centred in that width) |
| `05d` | `f"{7:05d}"` | `00007` |
| `,` | `f"{1234567:,}"` | `1,234,567` |
| `.1%` | `f"{0.256:.1%}"` | `25.6%` |

- `f"{x = }"` prints `x = 5` (debugging). `{{` / `}}` = literal braces. Older: `"{} is {}".format(a, b)`.
- Watch out: without the `f` prefix braces are plain text: `x = 5` -> `print("{x}", f"{x}", f"{x * 2:>4}|")` gives `{x} 5   10|`.

### Raw strings
- `\n` = newline, `\t` = tab in a normal string (breaks Windows paths). **Raw string** `r"..."` keeps backslashes; `fr"..."` combines with f-string. Cannot end in a single backslash.

```python
folder = "new_folder"
print(fr"C:\{folder}\test.txt")      # -> C:\new_folder\test.txt
```

## match, ternary, comprehensions
- **`match`** (3.10+): compares one value against cases; `case _` = default; **no fall-through** (first match runs, then done, no `break`).

```python
match value:
    case 1:
        print("one")
    case 3:
        print("three")
    case _:
        print("something else")
```

- **Ternary**: `value_if_true if condition else value_if_false`; `label = "Adult" if age >= 18 else "Minor"`. Simple choices only. Not `cond ? A : B`.
- **Comprehension**: `[expression for item in iterable if condition]` (`if` optional).

| Kind | Syntax |
|---|---|
| list | `[i ** 2 for i in range(5)]` |
| dict | `{i: i ** 2 for i in range(5)}` |
| set | `{i % 2 for i in range(5)}` -> `{0, 1}` |
| generator expression | `(i ** 2 for i in range(5))` |

- Generator expression = week 11 generator in one line: lazy, nothing stored, single-use.

```python
g = (i for i in range(3))
print(sum(g), sum(g))                            # -> 3 0   second sum finds it exhausted
print([i ** 2 for i in range(10) if i % 2 == 0]) # -> [0, 4, 16, 36, 64]  filter before squaring
```
- Watch out: `{}` is an empty **dict**; use `set()`. `{x for ...}` is a set, `{k: v for ...}` a dict.
- Watch out: `print(some_generator)` shows `<generator object ...>`; use `list(...)`.

## `__name__`
- Every module has `__name__`: `"__main__"` if the file is **run** directly; the module name (file name without `.py`) if **imported**.

```python
# example.py
print("name is", __name__)

def greet():
    print("Hello from example.py!")

if __name__ == "__main__":
    print("This is the main program.")
    greet()
```
- `python example.py` -> `name is __main__`, `This is the main program.`, `Hello from example.py!`.
- Imported (`import example`, `example.greet()`) -> `name is example`, `Hello from example.py!`; the guarded block is skipped.
- Why: import functions/classes without starting a demo, test or game. Reusable code at top level, "go" code under the guard.
- `__file__` = path of the current file (e.g. `os.path.dirname(__file__)`).

## Packing and unpacking
- **Packing**: several values -> one tuple. A function returns one object: `return 0, 1` returns `(0, 1)`.
- **Unpacking**: spread a sequence over names; counts must match, else `ValueError`.

```python
def test():
    return 0, 1          # packs into (0, 1)

a, b = test()            # unpacks
q, r = divmod(17, 5)     # 3, 2
a, b = b, a              # swap: pack right side, unpack onto left
```

### Star
- In an **expression** `*seq` expands items. On the **left of `=`**, `*name` collects the rest into a list (can be empty; list even when unpacking a string).

```python
seq = [1, 2, 3]
print([0, *seq])             # -> [0, 1, 2, 3]  (seq unchanged)
print(seq)                   # -> [1, 2, 3]
print(*seq)                  # -> 1 2 3  (three separate arguments)

first, *rest = [1, 2, 3, 4]      # first=1, rest=[2, 3, 4]
head, *middle, last = range(5)   # head=0, middle=[1, 2, 3], last=4

a, *b = [1]                      # a=1, b=[]
*c, d = "xyz"                    # c=['x', 'y'], d='z'
# x, y = [1, 2, 3]               # ValueError: too many values to unpack (expected 2)
```
- Same idea as `*args`; `**` for dicts (`f(**d)` passes key/value pairs as keyword arguments).
- Watch out: `print(x)` prints the list, `print(*x)` its items as separate arguments. `return a, b` returns **one** tuple.

## Practice

??? question "`summary(nums)`: return first, last and the sum of everything in between using star unpacking. Then label each number `"odd"`/`"even"` with a comprehension containing a ternary and print without brackets."
    ??? success "Answer"
        ```python
        def summary(nums):
            first, *middle, last = nums
            return first, last, sum(middle)

        nums = [3, 9, 4, 1, 7]
        lo, hi, inner = summary(nums)
        print(lo, hi, inner)                                # -> 3 7 14
        labels = ["odd" if n % 2 else "even" for n in nums]
        print(labels)                                       # -> ['odd', 'odd', 'even', 'odd', 'odd']
        print(*labels, sep=",")                             # -> odd,odd,even,odd,odd
        ```

??? question "Turn `["ann:7", "bo:x", "cy:9", "dee", "eli:7.5"]` into `(name, score)` pairs, skip and report malformed ones, print a ranking best first with `enumerate`."
    ??? success "Answer"
        `split(":")` unpacking fails with `ValueError` on a missing colon, `float` on a bad number: one `except` covers both.
        ```python
        raw = ["ann:7", "bo:x", "cy:9", "dee", "eli:7.5"]
        scores = []
        for line in raw:
            try:
                name, score = line.split(":")
                scores.append((name, float(score)))
            except ValueError:
                print("skipped:", line)
        scores.sort(key=lambda p: p[1], reverse=True)
        for rank, (name, score) in enumerate(scores, start=1):
            print(f"{rank}. {name:<5}{score:>5.1f}")
        # -> skipped: bo:x
        # -> skipped: dee
        # -> 1. cy     9.0
        # -> 2. eli    7.5
        # -> 3. ann    7.0
        ```
