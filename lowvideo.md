**Function** &emsp; Selects low-intensity characters.

**Syntax** &emsp; `void lowvideo(void);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; None.

**See also** `highvideo`, `normvideo`, `textattr`, `textcolor`

## Remarks

`lowvideo` selects low-intensity characters by clearing the high-intensity bit of the currently selected foreground color.

This function does not affect any characters currently on the screen, but does affect those displayed by functions (such as `cprintf`) that perform direct video, text mode output *after* `highvideo` is called.