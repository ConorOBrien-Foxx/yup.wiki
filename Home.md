# About yup

Yup is a stack-based, esoteric language. It is part of my attempt to find a mathematically terse system of operators. Combined with a stack, yup serves as a nice example of a minimal system.

## Commands

| Command | Effect                                                            |
|---------|-------------------------------------------------------------------|
| `0`     | Pushes 0 to the stack.                                            |
| `e`     | Takes an argument `N` and pushes `exp(N)`.                        |
| `\|`     | Takes an argument `N` and pushes `ln(N)`.                         |
| `~`     | Switches top two items on stack.                                  |
| `:`     | Duplicates the top item on the stack.                             |
| `-`     | Subtracts the top of stack from the second-to-top of stack.       |
| `{`     | Begin while loop (while top of stack is positive and is defined). |
| `}`     | End while loop.                                                   |
| `$`     | Reverse the stack.                                                |
| `[`     | Moves the bottom of the stack to the top of the stack.            |
| `]`     | Moves the top of the stack to the bottom of the stack.            |
| `*`     | Pushes an input item (char/number) to the stack.                  |
| `\`     | Terminates the program.                                           |
| `@`     | Outputs top of stack as a character.                              |
| `#`     | Outputs top of stack as a number.                                 |

And with these commands, I believe most operations can be calculated effectively.

The comment is `` ` ``.