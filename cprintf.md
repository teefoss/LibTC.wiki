**Function** &emsp; Writes formatted output to the screen.

**Syntax** &emsp; `int cprintf(const char *format, ...);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; `cprintf` returns the number of characters output.

**See also** `putch`, `cputs`

## Remarks

`cprintf` accepts a series of arguments, applies to each a format specification contained in the format string pointed to by `format`, and outputs the formatted data directly to the screen, to the current text window. There must be the same number of format specifications as arguments. For more information, see `printf` from the C Standard Library.

## Example
```c
int value = 110;
cprintf("Decimal value %d is hex: %X, octal: %o, character: %c\n", value, value, value, value);
```