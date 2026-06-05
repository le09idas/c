---
lesson: 1
topic: Getting Started — main, printf, Escape Characters
kr_section: Ch. 1.1
---

# Lesson 1 Quiz — Getting Started

> Each question is collapsed. Try to answer before expanding.

---

> [!question]- 1. What are the two fundamental building blocks of every C program?
> **Functions** and **variables**.
> Functions contain statements that specify operations. Variables store values used during those operations.

> [!question]- 2. Why must every C program have a `main` function?
> `main` is the entry point — it's where execution begins. Every program must have exactly one `main`.

> [!question]- 3. What does `#include <stdio.h>` do, and where does it go?
> It tells the preprocessor to include the standard input/output library header before compilation. It goes at the top of the file, before any functions.
> Without it, the compiler doesn't know what `printf` (or `scanf`, `getchar`, etc.) is.

> [!question]- 4. `printf("hello, world")` prints the text but leaves the cursor on the same line. Why, and how do you fix it?
> `printf` only prints what you give it — it does not automatically add a newline.
> Fix: include `\n` at the end of the string: `printf("hello, world\n");`

> [!question]- 5. What are the five escape sequences introduced in 1.1? What does each do?
> | Sequence | Meaning |
> |----------|---------|
> | `\n` | newline |
> | `\t` | tab |
> | `\b` | backspace |
> | `\"` | double-quote character |
> | `\\` | backslash character |

> [!question]- 6. What is a *string constant* (character string) in C?
> A sequence of characters enclosed in double quotes, e.g. `"hello, world\n"`.
> It is the argument passed to `printf` — not a variable, just a fixed value in the source.

> [!question]- 7. What is the difference between a *function call* and a *statement*?
> A **function call** is an expression that invokes a function, e.g. `printf("hello\n")`.
> A **statement** is a complete instruction terminated by a semicolon, e.g. `printf("hello\n");`
> A function call becomes a statement when you add the `;`.

> [!question]- 8. What output does this produce, and why?
> ```c
> printf("one ");
> printf("two");
> printf("\n");
> ```
> **Output:** `one two` followed by a newline.
> `printf` does not add spacing or line breaks on its own — each call continues exactly where the last one left off.
