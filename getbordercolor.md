**Function** &emsp; Gets the current color of the console border area.

**Syntax** &emsp; `int getbordercolor(void);`

**Prototype in** &emsp; [dos.h](https://github.com/teefoss/LibDOS/wiki/dos.h)

**Return value** &emsp; `getbordercolor` returns the current border color.

**See also** &emsp; [`setbordercolor`](https://github.com/teefoss/LibDOS/wiki/setbordercolor/) [`setbordersize`](https://github.com/teefoss/LibDOS/wiki/setbordersize/)

## Remarks

`getbordercolor` returns the current color of the border that surrounds the console, which can range from 0 to 15. The default border color is 0 (black).