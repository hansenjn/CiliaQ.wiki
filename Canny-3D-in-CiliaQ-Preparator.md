*CANNY 3D* finds objects by their **edges**, not by their brightness. An edge is where the intensity changes steeply,
for example at the border between a cilium and the background. Canny 3D measures for every voxel (a 3D pixel) how
steep this change is: the **edge strength**. It then keeps the strong edges and fills the objects they enclose.

**Metaphorical explanation:** as on the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator), think of the
image as a landscape where brightness is height. An intensity threshold asks "how high is the land?". Canny 3D asks
"how steep is it?": it finds the cliffs around each island and fills what they enclose. A low island with a steep
shore is found just like a high one. That is why Canny 3D can keep dim parts of a cilium that an intensity threshold
loses.

**When to use it:** for unevenly labelled cilia, with bright and dim parts, where even
[hysteresis thresholding](Hysteresis-threshold-in-CiliaQ-Preparator) on the intensity breaks them into pieces.

**The cost:** the masks are wider than with an intensity threshold, especially in z, and close cilia join more
easily. For evenly stained cilia, an intensity threshold may outline the cilium more precisely.

**Requirements:** the 3D ImageJ Suite. If you followed our guide [Installing CiliaQ](Installing-CiliaQ), it is already installed.

## How Canny 3D works in CiliaQ Preparator

The method is based on the **Canny edge detector**, developed by John F. Canny (Canny, 1986) and one of the most
widely used edge-detection methods. The two-threshold step of [hysteresis thresholding](Hysteresis-threshold-in-CiliaQ-Preparator)
also comes from Canny's method. CiliaQ uses Deriche's fast version of Canny's filter (Deriche, 1987),
applied along x, y and z. The filter is implemented in the 3D ImageJ Suite  (Ollion et al., 2013, [doi](https://doi.org/10.1093/bioinformatics/btt276)) and used by the [Canny 3D Thresholder plugin by Sebastian Rassmann](https://github.com/sRassmann/canny3d-thresholder) that was implemented into CiliaQ.

The steps are:

1. Each plane is blurred in 2D (setting: *sigma*).
2. A 3D Canny-Deriche filter calculates the **edge strength** of every voxel (setting: *alpha*).
3. A low and a high threshold are applied **to the edge strength**, as in
   [hysteresis thresholding](Hysteresis-threshold-in-CiliaQ-Preparator): every edge above the low threshold is kept if
   it is connected to an edge above the high threshold.
4. The objects enclosed by these edges are filled.

**The figures** show one stack twice: the whole field on top (maximum projection), an inset with side views below.
Each colour marks one separate object, as CiliaQ counts them; the colours carry no other meaning.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_vs_threshold.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_vs_threshold.png"
       alt="Otsu breaks the dim cilia, hysteresis and Canny 3D keep them whole, Canny 3D with wider masks"></a>
</p>

<p align="center"><em>
The same image segmented three ways.
<b>Otsu threshold:</b> the dim cilia break into pieces (22 objects).
<b>Hysteresis (Triangle / Otsu):</b> the cilia are whole and tightly outlined (15 objects).
<b>Canny 3D (defaults):</b> the cilia are whole too, plus a few specks (18 objects), but the masks are wider:
1.7 times the volume of the hysteresis masks, most of it in z (see the side views).
Image shows cilia in ASC52telo cells, immunofluorescence, 2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between planes;
CiliaQ Preparator preprocessing settings in all panels: pre-blur 2, subtract background 15. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, projections and object colours added.
</em></p>

## Choosing the two thresholds

The two thresholds work as in hysteresis thresholding: an **inclusive method for the low threshold** and a **strict
method for the high threshold**. The default Triangle / Otsu is a good start, and of all settings this pair changes
the result most.

**ATTENTION:** the thresholds are applied to the edge strength, not to the intensity. Pairs that work for hysteresis
on the intensity do not necessarily work here. For example, Li / Otsu works for hysteresis but fails with Canny 3D
(see the figure).

- Low threshold too low: the background edges are kept too, and large parts of the stack become one object.
- Thresholds too strict: dim cilia are lost or break into pieces.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_thresholds.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_thresholds.png"
       alt="Li / Otsu: one object fills most of the stack; Triangle / Otsu: the cilia; Otsu / MaxEntropy: dim cilia lost"></a>
</p>

<p align="center"><em>
Changing only the threshold pair; sigma 1 and alpha 5 (the defaults) in all panels.
<b>Li / Otsu (low threshold too low):</b> the background's edges are kept too, so almost a quarter of the stack becomes
one single object.
<b>Triangle / Otsu (the default):</b> the cilia (18 objects).
<b>Otsu / MaxEntropy (too strict):</b> the dim cilium in the inset is lost, and the cilium with the dim middle breaks
into two objects (13 objects).
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

## Alpha and sigma: how wide the masks are

Both settings change mainly **how wide** the masks are, not which objects are found. In the two figures below, only one
setting changes; the other stays at its default. The inset shows each object's **outline**, so you can see the mask
width. It contains a dim cilium (top), a bright cilium, and a small speck below the bright cilium.

### Alpha

Alpha is the parameter of Deriche's filter and sets how sharply the filter detects edges. A **lower alpha** makes the
filter look at a wider neighbourhood and smooth more: the edges become wider, and so do the masks. Above the default
of 5, little changes. The filter works in steps of one voxel, so in z, where the planes are usually further apart than
the pixels, its reach in µm is larger. This is likely why the masks widen mostly in z.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_alpha.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_alpha.png"
       alt="Alpha 1, 2, 5 and 10 with sigma 1: the lower the alpha, the wider the masks; 10 is like 5"></a>
</p>

<p align="center"><em>
Changing only alpha; sigma stays at 1.
<b>Alpha 1 (too low):</b> the masks are far wider than the cilia, most of all in z (1.7 times the volume at alpha 5).
<b>Alpha 2:</b> still clearly wider.
<b>Alpha 5 (the default):</b> the narrowest masks in this series.
<b>Alpha 10:</b> the same as alpha 5.
The cilia stay the same objects in all panels (17–18 objects in the field).
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### Sigma

Sigma is the strength of the 2D blur applied to each plane before the edges are detected, in pixels. A **higher
sigma** makes the masks wider, and close objects join.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_sigma.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/canny_sigma.png"
       alt="Sigma 0.5, 1, 2 and 4 with alpha 5: the higher the sigma, the wider the masks and the fewer the objects"></a>
</p>

<p align="center"><em>
Changing only sigma; alpha stays at 5.
<b>Sigma 0.5 and 1 (the default):</b> nearly the same masks (20 and 18 objects), because the pre-blur of 2 in the main
dialog had already smoothed the image.
<b>Sigma 2:</b> wider masks (17 objects).
<b>Sigma 4 (too high):</b> much wider masks, and close objects join: in the inset, the speck below the bright cilium
becomes part of it (14 objects).
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

**The settings that worked in our tests:** On the stack of the figures (preprocessing: median 1, pre-blur 2, background 15), sigma 2 or 3
with any alpha yielded the fewest extra objects (14-15, against 17 at the defaults sigma 1 and alpha 5); sigma 2 with alpha 10 results in lengths measured by
CiliaQ being closest to hand-tracing. Wider masks (lower alpha, higher sigma) make CiliaQ's lengths and volumes larger.

**Fields without cilia:** With automatic thresholds, Canny 3D may outline background structures. Check images with few or no cilia before running a whole data set. E.g., in a test on a stack with very few cilia, 2.6 % of the stack became detected objects and CiliaQ needed more than half an hour to process the image. 

## Settings

When you choose *CANNY 3D* as the segmentation method for a channel, the Preparator asks for these settings in a
separate dialog:

<p align="center">
  <a href="https://github.com/user-attachments/assets/19c12c50-b8e9-4d30-9b11-394439e979c1"><img width="572" src="https://github.com/user-attachments/assets/19c12c50-b8e9-4d30-9b11-394439e979c1"
       alt="Canny 3D settings dialog: sigma for Gaussian blur (1.0), alpha (5.0), method for low threshold (Triangle), custom low threshold value (0), method for high threshold (Otsu), custom high threshold value (0), and a Help button"></a>
</p>

| Setting | What to enter | Default |
|---|---|---|
| Sigma for Gaussian blur (pixels) | Strength of the 2D blur of each plane before edge detection. Higher: wider masks; close objects join. Usually keep it at 1 or below. | 1.0 |
| Alpha (sensitivity for edge detection) | Sharpness of the edge detection. Lower: wider masks. Usually keep it at 5 or above. | 5.0 |
| Select method for low threshold | An *inclusive* [automatic method](Intensity-thresholds-in-CiliaQ-Preparator), applied to the **edge strength**, or *Custom Value* to enter a value yourself. | Triangle |
| Low threshold value (if custom value is chosen) | An edge-strength value. Only used with *Custom Value*. Works from v0.2.1 on (see Things to watch). | 0 |
| Select method for high threshold | A *strict* automatic method, applied to the **edge strength**, or *Custom Value*. Must give a higher value than the low method. | Otsu |
| High threshold value (if custom value is chosen) | An edge-strength value, **higher than the low threshold value**. Only used with *Custom Value*. Works from v0.2.1 on. | 0 |


**Differences from the other threshold methods:**
- The stack handling of the main dialog does **not** apply.
- The thresholds are calculated from the edge strength of the **whole stack**.
- Since v0.2.1, to match behavior of other methods in CiliaQ Preparator, all
  time steps of a time-lapse share one pair of thresholds, computed from the edges of all of them together,
  unless *Threshold every time step independently* is ticked in the main dialog; then each time step gets its own,
  as in v0.2.0 and earlier (whose settings files load with the box ticked). If you observe varying intensity levels
  across time (e.g., due to photobleaching), tick the box. Determining shared thresholds over all time steps can
  generate more similar masks if intensities do not strongly vary over time, but this keeps the edges of every time
  step in memory. If the image would not fit the memory, CiliaQ Preparator skips it with an error message.
- Canny 3D blurs the image itself (sigma), but at the default sigma of 1 this is not enough for noisy images:
  in our test on the stack of the figures on this page, Canny 3D without any preprocessing found about 63,000 objects
  at sigma 1 (noise), and 15-20 at sigma 2 or 3. With the preprocessing of the figures (pre-blur 2, Subtract
  Background 15) and a median filter of 1, every sigma from 0.5 to 3 kept each cilium as one object. So: at sigma 1,
  preprocess the image in the main dialog, or raise sigma to 2.
- The method lists differ from those for hysteresis thresholding: there is no *Default*,
  and the custom option is called *Custom Value*.

## Things to watch

- **Hollow objects at the first and last plane.** Near the top and bottom of the stack, the edges can enclose an object
  without filling it. This is expected: CiliaQ's blur before skeletonization fills them (see the
  [Q&A on choosing a segmentation method](Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets%3F)).
- **"Custom Value" does not work in v0.2.0 or older.** The message "No enum constant
  ij.process.AutoThresholder.Method.Custom" appears, and the whole image becomes one object. On large stacks, Fiji can
  even run out of memory and stop with "Applying Canny 3D failed". This is fixed in v0.2.1. With v0.2.0 or older, use one of
  the automatic methods.
- **Large stacks need a lot of memory.** Canny 3D on one large 3D stack can run out of memory,
  e.g., a stack of 2048 × 2048 pixels, 42 planes, 4 channels can exceed 6 GB. In a macro, ImageJ then stops without
  an error of the Preparator; in the dialog, the error asks whether the 3D ImageJ Suite is installed, although the
  cause is memory. Provide Fiji with more memory if you can (*Edit › Options › Memory & Threads*) or process only
  crops of the image.

## Macro

Apply this per segmented channel, with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
second, and so on. **ATTENTION:** `<n>` counts the segmented channels and is NOT the channel number in the image.
`channels=` gives the number of channels to segment, and `c<n>-nr=` gives the image channel for each. For example,
if you segment only channel 2 of your image, use `channels=1 c1-nr=2` and the prefix `c1-` for all its settings (see
the [hysteresis page](Hysteresis-threshold-in-CiliaQ-Preparator#macro) for an example with two channels). The
settings dialog shows both numbers in its title: "Insert processing settings for channel 1 with channel nr 2".

**Tip:** the easiest way to get a correct macro command is to record it. Open *Plugins › Macros › Record…*, run the
CiliaQ Preparator once with the settings you want, and copy the recorded line. It contains all keys, for example:

```
run("CiliaQ Preparator v0.2.1", "process=[active image in FIJI] output=[save as filename + suffix 'CQP'] number-format=[US (0.00...)] segmentation-style=[Keep intensities above threshold (creates a background-removed image)] channels=1 c1-nr=2 c1-duplicate c1-median=1.000 c1-preblur=2.000 c1-subtract-bg=10.000 c1-method=[CANNY 3D] c1-canny-sigma=1.0 c1-canny-alpha=5.0 c1-canny-low=[Triangle] c1-canny-high=[Otsu] ");
```

The following snippet shows only the parts of the command that concern Canny 3D (one segmented channel, image
channel 2, default settings):

```
channels=1 c1-nr=2 c1-method=[CANNY 3D] c1-canny-sigma=1.0 c1-canny-alpha=5.0 c1-canny-low=[Triangle] c1-canny-high=[Otsu]
```

Unlike hysteresis thresholding, the command contains no stack handling key (`c1-stack=`) for Canny 3D, because the
thresholds are always calculated from the whole stack.

More on macros, e.g. reusing the settings of an earlier run or processing a folder: [Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator).

## If the result is not right

| What you see | Try |
|---|---|
| One object fills most of the stack | The low threshold is too low: choose a stricter low method (e.g. Triangle instead of Li). |
| Cilia missing or broken into pieces | The pair is too strict: choose a more inclusive method for the high (or low) threshold. |
| Masks much wider than the cilia | Canny 3D masks are wide by design. Keep alpha at 5 or above and sigma at 1 or below. For tight outlines, use an intensity threshold, e.g. [hysteresis](Hysteresis-threshold-in-CiliaQ-Preparator). |
| Close cilia joined | Lower sigma and keep alpha at 5 or above; or use hysteresis thresholding; or separate them later in the CiliaQ Editor. |
| Hollow objects at the top or bottom of the stack | Expected; CiliaQ's blur before skeletonization fills them. |
| Whole image is one object, "No enum constant …", or "Applying Canny 3D failed" | "Custom Value" was chosen in v0.2.0 or older: update to v0.2.1 or choose an automatic method. |
| Error: the 3D ImageJ Suite is missing | Install it (see Requirements) and restart Fiji. |

## References

- Canny J (1986). A computational approach to edge detection. *IEEE Transactions on Pattern Analysis and Machine
  Intelligence* 8(6): 679–698. [doi:10.1109/TPAMI.1986.4767851](https://doi.org/10.1109/TPAMI.1986.4767851)
- Deriche R (1987). Using Canny's criteria to derive a recursively implemented optimal edge detector. *International
  Journal of Computer Vision* 1(2): 167–187. [doi:10.1007/BF00123164](https://doi.org/10.1007/BF00123164)
- Ollion J, Cochennec J, Loll F, Escudé C, Boudier T (2013). TANGO: a generic tool for high-throughput 3D image
  analysis for studying nuclear organization. *Bioinformatics* 29(14): 1840–1841.
  [doi:10.1093/bioinformatics/btt276](https://doi.org/10.1093/bioinformatics/btt276)
- Rassmann S. Canny 3D Thresholder. [github.com/sRassmann/canny3d-thresholder](https://github.com/sRassmann/canny3d-thresholder)

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
