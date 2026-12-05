# Week 9: Recursion

## Idea
- **Recursion** = function solves a problem by calling itself on a **smaller** version of the same problem.
- **Base case**: answers directly, no further calls. **Recursive case**: shrinks the input toward the base case. No (or unreachable) base case -> `RecursionError`.
- Pending calls sit on the **call stack**; each has its own parameters/locals, so no running-total variable is needed. Answers combine while **unwinding**.

```python
def total(numbers):
    if not numbers:                          # base case: empty list
        return 0
    return numbers[0] + total(numbers[1:])   # first item + (trust: sum of the rest)

print(total([3, 2, 1]))    # -> 6
```
- Unwinding: `total([])`=0, `[1]`=1+0=1, `[2,1]`=2+1=3, `[3,2,1]`=3+3=6.
- `numbers[1:]` builds a new list each call. For a plain sum a loop is as good; recursion pays off on branching/nested data (trees, nested lists).

## Mental model: trust the recursive call
- Assume the call on the smaller input already works; don't unroll it (same logic as induction). Decide only:
    1. smallest input and its answer (base case)
    2. given the answer for a slightly smaller input, how to get mine (combine step)
- 5 steps: base case -> setup **before** the call (often nothing) -> recursive call(s) on smaller instances -> **after** the call: combine results -> return.
- Sanity checks on the call: **functionality** (what does one call compute), **input** (strictly closer to base case?), **output** (type the caller expects?).
- Watch out: `def forever(n): return forever(n + 1)` never shrinks -> `RecursionError`. Default limit about 1000 frames (`sys.getrecursionlimit()`); a correct but very deep recursion hits it too.
- Watch out: forgetting `return` (`numbers[0] + total(numbers[1:])`) -> every call returns `None` -> `TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'`.

## Fibonacci
- `F(0)=0`, `F(1)=1`, `F(n)=F(n-1)+F(n-2)`. Two base cases because the recursive case looks back two steps.

```python
def fib(n):
    if n < 2:                      # base cases: 0 -> 0, 1 -> 1
        return n
    return fib(n - 1) + fib(n - 2)

print([fib(i) for i in range(8)])    # -> [0, 1, 1, 2, 3, 5, 8, 13]
```
- Call tree of `fib(4)`: `fib(4)` -> `fib(3)`, `fib(2)`; `fib(3)` -> `fib(2)`, `fib(1)`; each `fib(2)` -> `fib(1)`, `fib(0)`. Leaves are base cases.
- `fib(2)` is computed twice: values are recomputed over and over -> very slow for larger `n`. (Outside the course: remembering results fixes it.)

## Before vs after the call
- Where the work sits decides the order: **before** = on the way down, **after** = while unwinding.

```python
def count_down(n):
    if n == 0:
        print("go")
        return
    print(n)               # BEFORE the call
    count_down(n - 1)

def count_up(n):
    if n == 0:
        return
    count_up(n - 1)
    print(n)               # AFTER the call
```
- `count_down(3)` prints `3 2 1 go`; `count_up(3)` prints `1 2 3`.
- `f(n)` returning `f(n-1) + str(n)` (base `""`) gives `'123'` for `f(3)`: deepest call finishes first.
- `g(n)`: `0` if `n <= 0` else `n + g(n - 2)`: `g(5)`=5+3+1+0=9, `g(4)`=4+2+0=6.
- `h(n)` printing `n` before and after the recursive call (`n > 0`): `h(2)` prints `2 1 0 0 1 2`.

## Merge sort
- Length 0 or 1 is already sorted (base case). Else split in half, sort each half recursively, **merge** two sorted lists by repeatedly taking the smaller front element. Merging `[0, 8]` and `[2, 3]` -> 0, 2, 3, then leftover 8: `[0, 2, 3, 8]`. Needs both inputs already sorted.

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    return merge(merge_sort(arr[:mid]), merge_sort(arr[mid:]))

def merge(left, right):
    result = []
    i = j = 0                              # a pointer into each list
    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])                # one of these two is empty
    result.extend(right[j:])
    return result

orig = [5, 2, 9, 1, 5, 6]
print(merge_sort(orig), orig)              # -> [1, 2, 5, 5, 6, 9] [5, 2, 9, 1, 5, 6]
print(merge_sort([]), merge_sort([7]))     # -> [] [7]
```
- Splitting is the recursive part (down); the real sorting happens in `merge` while unwinding (up).
- `arr[:mid]` stops before `mid`, `arr[mid:]` starts at it: nothing lost or duplicated (`arr[mid+1:]` would drop one).
- Input is not modified (slices copy, `merge` builds a new `result`).

## Tower of Hanoi
- `n` disks on one rod, biggest at the bottom; move the tower to another rod, one disk at a time, never a disk on a smaller one.
- Insight: move top `n-1` out of the way, move the big disk, move the `n-1` back on top. The **roles** of the rods rotate between the two calls.

```python
def hanoi(n, source, target, auxiliary):
    if n == 1:
        print(f"Move disk 1 from {source} to {target}")
        return
    hanoi(n - 1, source, auxiliary, target)      # clear top n-1 onto the spare rod
    print(f"Move disk {n} from {source} to {target}")
    hanoi(n - 1, auxiliary, target, source)      # put them back on top

hanoi(2, "A", "C", "B")
# -> Move disk 1 from A to B
# -> Move disk 2 from A to C
# -> Move disk 1 from B to C
```
- `n` disks need `2**n - 1` moves (3 disks: 7).

## Nested data
- Item not a list -> leaf (base case); else recurse into each item.

```python
def count_leaves(x):
    if not isinstance(x, list):
        return 1
    return sum(count_leaves(item) for item in x)

print(count_leaves([1, [2, [3, 4]], 5]))    # -> 5
```

## Practice

??? question "Recursive `term`: `term(0)=0`, `term(1)=1`, `term(n)=term(n-1)+2*term(n-2)`. Print the first 7 terms."
    ??? success "Answer"
        Two base cases, since each term looks back two steps.
        ```python
        def term(n):
            if n == 0:
                return 0
            if n == 1:
                return 1
            return term(n - 1) + 2 * term(n - 2)

        print([term(n) for n in range(7)])   # -> [0, 1, 1, 3, 5, 11, 21]
        ```

??? question "Recursive `squash(s)`: collapse runs of equal neighbouring characters, `"aabbbcaa"` -> `"abca"`."
    ??? success "Answer"
        ```python
        def squash(s):
            if len(s) <= 1:
                return s
            if s[0] == s[1]:
                return squash(s[1:])
            return s[0] + squash(s[1:])

        print(squash("aabbbcaa"), repr(squash("")))   # -> abca ''
        ```
