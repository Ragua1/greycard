# A lossy grey JPEG XL is coded in XYB

2026-12-29. Issue 1137.

§1053 coded a lossy JPEG XL in XYB where jixel can name its space, and in
YCbCr under a profile. Gray Gamma 2.2 goes under a profile, so it was
YCbCr. It is XYB now, still with its profile. greycard opens either with
the same tones, since it reads a grey profile's curve. What this buys is a
cheaper export.

**What no longer holds.** §1053 gave two reasons for YCbCr. One was that
jixel would read the values as sRGB's. It takes them to light by the curve
in its `color_encoding`, not by the profile's, and its `Bt470M` is gamma 2.2.
The profile says 2.1992, the nearest it can hold. So for this one space it
can be told the curve. Adobe RGB, ProPhoto RGB, and a profile from a file
stay YCbCr: jixel has no names for their primaries.

**What still holds.** The other reason was that an XYB file under a profile
needs a color engine in its reader. Six flat greys and the mean of a
photograph, read back from a canvas on Windows:

| | YCbCr | XYB |
|---|---|---|
| Chrome 159 | right | right |
| Chromium 156 | right | nothing: the canvas stays clear |
| Chromium 145 | greys right, the photograph does not open | shadows too dark, 25.5 as 19 |
| WebKit 26, Playwright's build | shadows too light, 5.1 as 13 | far too dark, 127.5 as 54 |
| Edge 159, Firefox 146, Chromium 147, 151, and 153 | does not open | does not open |

libjxl 0.13.0 handed back linear light for such a file, made with jixel
0.6.1 and a gamma 2.2 profile of our own. A viewer that takes that light for
sRGB shows what WebKit does. Safari was not tried. For such a reader there
are the other formats. A file at Quality 100 has not changed by a byte.

**What it saves.** Two developed 24 MP frames, their green channel as grey,
through the exporter with jixel 0.6.1 and 24 threads:

| Quality 92 | YCbCr | XYB |
|---|---|---|
| Peak in the encoder, bytes a pixel | 28.3 and 27.9 | 16.4 and 15.9 |
| Encode | 755 and 745 ms | 540 and 578 ms |
| File | 5.9 and 6.9 MB | 6.3 and 6.3 MB |
| PSNR, as sRGB values | 39.3 and 40.6 dB | 40.7 and 41.0 dB |

The peak is inside the encode and gone after it. On random samples at 24,
45, and 102 MP it is 8.6 times the samples at most, where YCbCr was 14.6.
The writer's reckoning counted 15 for a lossy grey file, and counts 9 now.

**What opening it costs.** The decoder gives linear floats, 12 bytes a pixel
in place of 2. Opening peaks at 24 bytes a pixel in place of 18: 576 MB for
433 at 24 MP. The check on what a picture may hold counts it. A thumbnail's
read peaks at 15 in place of 11. Opening is quicker all the same, 112 and
108 ms in place of 220 and 212 at Quality 92.

The focus score takes linear floats for sRGB values, so it is further off on
these files than it was: 0.712 in place of 0.652 on one frame, where 0.657 is
right, and 0.489 in place of 0.553 on another, where 0.565 is. That is a
fault of its own, not mended here.

**Tests.** `a_lossy_grey_file_holds_its_light` writes six greys from 0.02
to 0.8 at four qualities, and wants each file in XYB and each grey within a
level of 255. `the_file_says_its_color` asks the file itself for the profile
it carries, since the decoder says the profile of what it hands over.
