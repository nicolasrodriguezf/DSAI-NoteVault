# Week 1: Setup, Running Code, Error Kinds

## Programs and languages
- Program = **input -> transformation -> output**. A computer is literal: vague wishes must become exact steps.
- Big middle part -> split into smaller steps. Describe one round, the computer repeats it.
- Two languages in the course:

| Language | Role |
|---|---|
| **Start** | small teaching language, compiled into Python. Cheat sheet: [Start language](start-language.md) |
| **Python** | the real language, used for most of the course |

## Files and folders
- Source code = **plain text** (`.py`, `.start`, `.txt`, `.csv`): only characters, no fonts or colours. Word/Excel files hide formatting data, so they are not code files. Test: Notepad shows no weird symbols.
- A program runs *from a location*; other files are found relative to it. One folder per exercise, related folders together:

```text
leiden_uni/
└── intro_to_programming/
    ├── week1/
    │   └── exercise1/
    │       ├── hello.start
    │       └── hello.py
    └── week2/
```

- Watch out: no spaces in file/folder names (`my_exercise`, not `my exercise`). Don't leave everything in Downloads.

## Terminal
- The terminal sits "in" one folder and looks for file names **in that folder**.

| Command | Does |
|---|---|
| `pwd` | print current folder |
| `ls` (Windows: `dir`) | list files here |
| `cd week1` | enter folder (relative path: starts from here) |
| `cd ..` | one folder up |
| `cd /home/me/uni` | absolute path: starts at the root, works from anywhere |

- TAB auto-completes names.
- Watch out: `can't open file ... No such file or directory` although the file exists -> terminal is in another folder. Check `pwd` and `ls`.

## Setup (once)
1. **Python**: Anaconda (Python + `conda` environment manager + most modules). Remove old Pythons first. Windows: add to PATH. Check: `python --version`.
2. **Start compiler** = a Python package, not a language install. In a terminal showing `(base)`:
   ```text
   pip install start_compiler
   conda install lark
   ```
   If `conda install lark` errors, use `pip install lark`.
3. **Editor**: PyCharm Community, with the Anaconda Python as interpreter (VS Code is possible). Colour highlighting for `.start` is optional.

## How code runs
- **Python** = interpreted: the interpreter reads the file and executes it.
- **Start** = compiled first: the compiler translates `.start` into a `.py`, and that file is run. A compiler never runs code, it only produces new code.
- Hello world is identical in both:

```start
print("Hello world!")
```

```python
print("Hello world!")
```

Terminal, from the folder containing the file:

```text
python -m start_compiler.compile hello.start     # creates hello.py next to it
python hello.py                                  # runs it
```

- Play button in PyCharm = types these commands for you. Python file: default "Current File" is enough. Start file: run configuration of type Python, pick **module** (not script), module `start_compiler.compile`, file path as parameter.
- Watch out: edit `.start` -> compile again -> run. Running `hello.py` alone shows the **old** output.
- Watch out: don't hand-edit the generated `.py`; the next compile overwrites it.
- Watch out: generated `.py` imports `start_compiler`. `ModuleNotFoundError: No module named 'start_compiler'` -> wrong interpreter.

## Syntax vs semantic errors
- Before running, the file is **parsed**: tokens (lexical analysis), then checked against the grammar (syntax analysis).
- **Syntax** = rules of structure (brackets closed, colons, indentation). **Semantics** = what the code means and does.

| Kind | When | Effect |
|---|---|---|
| syntax error | caught while parsing, before line 1 runs | nothing is printed |
| semantic (runtime) error | structure is valid, fails mid-run | earlier lines already ran |

```python
print("one")
print("two"
print("three")
# -> SyntaxError: '(' was never closed   (not even "one" is printed)
```

```python
print("one")
print("two")
x = 10 / 0
print("three")
# -> one, two, then ZeroDivisionError: division by zero (line 4 never runs)
```

- Typo in a name is semantic: `print("Hello " + nme)` -> `NameError: name 'nme' is not defined`.
- Read tracebacks from the bottom: error type, then line number.

## Practice

??? question "You are in `intro_to_programming`. You run `cd week1`, `cd exercise1`, `cd ..`, `ls`. Whose contents are listed?"
    ??? success "Answer"
        `week1`. The two `cd` commands go down to `exercise1`, `cd ..` climbs back up one level.

??? question "Write a Start program: ask for hours, print the seconds. Declare every variable first."
    ??? success "Answer"
        ```start
        var hours is number
        var seconds is number
        print("Hours?")
        hours -> input_number()
        seconds -> (hours * 3600)
        print("That is", seconds, "seconds")
        ```
        Input `2` -> `That is 7200 seconds`.
