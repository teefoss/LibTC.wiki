**Function** &emsp; Gives horizontal cursor position within window.

**Syntax** &emsp; `int wherex(void);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; `wherex` returns an integer in the range 1 to 80.

**See also** `gettextinfo`, `gotoxy`, `wherey`

## Remarks
`wherex` returns the **x**-coordinate of the current cursor position (within the current text window).

## Example
```c
cprintf("The cursor is at (%d,%d)", wherex(), wherey());
```