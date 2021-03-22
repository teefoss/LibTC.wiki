**Function** &emsp; Positions cursor in text window.

**Syntax** &emsp; `void gotoxy(int x, int y);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; None.

**See also** &emsp; `wherex` `wherey` `window`

## Remarks
`gotoxy` moves the cursor to the given position in the current text window. If the coordinates are in any way invalid, the call to gotoxy is ignored. An example of this is a call to `gotoxy(40, 30)` when (35, 25) is the bottom right position in the window.

## Example
```c
gotoxy(10, 20); /* position the cursor at col 10, row 20 */
```