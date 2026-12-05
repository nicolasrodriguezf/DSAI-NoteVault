# Week 6: Methods

## Methods
- **Method** = function inside a class, works on *that object's* data. Call: `obj.method(args)`. In the memory picture it sits in the object's namespace next to the attribute names.
- Method vs function: needs one object's data -> method. General helper belonging to nobody (`sum`, maths utility) -> function. Reads nicely: `acc.deposit(50)` not `deposit(acc, 50)`.

## Python
```python
class Account:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):          # changes state, returns nothing
        self.balance = self.balance + amount

    def summary(self):                  # returns a value
        return f"{self.owner}: {self.balance}"

acc = Account("Kim", 100)
acc.deposit(50)
print(acc.summary())      # Kim: 150
```

- `acc.deposit(50)` = `Account.deposit(acc, 50)` -> definition has one more parameter (`self`) than the call has arguments. Other methods inside a method: `self.deposit(10)`.
- Watch out: missing `self` in the definition.

```python
class Dog:
    def bark():
        print("Woof")

Dog().bark()   # TypeError: Dog.bark() takes 0 positional arguments but 1 was given
```

- Watch out: missing `self.` makes a throw-away local; the attribute is untouched (reading bare `level` -> `NameError`).

```python
class Tank:
    def __init__(self):
        self.level = 0

    def fill(self, litres):
        level = self.level + litres    # should be self.level = ...

t = Tank()
t.fill(5)
print(t.level)    # 0
```

- Watch out: `acc.deposit` without brackets is the method object, not a call. `self.total` and `total` are different names.

## Start
- Not in the standalone Start reference; follows the course reader/lecture pattern.
- Methods are defined *inside* the `type` block next to the members:

```start
type tank contains start
    var level is number

    function fill is void contains start
        arguments start
            var litres is number
        end
        this["level"] -> (this["level"] + litres)
        return
    end
end

var t is tank
t -> tank(0)
t.fill(5)
print(t["level"])        # 5
```

- Instance is **`this`**, not listed among the arguments.
- Members use brackets (`this["level"]`), the *call* uses a dot (`t.fill(5)`).
- Return type mandatory; no default return value -> a method giving nothing back is `void` and ends with bare `return`.
- Arguments in an `arguments start ... end` block like any Start function.
- Own scope: members reached via `this`, never as bare names.

## Who touches attributes
- Reach an attribute from outside (`acc.balance = -999`) or from a method (`self.balance`). Course rule: **use attributes inside the class**; for *changing* them, almost never assign from outside, write a method and call it. (Getters/setters come later.)
- Why: the class controls its own data (balance later stored in cents -> edit one class, not every poking line), and a method can refuse nonsense:

```python
class Thermostat:
    def __init__(self):
        self.target = 20

    def set_target(self, value):
        if value < 5 or value > 30:
            raise ValueError("target out of range")
        self.target = value

t = Thermostat()
t.set_target(22)      # not: t.target = 22
```

- Same for objects inside objects: `Car` asks `self.engine.describe()` instead of reading the engine's attributes.

```python
class Engine:
    def __init__(self, cylinders):
        self.cylinders = cylinders

    def describe(self):
        return f"{self.cylinders}-cylinder engine"

class Car:
    def __init__(self, engine):
        self.engine = engine

    def describe(self):
        return "Car with " + self.engine.describe()

print(Car(Engine(4)).describe())     # Car with 4-cylinder engine
```

## Built-in methods

| Strings (immutable: **return a new string**) | Lists (mutable: **change the list**) |
|---|---|
| `s.upper()`, `s.lower()` | `l.append(x)` add at end |
| `s.strip()` remove outer whitespace | `l.remove(x)` delete first match |
| `s.replace(old, new)` | `l.sort()` sort in place |
| `s.split(sep)` makes a list | `l.pop(i)` remove and return item `i` (last if no `i`) |
| | `l.index(x)` position of first match |

```python
s = "  Hi there "
s.upper()                       # result thrown away, s unchanged
t = s.strip().replace("i", "o")
print(repr(s), repr(t))         # '  Hi there ' 'Ho there'

nums = [3, 1, 2]
out = nums.sort()
print(out, nums)                # None [1, 2, 3]

nums = [1, 2, 3]
print(nums, nums.pop(0), nums)  # [2, 3] 1 [2, 3]  (same list; pop ran before print)
```

- Watch out: `names = names.sort()`, `items = items.append(x)` leave `None`. `remove` raises `ValueError` if missing; `pop` on an empty list raises `IndexError`.
- Start cannot delete from a sequence: build a new sequence and copy what you keep.

## Practice

??? question "Python: `Elevator(top)` starts at floor 0 with `up(n)` and `down(n)` that move and return `True`, but change nothing and return `False` if the move leaves floors `0..top`. Try `up(3)`, `up(3)`, `down(3)`, `down(1)` on `Elevator(5)`."
    ??? success "Answer"
        Check the *target* floor first with an early `return False`, then assign.
        ```python
        class Elevator:
            def __init__(self, top):
                self.floor = 0
                self.top = top

            def up(self, n):
                if self.floor + n > self.top:
                    return False
                self.floor = self.floor + n
                return True

            def down(self, n):
                if self.floor - n < 0:
                    return False
                self.floor = self.floor - n
                return True

            def __repr__(self):
                return f"Elevator(floor = {self.floor}, top = {self.top})"

        lift = Elevator(5)
        print(lift.up(3), lift)     # True Elevator(floor = 3, top = 5)
        print(lift.up(3), lift)     # False Elevator(floor = 3, top = 5)
        print(lift.down(3), lift)   # True Elevator(floor = 0, top = 5)
        print(lift.down(1), lift)   # False Elevator(floor = 0, top = 5)
        ```

??? question "Python: write `tidy(text)` turning `'   hELLO    wORLD   from   PYTHON  '` into `'Hello world from python'`. Does the original change? What does `[3, 1, 2].sort()` return?"
    ??? success "Answer"
        ```python
        def tidy(text):
            words = text.strip().lower().split()
            return " ".join(words).capitalize()

        raw = "   hELLO    wORLD   from   PYTHON  "
        print(repr(tidy(raw)))      # 'Hello world from python'
        print(repr(raw.strip()))    # 'hELLO    wORLD   from   PYTHON'  (raw untouched)
        nums = [3, 1, 2]
        out = nums.sort()
        print(out, nums)            # None [1, 2, 3]
        ```
        `split()` without argument splits on any whitespace run. String methods build new strings; `sort` works in place and returns `None`.
