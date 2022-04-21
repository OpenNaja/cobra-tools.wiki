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

<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-16">
</head>
<body>
<pre>
<span class="offsetheader">Offset(d) 00       04</span>
<span class="offsetcol">00000896</span>  <span class="hexcol">05000000 00000000</span>  <span class="textcol">........</span>
<span class="offsetcol">00000904</span>  <span class="hexcol">26000000 00000000</span>  <span class="textcol">&amp;.......</span>
<span class="offsetcol">00000912</span>  <span class="hexcol">40504F49 4E544552</span>  <span class="textcol">@POINTER</span>
<span class="offsetcol">00000920</span>  <span class="hexcol">40504F49 4E544552</span>  <span class="textcol">@POINTER</span>
<span class="offsetcol">00000928</span>  <span class="hexcol">40504F49 4E544552</span>  <span class="textcol">@POINTER</span>
<span class="offsetcol">00000936</span>  <span class="hexcol">40504F49 4E544552</span>  <span class="textcol">@POINTER</span>
<span class="offsetcol">00000944</span>  <span class="hexcol">00000000 00000000</span>  <span class="textcol">........</span>
<span class="offsetcol">00000952</span>  <span class="hexcol">00000000 00000000</span>  <span class="textcol">........</span>
</pre>
</body>
</html>

