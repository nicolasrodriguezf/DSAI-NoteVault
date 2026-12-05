# Week 3: Conditionals, Loops, Comments

## Conditionals
- **Condition** = anything true or false; a conditional uses it to choose which block runs.

| | Start | Python |
|---|---|---|
| `if`, `if-else` | yes | yes |
| `if-elif-else` (first true branch of many) | **no** | yes |
| block | `start ... end` | colon + indentation |
| true / false | `1` / `0` | `True` / `False` |

- Start comparisons give `1`/`0`; `(score > 10)` and prefix `>(score, 10)` both valid.

```start
var score is number
var bonus is number
score -> 12
bonus -> 0
if (score > 10) start
    bonus = 5
end
print(score, bonus)        # 12 5
```

### elif
- Checked top to bottom; the **first** true branch runs, the rest is skipped even if also true. `else` = catch-all. Separate `if`s are all checked.

```python
x = 7
if x > 5:
    print("A")
if x > 3:
    print("B")
if x > 5:
    print("C")
elif x > 3:
    print("D")
# -> A, B, C (one per line)
```

- Watch out: order. `if temp > 10` before `elif temp > 25` swallows it (`temp = 30` gives mild, never hot). Strictest condition first.
- Start has no `elif`: nest `if-else` inside `else` (`end else start` glues blocks):

```start
var temp is number
temp -> 18
if (temp > 25) start
    print("hot")
end else start
    if (temp > 10) start
        print("mild")
    end else start
        print("cold")
    end
end
# prints mild
```


- Watch out: if no branch assigns a variable it never exists (`if False: secret = 1` then `print(secret)` -> `NameError`). Give it a default *before* the `if`.

## Loops
- **Loop** repeats a block. `while` = unknown number of rounds; for-each = walk a collection / known count (Python only). Start counting loop = `while` + counter.

### while
- Condition checked **before every round**; false at once -> body runs zero times. The body must eventually make it false, else **infinite loop**.
- Variable keeps its last value after the loop.

```start
var total is number
var count is number
total -> 0
count -> 1
while (count < 6) start
    total = (total + count)
    count = (count + 1)      # forget this: infinite loop
end
print(total)                 # 15
```

```python
n = 5
while n > 0:
    n -= 2
print(n)    # -1   (n keeps its last value)
```

### for-each (Python)
- `range(stop)`, `range(start, stop)`, `range(start, stop, step)`: stop **never included**. Default step +1; counting down needs a negative step.
- Which loop: "for each item" -> `for`; "until something happens" -> `while`.

```python
for i, color in enumerate(["red", "green"]):
    print(i, color)                      # 0 red / 1 green
print(list(range(2, 10, 3)), list(range(5, 0)), list(range(3, 0, -1)))
# [2, 5, 8] [] [3, 2, 1]
```

## Code blocks and scope
- **Code block** = a few lines doing one job (read input, validate, compute, one whole `if`, one whole loop). Needing a paragraph to describe it -> it is several blocks.
- Python: indentation defines membership of `if`/`while`/`for`/`def`. Start: `start` / `end`.
- Slides link blocks to scope, but in real Python **only functions (and classes) create a new scope**. `if`/`while`/`for` bodies don't: variables live on.

```python
for i in range(3):
    last = i * 10
print(i, last)     # 2 20
```

## Comments
- Ignored by the computer, written for humans. `#` in both languages.

| Kind | Job | Looks like |
|---|---|---|
| **Structuring** | plan before coding; delete or promote later | `# Ask for the first grade` |
| **Documentation** | say *what* the code is for | header, docstring, block comment, inline comment |
| **Clarification** | explain *how* a tricky line works | `#` at end of line |
| **Annotation** | temporary reminder | `# TODO:`, `# FIXME:`, `# NOTE:` |

- Documentation says what, not how a built-in works: `# Ask the user for the first grade`, not `# input() returns a string`.
- Four sizes: **header** (top of file: contents, author), **docstring** (function), **block comment** (1-2 lines above a code block, most important for now), sparing **inline comment**.
- Structuring trick: paper plan as `#` lines first, then fill in code.

```python
def to_fahrenheit(celsius):
    """Convert Celsius to Fahrenheit.

    :param celsius: temperature in degrees Celsius
    :return: temperature in degrees Fahrenheit
    """
    return celsius * 9 / 5 + 32
```

- Watch out: `while count < 3` without colon = `SyntaxError`. Start equivalent: missing `start`, or `end` without partner.

## Practice

??? question "Start: ask for a target number. Starting from 1, double until the value is at least the target; print how many doublings."
    ??? success "Answer"
        ```start
        var target is number
        var value is number
        var steps is number
        target -> input_number()
        value -> 1
        steps -> 0
        while (value < target) start
            value = (value * 2)
            steps = (steps + 1)
        end
        print(steps)
        ```
        Target 100: value goes 1, 2, 4, ... 128 -> `7`.

??? question "Python: for `temps = [4, 2, 1, -3, 5, -8]` print the index of the first reading below zero (`-1` if none) and how many are below zero, on one line."
    ??? success "Answer"
        ```python
        temps = [4, 2, 1, -3, 5, -8]
        first, count = -1, 0
        for i, t in enumerate(temps):
            if t < 0:
                count += 1
                if first == -1:
                    first = i
        print(first, count)    # 3 2
        ```
        No `break` (it would stop the counting): record the index only while `first` is still `-1`.
