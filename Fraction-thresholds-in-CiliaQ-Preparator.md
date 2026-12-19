*FRACTION of intensity range* sets **one threshold for the whole image**, at a chosen **fraction f of the way from the
background level up to the signal level** of that image:

- the **background level** is the median of the image: the brightness of a typical pixel, which in cilia images is
  background;
- the **signal level** is the 99.9th percentile: the brightness that only the brightest 0.1 % of the pixels exceed;
- the threshold is `background + f × (signal − background)`. f = 0.05 puts it 5 % of the way up, f = 0.5 halfway.

Both levels are measured anew in every image. So the same f adapts to each image: if the staining of one image is
twice as bright, its threshold is twice as high.

**Use it when you want a threshold that you can understand and control with one number**, and that still adapts to
the brightness of each image. [Automatic methods](Intensity-thresholds-in-CiliaQ-Preparator) such as Otsu or Triangle decide from the shape of the histogram, which
also changes with how many cilia a field contains; a custom threshold does not adapt at all.

***LOCAL FRACTION of intensity range*** does the same in small tiles of the image, for fields whose brightness
varies across the image (see below).

**Metaphorical explanation:** as on the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator), think of the
image as a landscape where brightness is height. The background level is the height of the plain; the signal level is
about the height of the hills, more exactly the height that only the top 0.1 % of the land reaches. **f says how high
the water stands between the two.** At f = 0.05 the water just covers the plain: the hills stick out with wide shores,
and so does every small bump of noise. At f = 0.5 the water stands halfway up the hills: only their upper parts stick
out, and low hills (dim cilia) drown or turn into chains of small islands.

**The cost:** f is a number to tune for your images, not a preset that works everywhere (see *Getting started*). Too
low, and the masks are wide and the background is full of small specks; too high, and dim cilia break into pieces or
disappear.

**Requirements:** None. The methods are part of CiliaQ Preparator since v0.2.1.

## How it works in CiliaQ Preparator

1. The levels are calculated on the **preprocessed** image, i.e., after the median filter, the blur and the
   background subtraction of the main dialog. The stack handling of the main dialog decides which image the levels
   are calculated on: by default, the maximum-intensity projection of the stack. The background level is the 50th
   percentile (the median), and the signal level is the 99.9th percentile.
2. The threshold is `background + f × (signal − background)`. In the figures below, the background level is 0 (after
   *Subtract Background* most pixels are 0) and the signal level 3,909, so f = 0.05 gives a threshold of 195.
3. Every voxel above the threshold is object. Object voxels that touch each other, also across planes, form one
   object, as CiliaQ counts them.

In a time-lapse, the setting *Threshold every time step independently* of the main dialog applies as for the other
threshold methods: if it is ticked, the levels and the threshold are calculated for each time step separately;
otherwise, all time steps share one threshold. The report (`_CQP.txt`) gives the threshold of every image. For LOCAL
FRACTION, which calculates many thresholds per image, it gives the lowest and the highest of them.

**LOCAL FRACTION** splits the image into tiles (by default 64 × 64 px) and calculates a background level, a signal
level (the 99th percentile within a tile) and a threshold for each tile, with its own f. The threshold is never lower
than the global FRACTION threshold, so tiles with only background do not turn their noise into objects.

**The figures** show one stack twice: the whole field on top (maximum projection), an inset with side views below.
Each colour marks one separate object, as CiliaQ counts them; the colours carry no other meaning. The column *after
preprocessing* shows the image the threshold is calculated on. The grey levels of each view are stretched so that the
background is visible.

## Getting started with your images

Most images need two decisions: **how much median filter** (main dialog) and **which f**. To find them from your own
images:

1. **Choose the median filter by the noise.** Zoom in on the background between the cells. If it looks smooth, use
   median 1; if it looks grainy, with single bright pixels, use median 2; if it is very grainy, use 3. Also use a light
   pre-blur and *Subtract Background*; all figures here use pre-blur 2 and radius 15. The exact radii may need
   tailoring to your data, especially if the pixel size in your images is different from the stack shown here; for
   comparison, in the stack of the figures the pixel size was 0.07 µm.
2. **Start with the default f = 0.05** and run two images: the one with the **dimmest cilia**, and the one with the
   **brightest other structures** (bright cells, aggregates, many cilia). Bright structures raise the signal level of
   their image, and so its threshold.
3. **Look at the result in Fiji** (*Image › Stacks › Orthogonal Views* for the side views). Check: are the dim cilia
   whole? Are the masks much wider than the cilia in the raw image, also in the side views? Specks in the background
   remain; step 5 deals with them.
4. **If the dim cilia are whole but the masks are wide, raise f in steps** (0.1, 0.2, 0.3) and look again. Stop one
   step before the first dim cilium breaks into pieces or disappears, in either of the two images. In the figures
   here, every cilium stayed whole up to f = 0.2, and the first broke at 0.3.
5. **Set CiliaQ's *Minimum cilium size* above the specks.** Many specks have more voxels than CiliaQ's default of 10:
   in the field of the figures, CiliaQ kept about 750 of the 1,404 objects at f = 0.05. In CiliaQ, raise *Minimum
   cilium size [voxel]* until the specks are gone but your shortest cilium is still counted. Here, at f = 0.05, the
   traced cilia had 2,500 to 11,100 voxels and only 3 other objects had more than 500, so 500 voxels left 15 objects.
   The numbers depend on your voxel size, blur and f: look at the sizes in your own images.
6. **Use the same f for all images of the experiment**, e.g. with a [macro](Macros-in-CiliaQ-Preparator), and check
   a few more images. If one image gives a very different threshold in its `_CQP.txt` than the others, look at it.

**What each setting means, in short:**

- **f:** the *water level*, as a share of the way from the background up to the signal. Lower f: wider masks, more
  specks. Higher f: tighter masks, until dim cilia break.
- **Median filter** (main dialog): the *noise eraser*. It removes single bright noise pixels before the threshold sees
  them.
- **Background percentile** (50) and **signal percentile** (99.9): *what counts as the background level and as the
  signal level*. Leave them.
- **LOCAL FRACTION only:** the **tile size** is the *area each local threshold is calculated for*; the **local f**
  works like f within a tile; the **global f** is the *floor* no tile goes below.

### The fraction f: from wide masks to broken cilia

- Too low: masks much wider than the cilia, reaching over more planes; the background is full of specks.
- Too high: dim cilia break into pieces, or disappear when their brightest part is below the threshold.
- **Here, every cilium stayed whole up to f = 0.2.** Where the limit lies depends on the image (see below).

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/fraction_f.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/fraction_f.png"
       alt="f = 0.02, 0.05, 0.20 and 0.45: specks everywhere and wide masks, fewer specks, tight masks, dim cilia broken"></a>
</p>

<p align="center"><em>
Changing only f; median 1, pre-blur 2, background 15 in all panels, threshold from the maximum projection.
<b>f = 0.02 (too low):</b> specks everywhere (5,897 objects in the field), and the masks are much wider than the
cilia, most visibly in the side views.
<b>f = 0.05 (the default):</b> far fewer specks (1,404 objects); the masks are still wide.
<b>f = 0.20:</b> almost only the cilia are left (75 objects), with tighter masks; both dim cilia in the inset (upper
left and centre) are still one object each.
<b>f = 0.45 (too high):</b> the masks are tight, but both dim cilia of the inset have broken into two pieces (two
colours each); 25 objects.
Cilia in ASC52telo cells, immunofluorescence, 2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between planes.
Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, projections and object colours added.
</em></p>

For a closer look, we traced 12 cilia of this field by hand and measured, for each f, how wide the masks are across
these cilia and how many of them broke into more than one object:

| f | Threshold | Objects in the field | Mask width across the cilia | Masks reach over | Traced cilia broken (of 12) |
|---|---|---|---|---|---|
| 0.02 | 78 | 5,897 | 25 px | 7 planes | 0 |
| 0.05 (default) | 195 | 1,404 | 22 px | 6 planes | 0 |
| 0.10 | 391 | 380 | 18 px | 5 planes | 0 |
| 0.15 | 586 | 153 | 15 px | 5 planes | 0 |
| 0.20 | 782 | 75 | 13 px | 4 planes | 0 |
| 0.30 | 1,173 | 39 | 12 px | 4 planes | 1 |
| 0.45 | 1,759 | 25 | 10 px | 3 planes | 3 |
| 0.60 | 2,345 | 23 | 9 px | 3 planes | 3 |

The cilia themselves appear about 5 px wide in the images (note that real cilia width is at the diffraction limit and thus, appears wider from the light spread in the microscope; real width is likely less). Every mask here is wider than that, also because of the blur in
preprocessing and because the width is measured in the maximum projection, across all planes. Wide masks make the
volume that CiliaQ measures larger and its lengths longer: in our test, CiliaQ's lengths came closer to the
hand-traced ones as f rose.

Not every object in the table is a speck that CiliaQ drops: at its default minimum size of 10 voxels, CiliaQ kept
about 750 objects at f = 0.05 and about 45 at f = 0.2. So set its minimum size as well (step 5 of *Getting started*).

**The upper limit of f is set by the dimmest cilium, and it differs between images.** In this field, the cilia are
few and are the brightest structures, so the signal level (3,909, the 99.9th percentile) lies at about the brightness
of the dimmer cilia (along the traced cilia, their median brightness ranged from 3,654 to 19,680), and f can go up to
about 0.2. In an image with more bright structures, the signal level is higher, and the same f cuts deeper into the
dim cilia: in another ICC IF test image, whole cilia disappeared above
f ≈ 0.1 (123 objects became 1 at 0.15). This is why step 2 above tests the image with the brightest structures, and
why the progress window shows a note when f is above 0.10. The note is a reminder to check the dim cilia, not an error:
here, f = 0.2 was fine.

### The median filter: fewer specks

If the background is full of specks, add or raise the **median filter** (main dialog) before you change f. It removes
single noise pixels, so fewer of them rise above the threshold, while the cilia stay.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/fraction_median.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/fraction_median.png"
       alt="Median 0, 1, 2 and 3 at f = 0.05: from noise everywhere to almost only the cilia"></a>
</p>

<p align="center"><em>
Changing only the median filter; f = 0.05, pre-blur 2, background 15 in all panels. Each result is drawn over its own
preprocessed image.
<b>Median 0 (off):</b> noise everywhere (13,797 objects); in the side views the specks fill whole columns. Two of the
12 traced cilia even broke into pieces.
<b>Median 1:</b> far fewer specks (1,404 objects).
<b>Median 2:</b> the cilia and a few specks (123 objects).
<b>Median 3:</b> almost only the cilia (42 objects). From median 1 on, every traced cilium is one object.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

The median also changes the threshold: without it, noise pixels are among the brightest 0.1 % and raise the signal
level. The threshold was 418 without the median, against 195 with median 1, 183 with median 2 and 169 with median 3.

A stronger **pre-blur** (main dialog) also removes specks: with median 1 and f = 0.05, pre-blur 3 instead of 2 left
364 objects instead of about 1,400, and every traced cilium was still found.

### The threshold from the projection, not from the stack histogram

Keep the main dialog's default for stacks, *apply threshold determined in a maximum-intensity-projection*. In the
stack, each cilium is bright in only a few of the planes, while the background fills all of them. So the brightest
0.1 % of the voxels are mostly dim, out-of-focus light, and the signal level is much lower than in the projection. In
the field of the figures, f = 0.05 gave a threshold of 19 from the stack histogram instead of 195 from the projection,
and about 5,200 objects instead of 1,400. With the stack histogram, f = 0.45 gave about as many objects as f = 0.05
with the projection.

### LOCAL FRACTION

LOCAL FRACTION is meant for fields whose brightness varies across the image, e.g. a bright and a dim region of cells.
**On an evenly lit field, such as the one above, it brings nothing.** Tiles that hold only background get the floor,
the global f (default 0.05), and keep its specks. Here, LOCAL FRACTION kept 1,150 to 1,340 objects with every tile
size (32, 64 and 128 px) and local f (0.1 to 0.45) we tried, about as many as FRACTION at f = 0.05; FRACTION at
f = 0.2 kept 75. On such fields, use FRACTION.

For fields with uneven brightness, calibrate the local f in the same way as f, on images with the uneven brightness
it is meant for, and raise the global f if the background keeps many specks. A tile should be larger than a cilium,
so that each tile also holds background. Tiles smaller than 8 px are set to 8 px (with a note).

## Settings

When you choose *FRACTION of intensity range* or *LOCAL FRACTION of intensity range* as the segmentation method for a
channel, the Preparator asks for these settings in a separate dialog:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/fraction_settings.png"><img width="420" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/fraction_settings.png"
       alt="FRACTION settings: fraction f, background and signal percentiles"></a>
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/local-fraction_settings.png"><img width="420" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/local-fraction_settings.png"
       alt="LOCAL FRACTION settings: local fraction f, tile size, global fraction f as lower bound, percentiles"></a>
</p>

| Setting | Method | What to enter | Default |
|---|---|---|---|
| Fraction f (0-1) | FRACTION | The share of the way from the background level to the signal level (see above). | 0.05 |
| Local fraction f (0-1) | LOCAL FRACTION | The same, within each tile. | 0.20 |
| Tile size (px) | LOCAL FRACTION | The size of the square tiles each local threshold is calculated for. | 64 |
| Global fraction f (used as the lower bound) | LOCAL FRACTION | The f of the global threshold that no tile goes below. | 0.05 |
| Background percentile | both | Which percentile counts as the background level. Leave it. | 50 |
| Signal percentile | FRACTION: whole image / LOCAL FRACTION: per tile | Which percentile counts as the signal level. Leave it. | 99.9 / 99 |

The signal percentile within a tile is lower on purpose. A 64 × 64 px tile has only 4,096 pixels, so its 99.9th
percentile would be about the 4th brightest pixel of the tile, and single hot pixels would decide the signal level.
The lower bound of LOCAL FRACTION (the global threshold calculated with the global f) always uses the signal percentile
99.9. LOCAL FRACTION has no setting to change it; if a macro for LOCAL FRACTION contains the key
`fraction-signal-percentile`, CiliaQ Preparator ignores it and shows a warning that the key is not used.

A higher signal percentile acts like a higher f: in the field of the figures, 99.99 instead of 99.9 at f = 0.05 left
87 objects instead of about 1,400, close to f = 0.2 with the default percentile. Tune f instead. The 99.99th
percentile rests on the brightest 0.01 % of the pixels (here about 420 of 4.2 million), so a single bright structure
can move it.

CiliaQ Preparator checks the settings before the run. If a setting cannot work, e.g., an f that is not a number or a
percentile outside 0–100, it does not start and tells you which setting is wrong and why. During the run, the progress
window shows a note when f (for LOCAL FRACTION: the local f) is 0 or less, or 1 or more, and when the f of FRACTION is
above 0.10 (see above).

## Things to watch

- **Zero background.** After *Subtract Background*, or in a cropped, masked or stitched image, much of the image can
  be exactly 0. The background level is then 0, and the threshold is simply `f × signal`, as in the figures here.
  If you use the segmentation style *Set intensities above thresholds to max unless 0 after preprocessing* (main
  dialog), voxels that are 0 always stay background, whatever the threshold.
- **Divide by Background** (main dialog) can create voxels that are not a number (0 divided by 0) or infinite (a
  value divided by 0). The percentiles of such an image cannot be calculated in a meaningful way, so CiliaQ
  Preparator does not process the image and shows an error. Use *Subtract Background* instead.
- The option *Automatic threshold from the full 16-bit histogram* (main dialog) has no effect on FRACTION and LOCAL
  FRACTION, because they calculate no automatic threshold from a histogram. The progress window and the report note
  this.
- **Very large time-lapse images.** If the threshold is determined in the stack histogram (or in the whole stack with
  *input image is no stack*) and all time steps share one threshold, FRACTION must sort every voxel of all time steps
  at once to find the percentiles. From about one billion voxels per channel (e.g., 1024 × 1024 px × 30 planes × 35
  time steps), this needs several GB of memory. Above about two billion voxels, it is not possible: the image fails
  with an error, and a batch run goes on with the next image. For such images, use the maximum-intensity projection
  (the default) or tick *Threshold every time step independently*.

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
second, and so on. **ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
`channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each.

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run CiliaQ
Preparator once with the settings you want, and copy the recorded line.

The keys of these methods: `fraction-f=`, `fraction-f-local=`, `fraction-tile=`, `fraction-bg-percentile=`,
`fraction-signal-percentile=` and `fraction-signal-percentile-local=`. The following snippet shows only the parts of
the command that concern this method; a full command contains more keys.

Cilia in image channel 3, with the settings of the figures, f = 0.2, and an unsegmented copy of the channel kept for
intensity measurements:
```
channels=1 c1-nr=3 c1-duplicate c1-median=1 c1-preblur=2 c1-subtract-bg=15 c1-method=[FRACTION of intensity range] c1-fraction-f=0.2 c1-stack=[apply threshold determined in a maximum-intensity-projection]
```

For LOCAL FRACTION, use `c1-method=[LOCAL FRACTION of intensity range]` with `c1-fraction-f-local=` (the local f),
`c1-fraction-tile=` (the tile size) and `c1-fraction-f=` (the global f, used as the lower bound).

**Always write either `c1-duplicate` or `c1-no-duplicate`.** If a macro contains neither, CiliaQ Preparator keeps no
unsegmented copy of the channel (as macros written for earlier versions expect) and shows a warning. The page
[Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator) explains more about macros, e.g., how to reuse the
settings of an earlier run or how to process all images in a folder.

## If the result is not right

| What you see | Try |
|---|---|
| Dim cilia broken into pieces or missing | f is too high: lower it. Check the image with the brightest structures. |
| Many small specks in the background | Raise the **median filter** to 2 or 3, or raise f; then raise CiliaQ's *Minimum cilium size* above the specks that remain (step 5 of *Getting started*). |
| Thousands of specks and a very low threshold in `_CQP.txt` | The threshold comes from the stack histogram: choose the maximum projection (main dialog). |
| LOCAL FRACTION keeps many specks | The background tiles use the global f: raise it. On an evenly lit field, use FRACTION. |
| Masks much wider than the cilia | Raise f in steps while the dim cilia stay whole. |
| Thresholds differ a lot between similar images | Look for very bright structures or hot pixels in the image with the high threshold; a median filter removes hot pixels. |
| Brightness varies across the field | Use LOCAL FRACTION. |
| The image is not processed after Divide by Background | The division created voxels that are not a number or infinite. Use *Subtract Background* instead. |

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
