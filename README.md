# C Learning Hub

> Based on *The C Programming Language*, 2nd Edition — Brian W. Kernighan & Dennis M. Ritchie (K&R ANSI C)

A structured self-study repo: lesson plan, notes, exercises, and flashcards.

---

## Lesson Plan

8 weeks · 2 lessons per week · mapped directly to K&R chapters

| Week | Lesson | K&R Section | Topic |
|------|--------|-------------|-------|
| 1 | 1 | Ch. 1.1–1.4 | Hello World, variables, arithmetic, `for` loops, symbolic constants |
| 1 | 2 | Ch. 1.5–1.9 | Character I/O (`getchar`/`putchar`), arrays, functions, return values |
| 2 | 3 | Ch. 1.10, 2.1–2.4 | External/auto variables, scope; data types, sizes, constants |
| 2 | 4 | Ch. 2.5–2.12 | Declarations, arithmetic/relational/logical ops, type conversions, bitwise, precedence |
| 3 | 5 | Ch. 3.1–3.4 | Statements & blocks, `if-else`, `else-if` chains, `switch` |
| 3 | 6 | Ch. 3.5–3.8 | `while`, `for`, `do-while`, `break`, `continue`, `goto` |
| 4 | 7 | Ch. 4.1–4.5 | Functions, non-integer return types, external variables, scope, header files |
| 4 | 8 | Ch. 4.6–4.11 | `static`, `register`, block structure, initialization, recursion, preprocessor |
| 5 | 9 | Ch. 5.1–5.4 | Pointers & addresses, pointers & function args, pointers & arrays, address arithmetic |
| 5 | 10 | Ch. 5.5–5.8 | Character pointers, pointer arrays, pointers to pointers, multi-dimensional arrays |
| 6 | 11 | Ch. 5.9–5.12 | Command-line args, function pointers, complex declarations |
| 6 | 12 | Ch. 6.1–6.7 | Structures, arrays of structs, pointers to structs, `typedef`, `union`, bit-fields |
| 7 | 13 | Ch. 7.1–7.5 | Standard I/O, `printf`/`scanf`, variable-length arg lists, file access (`fopen`/`fclose`) |
| 7 | 14 | Ch. 7.6–7.8 | Error handling (`stderr`, `exit`), line I/O, misc functions (string ops, math, random) |
| 8 | 15 | Ch. 8.1–8.4 | File descriptors, low-level I/O (`read`/`write`), `open`/`creat`/`close`, `lseek` |
| 8 | 16 | Ch. 8.5–8.7 | Directory listing example, storage allocator example, review & next steps |

---

## Progress

- [ ] **Week 1** — Getting Started
  - [ ] Lesson 1: Hello World → Symbolic Constants
  - [ ] Lesson 2: Character I/O → Functions
- [ ] **Week 2** — Types, Operators & Expressions
  - [ ] Lesson 3: Data Types & Scope
  - [ ] Lesson 4: Operators & Precedence
- [ ] **Week 3** — Control Flow
  - [ ] Lesson 5: `if-else`, `switch`
  - [ ] Lesson 6: Loops, `break`, `continue`
- [ ] **Week 4** — Functions & Program Structure
  - [ ] Lesson 7: Functions, Headers, External Variables
  - [ ] Lesson 8: `static`, Recursion, Preprocessor
- [ ] **Week 5** — Pointers & Arrays (Part 1)
  - [ ] Lesson 9: Pointers, Address Arithmetic
  - [ ] Lesson 10: Character Pointers, Multi-dimensional Arrays
- [ ] **Week 6** — Pointers (Part 2) & Structures
  - [ ] Lesson 11: CLI Args, Function Pointers, Declarations
  - [ ] Lesson 12: Structures, `typedef`, `union`
- [ ] **Week 7** — Input and Output
  - [ ] Lesson 13: `printf`/`scanf`, File I/O
  - [ ] Lesson 14: Error Handling, Line I/O, Misc Functions
- [ ] **Week 8** — UNIX System Interface
  - [ ] Lesson 15: Low-level I/O, File Descriptors
  - [ ] Lesson 16: Examples, Storage Allocator, Review

---

## Repository Structure

```
lessons/
  00_template.md        ← copy for each new lesson
  week1_lesson1.md
  week1_lesson2.md
  ...

flashcards/
  week1_getting_started.md
  week2_types_operators.md
  week3_control_flow.md
  week4_functions.md
  week5_pointers_part1.md
  week6_pointers_part2_structures.md
  week7_io.md
  week8_unix_io.md

exercises/
  week1/
    lesson1_hello.c           ← book examples you typed out
    lesson2_wordcount.c
    ex1-1_hello_mod.c         ← end-of-chapter exercises (K&R numbering)
    ex1-8_count_blanks.c
  week2/
  ...

quizzes/
tests/
```

---

## Flashcards

Flashcard files are in `flashcards/` and use [Obsidian Spaced Repetition](https://github.com/st3v3nmw/obsidian-spaced-repetition) format.

- Single-line card: `Question :: Answer`
- Multi-line card: question on one line, `?` on the next, answer below

Open any flashcard file in Obsidian and use the plugin's review mode to study.

---

## Setup

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install build-essential
gcc --version
```

### Linux (Fedora/RHEL)
```bash
sudo dnf install gcc
gcc --version
```

### macOS
```bash
xcode-select --install   # includes clang (works as gcc)
# or: brew install gcc
gcc --version
```

### Windows
- **WSL (recommended):** Install [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install), then follow the Linux steps.
- **MinGW:** Install [MinGW-w64](https://www.mingw-w64.org/) for native `gcc`.

---

## Compiling

```bash
gcc -Wall -g -o my_program my_program.c
./my_program
```

| Flag | Purpose |
|------|---------|
| `-Wall` | Enable common warnings |
| `-g` | Include debug info (for use with `gdb`) |
| `-ansi` | Enforce ANSI C (K&R 2nd ed. standard) |
| `-pedantic` | Reject non-standard extensions |
