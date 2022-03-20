## Abacus Calculator Mode
> **NOTE:** this was the old plan and may be implemented in the future but for now im going to only do partial mode as i cannot figure out how to stop IPython from transforming every single line of code as that breaks sympy `auto_symbols` and `auto_integer`, is there a way to run the transformation last? i do not know atm

Calculator mode is optional syntax sugar for the IPython interface

I am making doing math easier by making two modes (three if you include pure IPython):
- Full
- Partial

### Full Mode
Full mode is math oriented so almost all operators are changed and  most code will will break in this mode, this mode is the default

The transformations made in Full mode:
- All operations except assignment are changed into sympy's versions for symbols (ex. `A == B` is transformed into `Eq(A, B)`)
- Inferred multiplication, multiplication sign is added in several cases:
    - When two numbers, two identifiers or combination of the two are next to each other (ex. `A B`, `1 2`, `A 2`)
    - When identifier or number is placed next to parenthesis `()` (ex. `) A`, `2 (`), to stop this from happening prefix whole parenthesis with `@` like so `@(...)` or for a single function `@function(...)`

### Partial Mode
Partial mode is balance between math and python, python code should still be compatible but with slight tweaks **that still may cause weirdness like with error messages**

Partial mode makes two transformations:
- Inferred multiplication, multiplication sign is added in several cases:
    - When two numbers, two identifiers or combination of the two are next to each other (ex. `A B`, `1 2`, `A 2`)
    - When identifier or number is placed after a closing parenthesis `)` (ex. `) A`, `) 2`)
- Full mode is applied inside parenthesis if they are prefixed with `@` like `@(...)`