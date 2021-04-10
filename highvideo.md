**Function** &emsp; Selects high-intensity characters.

**Syntax** &emsp; `void highvideo(void);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; None.

**See also** `cprintf`, `cputs`, `gettextinfo`, `lowvideo`, `normvideo`, `textattr`, `textcolor`

## Remarks

`highvideo` selects high-intensity characters by setting the high-intensity bit of the currently selected foreground color.

This function does not affect any characters currently on the screen, but does affect those displayed by functions (such as `cprintf`) that perform direct video, text mode output *after* `highvideo` is called.