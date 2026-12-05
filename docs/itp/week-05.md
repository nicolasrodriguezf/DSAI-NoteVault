# Week 5: Custom Types, Classes, Scope

## Complex types
- **Complex type** = box with compartments. Compartments found by:

| Found by | Name | Start | Python |
|---|---|---|---|
| position (0, 1, 2...) | sequence | `type t contains number[2]` | `list`, `tuple`, `str` |
| name (`"size"`, `"topping"`) | class-like | `type t contains start ... end` | `class` |

- Why: related data under one name, many copies from one definition, behaviour attached later (week 6).

### Start: named compartments
- Declare compartments like variables inside `start ... end`. Order irrelevant, each has its own type. Access with brackets and a **string**; types can contain types (chain brackets).

```start
type pizza contains start
    var size is number
    var topping is string
end
type order contains start
    var item is pizza
    var table is number
end

var dinner is pizza
var o is order
dinner -> pizza(30, "ham")      # constructor: build box, put tag on it
dinner["size"] -> 32            # re-point the "size" compartment
o -> order(dinner, 4)
o["item"]["size"] -> 28         # size of the pizza inside the order
print(dinner["size"])           # 28
```

- Constructor arguments are passed **by reference**: `o["item"]` and `dinner` are the *same* pizza, hence `28`. Independent pizza -> copy with `=` first. (`->` shares, `=` new box, `:=` pours into existing box.)
- Compile with `-n` -> printed objects show member names.

### Python: classes
- **Class** = blueprint; calling it builds an **instance**. Define, create, use.

```python
class Pizza:
    def __init__(self, size, topping):
        self.size = size
        self.topping = topping

    def __repr__(self):
        return f"Pizza(size = {self.size}, topping = {self.topping})"

dinner = Pizza(30, "ham")
dinner.size = 32
print(dinner)             # Pizza(size = 32, topping = ham)
```

- `__init__` = constructor, called by `Pizza(...)`.
- `self` = the instance being worked on; first parameter of every method; never passed by hand.
- `__repr__` returns a string (not prints). Without it: `<__main__.Pizza object at 0x...>`.
- Class names `CapitalisedLikeThis`, attributes `lower_with_underscores`. Objects can hold objects; check whether two tags lead to the same inner object.
- Watch out: `name = name` in `__init__` only assigns the parameter to itself -> `p.name` gives `AttributeError`. Need `self.name = name`.

## Scope
- Every memory object has its own **namespace** (names that belong to it). A name is valid in the namespace it was created in, or reached through its owner.
- Scope limits where a *name* works, not where an *object* lives: one object, many names in many scopes.

| Scope | Rule |
|---|---|
| local | names made in a function die when the call ends (`NameError` outside). Object members: reached via the object (`dinner.size`) |
| global | whole program = one big object. Python functions may *read* globals; Start only sees names of its own scope, never a global |
| module | `import math` puts a module object in global scope: `math.sqrt(4)` is `2.0`; bare `sqrt` -> `NameError` |
| block | none in Python or Start (C/Java have it). Loop variables survive the loop |

- Watch out: "no block scope" is not "always defined". A name assigned only in an `if` body that never ran doesn't exist (`NameError`).

### Assigning to globals
- `x = 20` inside a Python function creates a **new local** `x` hiding the global (**scope conflict**), unless `global x` is declared first.

```python
x = 10
def f():
    x = 20
    return x
def g():
    global x
    x = 30
print(f(), x)    # 20 10
g()
print(x)         # 30
```

- Watch out: `UnboundLocalError`. If a function assigns to a name *anywhere*, it is local for the **whole** function; reading it earlier fails. `count = count + 1` inside a function -> `cannot access local variable 'count' where it is not associated with a value`. Fix: pass in and return (better), or `global count`.
- Mutate vs rebind again; no `global` needed since no outer name is reassigned:

```python
scores = [1, 2]
def add(s):
    s.append(3)         # mutates shared list
def rebind(s):
    s = s + [4]         # new list, only local tag moves
def extend(s):
    s += [5]            # list +=: in place
add(scores); rebind(scores)
print(scores)           # [1, 2, 3]
extend(scores)
print(scores)           # [1, 2, 3, 5]
```

## Start vs Python

| | Start | Python |
|---|---|---|
| define a type | `type t contains start var x is number end` | `class T:` with `__init__` |
| build one | `v -> t(1)` | `v = T(1)` |
| read a member | `v["x"]` | `v.x` |
| function reads / changes a global | not possible | allowed / needs `global` |

## Practice

??? question "Python: classes `Book(title, pages)` and `Reader(name, current)`. Give one `Book` to Ann and Bob, set `bob.current.pages = 1`: what does Ann see? Give Cy a separate `Book` with the same title and pages and change his pages to 999: does Ann change?"
    ??? success "Answer"
        ```python
        class Book:
            def __init__(self, title, pages):
                self.title, self.pages = title, pages

        class Reader:
            def __init__(self, name, current):
                self.name, self.current = name, current

        book = Book("Dune", 612)
        ann, bob = Reader("Ann", book), Reader("Bob", book)
        bob.current.pages = 1
        print(ann.current.pages, bob.current is ann.current)   # 1 True
        cy = Reader("Cy", Book(book.title, book.pages))
        cy.current.pages = 999
        print(ann.current.pages, cy.current.pages)             # 1 999
        ```
        Ann and Bob hold the same book, so the change shows. Cy's book is a different object.

??? question "Python: global `visits = 0` with `visit()` adding 1; global list `log` with `note(msg)` recording a message. Which needs `global`? Then show the error from `visits = visits + 1` without the fix."
    ??? success "Answer"
        ```python
        visits = 0
        log = []
        def visit():
            global visits
            visits = visits + 1
        def note(msg):
            log.append(msg)        # mutation, no global needed
        def broken():
            visits = visits + 1    # assigned -> local, read before it exists
        visit(); visit(); note("a"); note("b")
        print(visits, log)         # 2 ['a', 'b']
        try:
            broken()
        except UnboundLocalError as e:
            print("UnboundLocalError:", e)
        # UnboundLocalError: cannot access local variable 'visits' where it is not associated with a value
        ```
        `visit` reassigns a name (needs `global`); `note` only mutates an object.
