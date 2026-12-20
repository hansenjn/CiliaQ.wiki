*RIDGE DETECTION (filaments)* traces each filament, such as a cilium or a flagellum, **along its centre line**, and
writes a **label image**: every filament gets its own value. So:

- each filament becomes one thin line, one to a few voxels wide, in the plane where it is in focus;
- two filaments that touch stay two objects; two that cross stay two as well, if the *crossing rule* is on;
- the shape decides, not only the brightness: long, narrow structures are traced; a dot or a round blob gives no
  line, or only a short one that the minimum length removes.

**Use it when you need each cilium as one clean line**, e.g. to count cilia or measure their length, and when a
threshold makes the masks wide or blobby, or joins cilia that touch. For long filaments that cross each other, such as crossing
flagella, it is the only method of the Preparator that keeps them apart.

**Not the right tool when you need the full width of each cilium**, e.g. for its volume: the mask is the centre line.
For masks at the full width of a threshold, but with touching cilia kept apart, use
[expansion from seeds](Expansion-from-seeds-in-CiliaQ-Preparator) with ridge seeds. For dots such as basal bodies,
use [spot detection](Spot-detection-in-CiliaQ-Preparator).

**Correcting by hand:** The output is a label image, i.e., each filament is stored as its own number instead of its
intensities. [CiliaQ Editor](https://github.com/hansenjn/CiliaQ_Editor) (v0.0.4) cannot edit label images: it needs a
segmented channel whose intensities match those of the unsegmented copy, and it refuses other channels.

**Metaphorical explanation:** as on the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator), think of the
image as a landscape where brightness is height. A cilium is a long, narrow mountain ridge. A threshold floods the
landscape and keeps everything above the water, as wide as the water level allows. Ridge detection instead walks
along the **crest line** of each ridge, where the land falls off to both sides, and marks only that line. A round hill
has no crest line, so dots are not traced. Where two ridges cross, the walker must decide which way each one goes on:
that is what the clean-up rules below are for.

**Requirements:** None. The method is part of CiliaQ Preparator since v0.2.1. It contains its own copy of the code of
the ImageJ *Ridge Detection* plugin by Thorsten Wagner and Mark Hiner (Steger's line detector), with changes that make
the result reproducible and fix bugs, listed in the
[README of the detector package](https://github.com/hansenjn/CiliaQ_Preparator/tree/master/src/main/java/ciliaQ_Prep_jnh/ij_ridge_detector_steger).
The same image and settings always give the same result.

## How it works in CiliaQ Preparator

1. **Thresholds from the image.** The line detector needs two thresholds (an upper and a lower one), which CiliaQ
   Preparator derives from the *contrast sensitivity* and from the signal range of the channel. The signal range is
   how far the bright end of the channel (the 99.9th percentile of its intensities) lies above its median. To keep a
   single bright artefact from setting the signal range, it is measured in the whole image and in 18 tiles of the
   image, and the median of these values is used.
2. **The crest lines, plane by plane.** Steger's line detector (Steger, 1998) smooths each plane with a Gaussian whose
   size (*sigma*) follows from the *expected filament width* (`sigma = width / (2√3) + 0.5`), and traces the lines
   where the brightness falls off to both sides.
3. **Through z.** The *z method* decides how the lines of the planes become 3D objects (see *Z-stacks*). By default,
   each point of a line is kept only in its in-focus plane, and the kept points are joined to their neighbours in 3D.
4. **Clean-up rules.** Where lines meet, rules decide which lines belong to different filaments and must stay apart
   (see *Clean-up rules*).
5. **Short pieces.** Small separate pieces next to a filament are joined to that filament (or dropped, or kept apart).
6. **Fork trim.** In z-stacks with *2D in-focus plane* or *3D*, the forks and blobs of short lines that the detector
   draws at the ends of a filament are trimmed: the line runs into the middle of the end blob and ends there.
7. **Objects.** Filaments shorter than the *minimum filament length* are removed. Each filament is written as one label
   value.

**The figures** show one stack twice: the whole field on top (maximum projection), an inset with side views below.
Each colour marks one separate object, as CiliaQ counts them; the colours carry no other meaning. Where a result is
drawn over the image *after preprocessing*, that is the image the detector works on. The grey levels of each view are
stretched so that the background is visible.

[![The same preprocessed image with a Triangle threshold and with ridge detection](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_vs_threshold.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_vs_threshold.png)

*The raw channel, the image after preprocessing, and two results on it. **Triangle threshold** (from the maximum
projection): many small specks of background become objects, and the cilia are thick blobs. **Ridge detection**
(settings found for this image as described below; they are listed on the figure): each cilium is one thin line
through z, including the short ones, and the background specks are gone. A few short traces of round dots remain; see *Minimum filament length* for how to remove them. Cilia
in ASC52telo cells, immunofluorescence, 14 planes, 0.07 µm per pixel, 0.70 µm between planes. Image credit: Human Protein Atlas; image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); one channel, projections and object colours added.*

## Finding settings for your images

There are no settings that work for every image: the right values depend on your microscope, pixel size, noise,
staining and the kind of filaments. The steps below show how to find them on your own images. The z-stack of the
figures serves as an example for each step; its values belong to that image and are not a recommendation for yours.

1. **Measure the width of a typical cilium, in pixels.** Open an image in Fiji, zoom in on a cilium, draw a straight
   line across it (*Straight line* tool) and read its length in the status bar. Measure the bright signal, not its faint
   halo. (In the example, a cilium is about 5 px wide.)
2. **Set the preprocessing in the main dialog.** Start light: a small median filter, a small blur before background
   removal (*pre-blur*), and *Subtract Background*. Look at the result: each cilium should be one smooth ridge,
   without grainy noise along it, but still narrow. More blur makes the cilia wider and can merge cilia that lie close
   together; a stronger median removes cell texture but makes the ends ragged (see *Preprocessing*). The radii depend on
   how many pixels a cilium spans in your images: with smaller pixels, larger radii.
3. **Set the expected filament width.** The detector sees the cilium after the blur, so it is wider than you measured.
   Measure it on the preprocessed image, or try a few widths around your estimate (see *The width*). (In the example,
   the cilia of about 5 px were about twice as wide for the detector after the pre-blur.)
4. **Set the contrast sensitivity.** Higher values are stricter. Run once, then change the value by about a factor of
   2 at a time: raise it if the background or the texture of the cells is traced; lower it if dim cilia are missing
   or broken into pieces (see *The contrast sensitivity*). Good values differ widely between data sets.
5. **Set the minimum filament length** just below the length of the shortest real cilium, in pixels. If short
   artefacts, such as bright round dots, become objects, raise it above their length (and accept that shorter cilia
   are lost), or remove them later in CiliaQ by linking cilia and basal bodies, if you have a basal-body channel.
6. **Leave the rest at the defaults for cilia:** *2D in-focus plane*; all clean-up rules off (copy, kink, branch,
   crossing and parallel rule); short pieces *join their filament*; forks at filament ends trimmed within 1.5 line
   widths. The figures on this page use these defaults too. Set the voxel size of z-stacks (*Image › Properties…*).
7. **Run two or three typical images** and look at the result in Fiji (*Image › Stacks › Orthogonal Views* for the
   side views). Check: is every cilium one line? Are dim cilia found? Is background traced?
   Decide first what counts for your measurement: every cilium as one whole object, only separate filaments of the
   expected length, or every piece. More objects is not always better: often the extra objects are fragments of
   filaments. For a problem region, tune on a crop of the image, which runs much faster, and then confirm on whole
   images: with derived thresholds, a crop gets other thresholds than the whole image (fix them first, step 9).
8. **Change one setting at a time** if needed (see also *If the result is not right*, at the end).
9. **Fix the thresholds for the whole data set.** Run several typical, well-stained images and open their reports
   (`<name>_CQP.txt`). Read *Sigma*, *Upper threshold* and *Lower threshold*. Sigma is the same for all images, since
   it follows from the width. For each threshold, take the median of the values, and leave out images whose values lie
   far below the others (images with few or no filaments). Enter all three under *Show advanced settings*. Without
   this, the thresholds are derived anew for every image, and on images with many or very bright cilia they come out
   so strict that most cilia are missed (see *Many or bright cilia*). Check the dimmest and the brightest image of the
   data set with these values, then run all images with the same settings, e.g. with a
   [macro](Macros-in-CiliaQ-Preparator).

**What each setting means, in short:**

- **Expected filament width:** *how wide the ridges are that the detector searches*, considering the image after
  preprocessing. This parameter sets the size of its smoothing (sigma).
- **Contrast sensitivity:** *how much a ridge must stand out* from the background to be traced. Higher = stricter.
- **Minimum filament length:** *the shortest line that counts as a filament.*
- **Z method:** *how the lines of the individual z planes become 3D objects.*
- **Clean-up rules:** *where lines meet, the rules define how to disentangle them.*
- **Short pieces:** *what happens to small separate bits next to a filament.*
- **Trim forks at filament ends:** *how far from each end forks and blobs are trimmed, in filament widths (0 = off).*

### The width

The width is the width of the filament **in the image after preprocessing**, which is wider than in the raw image
when you blur. From the width the detector sets its smoothing (sigma).

- Too small: a cilium made of bright spots breaks into pieces, and faint cilia are missed.
- Too large: spots next to a cilium are fused into it, spurs grow at its ends, and two filaments running close
  together become one.
- In between, the exact value matters little after a pre-blur: a range of widths detected the same cilia.

[![The width from too small to too large: a spotty cilium broken and a faint one missed, the same objects, a spot fused in](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_width.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_width.png)

*Only the width changes; the other settings of the example are listed on the figure. **Width 4 (too small):** two dim cilia are
missed and two cilia break in two, among them the one made of two bright spots (inset, upper left). **Widths 8, 12
and 16:** the same cilia, every cilium one object. **Width 24 (too large):** a round dot breaks into many pieces, part
of the small spot below the bright cilium is fused into it, and spurs grow at the ends of the cilia. Image credit: Human
Protein Atlas, CC BY 4.0, as above.*

**Sigma: leave it derived.** You can override the sigma under *Show advanced settings*, but the thresholds then stay at
the values derived for the default sigma. A smaller sigma makes the objects ragged and traces more background; a larger
one loses dim cilia. Set the width and the contrast sensitivity first.

[![Sigma below and above the default: ragged outlines below it, dim cilia lost above it](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_sigma_cilia.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_sigma_cilia.png)

*Only sigma changes; the other settings of the example are listed on the figure. **Below the default:** the same cilia, but their
outlines are ragged and wander through the planes, and short pieces of round dots and of the image border are added.
**The default (derived from the width):** every cilium one thin object. **Above the default:** dim cilia are lost,
more the larger the sigma. Image credit: Human Protein Atlas, CC BY 4.0, as above.*

### The contrast sensitivity

The sensitivity sets how much a ridge must stand out from the background to be traced. Higher values are stricter.

- Too low: background, cell texture and noise are traced as many small pieces, and side branches grow along the
  cilia.
- Too high: dim cilia are missed or broken into pieces.
- In between lies a range in which the same cilia are found; only short traces of round dots come and go.

[![Contrast sensitivity from low to strict: from spurs and background pieces to missed dim cilia](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_sensitivity.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_sensitivity.png)

*Only the contrast sensitivity changes; the other settings of the example are listed on the figure. **Low:** many
short pieces of background and round dots all over the field, and spurs on the cilia. **Medium:** every cilium one
object. **Strict:** dim cilia are missed. Image credit: Human Protein Atlas, CC BY 4.0, as above.*

**Good values depend on the data,** because the sensitivity is applied to the signal range of each channel. In our
tests, good values ranged from below 1 to about 40, depending on the type of image, its bit depth, the width and the
preprocessing. So tune the sensitivity on your own images.

**Many or bright cilia: fix the thresholds for the data set.** The signal range comes from the brightest 0.1 % of the
voxels (see *How it works*). Where the cilia cover more than that, because there are many of them or they are very
bright, those voxels lie inside the cilia. The thresholds derived from them are then so strict that most cilia are
missed, while the same sensitivity works on a sparse field. In our tests, one fixed set of thresholds for a data set
found the cilia reliably on every image, where the sensitivity alone failed on the most crowded ones. So **tune the
sensitivity on one typical image, then use the thresholds it gave for all images** (step 9 of *Finding settings for
your images*).

**Why fixed thresholds, and when.** A threshold is a brightness criterion. When all images of a data set were stained
and acquired the same way (same staining protocol, microscope, objective, laser power, exposure or gain, pixel size),
the same brightness means the same in every image, so one fixed criterion treats all images alike. The sensitivity
instead adapts the thresholds to each image's own content: an image with many or bright cilia gets stricter thresholds
than a sparse one. That can hide a real difference: if a treatment raises the number of cilia, the treated images get
stricter thresholds and lose cilia, and the count understates the effect.

- **Use fixed thresholds** for a data set acquired the same way, and keep them for every image you compare.
- **Tune again** for a part of the data that was acquired differently, and compare such parts only after checking
  them visually for accuracy.
- **The sensitivity alone** is fine for a first look at single images.

### The minimum filament length

*The shortest line that counts as a filament,* in pixels. It removes short pieces of background that the detector
traced, and keeps everything longer. It is measured on the **finished object**, after the planes are joined: its length
in x and y, and for the *in-focus* and *3D* methods also how far it reaches through z. So a tilted cilium counts with
its whole length, and a cilium standing upright counts its height.

- Too low: short pieces of background stay and become objects.
- Too high: short real cilia are removed, e.g. a cilium seen almost end-on.
- **Set it just below the length of your shortest real cilium,** and fine-tune it on your own images. Whether short
  objects are cilia shows best in a basal-body channel, if you have one.
- **Bright round dots are not cilia.** Some images hold bright round dots in the cilia channel: artefacts (for
  example of the staining), not cilia. The detector traces such a dot as a small ring. If your images hold such dots,
  raise the minimum length above the length of these rings (and accept that shorter cilia are lost), or remove them in
  CiliaQ: with a
  segmented basal-body channel, the default *Remove: cilia without BBs and BBs without cilia* drops objects without a
  basal body.

**Images with few or no filaments.** The thresholds are derived from each image. On an image with no or very few
filaments, the bright end of the channel is background, so the derived thresholds are low and the detector traces
background speckles. Tracing all these speckles also takes time: such an image can take many times longer than a
typical one, which matters in a large data set. Fixed thresholds avoid both. When the images of one data set differ in
how many filaments they hold, run a few typical images with filaments, read the derived sigma and thresholds from
their reports (`_CQP.txt`), and enter fixed values for the data set under *Show advanced settings*. The progress
window shows a note when the signal range of the raw channel is less than 15 times its noise: then enter the
thresholds yourself, or do not segment this channel with ridge detection.

### Preprocessing

Cilia and flagella are thinner than the microscope can resolve, so across the filament their brightness is a smooth
bell curve. On noisy images, a light blur before background removal (*pre-blur*) makes each cilium one smooth ridge;
too much blur widens them and merges filaments that run close together. Where the background has texture that gets
traced in the noise (cells, debris), a median filter of 2–3 can remove most of it (values depending on the image resolution). Against plain pixel noise, a median adds little
beyond the blur.

[![Preprocessing, one setting at a time around the baseline, each as image and result](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_preprocessing.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_preprocessing.png)

*One setting at a time around the preprocessing of the example; the other settings are listed on the figure.
Top two rows: ridge detection over each preprocessed image, in the whole field and in the inset; bottom row: the same
inset of the preprocessed image alone. **Less pre-blur:** the same cilia, with a few more pieces at round dots; the
cilia look less smooth. **More pre-blur:** the same cilia, which look wider. **No median:** a dim cilium is missed.
**A stronger median:** the ends of the cilia become ragged, with short spurs. Image credit: Human Protein Atlas, CC BY 4.0,
as above.*

- **Divide by Background** changes the intensity scale: the image then holds ratios instead of intensities, so the
  contrast sensitivity that works after it differs from the one after Subtract Background; test it again. Voxels that
  are not a number after the division (0 divided by 0) are read as 0 by the detector, and the report gives their share.
- **Dark line** (advanced settings) inverts the channel, for dark filaments on a bright background. Areas of exactly 0
  (e.g., in a cropped, masked or stitched image) then become the brightest part of the image. If a channel contains
  voxels that are not a number or infinite, CiliaQ Preparator refuses to process it with *Dark line*.

## Z-stacks

Choose how the lines of the planes become objects. On a single plane all three give the same result.

| Z method | What it does | Use it when |
|---|---|---|
| Classic 2D (all planes) | Every plane a line is found in is painted; lines in neighbouring planes that overlap are joined. | The simplest method; objects are as thick in z as the filament's out-of-focus light. |
| **2D in-focus plane** (default) | Each point of a line is kept only in its in-focus plane (where its brightness through z peaks, or where it is sharpest if it lies flat), then joined to its neighbours in 3D. | Most z-stacks: one plane per filament; steep filaments are still followed through z. |
| 3D (in-focus plane and crossing pairing) | As 2D in-focus, and where filaments cross at different depths, their branches are paired across planes (the straightest continuation). | Dense filaments that cross each other in z. Slower. |

**Set the voxel size** (*Image › Properties…*) before running on a z-stack. When the lines of neighbouring planes are
joined, distances are measured with z scaled by the voxel depth. Without a calibration, voxels are treated as cubes,
so filaments that lie above each other in z are joined too easily.

**Standing cilia.** A cilium that stands upright in the stack is short in xy but extends through several planes. In
*2D in-focus plane* and *3D*, its extent through z counts towards its length, so it is not treated as a short piece.
*Classic 2D* cannot tell a standing cilium from a short piece next to a filament: for stacks with standing cilia next to
other filaments, use *2D in-focus plane* or *3D*, or set short pieces to *keep apart*. CiliaQ Preparator shows a
warning when *Classic 2D* is combined with short pieces set to *join* or *drop*.

[![The three z methods: Classic 2D paints every plane, in-focus and 3D keep one plane per point](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_z_methods.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_z_methods.png)

*Only the z method changes; the other settings of the example are listed on the figure. On the left of each panel the projection from
above, on the right and below the side views, at true scale. **Classic 2D:** each cilium is painted in every plane its
out-of-focus light reaches, so the objects are thick blocks in the side views, and a small spot below the lower cilium
is joined to it. **2D in-focus plane** and **3D:** each point of a cilium sits in its own in-focus plane, so the objects
follow the cilia through z as thin lines, and the spot stays an object of its own. Image credit: Human Protein Atlas; image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); one channel, cropped, projections and object colours added.*

## Clean-up rules

Most cilia and flagella do not have branches. Where lines meet, these rules decide which lines belong to different
filaments and keep them apart. Apart from the copy rule, which drops out-of-focus copies, the rules never delete
anything; only the copy rule, the short-piece step (if set to *drop*) and the fork trim remove points. The rules run in the order of the table.

**The branch, crossing and parallel rules only matter in z-stacks.** In a stack, the lines found in neighbouring planes
are joined into 3D objects, and these rules say which lines may not be joined. On a single plane, every traced line is
an object of its own anyway. The kink rule (it cuts lines) and the short-piece step also work on single planes.

| # | Rule | What it does | Default | Use it for |
|---|---|---|---|---|
| 1 | Copy rule | Drops out-of-focus copies: a point is a copy if a point at least *ratio* times brighter lies beside it in another plane, within the *reach* (in line widths; in-focus and 3D only). | off; ratio 4, reach 1.5 | z-stacks whose out-of-focus image is shifted sideways (see below) |
| 2 | Kink rule | Cuts a line where it bends by at least the angle. Also cuts natural curves and loops. | off; 25° | filaments that meet end to end at a sharp angle |
| 3 | Branch rule | A line that ends on another line's side is kept apart from it (a T is two filaments). | off | long filaments such as flagella; rarely needed for sparse cilia |
| 4 | Crossing rule | Two lines traced through the same crossing are kept apart. | off | long filaments that cross, such as flagella; not for short cilia (see below) |
| 5 | Parallel rule | Two lines that run side by side are kept apart. | off | filaments lying side by side that are traced as one object |
| | Turn release | With the parallel rule: a pair joined around a turn with continuous signal stays one filament (a hairpin). | on | |
| 6 | Short pieces | A small object next to a filament is *joined* to the filament, *dropped*, or *kept* as an object of its own. | join their filament | *drop* for a cleaner mask; *keep apart* to see every piece |
| 7 | Trim forks at filament ends | Forks and blobs of short lines at each end are trimmed, within this many widths of the end (z-stacks, *2D in-focus plane* and *3D*). | 1.5 widths (0 = off) | raise it for longer forks |

**When to switch on the crossing rule:** long filaments that cross each other. Without it, two filaments that cross
become one object. **Leave it off for sparse primary cilia:** on short filaments, the line detector sometimes traces
one filament twice in the same plane, the two lines lying on top of each other. The crossing rule cannot tell these
two traces from a crossing and keeps them apart, so one cilium becomes two objects side by side, which CiliaQ then
counts as two cilia. Where cilia rarely cross, the rule harms more than it helps.

**Out-of-focus copies: when to switch on the copy rule.** In a z-stack, each filament is sharp in one plane and
blurred in the planes above and below it. In some data the defocus blur also shifts the blurred image sideways. Beside
the filament, the brightness through z then peaks in the out-of-focus plane, so *2D in-focus plane* keeps a second,
dimmer line there, running beside the filament, and lengths and counts come out too high. Two ways to avoid it:

- **Switch on the copy rule.** If thin side lines remain, raise its reach; if a copy is almost as bright as the
  filament, lower its ratio. Check that no dimmer filament close beside a bright one disappears.
- **Analyse the sharpest plane alone** as a 2D image, if your question allows it.

**When the copy rule does not remove a copy.** Next to a very bright filament, an out-of-focus copy can remain,
no matter how you set the reach and the ratio. The reason lies in how the copy rule decides. It looks at how the brightness
of each point changes from plane to plane. A typical copy is brightest in one plane, and the rule finds the brighter
filament beside it in another plane. Next to a very bright filament, however, the light of that filament reaches into
many planes. At the place of the copy, the brightness then stays high over many planes instead of peaking in one. The
copy rule leaves such points alone on purpose: a filament that runs steeply up through the stack, or a cilium that
stands upright, looks just like this, and the rule must not delete it.

What you can do:

- **Use a smaller *Subtract Background* radius,** just a little larger than the width of the filaments. It removes
  much of the out-of-focus light, and with it many of these copies. But a small radius can also make crossing
  filaments merge into one object, and dim parts of filaments can get lost. So try it first on a crop of your image
  that contains crossings, and compare with your usual radius.
- **Check whether the copy matters for your measurement.** If the copy hangs on its filament as a short side branch,
  the length that CiliaQ measures does not change, because CiliaQ measures the length along the longest path through
  the filament's skeleton (the longest of the most direct paths between two end points of the skeleton). If the copy is an object of its own and it is hort (does not follow the whole in-focus image), the minimum filament length could be fine-tuned to remove it.

**When to switch on the parallel rule:** filaments that often run side by side and are traced as one object. Check
first that sigma is not set below the derived value: with the derived sigma, filaments a few pixels apart are usually
traced apart already. **Warning:** a curled-up filament, whose turns run side by side, is split into pieces by the
parallel rule; such coils cannot be resolved reliably even by eye.

**Short pieces.** The detector sometimes cuts a bit off a cilium's tip, or traces a small piece beside a filament, as
a separate line. Each such piece becomes a tiny object next to its cilium, often too large for a size filter to remove
it without also removing short cilia. *Join their filament* (the default) makes the piece part of the cilium. The
decision is made on the complete objects, after the lines of all planes have been joined, so a line that is short in
one plane but belongs to a longer filament is not treated as a short piece.

**Fork trim.** Where a cilium's end is broad or bright, the detector often draws a small fork there, or a blob of short
lines. The fork widens the painted end and adds to the measured length. The fork trim replaces it by one straight line
into the middle of the end blob, which fitted the length of hand-traced cilia better in our tests. *Classic 2D* and
single-plane (2D) images have no fork trim. The minimum length is applied to the trimmed filament, so a filament just
above the minimum length can fall below it and be removed.

## Output and CiliaQ

The segmented channel holds one label value per filament: all voxels of the first filament have the value 1, all
voxels of the second filament the value 2, and so on. Therefore, the segmentation style *Keep intensities* does not
apply to this channel, and the report notes this. If there are more filaments than the bit depth of the output can hold
(255 in 8-bit, 65,535 in 16-bit), the whole output image is converted to the next higher bit depth. In the saved image,
the slice labels of the channel start with "segm labels ", so that CiliaQ v0.2.2 recognises it as a label channel.

- **CiliaQ v0.2.2** reads the channel in label mode: every label is one cilium, so touching and crossing filaments
  stay apart.
- **CiliaQ v0.2.1** reads it as a mask: filaments that touch are joined again, and the label values are used as
  intensities.
- **Time-lapse images:** The labels are numbered anew in every time step. In CiliaQ v0.2.2, link the cilia across time
  with **linear assignment**, not "by label ID" (which needs labels that stay the same across time steps) and not the
  classic connection (which joins touching filaments by overlap).

**Ridge detection and CiliaQ's length.** CiliaQ measures a cilium's length along its skeleton. For ridge objects, its
lengths came out somewhat longer than lengths traced by hand, by a similar amount per cilium, so short cilia are
affected the most; the order of the cilia by length was mostly kept. Ridge lines gave lengths closer to the traced ones
than the wide masks of a threshold. When you compare groups imaged and analysed with the same settings, this extra
length is similar in each group; for absolute lengths, especially of short cilia, keep it in mind.

**Ridge seeds in expansion from seeds.** The seed tool can start from ridge detection: after the seed dialog, the same
ridge detection dialog opens. In a macro, write every ridge key with `exp-` in front, e.g.
`c1-exp-ridge-width=<width> c1-exp-ridge-z=3D`. See [expansion from seeds](Expansion-from-seeds-in-CiliaQ-Preparator).

## Settings

When you choose *RIDGE DETECTION (filaments)* as the segmentation method for a channel, the Preparator asks for these
settings in a separate dialog; *Show advanced settings* opens a second one.

[![Ridge detection settings: filament width, contrast sensitivity, minimum length, z method, clean-up rules, short pieces](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_settings.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/ridge_settings.png)

| Setting | What to enter | Default |
|---|---|---|
| Expected filament width in preprocessed image (px) | The filament's width in the image after preprocessing (see above). | 2 |
| Contrast sensitivity (higher = stricter = fewer lines) | How much a ridge must stand out. Depends on the data (see above). | 8 |
| Min. filament length (px) | Just below the length of the shortest real filament, measured without its end forks. Shorter lines are removed. | 5 |
| Resolve crossings | Traces filaments through crossings instead of ending there. Used by *Classic 2D* only. Keep it on. | on |
| Z method | See *Z-stacks*. | 2D in-focus plane |
| Clean-up rules 1–7 | See *Clean-up rules*. | copy off, kink off, branch off, crossing off, parallel off, short pieces join, fork trim 1.5 widths |

**Advanced settings:** *Sigma, Upper / Lower threshold* are derived from the first dialog and from each channel's
intensities; type in your own values to fix them for a data set (if you change any of the three, all three are fixed
at the values shown). *Maximum filament length* (0 = unlimited), *Dark line*, Steger's detector switches (*Correct
position*, *Estimate width*, *Extend line*), *Z-profile smoothing* (0 = automatic) and the turn-release values of the
parallel rule are also there.

CiliaQ Preparator checks the settings before the run. If a setting cannot work, it does not start and tells you which
setting is wrong and why. Some problems can only be found in the image itself; then CiliaQ Preparator skips the image
with an error message and goes on with the next one:
- **The image is too small** for the detector (smaller than about 4 sigma in x or y).
- **The lines barely stand out from the noise.**
- **No threshold can be derived** from the channel, because at most 0.1 % of its voxels lie above the median. This
  happens in an empty channel, but also after *Subtract Background* without a pre-blur on an image with few, thin
  cilia, or after a strong median on fields with very few cilia. If the channel does contain signal, add a pre-blur,
  lower the median, or set the thresholds by hand. A higher contrast sensitivity does not help.

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
second, and so on. **ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
`channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each.

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run CiliaQ
Preparator once with the settings you want, and copy the recorded line.

| Key | Value |
|---|---|
| `ridge-width=`, `ridge-sensitivity=`, `ridge-min-length=`, `ridge-max-length=` | numbers |
| `ridge-z=` | `classic`, `in-focus` or `3D` |
| `ridge-copy-rule`, `ridge-copy-ratio=`, `ridge-copy-reach=` | switch on the copy rule; its ratio; its reach (line widths) |
| `ridge-kink-rule`, `ridge-kink-angle=` | switch on the kink rule; its angle |
| `ridge-branch-rule` | switch on the branch rule (off by default) |
| `ridge-crossing-rule` | switch on the crossing rule (off by default) |
| `ridge-short-pieces=` | `join` (default), `drop` or `apart` |
| `ridge-trim-forks=` | the fork trim in filament widths (default 1.5; 0 = off) |
| `ridge-parallel-rule`, `ridge-no-turn-release` | switch the parallel rule on; the turn release off |
| `ridge-z-smoothing=`, `ridge-turn-angle=`, `ridge-turn-tangent=`, `ridge-turn-continuity=` | advanced numbers |
| `ridge-no-crossings`, `ridge-dark`, `ridge-no-correct-position`, `ridge-no-estimate-width`, `ridge-no-extend-line` | detector switches |
| `ridge-sigma=`, `ridge-upper=`, `ridge-lower=` | override the derived values |

The following snippet shows the form of the parts of the command that concern this method; a full command contains
more keys. Replace each `<…>` with the value you found for your images. Cilia in image channel 3, with an unsegmented
copy of the channel kept for intensity measurements:
```
channels=1 c1-nr=3 c1-duplicate c1-median=<radius> c1-preblur=<radius> c1-subtract-bg=<radius> c1-method=[RIDGE DETECTION (filaments)] c1-ridge-width=<width> c1-ridge-sensitivity=<sensitivity> c1-ridge-min-length=<length> c1-ridge-no-estimate-width c1-ridge-z=in-focus
```

**Always write either `c1-duplicate` or `c1-no-duplicate`.** If a macro contains neither, CiliaQ Preparator keeps no
unsegmented copy of the channel and shows a warning. The page [Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator)
explains more about macros, e.g., how to reuse the settings of an earlier run or how to process all images in a folder.

## Known limits

We found these limits while testing v0.2.1. No setting removes them.

- **Filaments exactly above each other, less than about 2 planes apart,** give one peak in z and become one object.
- **Two filaments that overlap within one line width** in xy are traced as one line there.
- **Where three or more filaments overlap in one bright spot,** no line is traced through the spot; the filaments
  meet there as one object or end there in pieces.
- **Crossings at shallow angles (below about 30°)** are split into pieces instead of being traced through.
- **With the crossing rule on, a filament traced twice in one plane stays two objects** (see *Clean-up rules*).
- **A tight loop at the end of a filament** can be split in *2D in-focus plane*; *3D* keeps the loop whole.
- **A short piece joins the nearest object that reaches at least 2 widths beyond it,** which is not always the filament
  the piece came from.
- **In 3D, a filament that another one meets at the same depth becomes one label in two pieces.** The voxels of the
  other filament lie between the two pieces, so the label is cut. Since both pieces carry the same label value, CiliaQ
  can put them back together with its join gap (set a join gap above 0 in CiliaQ). See the figure below.
- **With the branch rule on, a broad cilium that is traced as two lines can be split** where the second line ends on
  the side of the first one. This is why the rule is off by default.
- **A curled filament** is cut into pieces by the parallel rule.
- **In *Classic 2D*, short pieces are found in xy only;** *2D in-focus plane* and *3D* also compare the planes.

[![A T of two filaments in 3D: the top bar is one label, cut in two by the stem; CiliaQ counts two cilia with join gap 0 and one with a join gap of 1 µm](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/label_pieces_3D.png)](https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/label_pieces_3D.png)

*A filament that another one meets at the same depth, in 3D (a synthetic image). **(a)** The input: a horizontal bar
and a stem that ends on its side. **(b)** The labels as CiliaQ Preparator writes them: the bar is one label on both
sides of the stem, but the stem's voxels lie between the two halves, so the bar's label is in two pieces. **(c)**
CiliaQ with a join gap of 0 analyses each piece as a cilium of its own, and the log notes that a label lies in several
pieces. **(d)** With a join gap of 1 µm, CiliaQ joins the pieces of the same label, and the bar is one cilium again.
Labels of different filaments are never joined.*

## If the result is not right

| What you see | Try |
|---|---|
| Background or cell texture traced as many small pieces | Raise the contrast sensitivity; a median filter of 2–3 (main dialog). |
| Dim cilia missing or broken into pieces | Lower the contrast sensitivity; check the width. |
| Most cilia missing on some images of a data set (many or bright cilia), but not on others | Fix the thresholds for the data set (step 9 of *Finding settings for your images*). |
| Many small side branches along the cilia | Raise the contrast sensitivity, or the width. |
| Tiny objects at the tips of cilia | Short pieces: *join their filament* (default) or *drop*. |
| Forks or blobs at the ends of cilia | The fork trim (on by default; z-stacks with *2D in-focus plane* or *3D* only): raise it for longer forks. |
| One cilium is two objects side by side (two lines on top of each other) | Switch the crossing rule off (the default). |
| Two filaments that cross are one object | Switch on the crossing rule; for crossings at different depths use 3D. |
| Two filaments side by side are one object | First use less blur; if they still form one object, switch on the parallel rule. |
| A curled filament is cut into pieces | Switch the parallel rule off. |
| A filament appears twice, shifted, in neighbouring planes | Switch on the copy rule, or analyse the sharpest plane alone as a 2D image. |
| Thin lines remain beside the filaments with the copy rule on | Raise the copy rule's reach; if they stay, lower its ratio. Check that no dimmer filament beside a bright one disappears. |
| Thin lines beside very bright filaments stay at any reach and ratio | A *Subtract Background* radius just above the filament width; check that crossings stay apart (see *Clean-up rules*). |
| Filaments in a z-stack are several planes thick | Use 2D in-focus plane. |
| A standing cilium disappears or joins its neighbour (classic) | Use 2D in-focus plane or 3D, or short pieces *keep apart*. |
| A few images of a data set take very long | Fix the thresholds for the data set (step 9 of *Finding settings for your images*): with derived thresholds, images with few or no filaments trace noise. |
| "No threshold can be derived" (the channel is refused) | Add a pre-blur before *Subtract Background*, or set the thresholds under *Show advanced settings*. |
| Nothing is traced, without any preprocessing | Use a median filter and a pre-blur: without them, single bright pixels set the signal range and the thresholds come out too high. |

**Reference:** Steger C (1998). An unbiased detector of curvilinear structures. *IEEE Transactions on Pattern Analysis
and Machine Intelligence* 20(2), 113–125. [doi:10.1109/34.659930](https://doi.org/10.1109/34.659930)

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
