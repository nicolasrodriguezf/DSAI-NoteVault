# Week 11: Class attributes, dunder methods, iterators and generators

## Class attributes
- **Class attribute**: written in the class body (outside methods), one copy shared by all; exists even with zero objects. **Instance attributes**: `self.x = ...` in `__init__`, per object.

```python
class Example:
    shared_value = 42            # class attribute

    def __init__(self, name):
        self.name = name         # instance attribute

print(Example.shared_value)      # -> 42, no object needed
print(Example("t").shared_value) # -> 42, found via the class
```

- Reading `obj.attr`: object first, then its class.
- Writing: `ClassName.attr = v` changes it for everyone; `obj.attr = v` never touches the class value, it creates a **shadow** attribute on that object only.
- `Cat.lives = 9`; `a.lives = 1`; `Cat.lives = 7` -> `a.lives` is 1, `b.lives` is 7.

### Counter pattern
```python
class Enemy:
    count = 0                    # how many were ever created
    def __init__(self, name):
        self.name = name
        Enemy.count += 1         # through the CLASS name
```
- Bug: `self.n += 1` with class `n = 0` reads the class value, adds 1, writes a new **instance** attribute. `x, y = Bad(), Bad()` -> `Bad.n, x.n, y.n` = `0 1 1`.
- Watch out: `del obj` does not lower a counter unless you write that code.
- Watch out: a **mutable** class attribute (list/dict) is shared: `a.toys.append("ball")` shows up on `b.toys` (append assigns nothing). Per-object collections go in `__init__`.
- Uses: class constants, counters, default settings objects may override.

## Dunder methods
- **Dunder** (`__len__`): hook Python calls when you use normal syntax (`len()`, `print()`, `==`, `+`, `()`). Call `len(obj)`, never `obj.__len__()`. Missing hook -> `TypeError`.

```python
class Bag:
    def __init__(self, items):
        self.items = items
    def __len__(self):
        return len(self.items)

print(len(Bag([1, 2, 3])))   # -> 3
```

| You write | Python calls | Note |
|---|---|---|
| `Cls(...)` | `__init__` | sets up the new object |
| `print(o)`, `str(o)` | `__str__` | for humans; falls back to `__repr__` |
| `repr(o)`, shell, inside lists | `__repr__` | for developers; ideally the code that rebuilds it |
| `len(o)` | `__len__` | |
| `bool(o)` | `__bool__`, else `__len__` | truthy unless one says otherwise |
| `==`, `!=` | `__eq__`, `__ne__` | default `==` is `is`; `!=` defaults to "not `==`" |
| `<`, `<=`, `>`, `>=` | `__lt__`, `__le__`, `__gt__`, `__ge__` | |
| `+ - * / // % **` | `__add__`, `__sub__`, `__mul__`, `__truediv__`, `__floordiv__`, `__mod__`, `__pow__` | return a **new** object |
| `-a`, `abs(a)` | `__neg__`, `__abs__` | |
| `o(...)` | `__call__` | object becomes callable |
| `for`, `iter`, `next` | `__iter__`, `__next__` | see below |

- `__str__` / `__repr__` must **return** a string, not print. `print` uses `__str__`; a list shows elements with `__repr__`. Only `__repr__` defined -> used everywhere.

```python
class Money:
    def __init__(self, amount):
        self.amount = amount
    def __add__(self, other):
        return Money(self.amount + other.amount)   # a NEW object
    def __repr__(self):
        return f"Money({self.amount})"
    def __str__(self):
        return f"${self.amount}"

m = Money(1) + Money(2)      # = Money(1).__add__(Money(2))
print(m, [m])                # -> $3 [Money(3)]
```

### Comparisons
- With only `__eq__` and `__lt__` defined: `V(1) == V(1)`, `V(1) != V(2)` (derived), `V(2) > V(1)` (Python flips to `V(1) < V(2)`) all `True`; `V(1) <= V(1)` -> `TypeError` (no `__le__`).
- Recipe: define `__eq__` and one of `__lt__`/`__gt__`, build `__le__` as `self == other or self < other`, etc. `sorted` and `max` need only `__lt__`.
- Watch out: no `__eq__` -> `V(1) == V(1)` is `False` (different boxes). Defining `__eq__` makes the class **unhashable** (no set/dict-key use) unless `__hash__` is defined too.

### Callable objects
```python
class Power:
    def __init__(self, base):
        self.base = base
        self.last = None
    def __call__(self, exponent):
        self.last = self.base ** exponent
        return self.last

p = Power(2)
print(p(3), p(4), p.last)    # -> 8 16 16
```

## Iterators and generators
- **Iterable**: can be looped over. **Iterator**: hands out values one at a time, remembers position. `for x in thing:` =
    1. `it = iter(thing)` (calls `__iter__`)
    2. `next(it)` repeatedly (calls `__next__`)
    3. stops quietly on `StopIteration`
- A list is a book (each loop gets a fresh bookmark); an iterator is a bookmark (second loop gets nothing, already at the end).

### Loopable class
- **A: object is its own iterator.** Position lives in the object -> used up after one loop.

```python
class Countdown:
    def __init__(self, start):
        self.current = start
    def __iter__(self):
        return self
    def __next__(self):
        if self.current <= 0:
            raise StopIteration      # the "no more" signal
        self.current -= 1
        return self.current + 1

c = Countdown(3)
print(list(c), list(c))              # -> [3, 2, 1] []
```
- **B: hand out a fresh iterator.** `__iter__` builds a new iterator object each call, or returns `iter(self.data)`. Loops repeatably.
- **C: `__iter__` as a generator.** Shortest way to get B.

### Generators
- Function containing `yield` = **generator function**. Calling it runs nothing, returns a generator object (an iterator). Each `next()` runs to the next `yield`, hands over the value, **pauses** with locals intact. Falling off the end raises `StopIteration`.
- Values are **lazy** (one at a time): works for huge or endless sequences, far less code than an iterator class. Single-use.

```python
def evens():
    n = 0
    while True:          # infinite, tiny memory
        yield n
        n += 2

for x in evens():
    if x > 6:
        break
    print(x, end=" ")    # -> 0 2 4 6
```

```python
g = (n * n for n in range(3))
print(list(g), list(g))      # -> [0, 1, 4] []   exhausted, no error

class Squares:
    def __init__(self, n):
        self.n = n
    def __iter__(self):
        for i in range(self.n):
            yield i * i

s = Squares(4)
print(list(s), list(s))      # -> [0, 1, 4, 9] [0, 1, 4, 9]   each loop starts a new generator
```
- Watch out: `print(gen())` shows `<generator object ...>`; wrap in `list(...)`.
- Watch out: forgetting `raise StopIteration` in `__next__` -> endless loop; raising too early truncates.
- Watch out: `next()` on an exhausted generator raises `StopIteration`, not `None`.
- Generators underlie comprehensions (week 14) and line-by-line file reading (week 12).

## Practice

??? question "Class `Shop` with class attribute `tax = 0.20` and `price_with_tax(price)` (rounded to 2). Two shops `a`, `b`; print the price of 10 for both; set `Shop.tax = 0.10`; then `a.tax = 0.0`. Explain."
    ??? success "Answer"
        `Shop.tax = ...` changes it for all; `a.tax = 0.0` shadows only on `a`.
        ```python
        class Shop:
            tax = 0.20

            def __init__(self, name):
                self.name = name

            def price_with_tax(self, price):
                return round(price * (1 + self.tax), 2)

        a, b = Shop("A"), Shop("B")
        print(a.price_with_tax(10), b.price_with_tax(10))   # -> 12.0 12.0
        Shop.tax = 0.10
        print(a.price_with_tax(10), b.price_with_tax(10))   # -> 11.0 11.0
        a.tax = 0.0
        print(a.price_with_tax(10), b.price_with_tax(10))   # -> 10.0 11.0
        ```

??? question "Generator `windows(items, k)` yielding every run of `k` neighbouring items (slices). Average each window of `[1, 2, 3, 4, 5]`, `k = 3`. What for a sequence shorter than `k`?"
    ??? success "Answer"
        Start index `i` in `range(len(items) - k + 1)`; empty range -> yields nothing.
        ```python
        def windows(items, k):
            for i in range(len(items) - k + 1):
                yield items[i:i + k]

        for w in windows([1, 2, 3, 4, 5], 3):
            print(w, sum(w) / 3)
        # -> [1, 2, 3] 2.0
        # -> [2, 3, 4] 3.0
        # -> [3, 4, 5] 4.0
        print(list(windows("abc", 5)))   # -> []
        ```
