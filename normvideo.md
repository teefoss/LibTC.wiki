**Function** &emsp; Selects normal-intensity characters.

**Syntax** &emsp; `void normvideo(void);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; None.

**See also** `highvideo`, `lowvideo`, `textattr`, `textcolor`

## Remarks

`normvideo` selects normal characters by returning the text attribute (foreground and background) to the value it had when the program started.

This function does not affect any characters currently on the screen, but does affect those displayed by functions (such as `cprintf`) that perform direct video, text mode output *after* `normvideo` is called.