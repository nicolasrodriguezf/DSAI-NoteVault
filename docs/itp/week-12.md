# Week 12: Files, `with`, matplotlib

## Resources and `with`
- A file object is a **handle**, not the content. `open()` gives the handle; `.read()` / `.readlines()` give content. `print(f)` shows the handle.
- Files, DB connections, sockets are **resources** that must be given back (else locked or leaked).
- Manual way: `try ... finally` (`finally` runs even after an error):

```python
file = open("example.txt", "r")
try:
    content = file.read()
finally:
    file.close()
```

- `with` = the same in two lines; file closed on leaving the block, error or not:

```python
with open("example.txt", "r") as file:
    content = file.read()
```

- Works with any **context manager** (object with `__enter__` and `__exit__`); `as file` binds what `__enter__` returns.
- Keep the block small: only file access inside, processing after.

```python
with open("data.txt") as f:
    text = f.read()            # only the file access inside
numbers = text.split(",")      # processing outside
```
- Exception inside `with` -> file still closed (`f.closed` is `True` afterwards).

## Opening files
- **Plain text file** = raw characters only (`.txt`, logs, CSV); Word/PDF are not. `open(path, mode)` returns a file object.

| Mode | Meaning | File missing | Existing content |
|---|---|---|---|
| `'r'` (default) | read | `FileNotFoundError` | kept |
| `'r+'` | read and write | error | kept; writing starts at current position |
| `'w'` | write | created | **erased on open** |
| `'a'` | append | created | kept, new text at the end |

- Add `b` for binary (`'rb'`, `'wb'`). File has a **position** marker: after `read()` it is at the end, a second `read()` returns `''`.
- Watch out: `'w'` empties the file immediately, even if nothing is written. Add with `'a'`. Example: write `"x"`, append `"y"`, open with `'w'` and `pass` -> file is `''`.

## Reading and writing
```python
with open("example.txt") as f:
    content = f.read()           # ONE string

with open("example.txt") as f:
    lines = f.readlines()        # list of lines, each ending in "\n"

with open("example.txt") as f:
    for line in f:               # one line at a time: good for big files
        print(line.strip())

with open("out.txt", "w") as f:
    f.write("one string\n")
    f.writelines(["Line 1\n", "Line 2\n"])   # no newlines added either
```

- `write` / `writelines` add **no** `"\n"`. `write` takes **only strings**: `f.write(5)` -> `TypeError`; use `str(5)` or an f-string.
- Example: write `"a,b\n"`, `"c"`, `"d\n"` -> `readlines()` is `['a,b\n', 'cd\n']` ("c" and "d" glue together), then `read()` -> `''` (at the end).
- Watch out: `read()` gives a string, `readlines()` a list; looping over a string goes character by character.
- Watch out: Windows backslash paths need a raw string `r"C:\data\x.txt"` or forward slashes. `FileNotFoundError` -> check the working directory.
- String methods return **new** strings, reassign:

```python
items = "apple,banana,cherry".split(",")     # -> ['apple', 'banana', 'cherry']
clean = [line.strip() for line in lines]     # strip removes trailing "\n" too
fixed = "apple,banana".replace("banana", "mango")
```

### Storing whole objects
- **Serialize** to bytes and load back; binary mode.

```python
import pickle
with open("data.pkl", "wb") as f:
    pickle.dump({"nums": [1, 2, 3]}, f)
with open("data.pkl", "rb") as f:
    loaded = pickle.load(f)
```
- NumPy: `np.save("a.npy", arr)` / `np.load("a.npy")`. Python-only, fragile across versions: short-term storage.
- Watch out: only unpickle trusted files (loading can run code). Portable data: `json` (structured), `csv` (tables).

## matplotlib
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 20, 25, 30]
plt.plot(x, y, color="blue", linestyle="--", marker="o", label="growth")
plt.title("Line plot example")
plt.xlabel("X axis")
plt.ylabel("Y axis")
plt.grid(True)
plt.legend()                  # shows the label= texts
plt.savefig("example.png")    # BEFORE show
plt.show()
```

| Plot | Call | Use |
|---|---|---|
| line | `plt.plot(x, y)` | y against x |
| bar | `plt.bar(x, y)`, `plt.barh` (horizontal) | compare categories |
| histogram | `plt.hist(data, bins=5)` | distribution of values |
| scatter | `plt.scatter(x, y)` | individual points |
| heatmap | `plt.imshow(matrix, cmap="viridis")` + `plt.colorbar()` | 2D array as colours |

- `imshow` origin is **top-left** (row 0 on top, like a matrix).
- Watch out: `savefig` after `show` may save an empty figure. Save first.
- Watch out: `label=` shows nothing without `plt.legend()`.
- Watch out: several plot calls before one `show()` land on the **same axes**; `plt.figure()` starts a new one.

## Practice

??? question "Log lines look like `10:00 temp=20.5`, some are broken (`temp=oops`, or no `temp=`). Write `average_temp(path)` returning `(average, bad_line_count)`, average `None` if no line is valid."
    ??? success "Answer"
        `split("temp=")[1]` raises `IndexError`, `float("oops")` raises `ValueError`.
        ```python
        def average_temp(path):
            total, count, bad = 0.0, 0, 0
            with open(path) as f:
                for line in f:
                    try:
                        value = line.split("temp=")[1].strip()
                        total += float(value)
                        count += 1
                    except (IndexError, ValueError):
                        bad += 1
            return (total / count if count else None), bad

        with open("log.txt", "w") as f:
            f.write("10:00 temp=20.5\n10:05 temp=oops\n10:10 reboot\n10:15 temp=21.5\n")
        print(average_temp("log.txt"))   # -> (21.0, 2)
        ```

??? question "Write a text file, read it back, count word frequencies in a dict, write the 2 most common words with counts to a second file (one per line), read that back and print it."
    ??? success "Answer"
        ```python
        text = "the cat and the dog and the bird"
        with open("words.txt", "w") as f:
            f.write(text)

        counts = {}
        with open("words.txt") as f:
            for word in f.read().split():
                counts[word] = counts.get(word, 0) + 1

        top = sorted(counts.items(), key=lambda pair: pair[1], reverse=True)[:2]
        with open("top.txt", "w") as f:
            for word, n in top:
                f.write(f"{word} {n}\n")
        with open("top.txt") as f:
            print(f.read())
        # -> the 3
        # -> and 2
        ```
