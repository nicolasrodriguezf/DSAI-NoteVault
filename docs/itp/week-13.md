# Week 13: Items vs attributes, inheritance

## Items vs attributes
- **Items**: `obj[key]`, collections, key/index can be computed at run time. **Attributes**: `obj.name`, properties of one modelled thing, names fixed in the source.

```python
items = [10, 20, 30]
print(items[0])                  # item of a list

stats = {"damage": 50, "speed": 10}
print(stats["damage"])           # item of a dict

class Player:
    def __init__(self):
        self.damage = 50

print(Player().damage)           # attribute
```

| | Items | Attributes |
|---|---|---|
| Syntax | `obj[key]` | `obj.name` |
| Use for | collections, keys/indices decided at run time | properties of one modelled thing |
| Hook | `__getitem__`, `__setitem__` | normal lookup (`__setattr__` on assignment, `__getattr__` only as fallback) |

- Watch out: `d.damage` on a dict -> `AttributeError`; `player["damage"]` -> `TypeError`. Own class accepts brackets via `__getitem__` / `__setitem__`.
- Pick an attribute by string: `getattr(o, "n")`, `setattr(o, "n", v)`, `getattr(o, "n", default)`.

```python
p = Player()
setattr(p, "damage", 100)
print(getattr(p, "damage"))      # -> 100
```
- Start language is the reverse: attributes use brackets, methods use dots (see the Start reference).

### Getters and setters
- Plain attribute accepts anything; getter/setter validates. Leading `_` = internal by convention.

```python
class Player:
    def __init__(self):
        self._damage = 50
    def get_damage(self):
        return self._damage
    def set_damage(self, value):
        if value < 0:
            raise ValueError("Damage cannot be negative")
        self._damage = value
```
- Watch out: `p._damage = -5` still works and skips validation. (`@property` is the fancier route; course uses explicit getters/setters.)

## Inheritance
- **Child class** (subclass) takes everything from the **parent** (base class, superclass), adds or replaces parts: `class Child(Parent):`.
- Child objects use anything from the parent; the parent never sees child-only things. Lookup: own class first, then up.

```python
class Animal:
    def sound(self):
        return "generic"
    def speak(self):
        return "I say " + self.sound()

class Dog(Animal):               # Dog is-an Animal
    def sound(self):             # overrides Animal.sound
        return "Bark"

print(Dog().speak(), "|", Animal().speak())                 # -> I say Bark | I say generic
print(isinstance(Dog(), Animal), isinstance(Animal(), Dog)) # -> True False
```
- `speak` is written once, but `self.sound()` finds the child's override when `self` is a `Dog`.
- `isinstance(obj, Cls)`: true for the class and all ancestors. `issubclass(Child, Parent)` compares classes.
- Every class inherits from **`object`** (defaults `__init__`, `__repr__`, `__eq__`). `class A:`, `class A():`, `class A(object):` are identical. Default repr: `<__main__.A object at 0x...>`; own `__repr__` overrides.

### super()
- Extend the parent's method instead of replacing it:

```python
class Base:
    def __init__(self, value):
        self.value = value

class Child(Base):
    def __init__(self, value1, value2):
        super().__init__(value1)     # parent sets up its part
        self.value2 = value2
```
- Watch out: child `__init__` without `super().__init__(...)` -> parent's setup never runs -> `AttributeError: 'Child' object has no attribute 'value'`.
- Watch out: `super().method(args)`, not `super().method(self, args)`.
- Inherited `__init__` calling `self.setup()` runs the child's override if `self` is the child class (`Q(P)` overriding `setup` -> `Q().x` is the child's value).

### Multiple inheritance and MRO
- `class D(B, C):` inherits from both. Search order = **MRO**: class itself, then parents left to right (`D.__mro__`). `super()` follows it -> use `super()` instead of naming the parent.

```python
class A:
    def hi(self): return "A"
class B(A):
    def hi(self): return "B>" + super().hi()
class C(A):
    def hi(self): return "C>" + super().hi()
class D(B, C):
    def hi(self): return "D>" + super().hi()

print(D().hi())    # -> D>B>C>A
```
- Order is D, B, C, A, object. `B`'s `super()` goes to `C`: "next in the MRO of the object", not "my parent".

### Extending built-ins
```python
class UniqueList(list):
    def __setitem__(self, index, value):
        if value in self:
            raise ValueError("Value already exists")
        super().__setitem__(index, value)

u = UniqueList([1, 2, 3])
u.append(3)          # works: append never calls __setitem__
print(u)             # -> [1, 2, 3, 3]
# u[0] = 2           # ValueError
```
- Watch out: only overridden methods change; other ways of modifying don't go through your check.

## Is-a or has-a
- Sentence test: "Car **is a** Vehicle" -> inherit. "Car **has an** Engine" -> **composition**: hold the object as an attribute.

```python
class Engine:
    def start(self):
        return "Engine started!"

class Car:
    def __init__(self):
        self.engine = Engine()        # has-a
    def drive(self):
        return self.engine.start() + " Driving."
```
- Rules of thumb: keep parents simple, always `super()`, don't reach for inheritance by default.

## Practice

??? question "Base `Shape(name)` with `area()` returning 0 and `describe()` using `self.area()`. Add `Rectangle(w, h)` and `Square(side)` without repeating code."
    ??? success "Answer"
        `Square` only calls `super().__init__(side, side, "square")`; `describe` uses `self.area()`, so each class's own version wins.
        ```python
        class Shape:
            def __init__(self, name):
                self.name = name

            def area(self):
                return 0

            def describe(self):
                return f"{self.name} with area {self.area():.1f}"

        class Rectangle(Shape):
            def __init__(self, w, h, name="rectangle"):
                super().__init__(name)
                self.w, self.h = w, h

            def area(self):
                return self.w * self.h

        class Square(Rectangle):
            def __init__(self, side):
                super().__init__(side, side, "square")

        for s in [Shape("blob"), Rectangle(2, 3), Square(4)]:
            print(s.describe())
        # -> blob with area 0.0
        # -> rectangle with area 6.0
        # -> square with area 16.0
        ```

??? question "Subclass `list` as `CappedList(cap)` raising `OverflowError` when it would grow past `cap`; both `append` and `extend` must obey."
    ??? success "Answer"
        `extend` does not call `append`, so override both; loop `self.append(item)` in `extend`.
        ```python
        class CappedList(list):
            def __init__(self, cap):
                super().__init__()
                self.cap = cap

            def append(self, item):
                if len(self) >= self.cap:
                    raise OverflowError("full")
                super().append(item)

            def extend(self, items):
                for item in items:
                    self.append(item)

        c = CappedList(3)
        c.append(1)
        c.extend([2, 3])
        for action in (lambda: c.append(4), lambda: c.extend([5])):
            try:
                action()
            except OverflowError as e:
                print("error:", e)   # -> error: full  (twice)
        print(c, len(c))             # -> [1, 2, 3] 3
        ```
