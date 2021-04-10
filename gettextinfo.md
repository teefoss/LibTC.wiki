**Function** &emsp; Gets text mode video information.

**Syntax** &emsp; `void gettextinfo(struct text_info *r);`

**Prototype in** &emsp; conio.h

**Return value** &emsp; `gettextinfo` returns nothing; the results are returned in the structure pointed to by `r`.

**See also** `textattr`, `textbackground`, `textcolor`, `textmode`, `wherex`, `wherey`, `window`

## Remarks

`gettextinfo` fills in the `text_info` structure pointed to by `r` with the current text video information.

The `text_info` structure is defined in conio.h as follows:

```c
typedef struct text_info
{
    unsigned char winleft;      /* left window coordinate */
    unsigned char wintop;       /* top window coordinate */
    unsigned char winright;     /* right window coordinate */
    unsigned char winbottom;    /* bottom window coordinate */
    unsigned char attribute;    /* text attribute */
    unsigned char normattr;     /* normal attribute */
    unsigned char currmode;     /* BW40, BW80, C40, or C80 */
    unsigned char screenheight; /* bottom - top */
    unsigned char screenwidth;  /* right - left */
    unsigned char curx;         /* x coordinate in current window */
    unsigned char cury;         /* y coordinate in current window */
} TEXT_INFO;
```

## Example
```c
#include <conio.h>

struct text_info initial_info;

int main()
{
    gettextinfo(&initial_info);

    /* ... */

    /* Restore text mode to original value */
    textmode(initial_info.currmode);
    return 0;
}
```