**Function** &emsp; Suspends execution for an interval (seconds).

**Syntax** &emsp; `void sleep(unsigned seconds);`

**Prototype in** &emsp; dos.h

**Return value** &emsp; None.

**See also** `delay`

## Remarks

With a call to `sleep`, the current program is suspended from execution for the number of seconds specified by the argument `seconds`.

## Example
```c
#include <dos.h>
#include <conio.h>

int main()
{
    initdos();

    cprintf("My Program (C) 2021\n");
    cprintf("by Me");
    sleep(3); /* pause to let the user read the program info */
    clrscr();

    /* run program
    while (1) {
        /* ... */
    }
```