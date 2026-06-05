# C Learning Hub

> Based on *The C Programming Language*, 2nd Edition — Brian W. Kernighan & Dennis M. Ritchie (K&R ANSI C)

A structured self-study repo: lesson plan, notes, exercises, and flashcards.

---

## Lesson Plan

11 weeks · 2 lessons per week · mapped directly to K&R chapters

| Week | Lesson | K&R Section | Topic |
|------|--------|-------------|-------|
| 1 | 1 | Ch. 1.1 | Getting Started — `main`, `printf`, escape characters |
| 1 | 2 | Ch. 1.2–1.3 | Variables, arithmetic expressions, the `for` loop |
| 2 | 3 | Ch. 1.4–1.5.2 | Symbolic constants, character I/O basics |
| 2 | 4 | Ch. 1.5.3–1.5.4 | Character I/O — line counting, word counting |
| 3 | 5 | Ch. 1.6–1.7 | Arrays and functions |
| 3 | 6 | Ch. 1.8–1.10 | Call by value, character arrays, external variables |
| 4 | 7 | Ch. 2.1–2.4 | Data types, constants, declarations |
| 4 | 8 | Ch. 2.5–2.8 | Arithmetic, relational/logical ops, type conversions, incr/decr |
| 5 | 9 | Ch. 2.9–2.12 | Bitwise ops, assignment expressions, conditional expr, precedence |
| 5 | 10 | Ch. 3.1–3.4 | Statements, `if-else`, `else-if`, `switch` |
| 6 | 11 | Ch. 3.5–3.8 | Loops, `break`, `continue`, `goto` |
| 6 | 12 | Ch. 4.1–4.5 | Function basics, external variables, scope, headers |
| 7 | 13 | Ch. 4.6–4.11 | `static`, `register`, recursion, preprocessor |
| 7 | 14 | Ch. 5.1–5.4 | Pointers, function args, arrays, address arithmetic |
| 8 | 15 | Ch. 5.5–5.8 | Character pointers, pointer arrays, multi-dim arrays |
| 8 | 16 | Ch. 5.9–5.12 | CLI args, function pointers, complex declarations |
| 9 | 17 | Ch. 6.1–6.4 | Structure basics, arrays of structs, pointers to structs |
| 9 | 18 | Ch. 6.5–6.7 | Table lookup, `typedef`, `union`, bit-fields |
| 10 | 19 | Ch. 7.1–7.5 | Standard I/O, `printf`, varargs, `scanf`, file access |
| 10 | 20 | Ch. 7.6–7.8 | Error handling, line I/O, misc functions |
| 11 | 21 | Ch. 8.1–8.4 | File descriptors, low-level I/O, `open`/`creat`/`close`, `lseek` |
| 11 | 22 | Ch. 8.5–8.7 | Directory listing, storage allocator, final review |

---

## Progress

- [ ] **Week 1** — Getting Started
  - [ ] Lesson 1: Getting Started — `main`, `printf`, escape characters
  - [ ] Lesson 2: Variables, arithmetic, `for` loop
- [ ] **Week 2** — Ch. 1 Continued
  - [ ] Lesson 3: Symbolic constants, character I/O basics
  - [ ] Lesson 4: Character I/O — line and word counting
- [ ] **Week 3** — Ch. 1 Continued
  - [ ] Lesson 5: Arrays and functions
  - [ ] Lesson 6: Call by value, character arrays, external variables
- [ ] **Week 4** — Types, Operators & Expressions
  - [ ] Lesson 7: Data types, constants, declarations
  - [ ] Lesson 8: Arithmetic, relational/logical ops, type conversions
- [ ] **Week 5** — Types & Control Flow
  - [ ] Lesson 9: Bitwise ops, assignment, conditional expr, precedence
  - [ ] Lesson 10: Statements, `if-else`, `else-if`, `switch`
- [ ] **Week 6** — Control Flow & Functions
  - [ ] Lesson 11: Loops, `break`, `continue`, `goto`
  - [ ] Lesson 12: Function basics, external variables, scope, headers
- [ ] **Week 7** — Functions & Pointers
  - [ ] Lesson 13: `static`, `register`, recursion, preprocessor
  - [ ] Lesson 14: Pointers, function args, arrays, address arithmetic
- [ ] **Week 8** — Pointers
  - [ ] Lesson 15: Character pointers, pointer arrays, multi-dim arrays
  - [ ] Lesson 16: CLI args, function pointers, complex declarations
- [ ] **Week 9** — Structures
  - [ ] Lesson 17: Structure basics, arrays of structs, pointers to structs
  - [ ] Lesson 18: Table lookup, `typedef`, `union`, bit-fields
- [ ] **Week 10** — Input and Output
  - [ ] Lesson 19: Standard I/O, `printf`, varargs, `scanf`, file access
  - [ ] Lesson 20: Error handling, line I/O, misc functions
- [ ] **Week 11** — UNIX System Interface
  - [ ] Lesson 21: File descriptors, low-level I/O, `read`/`write`, `lseek`
  - [ ] Lesson 22: Directory listing, storage allocator, final review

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
