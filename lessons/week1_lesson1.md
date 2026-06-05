---
week: 1
lesson: 1
topic: Getting Started — Structure, main, printf, Escape Characters
kr_section: Ch. 1.1
date: 2026-06-04
---

# Week 1 · Lesson 1 — Getting Started

> K&R Ch. 1.1

---

## Key Concepts

- **1.1 — Getting Started**
  - The structure of a minimal C program
  - What `main` is and why it exists
  - How `printf` works and what `\n` does
  - Escape characters (`\n`, `\t`, `\b`, `\"`, `\\`)

---

## Syntax & Examples

```c
// your code from the book goes here as you type it out
//Example 1.1
//hello.c
#include <stdio.h>

main()
{
	printf("hello, world\n");    //prints hello, world
}

//Example 1.2
//hello2.c
#include <stdio.h>

main()
{
	printf("hello, ");
	printf("world");
	printf("\n");
}
```

---

## My Notes

> Things that clicked, things that surprised me, mental models that helped.

### 1.1 Getting Started

C Programs all consist of *functions* and/or *variables*.

**Functions** contain *statements* that execute computing operations and values used during those operations can be stored in **variables**.

All programs must contain the *main* function. This is what the program uses to execute the code defined in it's body and from other files and functions.

```c
#include <stdio.c>
```

tells the compiler to include the standard input and output library.

*Arguments* can be shared between functions that call in a list enclosed by *()* after the function name (or can be left empty as in the example of ) . The () enclose a list of arguments. 

*Statements* of a function come after the argument list between *{}*. 

To call a function, you declare its name followed by the () with arguments. 

```c
//Example
printf("hello, world\n");
```

Above, the function name in *printf*. It takes one parameter, a *string*, which in this case is *"hello, world\n"*.

*"hello, world\n"* is a *character string* or *string constant*. It is a sequence of characters in C. 

*\n* is needed to indicate to the *printf()* function to print a *newline character*, which in practice advances the cursor to the next line of the console the shell running the program. 

*printf()* doesn't advance the cursor to the next line. It just prints text where the cursor happens to be at the time  when when it is called within a function's statement body.

Thus, there are a couple of *escape* *characters* that can be included in a string to have the program exhibit different printing behaviors. 

*\t* equates to a tab.
*\b* deletes the previous character in the string (backspace).
*\"*  adds the double quote character to the actual string.
*\\* add the backslash character to a string.

---

## Confusions / Questions

- [ ] 

---

## Exercises Attempted

| Exercise | Description                                                  | Status | Notes |
| -------- | ------------------------------------------------------------ | ------ | ----- |
| 1-1      | Run hello world, experiment with leaving parts out |        |       |
| 1-2      | Try `printf` with `\c` for unlisted characters     |        |       |
### Ex. 1.-1
The following were changes that gave warnings but still compiled the program:
1. Removing *#include <stdio.h>* compiled and even added the function to the code.
2. Adding a *"* after hello and before world, leaving the *,* as a separator, gave warnings that *printf()* had too many args. But the program still compiled. I ran it and i got hello% printed.
The following were changes that resulted in compilation errors.
3. Deleting the ; at the end of the *printf()* function gave this error: error: expected ‘;’ before ‘}’ token
4. Deleting the final } gave this error: error: expected declaration or statement at end of input
5. Deleting the first *"* of the string argument for *printf()* gave these errors:
   
   ```bash
   exercise1.c:2:24: error: stray ‘\’ in program
    2 |     printf(hello, world\n");
      |                        ^
exercise1.c:2:19: error: ‘world’ undeclared (first use in this function)
    2 |     printf(hello, world\n");
      |                   ^~~~~
exercise1.c:2:24: error: expected ‘)’ before ‘n’
    2 |     printf(hello, world\n");
      |           ~            ^~
      |                        )
exercise1.c:2:26: warning: missing terminating " character
    2 |     printf(hello, world\n");
      |                          ^
exercise1.c:2:26: error: missing terminating " character
    2 |     printf(hello, world\n");
      |                          ^~~
exercise1.c:2:26: error: expected ‘;’ before ‘}’ token
    2 |     printf(hello, world\n");
      |                          ^
      |                          ;
    3 | }
      | ~
   ```
   
   It appears the first error addresses the *\\* as being a stray. Whatever that means.
   The second seems to indicate that world is an undeclared variable.
   The third seems to be expecting that hello, and world are supposed to be the arguments in the list of arguments for *printf()*.
   The fourth seems the indicate that a string was started but not ended as does the fifth.
   The sixth seems to imply that there is a missing statement.

### Ex. 1 - 2
My program still compiles with a warning: warning: unknown escape sequence: '\c'.
But it seems to ignore the *\\* and prints the *c*.
