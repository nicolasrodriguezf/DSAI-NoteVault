# Start cheat sheet

- **Start**: tiny statically typed teaching language: 3 types, 3 assignment operators, `if`, `while`, user types and functions. Compiler turns `.start` into `.py` ([Week 1](week-01.md)); ideas in [Week 2](week-02.md).

```text
python -m start_compiler.compile file.start
python file.py
```

## Rules
| Rule | Detail |
|---|---|
| comments | `#` |
| blocks | `start` ... `end` (indentation only cosmetic) |
| declare before use | `var <name> is <type>`; unassigned holds a "zero" (`0`, empty char, empty string) |
| literals | char `'a'` (single quotes), string `"hi"` (double), number `10`, `-3`, `0.5` |
| operators | every operator is a function: prefix `+(1, 2)` or infix `(1 + 2)`; **infix needs its own parentheses** |
| results | every operator/function returns a **new** memory object |
| passing | arguments and return values by reference |

## Types
| Type | Holds | Literals |
|---|---|---|
| `number` | any number (no int/float split) | `10`, `0.5` |
| `char` | one character | `'a'`, `65c` (ASCII code of `'A'`) |
| `string` | atomic text | `"hello"` |

## Assignment
| Operator | Name | Effect | New box? |
|---|---|---|---|
| `a -> b` | by reference | `a` points at `b`'s box | no |
| `a = b` | by value | new box with `b`'s value, `a` points to it | yes |
| `a := b` | by copy | `b`'s value poured into the box `a` already uses | no |

```start
var a is number
var b is number
var c is number
a -> 1
b -> a      # b shares a's box
c = a       # c gets its own box holding 1
a := 5      # rewrites the shared box
print(a, b, c)    # 5 5 1
```
- Default to `=`. `->` with constructors and to share. `:=` rarely: it also changes every other variable on that box.

## Operators
- True is `1`, false is `0`; in logic `0` is false, anything else true.

| Group | Operators | Example | Result |
|---|---|---|---|
| arithmetic | `+ - * /` | `(2 + 5)` or `+(2, 5)` | `7` |
| power / root | `^` | `^(4, 0.5)` | `2` |
| remainder | `%` | `(12 % 5)` | `2` |
| compare values | `== < <= > >=` | `(2 > 4)` | `0` |
| same box | `===` | `(a === b)` | `1` if same object |
| logic | `!` `&` `\|` | `((g > 6) & (g < 7))` | `0` or `1` |
| join strings | `++` | `("co" ++ "de")` | `"code"` |
| item | `[]` | `xs[0]` | first item |

- `==` compares values, `===` identity. `!` takes one argument: `!(0)` is `1`.
- `%` works in the compiler but is not in the complete language reference: check before relying on it.

## Built-in functions
| Function | Does |
|---|---|
| `print(a, b, ...)` | prints values separated by spaces; nested objects shown in `[]` |
| `print_raw(a, ...)` | raw dump of the values, no extra formatting |
| `len(x)` | number of elements (simple value has length 1) |
| `input_number()` | read a number (error otherwise) |
| `input_char()` | read one char (error otherwise) |
| `input_string()` | read a string |

```start
var name is string
print("Your name?")
name = input_string()
print("Hello", name)
```

## Own types
- No built-in lists; build them with `type`.

| Declaration | Meaning |
|---|---|
| `type T contains start ... end` | **record**: named members, access `r["x"]` |
| `type T contains number[2]` | exactly 2 items, index `0..1` |
| `type T contains number[*]` | any length; writing to index `len` appends |

```start
type coordinate contains start
    var x is number
    var y is number
end
type pair contains number[2]
type numbers contains number[*]

var p is pair
p -> pair(3, 4)
p[0] = 9
print(p, len(p))        # [9, 4] 2

var xs is numbers
xs -> numbers(1, 2, 3)
xs[3] = 4               # grows the sequence
print(xs)               # [1, 2, 3, 4]

var here is coordinate
here -> coordinate(0.5, 0.7)
here["x"] -> 0.2        # members accessed by name
```
- Use `->` with constructors (they already make a new box). `coordinate()` without arguments fills defaults; passing values is proper style.

## Functions
```start
function double is number contains start
    arguments start
        var x is number
    end
    var result is number
    result = *(x, 2)
    return result
end

var r is number
r -> double(21)
print(r)                # 42
```
- Header `function name is returnType contains start`; then `arguments start ... end`, locals, a `return`, closing `end`. A function must return something.
- Watch out: arguments/results are shared, not copied. If a function stores an argument inside a returned sequence and the caller later does `x := ...`, the stored item changes too. Use `=` inside the function for a real copy.

## Control flow
- Only `if`/`else` and `while`. No `elif`, no `for`.

```start
var n is number
n -> 3
if (n > 2) start
    print("big")
end else start
    print("small")
end

while >(n, 0) start
    print(n)            # 3, 2, 1
    n = (n - 1)
end
```

## Start vs Python
| Idea | Start | Python |
|---|---|---|
| typing | static, `var x is number` | dynamic, `x = 5` |
| numbers | one `number` | `int`, `float`, `bool`, ... |
| text | `char` `'a'`, atomic `string` `"..."` | `str` only |
| share a box | `a -> b` | `a = b` |
| new box, same value | `a = b` | `copy.deepcopy(b)` |
| overwrite a box | `a := b` | not available |
| operators | prefix or infix with `( )` | infix only |
| power | `^` | `**` |
| logic | `! & \|`, gives `0`/`1` | `not and or`, gives `True`/`False` |
| value / identity | `==` / `===` | `==` / `is` |
| join strings | `++` | `+` |
| blocks | `start` ... `end` | colon + indentation |
| more than 2 paths | nest `if-else` | `elif` |
| loops | `while` only | `while`, `for` |
| lists | `type T contains number[*]` | `list` |
| input | `input_number()` etc. | `input()` returns `str` |
| function | `function f is number contains start ... end` | `def f(x): ...` |
