This tutorial assumes that you have basic knowledge of a hex editor, data types and reverse engineering in general.

1. Open an OVL file with your format in the OVL editor, run `Util > Dump Debug Data`.

2. Open the `.stack` file that was created in your OVL's folder. Search for your file extension. You will find, for example, the following:

```
FILE [  0 |    896] (  64) cc_anubis.fgm
  PTR @ 16   -> SUB [  0 |    164] ( 120)
  PTR @ 24   -> SUB [  0 |    288] ( 608)
  PTR @ 32   -> SUB [  0 |   1008] (  40)
    DEP @ 0    -> cc_anubis.paosamplertexture.tex
    DEP @ 8    -> cc_anubis.pbasecolourtexture.tex
    DEP @ 16   -> cc_anubis.pflexicolourmaskssamplertexture.tex
    DEP @ 24   -> cc_anubis.pmetalsmoothnesscavitysamplertexture.tex
    DEP @ 32   -> cc_anubis.pnormaltexture.tex
  PTR @ 40   -> SUB [  0 |      0] ( 164)
```

3. The above tells you that the main struct for `cc_anubis.fgm` starts in pool number 0 at offset `896` and occupies `64` bytes, starting at that offset.

4. Open the pool `.dmp` file in a hex editor. If you set the width to `8` (not always useful), navigate to offset `896`, you will see the following:
```
Offset(d) 00       04
00000896  05000000 00000000  ........
00000904  26000000 00000000  &.......
00000912  40504F49 4E544552  @POINTER
00000920  40504F49 4E544552  @POINTER
00000928  40504F49 4E544552  @POINTER
00000936  40504F49 4E544552  @POINTER
00000944  00000000 00000000  ........
00000952  00000000 00000000  ........
```
The hex and the stack log tell you a number of things:
* There are 4 pointers in your struct, which occupy 32 bytes in total (from 912-944, or relative to the struct: 16-48). For convenience, pointers are always given with `PTR @ relative_offset` in the log.
* There are likely integers at relative offsets 0 and 8. These could represent counts for one of the pointers.
* This file depends on 5 external files (in this case `.tex` textures, which makes sense, as a `.fgm` material has to refer to them). These are marked `DEP @ relative_offset` in the log. But these do not appear directly in the main struct.
