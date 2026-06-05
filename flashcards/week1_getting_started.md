---
tags:
  - flashcards/c
---

# Week 1 — Getting Started (K&R Ch. 1)

What does `#include <stdio.h>` do? :: Tells the compiler to include the standard input/output library header, giving access to `printf`, `scanf`, `getchar`, etc.

What is the minimal valid `main` function signature in ANSI C? :: `int main(void)` or `int main(int argc, char *argv[])`

What does `printf` return? :: The number of characters printed.

What format specifier prints a decimal integer? :: `%d`

What format specifier prints a float? :: `%f`

What format specifier prints a string? :: `%s`

What format specifier prints a single character? :: `%c`

What format specifier prints an integer in octal? :: `%o`

What format specifier prints an integer in hexadecimal? :: `%x`

What does `\n` represent in a string literal? :: A newline character.

What does `\t` represent in a string literal? :: A tab character.

How do you define a symbolic constant in C?
?
`#define NAME value`
Example: `#define MAXLINE 1000`
No semicolon. No `=`. The preprocessor does a text substitution before compilation.

What does `getchar()` do? :: Reads the next input character from stdin and returns it as an `int`.

What does `putchar(c)` do? :: Writes the character `c` to stdout.

What type does `getchar()` return, and why `int` instead of `char`?
?
`int` — because it must be able to return `EOF` (typically `-1`), which cannot be stored in a `char` on all platforms.

What is EOF and what value does it typically have? :: End-of-file signal. Its value is `-1`, but always use the macro `EOF` (defined in `<stdio.h>`) rather than the literal value.

How do you declare an integer array of 10 elements named `a`? :: `int a[10];`

What are the valid indices for `int a[10]`? :: `0` through `9` — C arrays are zero-indexed.

What is an external variable?
?
A variable defined outside any function. It has global scope (accessible from any function in the same file after its definition) and persists for the lifetime of the program.

What is an automatic variable? :: A local variable declared inside a function. It exists only while that function is executing, then disappears.

In K&R's word-count example, what three things does it count? :: Lines, words, and characters.

What is the `while` loop syntax in C?
?
```c
while (condition) {
    /* body */
}
```
The condition is tested before each iteration — the body may never execute.

What is the `for` loop syntax in C?
?
```c
for (init; condition; post) {
    /* body */
}
```
Equivalent to: `init; while (condition) { body; post; }`

How do you define a function in C?
?
```c
return_type function_name(parameter_type param, ...) {
    /* body */
    return value;
}
```
Example: `int square(int n) { return n * n; }`

What happens if a function has no `return` statement? :: For a `void` function, nothing. For a non-`void` function, the return value is undefined — this is a bug.

What does `int` store vs `float`? :: `int` stores whole numbers (no decimal). `float` stores floating-point numbers with a fractional part, but with limited precision.
