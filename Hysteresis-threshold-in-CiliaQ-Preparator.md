*HYSTERESIS threshold* uses **two thresholds**. Every region above the **low** threshold is a candidate object. A
candidate is kept only if it contains at least one voxel (a 3D pixel) above the **high** threshold. So:

- the **low threshold sets how wide** the objects are;
- the **high threshold decides which objects are kept.**

Use it when no single threshold works, e.g., when an inclusive one keeps the cilia whole but also detects background specks, and a strict
one drops the specks but makes the cilia thin or breaks dim ones into pieces.

**Metaphorical explanation**: Think of the image as a landscape where brightness is height. The low threshold is a water level: everything sticking out of the water is an island, and that sets each island's outline. The high threshold is a mountain height: only islands with at least one peak above it are kept. Small, flat islands (specks) are removed; the kept islands keep their full coastline.

The idea of hysteresis thresholding comes from the Canny edge detector (Canny, 1986), which CiliaQ also offers as
[Canny 3D](Canny-3D-in-CiliaQ-Preparator).

**Requirements:** the 3D ImageJ Suite must be installed in Fiji (*Help › Update…*, update site "3D ImageJ Suite"). If you followed our guide [Installing CiliaQ](Installing-CiliaQ), it is already installed. The Preparator checks for it before it starts.

## How it works in CiliaQ Preparator

1. Both thresholds are determined on the **preprocessed** image (e.g., after the blur and background subtraction as set up in the
   main dialog), with the main dialog's stack handling (see below) and, if set, for every time step.
2. The *3D Hysteresis Thresholding* of the 3D ImageJ Suite (Ollion et al., 2013, [doi](https://doi.org/10.1093/bioinformatics/btt276))
   keeps every region above the low threshold that contains a voxel above the high one. Voxels above the low threshold that touch each
   other, also across planes, form one region: regions are connected **in 3D**.

**The figures** show one stack twice: the whole field on top (maximum projection), an inset with side views below.
Each colour marks one separate object, as CiliaQ counts them; the colours carry no other meaning.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/hysteresis_low_high.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/hysteresis_low_high.png"
       alt="The low threshold alone keeps hundreds of specks, the high one alone breaks the dim cilia, hysteresis keeps the full width and drops the specks"></a>
</p>

<p align="center"><em>
Low threshold alone (Triangle, intensity threshold 985): the cilia at full width, plus over 150 specks across the field (172 objects).
High threshold alone (Otsu, intensity threshold 4803): no specks, but the cilia are thin, and the cilium with the dim middle (upper left
in the inset) falls into two pieces (22 objects). Hysteresis with both: the width of the low threshold, without the
specks (15 objects). Cilia in ASC52telo cells, immunofluorescence, 2048 × 2048 px, 14 planes, 0.07 µm per pixel,
0.70 µm between planes; CiliaQ Preparator preprocessing settings: pre-blur 2, subtract background 15. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, projections and object colours added.
</em></p>

## Choosing the two thresholds

Start with two methods rather than custom values: an **inclusive one for the low threshold** (it outlines even the dim cilia completely; specks
do not matter) and a **strict one for the high threshold** (it finds a bright part of every real cilium but nothing in
the background). Triangle / Otsu (the default) and Li / Otsu are common pairs.

**The settings that worked in our tests:** On the stack of the figures, we tested 24 pairs of methods for the low and the
high threshold, each with three different preprocessing settings and two stack handling options, and compared the
masks with 12 cilia that we traced by hand. Triangle / Otsu gave good masks in 4 of these 6 combinations, more than
any other pair. With Yen, MaxEntropy or RenyiEntropy as the high threshold, dim cilia or dim pieces of cilia were
missing from the masks, because no part of them reached the high threshold. The preprocessing that gave good masks
with the most pairs (10 of 48) was a median filter of 1, a pre-blur of 3 and *Subtract Background* with a radius
of 25. So, start with Triangle / Otsu and preprocessing involving median, pre-blur, and *Subtract Background*. The exact radii used in preprocessing may need tailoring to your data, especially if the pixel size in your images is different from the stack shown here; for comparisons, in the stack of the figures the pixel size was 0.07 µm.

If you want to compare numerically, the values the methods determined are in the `_CQP.txt` file ("Hysteresis threshold(s) for channel …").

### The low threshold: how wide

- Set too low: masks wider than the cilia; close objects join.
- Set too high: cilia thin, broken into pieces.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/hysteresis_low_sweep.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/hysteresis_low_sweep.png"
       alt="Low threshold 400, 985 and 2000 with the high threshold fixed: too wide, right, broken"></a>
</p>

<p align="center"><em>
Changing only the low intensity threshold while keeping the high threshold fixed (at 4803).
<b>Low 400 (too low):</b> the masks are much wider than the cilia, most visibly in the side views, and the small speck
below the bright cilium (bottom of the inset) merges with it.
<b>Low 985 (Triangle, the default):</b> the masks follow the cilia.
<b>Low 2000 (too high):</b> the masks shrink to the brightest parts, and the cilium with the dim middle (upper left in
the inset) breaks into two objects.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### The high threshold: which objects

- Set too low: background specks are kept.
- Set too high: whole dim cilia disappear. Nothing is thinned: an object is kept whole or dropped.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/hysteresis_high_sweep.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/hysteresis_high_sweep.png"
       alt="High threshold 1500, 10000 and 20000 with the low threshold fixed: specks stay, dim cilia go, only the brightest stay"></a>
</p>

<p align="center"><em>
Changing only the high intensity threshold while keeping the low threshold at 985.
<b>High 1500 (too low):</b> many small background specks are kept as extra objects (52 objects), for example the small
dots in the inset.
<b>High 4803 (Otsu, the default; see the first figure):</b> the specks are gone, all cilia are kept (15 objects).
<b>High 10000 (too high):</b> dim cilia disappear completely, such as the faint cilium in the centre of the inset
(8 objects).
<b>High 20000:</b> only the 3 brightest objects are left.
The objects that are kept do not change in size: the high threshold only decides whether an object stays or goes.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>


## Stack handling

The two thresholds are calculated according to the stack handling set for that channel in the main dialog. Using a maximum projection is often beneficial for cilia images since it increases the percentage of foreground pixels in the histogram calculation that auto-threshold algorithms perform. See also [Intensity thresholds](Intensity-thresholds-in-CiliaQ-Preparator#z-stacks-and-time-lapse-images-stack-handling).

| Stack handling | Thresholds from | For the image in the figures |
|---|---|---|
| *apply threshold determined in a maximum-intensity-projection* (default) | the maximum projection | 985 / 4803: 15 objects |
| *stack histogram* | all voxels of the stack | 739 / 3571: lower, because most voxels are background; 19 objects |
| *input image is no stack* | the single image | – |

The segmentation itself is always done on the whole stack in 3D.

## Settings

When you choose *HYSTERESIS threshold* as the segmentation method for a channel, the Preparator asks for these four settings
in a separate dialog:

<p align="center">
  <a href="https://github.com/user-attachments/assets/e1362574-1b6b-4071-8d22-c43125adec79"><img width="469" src="https://github.com/user-attachments/assets/e1362574-1b6b-4071-8d22-c43125adec79"
       alt="Dialog rows for the hysteresis threshold: method for low threshold (Triangle), custom low threshold (0), method for high threshold (Otsu), custom high threshold (0)"></a>
</p>

| Setting | What to enter | Default |
|---|---|---|
| Select method for low threshold | An *inclusive* [automatic method](Intensity-thresholds-in-CiliaQ-Preparator) (gives a lower value, so the masks include more), or *CUSTOM threshold* to enter a value yourself. | Triangle |
| Low threshold (if 'CUSTOM threshold' is chosen) | An intensity value of the preprocessed image. Only used with *CUSTOM threshold*. | 0 |
| Select method for high threshold | A *strict* automatic method (gives a higher value, so fewer objects are kept), or *CUSTOM threshold* to enter a value yourself. | Otsu |
| High threshold (if 'CUSTOM threshold' is chosen) | An intensity value of the preprocessed image, **higher than the low threshold**. Only used with *CUSTOM threshold*. | 0 |

**Using *CUSTOM threshold*:** replace the default 0 with a real value. Note that a custom value is applied unchanged to every image. If you analyse a batch of images, their brightness often differs (e.g., due to staining, imaging, or biological variation), so a value that works for one image may not work for another. An automatic method calculates new thresholds for each image and is therefore often more robust. Test a few methods on several of your images and use the pair that works best.

## Things to watch

- **The low threshold must be below the high one.** If it is not, the Preparator shows a note for each image in its
  progress window, but it still segments the image. The result is then no hysteresis: every voxel above the high
  threshold already counts as an object, so the result is the same as if only the high threshold was applied. E.g., for a typical cilia image, with Otsu low and Triangle high, the result is about the same as Triangle alone (in our example image, 171 objects against 172 for Triangle alone).
- **The same method for both** works like a plain, NON-hysteresis threshold; the Preparator warns before it starts.
- **Images whose background is mostly exactly 0:** the method for the high threshold can return 0, so the pair is
  inverted and every voxel above 0 is kept. The same note appears. Use other methods or a *CUSTOM threshold*.
- **Voxels that are not a number or infinite**, e.g. after *Divide by Background* where the image or its background is
  0: the automatic thresholds leave them out, as ImageJ's Threshold dialog does with *Stack histogram*. A voxel that is
  not a number never passes a threshold; an infinite voxel passes both, and the Preparator notes how many voxels of the
  mask are infinite. On images with a background of 0, prefer *Subtract Background* to *Divide by Background*.
- **A time step without signal** (all voxels have the same value) stays empty, and the Preparator shows a note,
  in case the Preparator was set up to threshold timesteps independently, or when both thresholds are custom values.

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the second, and so on.
**ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
For example, if you segment channels 2 and 4 of your image, use `c1-` for channel 2 and `c2-` for channel 4.
Two keys in the same macro command set this: `channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each. For the example above: `channels=2 c1-nr=2 … c2-nr=4 …`.

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run the CiliaQ Preparator once with the settings you want, and copy the recorded line. It contains all keys, including the channel selection and the hysteresis settings.

The following code snippets show only the parts of the command that concern the hysteresis threshold. A full command contains more keys (see the tip).

Auto-threshold methods, one segmented channel (image channel 1):
```
channels=1 c1-nr=1 c1-method=[HYSTERESIS threshold] c1-hyst-low=[Triangle] c1-hyst-high=[Otsu]
```

Custom thresholds, one segmented channel (image channel 1):
```
channels=1 c1-nr=1 c1-method=[HYSTERESIS threshold] c1-hyst-low=[CUSTOM threshold] c1-hyst-low-thr=985 c1-hyst-high=[CUSTOM threshold] c1-hyst-high-thr=4803
```

Two segmented channels (image channels 2 and 4), hysteresis for both:
```
channels=2 c1-nr=2 c1-method=[HYSTERESIS threshold] c1-hyst-low=[Triangle] c1-hyst-high=[Otsu] c2-nr=4 c2-method=[HYSTERESIS threshold] c2-hyst-low=[Li] c2-hyst-high=[Otsu]
```

The page [Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator) explains more about macros, e.g., how to reuse the settings of an earlier run or how to process all images in a folder.

## If the result is not right

| What you see | Try |
|---|---|
| Cilia too wide, close objects joined | A stricter method or a higher value for the **low** threshold. |
| Cilia thin or broken into pieces | A more inclusive method or a lower value for the **low** threshold. |
| Background specks kept | A stricter method or a higher value for the **high** threshold. |
| Dim cilia missing | A more inclusive method or a lower value for the **high** threshold. |
| Everything above the low threshold is kept | Check the notes in the progress window and the thresholds in the `_CQP.txt`: the pair is inverted (see above). |
| Error: the 3D ImageJ Suite is missing | Install it (see Requirements) and restart Fiji. |

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
