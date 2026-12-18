*PHANSALKAR local threshold* decides for every pixel separately whether it belongs to an object. Instead of comparing
the pixel with **one threshold for the whole image**, it compares the pixel with its **neighbourhood**: the pixels
within a circle around it (the *radius*). So:

- a pixel that is clearly brighter than its surroundings becomes object, even if it is dim compared with the rest of
  the image;
- a pixel in a bright region must stand out from that bright region.

**Use it when the cilia themselves differ in brightness** across the image, e.g. some cilia are stained strongly and
some weakly. A single threshold then has to choose: low enough for the dim cilia makes the bright ones too wide and
keeps background specks; high enough for the bright ones loses the dim ones or breaks them into pieces.

**Not needed when only the background varies** (e.g. brighter in the middle of the field than at its edges): then
*Subtract Background* in the main dialog evens out the background, and a normal threshold works.

**Metaphorical explanation:** as on the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator), think of the
image as a landscape where brightness is height. A normal (global) threshold is one water level for the whole
landscape: low hills in one corner disappear, while mountains elsewhere stick out far. A local threshold sets a
separate water level at every place, a bit above the average height of the land around it. A small hill in a flat
region then sticks out just as clearly as a peak among mountains.

**The cost:** noise stands out locally too. In dark background the local average is very low, so "about three times
the average" (see *How it works*) is still low, and a single bright noise pixel passes. Without enough smoothing,
every noisy patch of background becomes a small object. A **median filter** (main dialog) is therefore part of using
this method (see below). The specks that remain after it are not all tiny: after the blur, many have tens to hundreds
of voxels (3D pixels). So in CiliaQ, set the *Minimum cilium size* above them (see *Getting started*, step 5).

**Requirements:** None. The method is part of CiliaQ Preparator since v0.2.1.

## How it works in CiliaQ Preparator

The method was published by Phansalkar et al. (2011) for images with sparse, small objects on a dark background,
which suits cilia. The steps are:

1. The intensities of the channel are scaled to the range 0–1, using the darkest and the brightest voxel of the
   whole preprocessed channel (all planes and time steps), so that all planes share one scale. With *Threshold every
   time step independently* (main dialog), each time step of a time-lapse gets its own scale (see *Things to watch*).
2. For every pixel, the **mean** (average) and the **standard deviation** (how much the intensities vary) of the
   pixels within the radius are calculated, in its own plane.
3. The pixel becomes object if it is brighter than its local threshold
   `t = mean × (1 + p · exp(−q · mean) + k · (sd / r − 1))`. In words:
   - in a **dark neighbourhood**, the term `p · exp(−q · mean)` raises `t`: with the default p = 2, a pixel must be
     about three times as bright as the average of its surroundings. With a radius larger than the cilia (as
     recommended below), the neighbourhood of a pixel on a cilium is mostly background, so this is the rule that
     decides whether a pixel of a cilium is kept. It also keeps most of the background noise out;
   - in a **bright neighbourhood** (a bright region wider than the radius), this term almost vanishes and `t` lies a
     little below the local mean; `k` sets how far below. Since cilia are thin, this case is rare for cilia, which is
     why changing k had little effect in our tests;
   - `q` sets how fast the extra strictness of dark surroundings fades as they get brighter; `r` scales the standard
     deviation.
4. This is done plane by plane, so the stack handling of the main dialog does not apply to this method.

The formula and the default constants are the same as in Fiji's *Auto Local Threshold* (Phansalkar method). On 8-bit
images, both gave the same pixels in our tests (apart from a small rounding stretch Fiji applies to 8-bit images that
do not span 0–255). Fiji's plugin, however, only accepts 8-bit images, so 16-bit images must first be converted, which
merges close intensities. CiliaQ Preparator works at the image's own bit depth.

**The figures** show one stack twice: the whole field on top (maximum projection), an inset with side views below.
Each colour marks one separate object, as CiliaQ counts them; the colours carry no other meaning. Where a column is
labelled *after preprocessing*, it shows the image the threshold is calculated on, after the median filter and the blur.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_vs_global.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_vs_global.png"
       alt="A global threshold breaks the dim cilium; PHANSALKAR keeps it whole, with small specks in the background"></a>
</p>

<p align="center"><em>
The same preprocessed image (median 2, pre-blur 2) segmented two ways.
<b>Global threshold (Otsu):</b> the bright cilia are found, but the dim cilium in the inset (middle) falls apart into
small pieces, because parts of it are dimmer than the one threshold (25 objects).
<b>PHANSALKAR (radius 25):</b> every cilium is found whole, also the dim one. The background now holds many specks
(234 objects in the field). Many of them have tens to hundreds of voxels, so CiliaQ keeps them at its default
minimum size of 10 voxels (229 objects); a minimum size of 500 voxels leaves 15 objects, nearly only the cilia (see
<i>Getting started</i>, step 5).
Cilia in ASC52telo cells, immunofluorescence, 2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between
planes. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, projections and object colours added.
</em></p>

On this example image, [hysteresis thresholding](Hysteresis-threshold-in-CiliaQ-Preparator) also keeps the dim
cilium whole, with fewer specks. PHANSALKAR helps most when **whole cilia** are much dimmer than others: hysteresis
then drops them completely, since they contain no voxel above its high threshold, while PHANSALKAR compares each
pixel only with its surroundings.

## Getting started with your images

Most images need only two decisions: **how much median filter** (main dialog) and **which radius**. The constants
k, p, q and r can stay at their published values. To find the two from your own images:

1. **Measure the width of a typical cilium, in pixels.** Open an image in Fiji, zoom in on a cilium, draw a straight
   line across it (*Straight line* tool) and read its length in the status bar (or *Analyze › Measure*). Measure the
   width of the bright signal, not of its faint halo. In the figures on this page a cilium is about 5 px wide (most
   between 4 and 8 px).
2. **Set the radius to 3–5 times that width.** Here: 15–25 px.
3. **Judge the noise and choose the median filter** (main dialog: *Remove speckles with median filter*, the number is
   the radius of its window in pixels; unticked = off). Zoom in on the background between the cells. If it looks
   smooth, use median 1; if it looks grainy, with single bright pixels, use median 2; if it is very grainy, use 3.
   Also use a light pre-blur (main dialog); all figures here use pre-blur 2. The exact radii may need tailoring to
   your data, especially if the pixel size in your images is different from the stack shown here; for comparison, in
   the stack of the figures the pixel size was 0.07 µm. In our tests on the image of the figures, the
   median decided the result more than any other setting: median 0 gave tens of thousands of objects, median 1 about
   5,000, median 2 about 230.
4. **Run two or three typical images**, including one with dim cilia, and look at the result in Fiji (*Image › Stacks
   › Orthogonal Views* for the side views). Check: are the dim cilia whole? Are the masks not much wider than the
   cilia? Specks in the background remain; the next step deals with them.
5. **Set CiliaQ's *Minimum cilium size* above the specks.** Many specks have tens to hundreds of voxels, more than
   CiliaQ's default of 10. In CiliaQ, raise *Minimum cilium size [voxel]* until the specks are gone but your shortest
   cilium is still counted. In the field of the figures, the specks had up to about 570 voxels and the smallest cilium
   about 840, so 500 voxels left 15 objects instead of 229. The numbers depend on your voxel size and blur: look at
   the sizes in your own images.
6. **Change one setting at a time** if needed (table at the end of this page), then run all images of the experiment
   with the same settings, e.g. with a [macro](Macros-in-CiliaQ-Preparator).

**What each setting means, in short:**

- **Median filter** (main dialog): the *noise eraser*. It removes single bright noise pixels before the threshold
  sees them.
- **Radius:** the *size of the neighbourhood* each pixel is compared with. The question is always "is this pixel
  brighter than the area around it?", so the area must be larger than a cilium.
- **p:** *how strict the method is in dark surroundings*, i.e. in the background. Higher p keeps more noise out, but
  also cuts dim parts of cilia.
- **k:** *how generous it is on bright objects*: how far below the local average a pixel on a cilium may be and still
  count. Higher k, wider masks.
- **q:** *how fast the extra strictness of p fades* as the surroundings get brighter. Rarely matters.
- **r:** a scaling constant of the published method. Leave it.

The sections below show what each setting does on one image.

### The median filter: the most important setting

The median filter (main dialog, *Median filter*) replaces each pixel by the middle value of its neighbours. It
removes single bright noise pixels but keeps edges sharp. A local threshold needs this more than a global one: it
looks for anything brighter than its surroundings, and a noise pixel is exactly that.

- Too little (median 1 on a noisy image): thousands of noise specks.
- Too much: a median filter removes structures smaller than its window, so with very thin or very short cilia, stay
  at 2–3 and check that the short cilia are still found. (Medians above 3 were not tested here.)
- **In our tests: median 2–3 for noisy images, median 1 for clean ones.** Judge the noise in your own images (step 3
  of *Getting started*).

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_median.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_median.png"
       alt="Median 1, 2 and 3 before PHANSALKAR: noise everywhere, specks, almost only cilia"></a>
</p>

<p align="center"><em>
Changing only the median filter; radius 25, pre-blur 2 in all panels. Each result is drawn over its own preprocessed
image, so you can see what the threshold worked on.
<b>Median 1 (too little for this noisy image):</b> the background noise passes the local threshold everywhere
(5,057 objects in the field).
<b>Median 2:</b> the cilia, plus small specks (234 objects).
<b>Median 3:</b> almost only the cilia (56 objects); the masks are a little tighter.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### The radius: larger than the cilia

The radius sets how large the neighbourhood is that each pixel is compared with. It must be **larger than the width
of the objects**, so that the neighbourhood of a pixel on a cilium also contains background. If the circle fits
inside the cilium, the cilium becomes its own background, and only its brightest centre is kept.

- Too small: thin masks, dim cilia broken into pieces.
- Too large: the masks get wider, and in fields with uneven brightness the threshold is no longer "local".
- **Start with 3–5 times the width of a cilium** (in pixels). The cilia here are about 5 px wide, so 15–25 px; radius
  5, about one cilium width, is too small.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_radius.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_radius.png"
       alt="Radius 5, 15, 25 and 50: thin and broken, then whole cilia, with masks widening as the radius grows"></a>
</p>

<p align="center"><em>
Changing only the radius; median 2, pre-blur 2 in all panels.
<b>Radius 5 (too small):</b> the circle is barely wider than a cilium; the masks are thin, and the dim cilium in the
inset breaks into pieces (309 objects).
<b>Radius 15 (the default):</b> the cilia are whole (252 objects).
<b>Radius 25:</b> the same cilia, slightly wider masks (234 objects). The other figures use radius 25, the upper end
of the recommended range (3–5 times the cilium width of about 5 px).
<b>Radius 50:</b> the masks are clearly wider, especially in the side views (226 objects; about ten times the volume
at radius 5). Most of the objects counted are background specks, so judge by the shapes of the cilia, not by the
counts.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### k, p and q: fine-tuning

Usually not needed. Each was changed alone from the settings above (median 2, radius 25):

| Setting | What it does | Effect in this field |
|---|---|---|
| **p** (2) | How much stricter the threshold is in dark surroundings. | **p 4:** fewer, tighter masks, but dim stretches of cilia are cut, so cilia break into pieces (13 breaks instead of 3). **p 1:** masks a little wider. |
| **k** (0.25) | How far below the local average a pixel on a bright object may be and still count. Higher k, wider masks. | Little change at 0.1 or 0.5. |
| **q** (10) | How fast the extra strictness of dark surroundings fades as they get brighter. | Little change at 5 or 20. |
| **r** (0.5) | Scales the standard deviation; part of the published method. | Leave it. |
| *Subtract Background* (main dialog) | Removes uneven background before the threshold. | No change: the threshold is local already. |

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_parameters.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_parameters.png"
       alt="One setting changed at a time in four windows on cilia: only p 4 and the median change the result visibly"></a>
</p>

<p align="center"><em>
Four windows on cilia, each enlarged 3 times; each column changes one setting from the base (median 2, pre-blur 2,
radius 25, k 0.25, p 2, q 10). The number in brackets is the count of objects in the whole field.
<b>p 4:</b> the long cilium in the third window breaks into several objects.
<b>Median 1:</b> every window fills with noise specks.
<b>Median 3:</b> the cleanest result; in the first window the cilium joins a small spot at its end.
<b>k, q and background subtraction:</b> almost no change.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

## Settings

When you choose *PHANSALKAR local threshold* as the segmentation method for a channel, the Preparator asks for these
settings in a separate dialog:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_settings.png"><img width="516" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/phansalkar_settings.png"
       alt="PHANSALKAR settings dialog: radius (15), k (0.25), r (0.5), p (2), q (10), and a Help button"></a>
</p>

The *Help* button in this dialog opens this page.

| Setting | What to enter | Default |
|---|---|---|
| Radius (pixels) | The neighbourhood each pixel is compared with: larger than the width of the objects (see above). | 15 |
| k | How far below the local average a pixel may be. Leave it unless you have a reason. | 0.25 |
| r | Scales the standard deviation. Leave it. | 0.5 |
| p | How much stricter the threshold is in dark surroundings. Raising it breaks dim cilia. | 2 |
| q | How fast that extra strictness fades in brighter surroundings. | 10 |

CiliaQ Preparator checks the settings before the run. If a setting cannot work (a radius of 0 or less, r = 0, or a
value that is not a number), it does not start and tells you which setting is wrong and why. During the run, a radius
below 2 px gives a note in the progress window, since each pixel is then compared almost only with itself.

## Things to watch

- **A single very bright pixel changes the whole result.** The scale (step 1 above) comes from the darkest and the
  brightest voxel of the channel. One hot pixel or bright dust particle sets the brightest value, so everything else
  looks dark, and the threshold becomes stricter in every plane. The median filter removes such pixels; if the results
  differ a lot between similar images, check for them.
- **Time-lapses: brightness that changes over time.** By default, all time steps share one scale (step 1). If whole
  time steps get brighter or darker, e.g., because the lamp intensity drifts, tick *Threshold every time step
  independently* in the main dialog. In a test, one time step that was brighter than the others by 400 passed the
  threshold almost completely without this setting (12,241 of its 12,288 voxels); with the setting, it was segmented
  like the other time steps. With **photobleaching**, compare both settings on your images: a time step that is dim
  as a whole and is scaled on its own can make its noise pass the threshold (in the same test, 448 objects instead
  of 8). Planes or time steps without any signal (the same value everywhere) are left empty, and a note says so.
- **Divide by Background** (main dialog) can create voxels that are not a number (0 divided by a background of 0) or
  infinite (another value divided by a background of 0). With such voxels, the scale in step 1 and therefore the
  threshold would be infinite or not a number. CiliaQ Preparator therefore does not process such an image and shows
  an error that says how many of these voxels there are. Use *Subtract Background* instead. If your 32-bit input image
  already contains voxels that are not a number, you can replace them with *Process › Noise › Remove NaNs…* in Fiji.
- **Black areas (exactly 0).** In a stitched, cropped or masked image, an area of 0 counts as very dark surroundings.
  Within about one radius of such an area, the local average drops, so the tissue next to the area passes the
  threshold and shows up as specks along the edge (in a test image: about 30 % of a 6 px band along the edge, against
  1.5 % without the black area). The segmentation style *Set intensities above thresholds to max unless 0 after
  preprocessing* does not help here, because it only keeps voxels that are 0 out of the mask, and the tissue next to
  the black area is not 0. Crop the image to the tissue, or use another method for such images.
- **Plane by plane:** a cilium that runs steeply through the stack is thresholded in each plane separately; its parts
  are joined again afterwards because they touch. In each plane the threshold also keeps the out-of-focus light of a
  cilium in the planes above and below it, so the masks are thicker in z than the cilium, and more so with a large
  radius (see the side views of the radius figure).
- **The specks need CiliaQ's minimum size.** The default of 10 voxels keeps most of them (step 5 of *Getting
  started*).

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
second, and so on. **ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
`channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each. The settings
dialog names both numbers at its top, e.g. "Settings for channel 1 with channel nr 3".

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run CiliaQ
Preparator once with the settings you want, and copy the recorded line.

The keys of this method: `phansalkar-radius=`, `phansalkar-k=`, `phansalkar-r=`, `phansalkar-p=`, `phansalkar-q=`.
A key you leave out keeps its default (the table above).
The following snippet shows only the parts of the command that concern this method; a full command contains more keys.

Cilia in image channel 3, median 2 and pre-blur 2, radius 25, with an unsegmented copy of the channel kept for
intensity measurements:
```
channels=1 c1-nr=3 c1-duplicate c1-median=2 c1-preblur=2 c1-method=[PHANSALKAR local threshold] c1-phansalkar-radius=25
```

**Always write either `c1-duplicate` or `c1-no-duplicate`.** If a macro contains neither, CiliaQ Preparator keeps no
unsegmented copy of the channel (as macros written for earlier versions expect) and shows a warning. The page
[Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator) explains more about macros, e.g., how to reuse the
settings of an earlier run or how to process all images in a folder.

## If the result is not right

| What you see | Try |
|---|---|
| Many small specks in the background | Raise the **median filter** to 2 or 3; then raise CiliaQ's *Minimum cilium size* above the specks that remain (often a few hundred voxels). |
| Cilia hollow, thin or broken into pieces | Raise the **radius** above the width of the cilia; check that p is not above 2. |
| Cilia much too wide | Lower the radius a little (but keep it larger than the cilia). |
| Dim cilia missing | Check the radius and the median filter first; the constants are best left at their published values. |
| Results differ a lot between similar images | A hot pixel sets the scale: use the median filter. |
| The image is not processed after Divide by Background | The division created voxels that are not a number or infinite. Use *Subtract Background* instead. |

## References

- Phansalkar N, More S, Sabale A, Joshi M (2011). Adaptive local thresholding for detection of nuclei in diversity
  stained cytology images. *International Conference on Communications and Signal Processing (ICCSP)*, 218–220.
  [doi:10.1109/ICCSP.2011.5739305](https://doi.org/10.1109/ICCSP.2011.5739305)

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
