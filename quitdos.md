**Function** &emsp; Shut down LibDOS.

**Syntax** &emsp; `void quitdos(void);`

**Prototype in** &emsp; dos.h

**Return value** &emsp; None.

**See also** &emsp; `initdos`

## Remarks

`initdos` shuts down LibDOS and terminates your program. `initdos` is called automatically when the program's window is closed or on receiving a quit event (like ⌘Q on Mac), so calling this is optional.

