**Function** &emsp; Initialize LibDOS.

**Syntax** &emsp; `void initdos(void);`

**Prototype in** &emsp; dos.h

**Return value** &emsp; None.

**See also** &emsp; `quitdos`

## Remarks
`initdos` initializes LibDOS. This should usually be called at the start of the program after any initialization options, such as `setscreensize`.

## Example
```c
/* custom initialization */
textmode(C40);
setscreensize(20, 20);
setcursor(CURSOR_NONE);

initdos();
```