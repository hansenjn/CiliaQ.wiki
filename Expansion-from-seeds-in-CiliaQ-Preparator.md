*EXPANSION from seeds (labels)* **separates objects that touch**. A threshold decides which voxels belong to objects
(the *object extent*). Seeds, one per object, then grow through that extent at the same time; where two growing
objects meet, the border between them is drawn. So:

- **two touching objects become two objects**, each with its own label value;
- **every object keeps the full width of the threshold**, unlike the thin line of ridge detection or the single voxel
  of spot detection;
- **parts of the extent that no seed reaches are dropped**, like the specks of a low threshold in
  [hysteresis thresholding](Hysteresis-threshold-in-CiliaQ-Preparator).

**Use it when objects of one kind touch** and must be counted and measured separately, e.g. two spots that touch,
such as the two centrioles at the base of a cilium, or a cilium and a small spot lying against it. CiliaQ v0.2.2 reads the result as labels, so the objects stay
apart there too.

**Not for objects that cross:** where two filaments cross, the growth cannot tell which voxels belong to which, so
crossing objects are left as one object on purpose. For separate filaments at crossings, use
[ridge detection](Ridge-detection-in-CiliaQ-Preparator) directly, with its crossing rule on.

**Metaphorical explanation:** as on the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator), think of the
image as a landscape where brightness is height. The threshold is a water level: the land above it forms islands.
The seeds are flags, one planted on each object. From every flag, the land around it is claimed, step by step and at
the same speed in all directions. Where the claims of two flags meet, a border is drawn. An island with two flags is
shared between them; an island without a flag is left out.

**Requirements:** None. The method is part of CiliaQ Preparator since v0.2.1.

**Correcting by hand:** The output is a label image, i.e., each object is stored as its own number instead of its
intensities. [CiliaQ Editor](https://github.com/hansenjn/CiliaQ_Editor) (v0.0.4) cannot edit label images: it needs a
segmented channel whose intensities match those of the unsegmented copy, and it refuses other channels.

## How it works in CiliaQ Preparator

1. **Object extent.** All voxels of the preprocessed image at or above the *threshold for the object extent* can
   belong to an object. The threshold is determined by an [automatic method](Intensity-thresholds-in-CiliaQ-Preparator) or given as a custom value. The stack
   handling and *Threshold every time step independently* of the main dialog apply to the expansion method as for any other threshold method,
   except that a separate threshold for each slice is not possible since the objects are expanded in all three dimensions (CiliaQ
   Preparator then uses the stack histogram).
   Voxels above the threshold that touch each other, also across planes, form one object.
2. **Seeds,** from one of three sources:
   - *Ridge detection - filaments (recommended for cilia)*: for cilia and flagella. Each filament found by
     [ridge detection](Ridge-detection-in-CiliaQ-Preparator) is a seed.
   - *Spot detection - punctate (LoG/DoG)*: for basal bodies and other spots. Each spot found by
     [spot detection](Spot-detection-in-CiliaQ-Preparator) is a seed.
   - *High intensity cores (hysteresis-style)*: the voxels above a second, higher threshold, as in hysteresis thresholding; each core is
     a seed.
3. **Growth.** All seeds grow at the same time, one layer of voxels per step, through the extent only (never across
   background). A voxel goes to the seed that reaches it first, i.e. the nearest seed within the object. Parts of the
   extent that no seed reaches are dropped; the report gives their number and size.
4. **Guard.** A split that would leave an object smaller than the *minimum object size after splitting* is undone,
   and the object stays whole. This keeps crossing and tangled objects in one piece instead of cutting them into
   slivers.

**The figures** show one stack twice: the whole field on top (maximum projection), an inset with side views below.
Each colour marks one separate object, as CiliaQ counts them; the colours carry no other meaning. Crosshairs mark the
seeds of spot detection. Each result is drawn over the image *after preprocessing*, the one the method works on. The
grey levels of each view are stretched so that the background is visible.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_cilia.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_cilia.png"
       alt="Threshold alone: cilia and over a hundred specks; ridge seeds: one line per cilium and a few dots; expansion: each cilium at the width of the threshold, specks gone"></a>
</p>

<p align="center"><em>
Cilia: the threshold sets the width, the ridge seeds pick the objects.
<b>Threshold alone (Triangle):</b> the cilia at full width, plus specks all over the field (152 objects).
<b>Ridge seeds:</b> one line per cilium (12), plus 4 short traces of round dots (16). The many small specks get none:
they are no ridge, or their trace is shorter than the minimum length.
<b>Expansion from ridge seeds:</b> 16 objects. Each cilium has the width of the threshold; the specks without a seed
are gone. The 4 dots with a seed stay as small objects, among them the small spot below the bright cilium in the
inset (bottom).
Median 1, pre-blur 3, background 15; ridge width 12, sensitivity 36, minimum length 10. Cilia in ASC52telo cells, immunofluorescence,
2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between planes. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, projections and object colours added.
</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_bb_pair.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_bb_pair.png"
       alt="Two centrioles close together: one object with the threshold alone, two seeds, two objects after expansion"></a>
</p>

<p align="center"><em>
Two spots that touch become two objects. The spot in the inset is the two centrioles at the base of a cilium, 0.9 µm
apart: the mother centriole, which forms the basal body, and the daughter centriole beside it.
<b>Threshold alone (Triangle):</b> the spot is one object (8 objects in the field).
<b>Spot seeds (contrast 600):</b> each centriole has its own peak of brightness and gets its own seed (9 seeds in the
field).
<b>Expansion from spot seeds:</b> the spot is split into two objects along the line between its peaks. Three small
objects of the threshold had no seed and are dropped (9 objects).
Whether you want this split depends on the question: to measure the two centrioles separately, yes; to count basal
bodies, only the mother centriole is one, so the daughter is an extra spot.
Median 1, pre-blur 5, background 15; spot diameter 8. Basal bodies in hTERT-RPE1 cells (serum starved),
immunofluorescence, 2048 × 2048 px, 12 planes, 0.07 µm per pixel, 0.70 µm between planes. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000166938-DIS3L/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/41805/2232_B10_36_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; basal body channel only, projections,
crosshairs and object colours added.
</em></p>

## Getting started with your images

Three decisions: **the seed source**, **the seed settings** and **the threshold for the object extent**.

1. **Choose the seed source by the shape of your objects.** Cilia and flagella: *Ridge detection*. Basal bodies and
   other spots: *Spot detection*. Never use spot seeds on cilia: spot detection may report a line of spots on a cilium,
   and, in turn, the cilium may be cut into pieces.
2. **Set the seeds as you would set the method itself.** Ridge seeds: the ridge detection dialog opens next, with all
   its settings; find them as on the [ridge detection page](Ridge-detection-in-CiliaQ-Preparator). Spot seeds: measure
   the diameter of a basal body and set the contrast as on the
   [spot detection page](Spot-detection-in-CiliaQ-Preparator). **Each object must get exactly one seed.** An object
   without a seed is dropped from the result, and an object with two seeds is split into two objects.
3. **Choose an inclusive threshold for the object extent,** as for the low threshold of hysteresis thresholding: it
   sets how wide the objects are. *Triangle* (the default) is a good start; a stricter method gives narrower objects.
   In the cilia field of the first figure, Triangle kept every traced cilium whole. Huang, Li and Mean gave much wider
   objects; Otsu was too strict and left out parts of the dim cilia.
4. **Leave the minimum object size after splitting at 200 voxels** to start. The objects separated in the figures had
   710 to 11,000 voxels; a split that would leave a smaller piece is undone. In the figure above, 50, 200 and 800 voxels
   gave the same cilia; only 800 undid the split of the small spot below the bright cilium. How many voxels an object
   has depends strongly on the voxel size (in the figures: 0.07 µm per pixel, 0.70 µm between planes), so check the
   sizes of your objects and adjust the value if your voxels are much smaller or larger.
5. **Run two or three typical images** and look at the result in Fiji (*Image › Stacks › Orthogonal Views* for the
   side views). Check: are touching objects two colours? Is no single object cut into pieces? Look at the brightest
   objects in particular (see the figure below).
6. **Change one setting at a time** if needed, then run all images of the experiment with the same settings, e.g. with
   a [macro](Macros-in-CiliaQ-Preparator).

**What each setting means, in short:**

- **Seed source:** *what marks one object*.
- **Seed settings** (the ridge dialog, or the spot diameter and contrast, or the core threshold): *which objects get a
  seed*.
- **Threshold for the object extent:** *how far each object reaches*, i.e. its width.
- **Minimum object size after splitting:** *the safety catch*: a split that would leave a tiny piece is undone.

### The seed contrast for very bright basal bodies

A very bright basal body is also visible out of focus: in planes far from its sharpest plane, its light forms a faint
ring around it. With a low seed contrast, spot detection finds spots on that ring, and expansion cuts the basal body
into pieces. **Raise the seed contrast until the brightest basal bodies get one seed each**, and check the side views.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_bb_halo.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_bb_halo.png"
       alt="Contrast 150: a ring of seeds around a bright basal body, which is cut into six; contrast 600: one seed, one object"></a>
</p>

<p align="center"><em>
A very bright basal body (inset), same image as above.
<b>Seeds, contrast 150 (too low for this image):</b> 35 seeds. The basal body in the inset gets six: one in its sharpest
plane and five around it in the lowest planes, where its out-of-focus light forms a ring (see the side views). Other
bright basal bodies of the field get several seeds too.
<b>Expansion, contrast 150:</b> the basal body is cut into six objects (14 objects in the field).
<b>Seeds, contrast 600 (the default):</b> one seed per basal body (9).
<b>Expansion, contrast 600:</b> the basal body is one object; the touching pair of the figure above is still split
(also at contrast 1200).
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

## Settings

When you choose *EXPANSION from seeds (labels)* as the segmentation method for a channel, the Preparator asks for
these settings in a separate dialog:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_settings.png"><img width="520" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/expansion_settings.png"
       alt="Expansion from seeds settings: threshold for the object extent, seed source, minimum object size after splitting"></a>
</p>

| Setting | What to enter | Default |
|---|---|---|
| Seed source | *Ridge detection* for filaments, *Spot detection* for spots, *High intensity cores* when neither fits. **The seed source must match the shape** (see above). | Ridge detection |
| Threshold for the object extent | The method that decides which voxels belong to objects; *Custom value* uses the number below. | Triangle |
| value (used only if custom value is chosen) | The threshold, if *Custom value* is chosen, in intensities of the preprocessed image. | 0 |
| Minimum object size after splitting (voxels) | A split that would leave anything smaller is undone. Too small: spurious splits stay; too large: real ones are undone. 0 switches the guard off (with a warning): crossing objects are then split. | 200 |
| Core threshold for high-intensity seeds | High intensity cores only: the method for the seed threshold. | Otsu |
| Manual core threshold (if custom value is chosen) | High intensity cores only: the value, if *Custom value* is chosen. | 0 |
| Diameter of spots to seed from (px) | Spot seeds only: as the expected diameter in [spot detection](Spot-detection-in-CiliaQ-Preparator). | 5 |
| Minimum contrast for spot seeds (intensity) | Spot seeds only: as the minimum spot contrast in spot detection, in pixel intensities of the channel after preprocessing. Higher = fewer seeds. | 600 |

For all other spot detection settings, the spot seeds use the defaults of spot detection (diameter variation 1,
automatic minimum spot intensity, scale ratio 1.6). In a time-lapse, the automatic minimum spot intensity is
determined from all time steps together, and the report lists it. If *Threshold every time step independently* is
ticked in the main dialog, each time step gets its own value instead. As in spot detection, the progress window and
the report show a note (once per channel) when the contrast does not fit the intensity range of the channel, or when
a z-stack has no voxel size.

**Ridge seeds use the full ridge detection settings.** With ridge seeds, the ridge detection dialog opens after this
one. It contains all settings of ridge detection (filament width, contrast sensitivity, z method, clean-up rules,
short pieces and the advanced settings), as described on the
[ridge detection page](Ridge-detection-in-CiliaQ-Preparator). If you choose *Dark line* there (for filaments that are
darker than their surroundings), both the object extent and the seeds are determined in an inverted copy of the
channel. A custom value for the object extent still refers to the original intensities: the voxels below this value
belong to objects.

CiliaQ Preparator checks the settings before the run. If a setting cannot work, e.g., a custom threshold that is not a
number, it does not start and tells you which setting is wrong and why.

## Things to watch

- **Keep the crossing rule and the branch rule of the ridge seeds off for cilia** (the default). Ridge detection
  sometimes traces a broad cilium as two lines side by side. With the crossing rule on, such a cilium gets two seeds
  and is cut lengthwise into two objects (see the ridge detection page). With the branch rule on, the same can happen.
- **One seed per object:** Check the brightest and the dimmest objects in your images. Bright spots can get extra
  seeds from their out-of-focus light (see the figure above), and dim objects that get no seed are dropped.
- **High intensity cores** split every object that has two bright cores, whatever its shape. Therefore, prefer ridge
  or spot seeds where they fit your objects. In the cilia field of the first figure, high intensity cores cut cilia
  into pieces 7 times, with every combination of thresholds we tried, while ridge seeds cut none.
- **If the object extent contains every voxel,** the objects grow over the whole image. This can happen when the
  automatic threshold for the object extent is so low that every voxel passes it, e.g., the method Li on the full
  16-bit histogram of a channel whose background is exactly 0. In this case, the progress window and the report show a
  note that names the affected time steps. To avoid this, choose another method for the object extent or switch off
  the 16-bit histogram option. If the background of your image is exactly 0, you can also use the segmentation style
  *Set intensities above thresholds to max unless 0 after preprocessing*, which keeps all zero voxels out of the
  object extent.
- **A custom value of 0** for the object extent (or for the high intensity cores) lets every voxel pass, and the
  progress window shows a warning. A plane or time step without any signal (the same value everywhere) stays empty,
  and a note says so.
- **For large objects, choose the *Subtract Background* radius larger than the objects.** Spot seeds can also mark
  larger round objects, such as nuclei. If the radius is smaller than such an object, the background subtraction
  carves into it: the object takes odd shapes, and it can get two seeds and be split in two. In a test with nuclei, a
  radius below the nucleus size gave cross-shaped objects and split some nuclei; a radius above it, with a lighter
  pre-blur, gave one oval object per nucleus.
- **Use CiliaQ v0.2.2 to analyse the output.** CiliaQ v0.2.1 cannot read label images: it reads the channel as a mask,
  so touching objects are joined again.

## Output and CiliaQ

The segmented channel holds one label value per object: all voxels of the first object have the value 1, all voxels
of the second object the value 2, and so on. Therefore, the segmentation style *Keep intensities* does not apply to
this channel, and the report notes this. The other channels of the image are not affected. If there are more objects
than the bit depth of the output can hold (255 in 8-bit, 65,535 in 16-bit), the whole output image is converted to the
next higher bit depth, and all values are kept. In the saved image, the slice labels of the channel start with "segm
labels ", so that CiliaQ v0.2.2 recognises the channel as a label channel.

- **CiliaQ v0.2.2** reads the channel in label mode: every label value is one object, so touching objects stay apart.
  With ridge seeds, one label can consist of several pieces, if a dim stretch of the filament lies below the threshold
  for the object extent. CiliaQ then counts these pieces as separate objects, unless you set *Join pieces closer than*
  in CiliaQ to at least the size of the gap.
- **Time-lapse images:** The labels are numbered anew in every time step, so the same object can have a different
  label value in each time step. In CiliaQ v0.2.2, link the objects across time with **linear assignment**. Do not
  link them "by label ID": this needs labels that stay the same across time steps (e.g., from a tracking tool), and
  CiliaQ warns if you choose it for such an image. Do not use the classic connection either: it links objects by
  overlap, so two touching objects become one object for the whole time-lapse as soon as their border moves by a
  pixel.
- **CiliaQ v0.2.1** reads the channel as a mask: touching objects are joined again, and the label values are used as
  intensities.

The report (`_CQP.txt`) lists for each time step:
- the thresholds used;
- the number of seeds;
- the number of objects before splitting;
- the number of splits, and the number of splits that were undone because a piece would have been smaller than the
  minimum object size after splitting;
- the number of objects in the label image;
- the number of objects that were dropped because they contained no seed.

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
second, and so on. **ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
`channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each.

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run CiliaQ
Preparator once with the settings you want, and copy the recorded line.

| Key | Value |
|---|---|
| `exp-seeds=` | `[Ridge detection - filaments (recommended for cilia)]`, `[High intensity cores (hysteresis-style)]` or `[Spot detection - punctate (LoG/DoG)]` |
| `exp-low=`, `exp-low-thr=` | threshold for the object extent; its value for `[Custom value]` |
| `exp-min-piece=` | minimum object size after splitting (voxels) |
| `exp-seed-alg=`, `exp-seed-thr=` | high intensity cores: core threshold method; its value |
| `exp-spot-diameter=`, `exp-spot-contrast=` | spot seeds: diameter (px); minimum contrast (pixel intensities) |
| `exp-ridge-…` | ridge seeds: **every ridge detection key with `exp-` in front**, e.g. `exp-ridge-width=12 exp-ridge-z=3D` |

The following snippets show only the parts of the command that concern this method; a full command contains more keys.

Cilia in image channel 3, ridge seeds, the settings of the first figure, with an unsegmented copy of the channel:
```
channels=1 c1-nr=3 c1-duplicate c1-median=1 c1-preblur=3 c1-subtract-bg=15 c1-method=[EXPANSION from seeds (labels)] c1-exp-seeds=[Ridge detection - filaments (recommended for cilia)] c1-exp-low=[Triangle] c1-exp-min-piece=200 c1-exp-ridge-width=12 c1-exp-ridge-sensitivity=36 c1-exp-ridge-min-length=10 c1-exp-ridge-no-estimate-width c1-exp-ridge-z=in-focus
```

Basal bodies in image channel 4, spot seeds, the settings of the second figure:
```
channels=1 c1-nr=4 c1-duplicate c1-median=1 c1-preblur=5 c1-subtract-bg=15 c1-method=[EXPANSION from seeds (labels)] c1-exp-seeds=[Spot detection - punctate (LoG/DoG)] c1-exp-low=[Triangle] c1-exp-spot-diameter=8 c1-exp-spot-contrast=600 c1-exp-min-piece=200
```

**Always write either `c1-duplicate` or `c1-no-duplicate`.** If a macro contains neither, CiliaQ Preparator keeps no
unsegmented copy of the channel (as macros written for earlier versions expect) and shows a warning. The page
[Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator) explains more about macros, e.g., how to reuse the
settings of an earlier run or how to process all images in a folder.

## If the result is not right

| What you see | Try |
|---|---|
| Touching objects stay one object | Check that each has its own seed (seed settings); lower the minimum object size after splitting. |
| A bright basal body is cut into pieces | Raise the seed contrast until it gets one seed; check the side views. |
| A cilium is cut into pieces | Use ridge seeds, not spot seeds or high intensity cores. If a cilium is cut lengthwise into two objects, switch off the crossing rule and the branch rule of the ridge seeds. |
| Parts of dim cilia are missing, objects are thin | The threshold for the object extent is too strict (e.g. Otsu): use Triangle. |
| Objects are cut into small slivers | Raise the minimum object size after splitting. |
| Objects are missing | Each object needs a seed: lower the seed contrast, the ridge contrast sensitivity or the core threshold. |
| Objects are too wide or too thin | Change the threshold for the object extent. |
| Crossing objects stay one object | This is intended: expansion from seeds leaves crossings whole. To separate filaments at crossings, use ridge detection directly, with the crossing rule on. |
| Touching objects are one object in CiliaQ | In case you used a CiliaQ version v0.2.1 or earlier, which reads labels as a mask, use CiliaQ v0.2.2 instead. Otherwise, check whether you checked `contains labels` in the CiliaQ settings for the reconstruction channel. |

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).
- hTERT-RPE1 cells (serum starved), from the DIS3L page (antibody HPA041805): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000166938-DIS3L/subcellular) ([direct link to the image](https://images.proteinatlas.org/41805/2232_B10_36_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
