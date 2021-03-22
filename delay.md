**Function** &emsp; Suspends execution for an interval (milliseconds).

**Syntax** &emsp; `void delay(unsigned milliseconds);`

**Prototype in** &emsp; dos.h

**Return value*** &emsp; None.

**See also** `sleep`

## Remarks

With a call to `delay`, the current program is suspended from execution for the number of milliseconds specified by the argument `milliseconds`.

## Example
```c
/* play detached notes */
sound(440, 250);
delay(50);
sound(550, 250);
delay(50);
sound(660, 250);
```