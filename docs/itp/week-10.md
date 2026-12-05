# Week 10: Function features and loop control

## Default arguments
- **Default argument** = value a parameter takes when the caller leaves it out.
- In a `def`, parameters with defaults go **after** those without: `def bad(unit="m", value)` -> `SyntaxError` (parameter without a default follows parameter with a default).

```python
def greet(name="Student"):
    print(f"Hello, {name}!")

greet()          # -> Hello, Student!
greet("Julia")   # -> Hello, Julia!
```

### Mutable default trap
- Default is created **once, when `def` runs**, not per call. Harmless for `0`/`"hi"`; for a list, every call using the default gets the **same** list.

```python
def pack(thing, bag=[]):       # one list, made at definition time
    bag.append(thing)
    return bag

print(pack("Apple"))     # -> ['Apple']
print(pack("Banana"))    # -> ['Apple', 'Banana']   surprise
```

- Fix: default `None`, build the object inside.

```python
def pack(thing, bag=None):
    if bag is None:
        bag = []              # fresh list per call
    bag.append(thing)
    return bag
```
- Test `is None`, not `if not bag`: otherwise an empty list the caller passed on purpose gets replaced.
- Example: `log(msg, history=[])` returning `len(history)`; `log("a"), log("b"), log("c", []), log("d")` -> `1 2 1 3` (call 3 passes its own list, shared one untouched).

## Named (keyword) arguments
- `parameter=value` in the call: order irrelevant, set only what you need, rest keep defaults.

```python
def display_info(name, age=30, city="Unknown"):
    return f"{name}, {age}, {city}"

display_info("Alice")                          # defaults for age and city
display_info(name="Alice", city="Amsterdam")   # skip age
display_info(city="Rome", name="Eva")          # any order
display_info("Bo", city="Oslo")                # positional first, then named
```

- In a **definition**: defaults last. In a **call**: positional first, then named.
- Watch out: `display_info(name="Bo", "Oslo")` -> `SyntaxError` (positional after keyword). Same parameter twice, `display_info("Bo", name="Cy")` -> `TypeError`.
- `show(a, b=2, c=3)`: `show(1)` -> `1 2 3`; `show(1, c=9)` -> `1 2 9`; `show(c=0, a=5)` -> `5 2 0`.
- `*args` (extra positional, tuple) and `**kwargs` (extra named, dict) exist; out of scope for grading.

## Lambda
- **Lambda** = anonymous function: `lambda <args>: <expression>`; value of the expression is returned, no `return`, no statements.
- Mostly used as a throw-away function for `key=` in `sorted`, `max`, `min` ("compare by this instead").

```python
sq = lambda x: x * x
print(sq(4))      # -> 16

names = ["Charlie", "alice", "Bob"]
print(sorted(names))                           # -> ['Bob', 'Charlie', 'alice']  capitals first
print(sorted(names, key=lambda s: s.lower()))  # -> ['alice', 'Bob', 'Charlie']
print(max(names, key=len))                     # -> Charlie
print(min([(1, "z"), (2, "a")], key=lambda p: p[1]))   # -> (2, 'a')
```
- Functions are ordinary values: can be parameters or defaults (`def apply(v, func=lambda v: v + 1)`).
- Watch out: one expression only (no `x = 1`, loops, `return`); otherwise use `def`. `sorted` is stable: ties keep original order.

## Getters and setters
- Convention: leading underscore (`_name`) = internal. Access via **getter** (returns value) and **setter** (changes it, can **validate**).

```python
class Temp:
    def __init__(self, celsius):
        self._c = celsius

    def get_c(self):
        return self._c

    def set_c(self, celsius):
        if celsius < -273.15:          # below absolute zero
            print("too cold")
            return
        self._c = celsius

t = Temp(20)
t.set_c(-500)        # -> too cold
print(t.get_c())     # -> 20  (rejected, unchanged)
```
- Why: **encapsulation** (data + code together, internals hidden), **abstraction** (callers need only method names), **flexibility** (store birth date, compute age in `get_age()`, no caller breaks).
- Watch out: private is only a promise. `t._c = -999` works. (`@property` exists in standard Python; not covered.)

## Combining operators
- `x op= y` = update `x` from its own value; `x += 3` is `x = x + 3`.

| Operator | Same as |
|---|---|
| `+=`, `-=`, `*=` | `x = x + y`, `x = x - y`, `x = x * y` |
| `/=`, `//=`, `%=`, `**=` | divide (float), floor-divide, remainder, power, then assign |
| `&=`, `\|=` | bitwise and / or, then assign |

```python
balance = 100
balance *= 1.05           # -> 105.0

x = 7
x //= 2                   # -> 3
x *= 1.5                  # -> 4.5
x **= 2                   # -> 20.25
x %= 4                    # -> 0.25

flags = 0b0001
flags |= 0b0010
print(bin(flags))         # -> 0b11
```
- Watch out: `/=` always gives a float. `y += 1` on a nonexistent name -> `NameError` (must read `y` first).
- Watch out: on a **list**, `+=` mutates in place; `lst = lst + [4]` makes a new list. Visible with an alias; tuples always build a new object.

```python
a = [1, 2]; b = a
a += [3]
print(b)          # -> [1, 2, 3]   same list
c = [1, 2]; d = c
c = c + [3]
print(d, c)       # -> [1, 2] [1, 2, 3]
```

## pass, continue, break

| Keyword | Effect |
|---|---|
| `pass` | placeholder, does nothing (`def later(): pass`, `class Empty: pass`) |
| `continue` | skip rest of **this** iteration, go to next |
| `break` | leave the loop; only the **innermost** loop |

- `continue` handles the skip case first so the main code stays unindented. `while True:` loops usually end via `break`.
- `for i in range(6)` with `if i % 2 == 0: continue` and `if i == 5: break`, printing `i` -> `1 3`.
- Watch out: `continue` in a `while` skips the update -> infinite loop. Put `i += 1` before `continue`.
- Leave nested loops: put them in a function and `return`.

```python
def contains(matrix, target):
    for row in matrix:
        for item in row:
            if item == target:
                return True      # leaves both loops and the function
    return False
```
- Loop `else` runs only if the loop ended **without** `break` (standard Python):

```python
for n in [3, 5, 7]:
    if n % 2 == 0:
        break
else:
    print("no even number")      # -> printed: no break happened
```

## Practice

??? question "Write `make_record(message, level="INFO", tags=None)` returning dict `msg`/`level`/`tags`; `tags` must end with the lowercase level, and two calls must never share a list."
    ??? success "Answer"
        ```python
        def make_record(message, level="INFO", tags=None):
            if tags is None:
                tags = []
            tags.append(level.lower())
            return {"msg": message, "level": level, "tags": tags}

        print(make_record("start"))                # -> {'msg': 'start', 'level': 'INFO', 'tags': ['info']}
        print(make_record("oops", level="ERROR"))  # -> {'msg': 'oops', 'level': 'ERROR', 'tags': ['error']}
        print(make_record("hi", tags=["x"]))       # -> {'msg': 'hi', 'level': 'INFO', 'tags': ['x', 'info']}
        ```

??? question "`scores = [("Mia", 80), ("Bo", 95), ("Al", 80), ("Zed", 70)]`: sort (a) highest score first, ties by name; (b) by name length, longest first."
    ??? success "Answer"
        A key may return a tuple; negate the number to sort it descending.
        ```python
        scores = [("Mia", 80), ("Bo", 95), ("Al", 80), ("Zed", 70)]
        print(sorted(scores, key=lambda s: (-s[1], s[0])))
        # -> [('Bo', 95), ('Al', 80), ('Mia', 80), ('Zed', 70)]
        print(sorted(scores, key=lambda s: len(s[0]), reverse=True))
        # -> [('Mia', 80), ('Zed', 70), ('Bo', 95), ('Al', 80)]
        ```
