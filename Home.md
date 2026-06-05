# C Learning Hub

> Based on *The C Programming Language*, 2nd Edition — Kernighan & Ritchie

---

<!-- progress-start -->
> [!tip] Current Progress
> **Week 1 of 11** — Getting Started
> **Up Next:** Lesson 2 — Variables, arithmetic expressions, the `for` loop — Ch. 1.2–1.3
> **Completed:** 1 / 22 lessons
<!-- progress-end -->

---

## Start Here

> [!example] Jump Back In
> - **Current lesson:** [[lessons/week1_lesson2|Week 1 · Lesson 2]]
> - **This week's flashcards:** [[flashcards/week1_getting_started|Week 1 Flashcards]]
> - **Full lesson table:** [[README|README → Lesson Plan]]

> [!check] New Machine Setup
> 1. Install GCC — see [[README#Setup|README → Setup]] for your OS
> 2. Verify: `gcc --version`
> 3. Open this vault in Obsidian
> 4. Install the **Spaced Repetition** plugin (`obsidian-spaced-repetition`) — Community Plugins → Browse → search "Spaced Repetition"
> 5. Set **Home.md** as your default note: Settings → Core Plugins → Daily Notes (or just pin this tab)
> 6. You're ready — open the current lesson link above and go

---

## How to Study

> [!note] Recommended Workflow — Per Lesson
> 1. **Read** the K&R section — slowly. Every sentence counts.
> 2. **Type** the code examples by hand. No copy-paste.
> 3. **Run** each example, then break it and modify it.
> 4. **Review** the flashcards for this week in the Spaced Repetition plugin.
> 5. **Write** notes — copy [[lessons/00_template|the template]] and fill it in.
> 6. **Do** 2–3 exercises from the chapter.
> 7. **Commit** your notes and code, then check in here — progress and quiz links get added as you go.

> [!warning] Common Pitfalls
> - Don't just read — K&R is dense and passive reading doesn't stick. Type everything.
> - Don't skip the exercises — they reveal gaps the examples hide.
> - If a concept feels shaky, add a card to the week's flashcard file before moving on.

---

## Quick Links

| Resource | Description |
|----------|-------------|
| [[README\|Setup & Lesson Plan]] | Installation, compiler flags, full lesson table |
| [[lessons/00_template\|Lesson Template]] | Copy this for every new lesson |
| [[flashcards/week1_getting_started\|Week 1 Flashcards]] | Getting Started — Ch. 1 |

> Add links to new flashcard files here as you unlock each week.

---

## Quizzes

Short quizzes produced at the end of each lesson — covering only what was just covered.

| Lesson | Topic | Quiz |
|--------|-------|------|
| 1 | Getting Started — `main`, `printf`, escape characters | [[quizzes/lesson1_quiz\|Quiz]] |
| 2 | Variables, arithmetic expressions, `for` loop | — |
| 3 | Symbolic constants, character I/O basics | — |
| 4 | Character I/O — line and word counting | — |
| 5 | Arrays and functions | — |
| 6 | Call by value, character arrays, external variables | — |
| 7 | Data types, constants, declarations | — |
| 8 | Arithmetic, relational/logical ops, type conversions | — |
| 9 | Bitwise ops, assignment, conditional expr, precedence | — |
| 10 | Statements, `if-else`, `else-if`, `switch` | — |
| 11 | Loops, `break`, `continue`, `goto` | — |
| 12 | Function basics, external variables, scope, headers | — |
| 13 | `static`, `register`, recursion, preprocessor | — |
| 14 | Pointers, function args, arrays, address arithmetic | — |
| 15 | Character pointers, pointer arrays, multi-dim arrays | — |
| 16 | CLI args, function pointers, complex declarations | — |
| 17 | Structure basics, arrays of structs, pointers to structs | — |
| 18 | Table lookup, `typedef`, `union`, bit-fields | — |
| 19 | Standard I/O, `printf`, varargs, `scanf`, file access | — |
| 20 | Error handling, line I/O, misc functions | — |
| 21 | File descriptors, low-level I/O, `open`/`read`/`write`, `lseek` | — |
| 22 | Directory listing, storage allocator, final review | — |

---

## Tests

One test per week — broader coverage, mixing concepts from both lessons.

| Week | Topic | Test |
|------|-------|------|
| 1 | Getting Started (Ch. 1.1–1.3) | — |
| 2 | Ch. 1 Continued — Symbolic constants, character I/O | — |
| 3 | Ch. 1 Continued — Arrays, functions, external variables | — |
| 4 | Types, Operators & Expressions (Part 1) | — |
| 5 | Types (Part 2) & Control Flow (Part 1) | — |
| 6 | Control Flow (Part 2) & Functions | — |
| 7 | Functions & Pointers (Part 1) | — |
| 8 | Pointers (Part 2) | — |
| 9 | Structures | — |
| 10 | Input and Output | — |
| 11 | UNIX System Interface | — |

---

## Lesson Plan

Lesson note files will light up as links once you create them.

| # | Week | Topic | K&R Section | Note |
|---|------|-------|-------------|------|
| 1 | 1 — Getting Started | Getting Started — `main`, `printf`, escape characters | Ch. 1.1 | [[lessons/week1_lesson1\|Notes]] |
| 2 | 1 — Getting Started | Variables, arithmetic expressions, the `for` loop | Ch. 1.2–1.3 | [[lessons/week1_lesson2\|Notes]] |
| 3 | 2 — Ch. 1 Continued | Symbolic constants, character I/O basics | Ch. 1.4–1.5.2 | [[lessons/week2_lesson3\|Notes]] |
| 4 | 2 — Ch. 1 Continued | Character I/O — line counting, word counting | Ch. 1.5.3–1.5.4 | [[lessons/week2_lesson4\|Notes]] |
| 5 | 3 — Ch. 1 Continued | Arrays and functions | Ch. 1.6–1.7 | [[lessons/week3_lesson5\|Notes]] |
| 6 | 3 — Ch. 1 Continued | Call by value, character arrays, external variables | Ch. 1.8–1.10 | [[lessons/week3_lesson6\|Notes]] |
| 7 | 4 — Types & Operators | Data types, constants, declarations | Ch. 2.1–2.4 | [[lessons/week4_lesson7\|Notes]] |
| 8 | 4 — Types & Operators | Arithmetic, relational/logical ops, type conversions | Ch. 2.5–2.8 | [[lessons/week4_lesson8\|Notes]] |
| 9 | 5 — Types & Control Flow | Bitwise ops, assignment, conditional expr, precedence | Ch. 2.9–2.12 | [[lessons/week5_lesson9\|Notes]] |
| 10 | 5 — Types & Control Flow | Statements, `if-else`, `else-if`, `switch` | Ch. 3.1–3.4 | [[lessons/week5_lesson10\|Notes]] |
| 11 | 6 — Control Flow & Functions | Loops, `break`, `continue`, `goto` | Ch. 3.5–3.8 | [[lessons/week6_lesson11\|Notes]] |
| 12 | 6 — Control Flow & Functions | Function basics, external variables, scope, headers | Ch. 4.1–4.5 | [[lessons/week6_lesson12\|Notes]] |
| 13 | 7 — Functions & Pointers | `static`, `register`, recursion, preprocessor | Ch. 4.6–4.11 | [[lessons/week7_lesson13\|Notes]] |
| 14 | 7 — Functions & Pointers | Pointers, function args, arrays, address arithmetic | Ch. 5.1–5.4 | [[lessons/week7_lesson14\|Notes]] |
| 15 | 8 — Pointers | Character pointers, pointer arrays, multi-dim arrays | Ch. 5.5–5.8 | [[lessons/week8_lesson15\|Notes]] |
| 16 | 8 — Pointers | CLI args, function pointers, complex declarations | Ch. 5.9–5.12 | [[lessons/week8_lesson16\|Notes]] |
| 17 | 9 — Structures | Structure basics, arrays of structs, pointers to structs | Ch. 6.1–6.4 | [[lessons/week9_lesson17\|Notes]] |
| 18 | 9 — Structures | Table lookup, `typedef`, `union`, bit-fields | Ch. 6.5–6.7 | [[lessons/week9_lesson18\|Notes]] |
| 19 | 10 — Input & Output | Standard I/O, `printf`, varargs, `scanf`, file access | Ch. 7.1–7.5 | [[lessons/week10_lesson19\|Notes]] |
| 20 | 10 — Input & Output | Error handling, line I/O, misc functions | Ch. 7.6–7.8 | [[lessons/week10_lesson20\|Notes]] |
| 21 | 11 — UNIX I/O | File descriptors, low-level I/O, `open`/`read`/`write`, `lseek` | Ch. 8.1–8.4 | [[lessons/week11_lesson21\|Notes]] |
| 22 | 11 — UNIX I/O | Directory listing, storage allocator, final review | Ch. 8.5–8.7 | [[lessons/week11_lesson22\|Notes]] |
