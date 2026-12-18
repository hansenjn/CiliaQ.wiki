*SPOT DETECTION (LoG/DoG)* finds **small round structures**, such as basal bodies or centrioles, and marks each with **one voxel at
its centre**. It does not outline the structure: the result is a list of positions, one per spot. So:

- each centriole / basal body becomes exactly one point, even when it is bright and blurred over several planes;
- two centrioles close together stay two points, as long as each forms its own bright peak, i.e. as long as they are far enough apart to look like two separate spots in the image.

**Use it for basal bodies, centrioles, and other spot-like structures** whose position you need, not their size or shape. To also outline them, use the spots as seeds for [expansion from seeds](Expansion-from-seeds-in-CiliaQ-Preparator). A normal
threshold outlines a basal body as a blob, and blobs of neighbouring basal bodies easily touch and merge. For
filaments such as cilia and flagella, use [ridge detection](Ridge-detection-in-CiliaQ-Preparator) instead: spot
detection would put a row of spots along them.

**Metaphorical explanation:** as on the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator), think of the
image as a landscape where brightness is height. Spot detection looks for **hilltops of a given size**. First it looks
at the landscape through a filter tuned to that size: a basal body becomes one round hill, while the tiny bumps of
noise blur away and broad, flat areas level out. Then every hilltop that rises at least a set height (the *minimum
spot contrast*) above the land right around it is kept, and its summit is marked.

**Requirements:** None. The method is part of CiliaQ Preparator since v0.2.1.

## How it works in CiliaQ Preparator

1. **Filter.** The channel is filtered with a *difference of Gaussians* (DoG): the image blurred a little minus the
   image blurred more. This makes round blobs of about the expected diameter bright and suppresses both finer noise
   and larger structures. It approximates the *Laplacian of Gaussian* (LoG), a standard spot ("blob") detector
   (Lindeberg, 1998). The filter is run at a few sizes around the expected diameter. In z-stacks it is 3D and uses the
   voxel size.
2. **Find the peaks.** In every plane, each peak of the filtered image is a candidate spot. It is kept if it stands out
   from the background right next to it by at least the **minimum spot contrast**, and if the channel there is at
   least the **minimum spot intensity**.
3. **Join through z.** A basal body is usually seen in several neighbouring planes, sharpest in one of them, so step 2
   finds it once in each of these planes. Spots that lie within one expected diameter of each other in xy are joined
   into one spot **if they belong to the same peak of brightness through z**. The joined spot is placed in the plane
   where the filter responds most, usually the sharpest plane. In this way, the faint, out-of-focus parts of a bright
   basal body above and below its sharpest plane are joined to it. Two basal bodies at the same xy position that each
   have their own peak of brightness in z, e.g., of two cells above each other in a thick sample, stay two spots.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_stacked.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_stacked.png"
       alt="Two basal bodies, each appearing twice at the same xy position, 14 planes apart: all four are found"></a>
</p>

<p align="center"><em>
Two basal bodies on top of each other are two spots. To show this, a 200 × 100 px crop with two basal bodies is
followed in z by the same 14 planes again: each basal body appears twice at the same xy position, 14 planes (9.8 µm)
apart.
<b>Left, the raw channel:</b> seen from above (xy, maximum projection), the two copies of each basal body lie exactly
on top of each other. Only the side views (yz on the right, xz below; z stretched 5 times) show them apart.
<b>Right, spot detection:</b> all four are found (rings). In the side views each copy has its own ring, because each
has its own peak of brightness through z.
Median 1, pre-blur 5, background 15; diameter 8, minimum spot contrast 300. Basal bodies in ASC52telo cells,
immunofluorescence, 0.07 µm per pixel, 0.70 µm between planes. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; basal body channel only, cropped, the planes
repeated, projections and rings added.
</em></p>

**The other figures** below show one stack twice: the whole field on top (maximum projection), an inset with side views
below. A crosshair marks each detected spot; the output itself holds a single voxel per spot. The colours only tell
neighbouring spots apart. Where a result is drawn over the image *after preprocessing*, that is the image spot
detection works on, after the median filter, the blur and the background subtraction of the main dialog. The grey
levels of each view are stretched so that the background is visible.

## Getting started with your images

Three settings decide the result: **the expected diameter**, **the blur before background removal** (main dialog)
and **the minimum spot contrast**. To find them from your own images:

1. **Measure the diameter of a typical basal body, in pixels.** Open an image in Fiji, go to the plane where a basal
   body is sharpest, zoom in, draw a straight line across it (*Straight line* tool) and read its length in the status
   bar. Measure the bright core, about where the brightness has dropped to half, not the faint halo. In the figures
   on this page the basal bodies are about 8 px across (measured on all 34: most between 6 and 12 px). Enter this as
   the *Expected object diameter*.
2. **Set the preprocessing in the main dialog:** Use a median filter, a blur before background removal (*pre-blur*) and
   *Subtract Background*. In our test, median 1, pre-blur 5 and *Subtract Background* with radius 15 worked for basal bodies about 8 px across, at a pixel size of 0.07 µm. The radii scale roughly with the size of your basal bodies in pixels: if they are much smaller (e.g., because your pixel size is larger), the blur should probably be smaller too. We tested only basal bodies of about 8 px.
3. **Estimate the minimum spot contrast.** Find the dimmest basal body you still want to count, in its sharpest plane
   of the original image (as it opens in Fiji, without preprocessing).
   Draw a small circle (*Oval* tool, about 3 px across) on its centre and measure the mean (*Analyze › Measure*); move
   the circle next to it, onto background, and measure again. The difference is how far this basal body rises above
   its background. **Start with about one tenth of it.** In the example image on this page, the dimmest basal body rises about 2,100 above the
   background, so about 200; both 150 and 300 found exactly the 34 basal bodies of the field. Then check that the
   brightest basal bodies have only one spot each (see *Things to watch*); if not, raise the contrast.
4. **Run two or three typical images** and look at the result in Fiji. A single voxel is hard to see: duplicate the
   segmented channel, enlarge the spots with *Process › Filters › Maximum 3D…* (x and y radius 3, z radius 1) and
   overlay them on the raw channel (*Image › Color › Merge Channels…*). Check: does every basal body have exactly one
   spot? Are there spots in the background? Check the side views too (*Image › Stacks › Orthogonal Views*).
5. **Change one setting at a time** if needed (see below), then run all images of the experiment with the same
   settings, e.g. with a [macro](Macros-in-CiliaQ-Preparator).

**What each setting means, in short:**

- **Expected diameter:** the *size of the hills* the filter looks for. About right is enough.
- **Pre-blur** (main dialog): the *noise smoother*. It melts the grainy bright pixels inside a basal body into one
  peak, so that each basal body gives one spot, not several.
- **Minimum spot contrast:** *how far a spot must rise above its surroundings* to count. It sets which basal bodies
  are found: too low and noise counts too, too high and the dim basal bodies are missed. The most important setting.
- **Minimum spot intensity:** a second, rarely needed floor on the brightness itself. Leave it on *auto*.
- **Diameter variation** and **scale ratio:** fine details of the filter. Leave them.

### The minimum spot contrast: which spots count

The contrast is given in **pixel intensities** of the channel after preprocessing, not in percent. The right value
therefore depends on how bright your images are, which is why step 3 above measures it on your own image. Step 3
measures on the original image, because that is the image you see in Fiji. After preprocessing, the basal bodies
rise less far above the background (in the stack of the figures, about a third as far), and the factor of one tenth
already allows for that.

- Too low: extra spots in the background and next to basal bodies.
- Too high: the dim basal bodies are missed. A basal body is never "half found": it has a spot or not.
- **Start at about a tenth of the rise of the dimmest basal body above its background** (measured on the original
  image, as in step 3), check, and change in steps
  of about a factor of 2.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_contrast.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_contrast.png"
       alt="Minimum spot contrast 75, 150, 600 and 1200: extra spots, all basal bodies, the brighter ones, the brightest"></a>
</p>

<p align="center"><em>
Changing only the minimum spot contrast; diameter 8, median 1, pre-blur 5, background 15 in all panels. The second
column shows the image after preprocessing: the dim basal bodies are faint there too.
<b>Contrast 75 (too low):</b> 56 spots: the 34 basal bodies plus 22 small, dim spots, about half as wide as a basal
body, some right next to a basal body (inset, upper left).
<b>Contrast 150:</b> 34 spots, one on each basal body of the field. Contrast 300 (not shown) found the same 34.
<b>Contrast 600 (the default; too high here):</b> 25 spots: the 9 dimmest basal bodies are missed, such as the dim one
next to the bright pair at the upper left of the inset.
<b>Contrast 1200:</b> 11 spots, only the brightest basal bodies.
Basal bodies in ASC52telo cells, immunofluorescence, 2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between
planes. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; basal body channel only, projections and
crosshairs added.
</em></p>

### The pre-blur: one peak per basal body

The blur before background removal (main dialog, *pre-blur*) matters as much as the contrast. A basal body in the raw
image is not a smooth hill but a grainy patch: many bright pixels with dimmer ones in between. Without enough blur,
each bright grain is its own little peak, and each becomes a spot.

- Too little: several spots on each basal body.
- Too much: dim basal bodies are smoothed into the background and lost.
- **For basal bodies about 8 px across, pre-blur 5 worked in our test**. For smaller or larger basal bodies (in pixels), test a smaller or larger pre-blur.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_preblur.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_preblur.png"
       alt="Pre-blur 2, 5 and 8 before background removal: hundreds of spots, one per basal body, fewer basal bodies"></a>
</p>

<p align="center"><em>
Changing only the blur before background removal; minimum spot contrast 150, diameter 8, median 1, background 15 in
all panels. Each result is drawn over its own preprocessed image.
<b>Pre-blur 2 (too little):</b> 312 spots: most basal bodies get a cluster of crosshairs, and faint structures in the
background get spots too.
<b>Pre-blur 5:</b> 34 spots, one per basal body.
<b>Pre-blur 8 (too much):</b> 28 spots: the dimmest basal bodies are lost (in the inset, 4 instead of 5).
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### The expected diameter: about right is enough

The diameter tells the filter which size of hill to look for. In the same field (contrast 300), diameters of 6, 8, 12
and 16 px all found 33–34 spots. A diameter of 4, half the size of these basal bodies, found 28: the filter then
looks for spots smaller than the basal bodies and responds less to them. If one basal body gets two spots side by side,
the diameter is too small.

## Settings

When you choose *SPOT DETECTION (LoG/DoG)* as the segmentation method for a channel, the Preparator asks for these
settings in a separate dialog:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_settings.png"><img width="520" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/spot_settings.png"
       alt="Spot detection settings: expected diameter, variation, minimum spot contrast"></a>
</p>

| Setting | What to enter | Default |
|---|---|---|
| Expected object diameter (pixels) | The diameter of a typical spot, measured in your image (see above). Basal bodies at 0.07 µm per pixel: about 8. | 5 |
| Diameter variation (pixels) | How much the diameter varies. The filter is run at sizes from diameter − 2 × variation to diameter + 2 × variation. | 1 |
| Minimum spot contrast | How far a spot must rise above the background right next to it, in pixel intensities of the channel after preprocessing. Higher = fewer spots. | 600 |
| Auto minimum spot intensity | On: a spot must also be at least as bright as the 10th percentile of the channel's non-zero voxels, i.e. brighter than the dimmest tenth of them. In a time-lapse, this value comes from all time steps together, unless *Threshold every time step independently* is ticked in the main dialog: then each time step gets its own. | on |
| override (used only if auto is off) | The minimum spot intensity, in pixel intensities. | 0 |
| Scale ratio | The ratio of the two blurs of the difference of Gaussians; 1.6 approximates the Laplacian of Gaussian. Leave it. | 1.6 |

CiliaQ Preparator checks the settings before the run. If a setting cannot work, it does not start and tells you which
setting is wrong and why. This happens for a diameter of 0 or less, a negative variation or contrast, a scale ratio of
1 or less, and a minimum spot intensity override that is not a number.

## Things to watch

- **The contrast depends on the bit depth.** 8-bit images have values from 0 to 255 only and need a far lower contrast
  than 16-bit images (0–65,535). 32-bit images, e.g. after *Divide by Background*, are in their own units, e.g. ratios
  around 1. Therefore, measure the contrast on your own images (step 3 above). CiliaQ Preparator shows a note in the
  progress window and in the report in two cases. First, when the contrast is as large as the whole intensity range of
  the channel after preprocessing or larger: then no spot can rise that far, and nothing is found. Second, when a
  16-bit channel has intensities above 4,095 but the contrast is below 100: then background noise may be detected as
  spots.
- **Set the voxel size** (*Image › Properties…*) before running on a z-stack. The 3D filter uses it to know how far
  apart the planes are. A stack without one is filtered as if its voxels were cubes, and the report says so.
- **Prefer *Subtract Background* to *Divide by Background*.** On an image whose background is exactly 0 in places
  (cropped, masked or stitched images), the division spikes along the edge of that area, and false spots are found
  there. Where the background is 0, the division also produces voxels that are not a number (NaN) or infinite. The
  filter would spread such voxels into false spots. Therefore, CiliaQ Preparator does not process an image whose spot
  channel contains such voxels, and the error message says how many there are. The same applies to spot seeds in
  *Expansion from seeds*.
- **Look at the side views as well**, not only from above: two spots that look like one in xy can be at different
  heights (see the first figure).
- **Very bright basal bodies can get extra spots around them.** Out of focus, their light forms a faint ring in the
  planes far from their sharpest plane, and spot detection finds spots on that ring. In another ICC IF image,
  contrast 150 gave one very bright basal body six spots (five of them on the ring, in the lowest planes); contrast
  600 gave it one. Check the brightest basal bodies in the side views and raise the contrast if they have extra spots.
  A figure is on the [expansion from seeds page](Expansion-from-seeds-in-CiliaQ-Preparator).

## Output and CiliaQ

The segmented channel holds **one voxel per spot**, set to the highest intensity of the bit depth (e.g., 65,535 in a
16-bit image). CiliaQ needs only the centre of a basal body, not its extent. Therefore, the segmentation style *Keep
intensities* (main dialog) does not apply to this channel, and the report notes this. The other channels of the image
are not affected. In the saved image, the slice labels of the channel start with "segm ", so that CiliaQ v0.2.2
recognises the channel as segmented.

In CiliaQ, use the channel as a *segmented* basal body channel. With **CiliaQ v0.2.2**, set the **minimum basal body
size to 1 voxel**. CiliaQ v0.2.1 has no separate minimum size for basal bodies and uses the minimum cilium size
instead, so it removes all one-voxel spots unless the minimum cilium size is 1.

**Basal body intensities:** Since every spot is one voxel at the highest intensity, CiliaQ's basal body intensity
columns all show this one value, which tells nothing about the basal body. CiliaQ v0.2.2 warns about this in its log
(the channel "holds a single non-zero value"). To measure the intensities of the basal bodies, keep an unsegmented
copy of the channel (*Include also an unsegmented copy of the channel* in the main dialog; in a macro
`c<n>-duplicate`) and select this copy as channel A or B in CiliaQ.

The report (`_CQP.txt`) lists:
- the filter sizes searched;
- the minimum spot intensity used. In a time-lapse where all time steps share one value, the report marks it with
  "all time steps"; otherwise it gives the value of the first time step;
- the number of spots before and after joining through z, for the first time step;
- the number of spots of all time steps together;
- the number of spots rejected because they were below the minimum spot intensity.

If no spot is found, the progress window says so.

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
second, and so on. **ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
`channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each.

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run CiliaQ
Preparator once with the settings you want, and copy the recorded line.

The keys of this method: `spot-diameter=` (expected diameter), `spot-variation=` (diameter variation),
`spot-contrast=` (minimum spot contrast), `spot-ratio=` (scale ratio) and `spot-min-intensity=` (`auto`, the default,
or a value). The following snippet shows only the parts of the command that concern this method; a full command
contains more keys.

Basal bodies in image channel 4, with the settings of the figures and an unsegmented copy of the channel kept for
intensity measurements:
```
channels=1 c1-nr=4 c1-duplicate c1-median=1 c1-preblur=5 c1-subtract-bg=15 c1-method=[SPOT DETECTION (LoG/DoG)] c1-spot-diameter=8 c1-spot-variation=1 c1-spot-contrast=150
```

**Always write either `c1-duplicate` or `c1-no-duplicate`.** If a macro contains neither, CiliaQ Preparator keeps no
unsegmented copy of the channel (as macros written for earlier versions expect) and shows a warning. The page
[Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator) explains more about macros, e.g., how to reuse the
settings of an earlier run or how to process all images in a folder.

## If the result is not right

| What you see | Try |
|---|---|
| Several spots on each basal body | Raise the **pre-blur** (main dialog); check that the diameter is not too small. |
| A ring of spots around a very bright basal body, in planes far from its focus | Raise the **minimum spot contrast** until it has one spot. |
| Spots in the background or next to basal bodies | Raise the **minimum spot contrast** by about a factor of 2. |
| Dim basal bodies have no spot | Lower the **minimum spot contrast** by about a factor of 2; check that the pre-blur is not too strong. |
| One basal body gets two spots side by side | The diameter is too small: raise it. |
| Two basal bodies at the same xy position but at different heights give only one spot | Check that the voxel size is set (*Image › Properties…*). The two basal bodies stay separate only if each has its own peak of brightness through z; if they blur into one peak, they give one spot. |
| False spots along the edge of a zero background | Use *Subtract Background* instead of *Divide by Background*. |
| No basal bodies in the CiliaQ results | In CiliaQ v0.2.2, set the minimum basal body size to 1 voxel. CiliaQ v0.2.1 removes spots smaller than the minimum cilium size. |
| A cilium gets a row of spots | Use [ridge detection](Ridge-detection-in-CiliaQ-Preparator) for filaments. |

**Reference:** Lindeberg T (1998). Feature detection with automatic scale selection. *International Journal of
Computer Vision* 30, 79–116. [doi:10.1023/A:1008045108935](https://doi.org/10.1023/A:1008045108935)

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
