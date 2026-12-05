# Week 4: Functions

## What a function is
- **Function** = named, reusable block: arguments in, **one** object out. Each **call** builds a fresh temporary "function box", destroyed when the call ends.
- Why: no repeated logic, big tasks split into small named pieces, a bug fixed in one place.

## Memory model of a call
- A function is a **blueprint for a memory object**; each call builds a new object with **named** members (arguments, locals). It is destroyed at the end -> locals never survive between calls, unreachable from outside.
- Three doors into the box: **arguments**, **return value**, **global variables** (Python only; Start has none). Use the first two.
- Passing a variable = assignment by reference: parameter and your variable point at the **same box**.
  - Mutating the object -> caller sees it (side effect).
  - Rebinding the local name -> caller doesn't.
  - `+=` differs by type: int -> new object; list -> extends the **same** list in place.
- Avoid side effects: work on a copy (`items.copy()`, `list(items)`) or build and return a new list.

```python
def add_item(items):
    items.append("x")        # mutates the shared box
def rebind(items):
    items = items + ["y"]    # NEW list, only the local tag moves
def inc(a):
    a += 1                   # int: new object
    return a
def grow(lst):
    lst += [0]               # list: in place

data, v, L = ["a"], 2, [1]
add_item(data); rebind(data)
print(data)                  # ['a', 'x']
print(inc(v), v)             # 3 2
grow(L)
print(L)                     # [1, 0]
```

## Return values
- Exactly **one** object (may be a container: tuple, list, Start sequence). `return` ends the function at once.
- Python: no `return` / bare `return` -> `None`. `return a, b` = `return (a, b)`, one tuple, can be **unpacked**.
- Start: must always return something; return type `void` when nothing useful comes back.
- `print` shows a value, only `return` hands it back.

```python
def split_time(total_seconds):
    return total_seconds // 60, total_seconds % 60

pair = split_time(135)
print(pair)                         # (2, 15)
minutes, seconds = split_time(135)
print(minutes, seconds)             # 2 15

def add(a, b):
    print(a + b)
total = add(2, 3)    # prints 5
print(total)         # None
```

- Watch out: `def square(x): result = x * x` has no `return` -> `square(4)` is `None`, `square(4) + 1` -> `TypeError`.
- Watch out: globals. Reading works; assigning needs `global counter`, otherwise `counter += 1` raises `UnboundLocalError` (Python treats it as a local with no value yet). Better: pass it in, return the new value.

## Writing functions
- Python: `def`, meaningful name, arguments in parentheses, colon, indented body. Empty body is a syntax error: use `pass` as placeholder.
- Start header: `function`, name, `is` + **return type** (always required), `contains start`. Then `arguments start ... end` with `var` declarations, local `var`s, `return`, final `end`.

```start
type numbers contains number[*]

function total_of is number contains start
    arguments start
        var values is numbers
    end
    var total is number
    var index is number
    total -> 0
    index -> 0
    while (index < len(values)) start
        total = (total + values[index])
        index = (index + 1)
    end
    return total
end

var nums is numbers
var result is number
nums -> numbers(4, 8, 15)
result -> total_of(nums)
print(result)            # 27
```

- Start also passes arguments/return values by reference; constructors store references. For an independent value use by-value `=` (`total = (...)` above).

| | Start | Python |
|---|---|---|
| define | `function f is rtype contains start ... end` | `def f(args):` |
| arguments | `arguments start ... end` block | in parentheses |
| return type | written explicitly | not written |
| nothing returned | still must `return` | `None` |
| passing | by reference | by reference |
| globals | none | allowed, discouraged |

## Structure
- **DRY** (Don't Repeat Yourself): repeated logic = repeated bugs, "fixed in one place but not the other". Put it in one function.
- Short functions (reader: about 30 lines max). Doing several things -> split off **helper functions**, one job each.
- Function = big sibling of a code block: groups lines *and* gives a reusable name; good names replace comments.
- Fewer indentation levels read better. **Guard clauses** return early instead of nesting:

```python
def check(a, b):
    if a <= 0 or b <= 0:
        return None
    return a + b
```

## Names

| For | Do | Example |
|---|---|---|
| variables | nouns, descriptive, `snake_case` | `total_price`, `lives_left` |
| functions | verbs | `calculate_total`, `send_email` |
| numbers in code | name magic numbers | `speed_limit = 20`, not bare `20` |
| everything | one consistent style, no near-twins | not `user_list` next to `user_lst` |

- No abbreviations or single letters (loop counter `i` is fine). No reserved words (`def`, `class`, `return`); if forced, add underscore (`class_`).
- Bad: `CalculateTotalPrice` with `totalPrice`, `itemList` (mixes PascalCase and camelCase). Better: `calculate_total_price`, `total_price`, `item_list`.
- Watch out: don't shadow built-ins (`sum`, `list`, `max`, `print`): `sum = 10` then `sum([1, 2])` -> `TypeError: 'int' object is not callable`.
- Start reserved words: `arguments`, `contains`, `else`, `end`, `function`, `if`, `is`, `return`, `start`, `type`, `var`, `while`, plus type names and built-ins like `print`, `len`.

## Practice

??? question "Start: write a function `larger` taking two numbers and returning the bigger one. Call it with two variables and print the result."
    ??? success "Answer"
        ```start
        function larger is number contains start
            arguments start
                var a is number
                var b is number
            end
            var best is number
            best = b
            if (a > b) start
                best = a
            end
            return best
        end

        var x is number
        var y is number
        var result is number
        x -> 3
        y -> 8
        result -> larger(x, y)
        print(result)
        ```
        Prints `8`.

??? question "Python: `add_bonus` should append `10` to the caller's list but `marks` stays `[4, 6]`. Why, and what is the fix? (`def add_bonus(scores): scores = scores + [10]`)"
    ??? success "Answer"
        `scores + [10]` builds a new list and moves only the local name; the caller's tag never moves. Mutate instead:
        ```python
        def add_bonus(scores):
            scores.append(10)

        marks = [4, 6]
        add_bonus(marks)
        print(marks)    # [4, 6, 10]
        ```
