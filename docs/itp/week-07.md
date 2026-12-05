# Week 7: Errors, Tests, Exceptions, Debugging

## Reading errors
- **Error** (Python: **exception**) stops the program and prints a **traceback** (trail of calls to the crash) plus the **error message** (`ErrorType: explanation`, last line).
- Read **bottom-up**: last line = *what*, line above = *where*, rest = how you got there. The *cause* is often in the call above ("who passed an empty list?").

```text
1.5
Traceback (most recent call last):
  File "demo.py", line 8, in <module>
  File "demo.py", line 6, in report
  File "demo.py", line 2, in average
    return sum(nums) / len(nums)
ZeroDivisionError: division by zero
```

- Here: `average`, line 2, called from `report` for group `[]` (`len([])` is 0); `1.5` printed before the crash. `~~~^^^` markers are just pointers.

| Error | Typical cause | Example |
|---|---|---|
| `SyntaxError` | invalid Python; found *before* anything runs | `for i in range(5)` (no colon) |
| `TypeError` | operation on wrong type | `"Hello" + 5` |
| `ValueError` | right type, unsuitable value | `int("abc")` |
| `ZeroDivisionError` | division by zero | `10 / 0` |
| `NameError` | name not defined in this scope | local used outside its function |
| `IndexError` | index outside the sequence | `[1, 2, 3][10]` |
| `KeyError` | dictionary key missing | `{}["a"]` |
| `FileNotFoundError` | file does not exist | `open("nope.txt")` |

- Watch out: `SyntaxError` is reported where Python *noticed* it. Unclosed bracket on line 3 is often blamed on line 4 -> if the flagged line looks fine, check the line above.

## Unit tests
- **Unit test** = tiny program calling one function with known inputs and checking the result. Module `unittest`.

```python
import unittest

def shout(text):
    return text.upper() + "!"

class TestShout(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(shout("hi"), "HI!")

if __name__ == "__main__":
    unittest.main()
```

- All pass -> nearly silent (`..`, `OK`). Otherwise a summary line per test (`E.F`) plus a block per problem: which test, failing line, traceback, expected vs actual (`AssertionError: 15 != 10`), then `FAILED (failures=1, errors=1)`.

- Outcomes: `ok` passed; `error` exception while the test ran (code crashed); `fail` no crash, wrong answer.

- Watch out: green tests only say "these examples work". Untested edge cases can still be broken.

## raise and try/except
- `raise` triggers an error on purpose when the program cannot sensibly go on. Pick the fitting type, write a helpful message.
- Course rule: **always name the error** in `except`. Bare `except:` swallows everything, also unexpected bugs and Ctrl-C. Several types: `except (ValueError, TypeError):`. Clauses checked top to bottom, the **first** match runs.

| Block | Runs when |
|---|---|
| `try` | always first |
| `except X` | the try raised an `X` |
| `else` | the try finished with **no** error |
| `finally` | **always**, error or not, even if nothing caught the error |

- Flow: `try` -> `else` (no error) or matching `except` -> `finally` -> carry on, or propagate.
- Keep `try` small (only the line that can fail). `else` is not guarded by the `except`, so bugs there aren't hidden.
- Unmatched error keeps travelling; inner `finally` still runs on the way out.
- `finally` runs *before* the function hands back its value. A `return` inside `finally` overrides the earlier one (avoid).

```python
def check_age(age):
    if age < 18:
        raise ValueError("Age must be 18 or older.")
    return "ok"

def show(text):
    try:
        print(10 / int(text))
    except ValueError:
        print("not a number")
    except ZeroDivisionError:
        print("zero")
    else:
        print("fine")
    finally:
        print("done")

try:
    check_age(10)
except ValueError as err:       # err = the exception object
    print("Problem:", err)      # Problem: Age must be 18 or older.

show("x")    # not a number / done
show("5")    # 2.0 / fine / done   (show("0"): zero / done)

try:
    try:
        int("x")
    except KeyError:
        print("inner")
    finally:
        print("fin")
except ValueError as e:
    print("outer", e)           # fin, then: outer invalid literal for int() with base 10: 'x'

def g():
    try:
        return "try"
    finally:
        return "finally"
print(g())                      # finally
```

- Watch out: wrong order. `except Exception` before `except IndexError` -> the specific one never runs (`IndexError` is an `Exception`, first match wins). Specific first.
- Watch out: `finally: f.close()` after `f = open(...)` in `try` -> `NameError` if `open` itself failed. Fix: `f = None` before `try` and close only `if f is not None`, or `with open(...) as f:` (closes for you).

## Debugging
- **Logic errors** run fine and give wrong answers with no message: the nasty kind. Crashes at least say where.

| Tool | Notes |
|---|---|
| test as you write | write a little, test, continue. `assert add(2, 3) == 5`: silent if true, `AssertionError` if false. Unit tests = organised version |
| print | check what you *think* the code does; delete afterwards |
| `logging` | levels `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`; filterable, can go to a file; better for bigger projects |
| paper | run by hand, write each variable after each line, draw which name points to which object |
| memory visualiser (Python Tutor) | step through, watch boxes and tags; good for aliasing bugs |
| IDE debugger | **breakpoint** (pauses), **Step Over** (run line, skip into calls), **Step Into** (go inside the call), **Step Out** (finish this function); inspect variables while paused |

- Workflow: read last traceback line, find the line (and the one before), guess a cause, test the guess, change **one** thing, re-run. Neat formatting helps; unreadable code hides bugs.

## Practice

??? question "Python: `moving_sum([1, 2, 3, 4], 2)` should be `[3, 5, 7]`. Write it with three asserts (normal, single element, window longer than the list -> `[]`). What does `range(len(nums) - k)` do?"
    ??? success "Answer"
        A list of length `n` has `n - k + 1` windows; `range` of a negative number is empty.
        ```python
        def moving_sum(nums, k):
            return [sum(nums[i:i + k]) for i in range(len(nums) - k + 1)]

        assert moving_sum([1, 2, 3, 4], 2) == [3, 5, 7]
        assert moving_sum([5], 1) == [5]
        assert moving_sum([1, 2], 3) == []
        print("all ok")
        ```
        With `range(len(nums) - k)` it returns `[3, 5]` and the first assert fails with a bare `AssertionError`: a logic error, only the test caught it.

??? question "Python: `withdraw(balance, amount)` raises `ValueError('amount must be positive')` for `amount <= 0`, `ValueError('insufficient funds')` if `amount > balance`, else returns the new balance. Write `attempt(balance, amount)` with try/except/else/finally: print `refused: <message>` and keep the balance on refusal, print the new balance on success, always print `receipt printed`."
    ??? success "Answer"
        Only `withdraw` in `try`; success in `else`; receipt in `finally` (runs even when `except`/`else` return).
        ```python
        def withdraw(balance, amount):
            if amount <= 0:
                raise ValueError("amount must be positive")
            if amount > balance:
                raise ValueError("insufficient funds")
            return balance - amount

        def attempt(balance, amount):
            try:
                new = withdraw(balance, amount)
            except ValueError as e:
                print("refused:", e)
                return balance
            else:
                print("ok, new balance", new)
                return new
            finally:
                print("receipt printed")

        attempt(100, 30)    # ok, new balance 70 / receipt printed
        attempt(70, 500)    # refused: insufficient funds / receipt printed
        ```
