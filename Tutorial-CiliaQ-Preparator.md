CiliaQ Preparator is the first step of the CiliaQ workflow. It decides, for every pixel of your image, whether it
belongs to a cilium or to the background. This is called **segmentation**. CiliaQ, the last step, then measures the
cilia that the Preparator found.

<p align="center">
<i>Written tutorial for CiliaQ Preparator v0.2.1, December 2026, based on an earlier draft by students of the lab.</i>
</p>

***

<p align="center">
   <i>Prefer a video? <a href="https://youtu.be/2H-jR04kPqY">Watch the video tutorial on YouTube</a>.
   Note though that it was made with an earlier version. Colors, layouts,  and buttons may differ and more functions have been added, but the ideas are the same. After watching the video, also read this page.</i>
   <br><br>
   <a href="https://youtu.be/2H-jR04kPqY"><img src="https://img.youtube.com/vi/2H-jR04kPqY/hqdefault.jpg" width=200px></a>
</p>

***

**On this page**
1. [What the Preparator does](#what-the-preparator-does)
2. [Before you start](#before-you-start)
3. [Your first run, step by step](#your-first-run-step-by-step)
4. [The start dialog](#the-start-dialog)
5. [The channel settings](#the-channel-settings)
6. [Choosing the files and running](#choosing-the-files-and-running)
7. [The output files](#the-output-files)
8. [Checking the result](#checking-the-result)
9. [Which settings for my images?](#which-settings-for-my-images)
10. [If the result is not right](#if-the-result-is-not-right)
11. [Using the settings of an earlier run](#using-the-settings-of-an-earlier-run)
12. [Many images and macros](#many-images-and-macros)
13. [Next step](#next-step)
14. [Error messages](#error-messages)

## What the Preparator does

Think of the Preparator as a **stencil maker**. You give it a fluorescence image. It cuts a stencil that is open
where the cilia are and closed everywhere else. CiliaQ then looks only through the open parts of the stencil.

A few words that this page uses:

- **Channel:** one color of a multi-color image, e.g. the cilia stain in one channel and the nuclei (DAPI) in another.
- **Z-stack:** a 3D image, made of several image planes (also called **slices**) taken at different depths.
- **Pixel and voxel:** a pixel is one dot of a 2D image. A voxel is one dot of a 3D image (a "3D pixel").
- **Intensity:** the brightness value of a pixel or voxel.
- **Threshold:** an intensity limit. Voxels above it count as cilium; voxels below it count as background.
- **Mask:** the result of the segmentation, i.e. the stencil: cilium voxels are kept, background voxels are set to 0.
- **Label image:** a mask in which every object has its own number (1, 2, 3, ...). Two cilia that touch stay two
  objects.

The Preparator works in two parts, for each channel you segment:

1. **Preprocessing** (optional): filters that clean the image so that the cilia stand out better, e.g. remove noise
   or uneven background. These filters only help to decide which voxels belong to cilia. **The saved image keeps the
   original intensities**, not the filtered ones.
2. **Segmentation:** a method decides which voxels are cilia. The simplest methods use one threshold. Others use two
   thresholds, edges, or trace each cilium along its center line.

It saves a new image, `<your image name>_CQP.tif`, and a text file with all settings, `<your image name>_CQP.txt`.
Your original image is not changed.

**Where it fits in the workflow:**

| Step | Plugin | What it does |
|---|---|---|
| 1 | **CiliaQ Preparator** (this page) | segments the cilia: `image.tif` → `image_CQP.tif` |
| 2 (optional) | [CiliaQ Editor](Tutorial-CiliaQ-Editor) | you correct the segmentation by hand: `image_CQP.tif` → `image_CQP_ed.tif` |
| 3 | [CiliaQ](Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ) | finds each cilium in the segmented channel and measures it |

## Before you start

1. **Install Fiji and CiliaQ.** Follow [Installing CiliaQ](Installing-CiliaQ). After the
   installation, the Preparator is in the menu *Plugins › CiliaQ › CiliaQ Preparator v0.2.1*.
2. **Your image file.** The Preparator reads `.tif` files and raw microscope files (e.g. `.czi`, `.nd2`, `.lif`,
   `.oib`), using Fiji's Bio-Formats. You do not need to convert or split the channels. Two limits:
   - The image must be **saved as a file**. The output is saved next to it. An image that you created or duplicated
     in Fiji and did not save cannot be processed.
   - **RGB images** (a color picture with red, green and blue in one image, e.g. a screenshot or a JPEG) cannot be
     processed. Use the original multi-channel file from the microscope.
3. **Know your cilia channel.** Open the image in Fiji and look at each channel (*Image › Color › Channels Tool…*).
   Note the number of the channel that shows the cilia stain (e.g. acetylated tubulin or ARL13B). Channels are counted
   from 1.
4. **Check the calibration.** Open *Image › Properties…*. The pixel size should be in µm (not "pixel"). The
   Preparator keeps it, and CiliaQ needs it to give lengths in µm. All radii and widths in the Preparator are in
   **pixels**, so also note how many µm one pixel is.
5. **Measure a typical cilium.** Zoom in on a cilium, draw a line across it with the *Straight line* tool and read its
   length in pixels in Fiji's status bar. Many settings below are easier to choose if you know how wide your cilia are
   in pixels.

## Your first run, step by step

This recipe gives a reasonable first result on most immunofluorescence (IF) images of cilia. It uses the
[hysteresis threshold](Hysteresis-threshold-in-CiliaQ-Preparator), which keeps dim and bright cilia whole without
keeping many background specks. Change the settings afterwards, guided by the result (see
[Which settings for my images?](#which-settings-for-my-images)).

1. Open your image in Fiji (*File › Open…*).
2. Start *Plugins › CiliaQ › CiliaQ Preparator v0.2.1*.
3. In the start dialog, choose `process` = *active image in FIJI* and `Preferences` = *manually enter preferences*.
   Press OK.
4. In the channel settings:
   - `Channel Nr`: your cilia channel.
   - Tick `Include also an unsegmented copy of the channel`.
   - Tick `2. Smooth with Gaussian blur` with a radius of about **a third to half of the cilium width** you measured
     (e.g. 2 for cilia 5 pixels wide).
   - Tick `3. Subtract Background` with a radius of about **three times the cilium width** (e.g. 15 for cilia 5 pixels
     wide). See [Choosing the radii for your pixel size](#choosing-the-radii-for-your-pixel-size).
   - `6. Segmentation method`: *HYSTERESIS threshold*.
   - `Stack handling`: for a z-stack keep *apply threshold determined in a maximum-intensity-projection*; for a single
     2D image choose *input image is no stack*.
   - `Segmentation style`: keep *Keep intensities above threshold* (but see
     [Segmentation style](#segmentation-style) if your image has a background of exactly 0).
   - Press OK.
5. In the hysteresis dialog, keep *Triangle* (low threshold) and *Otsu* (high threshold). Press OK.
6. If a window with warnings appears, read it, then press *Continue* (or *Cancel* to change the settings).
7. Wait until the progress window says *analysis done*. Read the notifications.
8. Open `<image name>_CQP.tif` from the folder of your image and check the result as shown in
   [Checking the result](#checking-the-result).
9. Try the same settings on two or three other typical images (a dim one, a bright one). If they work, keep them for
   the whole data set.

## The start dialog

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_start-dialog.png"><img width="583" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_start-dialog.png"
       alt="The start dialog of CiliaQ Preparator v0.2.1: process, preferences, output image name, output number format, keep computer awake"></a>
</p>

After an update, a *What's new* dialog lists the changes of the new version once before this dialog. Tick *Do not
show this again until the next update* to silence it.

**process** – which images to work on:

| Choice | What happens |
|---|---|
| *active image in FIJI* | the image in front (the one you clicked last) |
| *multiple images (open multi-task manager)* | a list of files that you make after the settings in the multi-file manager (see [Choosing the files](#choosing-the-files-and-running)); the files do not need to be open |
| *all images open in FIJI* | every open image, one after the other |

All images of one run get the **same settings**. The Preparator processes them one after the other, without asking
anything in between ("batch processing"). So you can start 100 images and do something else meanwhile.

**Preferences** – where the settings come from:

- *manually enter preferences*: you enter them in the next dialogs (this page).
- *load preferences from existing CiliaQ Preparator metadata file*: you pick a `_CQP.txt` file of an earlier run, and
  its settings are used (see [Using the settings of an earlier run](#using-the-settings-of-an-earlier-run)).

**Output image name:**

- *save as filename + suffix 'CQP'*: `image.tif` → `image_CQP.tif` and `image_CQP.txt`. **If these files already
  exist, they are overwritten.** That is fine when you re-run an image with better settings.
- *save as filename + suffix 'CQP' + date*: adds the date and time, e.g. `image_CQP_261212_143005.tif`
  (yyMMdd_HHmmss). Earlier results are kept. Use this while you compare settings.

**output number format:** how decimal numbers are written in the `_CQP.txt` file: *US (0.00...)* with a dot or
*Germany (0,00...)* with a comma. Choose what your spreadsheet program expects. Settings loaded from a file keep the
number format saved in that file.

**Keep computer awake during processing:** moves the mouse pointer now and then, so that the computer does not go to
sleep during a long run (the only way to keep MacBooks from falling asleep unintentionally).

**Help** opens the CiliaQ repository on GitHub.

## The channel settings

This dialog sets up the channel you segment. Each row is explained below, with what it does to your result.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_channel-settings.png"><img width="1048" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_channel-settings.png"
       alt="The channel settings dialog: channel number, unsegmented copy, five preprocessing steps, segmentation method, custom threshold, stack handling, time steps, 16-bit histogram, more channels, segmentation style"></a>
</p>

### Channel Nr

The number of the channel with the cilia stain (counted from 1, as in Fiji). A wrong channel number is the most
common reason for an empty or strange result.

### Include also an unsegmented copy of the channel

Adds an untouched copy of the channel to the output, right after the segmented channel. **Keep it ticked.** You need
the copy

- to **check** the segmentation: you compare the mask with the original signal (see
  [Checking the result](#checking-the-result));
- for the [CiliaQ Editor](Tutorial-CiliaQ-Editor), which copies voxels from it when you add them to the mask;
- to **measure intensities** in CiliaQ when the segmented channel holds no intensities (binary or label output).

The copy makes the output file larger. That is its only cost.

### Preprocessing (steps 1 to 5)

Each step is off until you tick it. The number next to it is its radius in **pixels**. The steps run in the order
shown. They only change which voxels the method selects; the saved intensities stay the original ones.

#### Choosing the radii for your pixel size

Because the radii are in pixels, the right numbers depend on how large one pixel is in your images. The same cilium
is 5 pixels wide at 0.07 µm per pixel, but only about 2 pixels wide at 0.2 µm per pixel, so it needs smaller radii
there. The simplest way to scale the radii is to relate them to the width of a cilium **in pixels**, which you
measured in *Before you start* (step 5):

| Step | Start with | Example: cilia 5 pixels wide (0.07 µm per pixel) | Example: cilia 2 pixels wide (0.2 µm per pixel) |
|---|---|---|---|
| 1. Median filter | 1, only if the image is grainy; off if cilia are only 1–3 pixels wide | 1 | off |
| 2. Gaussian blur (before the background) | a third to half of the cilium width | 2 | 0.5–1 |
| 3. Subtract Background | about three times the cilium width, and less than half as wide as the broad bright structures you want to remove beside the cilia, e.g. cell bodies | 15 (about 1 µm) | 6 |

To convert a size in µm into pixels, divide it by the pixel size in µm (*Image › Properties…*): 1 µm at 0.07 µm per
pixel is 1 / 0.07 ≈ 15 pixels. These values are a start, not a recipe: check the result (see
[Checking the result](#checking-the-result)) and change one radius at a time.

**1. Remove speckles with median filter** (default radius 1)
- *What it does:* replaces each pixel by the middle value of its neighbors. Single bright or dark noise pixels
  disappear; edges stay sharp.
- *When to use it:* noisy images with "salt-and-pepper" grain, and always with the local methods PHANSALKAR and
  FRACTION, which otherwise keep many specks.
- *Too large:* cilia that are only 1 to 3 pixels wide get thinner or vanish. Stay at 1 or 2.

**2. Smooth with Gaussian blur** (before the background removal; default radius 2)
- *What it does:* blurs the image slightly. Noise averages out, and a cilium with a dotted or uneven stain becomes one
  continuous object.
- *When to use it:* most images. It helps against cilia that break into pieces and against many tiny specks.
- *Too large:* the masks get wider than the cilia, two close cilia merge, and thin dim cilia fade into the background.
  Keep it well below the background radius (the Preparator warns if it is not smaller).

**3. Subtract Background** (default radius 10)
- *What it does:* ImageJ's "rolling ball": it estimates a smooth background, e.g. the glow of the cell bodies or
  uneven illumination, and subtracts it. Structures smaller than the radius stay.
- *When to use it:* when the background is uneven, or when the cilia stain also lights up larger structures.
- *The radius* should be several times the width of a cilium (see
  [Choosing the radii for your pixel size](#choosing-the-radii-for-your-pixel-size)).
  - *Too small:* parts of the cilia are taken for background: cilia get thinner and break, their ends are lost.
  - *Too large:* little background is removed.

**4. Divide by Background** (default radius 3)
- *What it does:* divides the image by a blurred copy of itself. Bright and dim regions end up on a similar scale, so
  a dim cilium and a bright one can pass the same threshold.
- *When to use it:* when brightness varies strongly across the image or along cilia.
- *Watch out:* where the background is (close to) 0, the division gives huge or undefined values, and the background
  can turn into foreground. The Preparator warns. For such images use *Subtract Background* instead.

**5. Smooth with Gaussian blur** (after the background removal; default radius 0.5)
- *What it does:* a light blur after the background step, e.g. to smooth the grain that *Divide by Background* leaves.
- *Usually* you use step 2 or step 5, not both. With both, the image is blurred twice, and the Preparator warns.

### Segmentation method

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_method-menu.png"><img width="700" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_method-menu.png"
       alt="The list of segmentation methods"></a>
</p>

The method decides which voxels count as cilia. Most methods open a second dialog for their own settings after you
press OK. That dialog has a *Help* button that opens the method's page here in the wiki.

| Method | In one line | Output | Details |
|---|---|---|---|
| Automatic thresholds (*Default*, *Huang*, *Li*, *Otsu*, *RenyiEntropy*, *Triangle*, ...) | ImageJ's automatic methods: one threshold for the whole channel, calculated from the image's intensities | mask | quick first look; works when cilia are clearly brighter than everything else; [Intensity thresholds guide](Intensity-thresholds-in-CiliaQ-Preparator) |
| *CUSTOM threshold* | one threshold that you type in (field below the method) | mask | [Q&A: manual threshold](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-and-when-could-I-use-a-manual-threshold-in-CiliaQ-Preparator%3F) |
| *HYSTERESIS threshold* | two thresholds: the low one sets how wide the objects are, the high one which objects are kept | mask | [Hysteresis threshold](Hysteresis-threshold-in-CiliaQ-Preparator) |
| *CANNY 3D* | finds cilia by their edges (where brightness changes steeply), then fills them | mask | [Canny 3D](Canny-3D-in-CiliaQ-Preparator) |
| *RIDGE DETECTION (filaments)* | traces each cilium along its center line; every cilium gets its own number | label image | [Ridge detection](Ridge-detection-in-CiliaQ-Preparator) |
| *SPOT DETECTION (LoG/DoG)* | finds dots such as basal bodies and marks each with one voxel at its center | spots | [Spot detection](Spot-detection-in-CiliaQ-Preparator) |
| *EXPANSION from seeds (labels)* | separates touching objects: seeds grow through a threshold mask until they meet (e.g., splitting the two centrioles of a centrosome region) | label image | [Expansion from seeds](Expansion-from-seeds-in-CiliaQ-Preparator) |
| *FRACTION of intensity range* | one threshold at a chosen fraction of the way from the background to the signal level | mask | [Fraction thresholds](Fraction-thresholds-in-CiliaQ-Preparator) |
| *LOCAL FRACTION of intensity range* | the same, computed in tiles, for uneven brightness across the field | mask | [Fraction thresholds](Fraction-thresholds-in-CiliaQ-Preparator) |
| *PHANSALKAR local threshold* | a threshold for every pixel from its neighborhood, for uneven brightness | mask | [PHANSALKAR](Phansalkar-local-threshold-in-CiliaQ-Preparator) |

**A word on ridge detection.** It does not ask "how bright is this voxel?" but "is there a thin bright line here?".
It follows each cilium along its middle and writes a thin line, one or a few voxels wide, with its own number. So two
cilia that touch stay apart, and the length is close to the real one. Its main settings are the expected width of a
cilium, how strongly a line must stand out, and the minimum length; how to set them is on its
[page](Ridge-detection-in-CiliaQ-Preparator). Because the lines are thin, it is not meant for measuring cilium
volume or width.

Not sure which one to take? See [Which settings for my images?](#which-settings-for-my-images).

The hysteresis dialog, as an example of a method's own dialog:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_hysteresis-dialog.png"><img width="545" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_hysteresis-dialog.png"
       alt="The hysteresis dialog: method for the low threshold (Triangle), custom low threshold, method for the high threshold (Otsu), custom high threshold, Help"></a>
</p>

### If 'CUSTOM threshold' was selected, specify threshold here

Only used with *CUSTOM threshold*: the intensity limit, measured on the **preprocessed** image. A typed threshold is
the same for every image, so it only works if all images are equally bright. If you leave it at 0, nothing is
removed (the Preparator warns).

### Stack handling

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_stack-handling-menu.png"><img width="700" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_stack-handling-menu.png"
       alt="The four stack handling choices"></a>
</p>

For a z-stack, this sets **from which voxels the automatic threshold is calculated**. The segmentation itself is
then applied to the whole stack. It matters because automatic methods look at the histogram (how many voxels have
which intensity), and in a z-stack almost all voxels are background. See also the
[Intensity thresholds guide](Intensity-thresholds-in-CiliaQ-Preparator#z-stacks-and-time-lapse-images-stack-handling).

| Choice | Threshold calculated from | Use it when |
|---|---|---|
| *apply threshold determined in a maximum-intensity-projection* (default) | the maximum projection: for every x/y position, the brightest voxel of all planes | most z-stacks. In the projection, cilia make up a larger share of the pixels, so automatic methods find a better threshold. |
| *apply threshold determined in the stack histogram* | all voxels of the stack | rarely for cilia: with so much background, thresholds come out lower, and masks get wider with more specks. |
| *apply a separate threshold for each slice* | each plane on its own | stacks whose brightness changes strongly with depth (e.g. thick tissue). Planes without cilia still get a threshold, so check them for noise. Not possible with hysteresis or expansion from seeds: they connect objects across planes and use the stack histogram instead (with a note). |
| *input image is no stack* | the single image | 2D images. On a z-stack, the threshold would come from the first plane only (with a note). |

As the dialog says, *CANNY 3D*, *PHANSALKAR*, *RIDGE DETECTION* and *SPOT DETECTION* do not use this setting. For a
2D image, choose *input image is no stack*. The other choices then give a note in the progress window; the stack
histogram can also give a threshold a few histogram bins away.

### Threshold every time step independently

Only for time-lapse images (several time points, also called frames).

- **Off** (default): one threshold for all time points, calculated from all of them together. Use this when brightness
  is stable over time, so that all time points are judged by the same rule.
- **On:** a new threshold for each time point. Use this when the stain bleaches or the brightness changes over time;
  otherwise the dimmer time points may lose their cilia or cilia in brighter time points may get inflated or fused with each other or background structures.

### Automatic threshold from the full 16-bit histogram (advanced)

Automatic methods normally sort the intensities into 256 bins. In 16-bit images with very few bright voxels, 256 bins
can be too coarse, and the threshold jumps. Tick this to use all 65,536 intensity values instead. It works only on
16-bit images with automatic methods, and some methods become slow (Huang: about a minute per plane). Leave it off
unless the thresholds look wrong or "jumpy" across images. What the option changes, with a good and a bad
example is shown in the [Intensity thresholds guide](Intensity-thresholds-in-CiliaQ-Preparator#the-option-automatic-threshold-from-the-full-16-bit-histogram).

### Segment more channels (e.g., basal body channel)

The number of **additional** channels to segment, e.g. 1 for a basal body channel. For each, a further dialog with
the same rows appears after this one. For basal bodies, choose *SPOT DETECTION* there; CiliaQ can then pair each
cilium with its basal body (see [Basal body detection in CiliaQ](Basal-body-detection-in-CiliaQ)). Each channel can
be segmented only once per run.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_additional-channel.png"><img width="890" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_additional-channel.png"
       alt="The dialog for a further channel to segment, with the same rows as the main dialog"></a>
</p>

### Segmentation style

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_segmentation-style-menu.png"><img width="700" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_segmentation-style-menu.png"
       alt="The three segmentation styles"></a>
</p>

This sets which values the kept voxels get in the output. It applies to all segmented channels of the run.

| Style | Kept voxels get | Use it when |
|---|---|---|
| *Keep intensities above threshold (creates a background-removed image)* (default) | their **original intensity**; background is 0 | most images. CiliaQ can measure the stain's intensity inside the cilia, and the CiliaQ Editor works with it. |
| *Set intensities above thresholds to maximum possible intensity value (creates a binary image)* | the maximum value (e.g. 65535 in a 16-bit image) | your image has a background of exactly 0 (see below), or you do not need intensities of this channel. Intensities that CiliaQ derives from this channel are then meaningless while intensities in other channels can be measured via the Intensity A and B selections in CiliaQ, so you can measure intensities in the unsegmented copy or other channels still. |
| *Set intensities above thresholds to max unless 0 after preprocessing (creates a binary image)* | as the binary style, but voxels that are 0 after preprocessing stay background | images with large areas of exactly 0 (e.g. black borders of stitched images) where a threshold of 0 would otherwise fill them. |

Ridge detection and expansion from seeds always write labels, and spot detection writes single voxels, whatever the
style. The progress window notes this. Other channels are not affected. With the third style, voxels that are 0 after
preprocessing are also kept out of the object extent of expansion from seeds.

**Images with a background of exactly 0.** Some detectors (e.g. some photon-counting detectors) or a detector offset
give a background of exactly 0, also between the bright pixels of a dim cilium. The preprocessing blur extends the
mask over these 0 voxels. With *Keep intensities*, they are written as 0, and CiliaQ counts only voxels above 0.
So the cilium gets holes and looks thinner or broken to CiliaQ. The Preparator then writes a note such as
"... segmented voxels (35 %) have an original intensity of 0 ...". If you see it, use a binary style.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_tutorial_keep_vs_binary.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_tutorial_keep_vs_binary.png"
       alt="A cilium in an image with a background of exactly 0: the keep-intensities mask is full of holes, the binary mask is solid"></a>
</p>

<p align="center"><em>
One plane of a z-stack whose background is exactly 0 in many places; the same hysteresis segmentation (Triangle /
Otsu) saved in two styles. Green: the unsegmented copy. Magenta: the mask, as CiliaQ reads it (every voxel above 0).
White: both. <b>1. Unsegmented copy:</b> the dim cilium (left) is a cloud of single bright pixels with 0 in between;
the dot on the right is bright. <b>2. Keep intensities:</b> the mask has holes wherever the original voxel was 0. In
the whole stack, 35 % of the segmented voxels were written as 0, and the Preparator noted this. CiliaQ would see a
thin, porous object. <b>3. Binary:</b> the same voxels, all kept: one solid object. Scale bar 2 µm. Cilia in
ASC52telo cells, immunofluorescence, 0.07 µm per pixel, 0.70 µm between planes; preprocessing: pre-blur 2, subtract
background 15. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, crop, zoom and colors added.
</em></p>

### Before the run: the settings check

When you press OK, the Preparator checks the settings. Settings that cannot work (e.g. a radius of 0, the same
channel twice, a method that needs the missing 3D ImageJ Suite) are refused with the reason, and nothing runs.
Settings that are allowed but probably not intended are listed together, with *Continue* and *Cancel*. The full
explanations are in Fiji's Log window.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_warnings.png"><img width="759" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_warnings.png"
       alt="The warnings dialog: the image is blurred twice; binary output. Continue or Cancel"></a>
</p>

## Choosing the files and running

With *active image in FIJI* or *all images open in FIJI*, the run starts right after the settings. With *multiple
images*, the **multi-file manager** opens first:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_multi-file-manager.png"><img width="598" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_multi-file-manager.png"
       alt="The multi-file manager with two files in its list and the buttons select files individually, select files by pattern, remove selected files, start processing"></a>
</p>

- **select files individually:** pick one or more files in a file dialog. You can press it several times to add files
  from different folders.
- **select files by pattern:** pick a folder. All files in it **and in its subfolders** whose names match a pattern
  are added. The dialog asks for three patterns:
  - *pattern to be matched in filenames*: a file is added if its name **contains** this text, e.g. `.czi`. A `*`
    stands for any text, e.g. `ctrl*.tif`. Left empty, every file matches.
  - *pattern in filenames to exclude files*: e.g. `_CQP`, so that the outputs of earlier runs are not processed again.
  - *pattern in parent directories to exclude files*: folders whose names contain this text are skipped.
  - Tick *Input as Regex* only if you write regular expressions.
- **remove selected files:** removes the files highlighted in the list.
- **start processing:** starts the run. Closing the window instead cancels the run.

A raw microscope file can hold several images ("series", e.g. several positions). Each series is processed as its
own image, and its output name gets `_s1`, `_s2`, ...

### The progress window

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_progress-running.png"><img width="598" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_progress-running.png"
       alt="The progress window during a run: remaining files, processed files, the current step, elapsed and remaining time, notifications"></a>
</p>

The window lists the files still to do and those done. The bar shows the current step; below it, the elapsed and the
estimated remaining time. **Notifications** collect what you should know about each image ("Task 1/2" = the first of
two images):

- a **note** says that something was done differently than you might expect, e.g. "ridge detection writes a LABEL
  image, so 'keep intensities' cannot apply to this channel", or that segmented voxels had an intensity of 0;
- an **ERROR** says that an image could not be processed, and why. The run then goes on with the next image.

At the end, the bar says *analysis done!*, *analysis done, but some notifications are available!* or *analysis done
but some tasks failed (see notifications)!*. **Read the notifications before you go on.** They are also saved at the
end of each image's `_CQP.txt` file. Scroll sideways for long lines.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_progress-done-notes.png"><img width="602" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_progress-done-notes.png"
       alt="The progress window after a run: analysis done, but some notifications are available, with two notes"></a>
</p>

Closing the progress window during a run stops the run. Only one Preparator run at a time can work in one Fiji; to
run two in parallel, start a second, separate copy of Fiji.

## The output files

Both files are saved in the folder of the input image.

### `<name>_CQP.tif`: the segmented image

It contains **all channels of your image**. The segmented channel replaces the original one at the same position.
The unsegmented copy (if ticked) follows right after it, so the channels behind it move up by one. Example: an image
with 4 channels, cilia in channel 3, segmented with a copy:

| Channel in `_CQP.tif` | Content |
|---|---|
| 1 | channel 1, unchanged |
| 2 | channel 2, unchanged |
| 3 | channel 3, **segmented** |
| 4 | channel 3, unsegmented copy |
| 5 | channel 4, unchanged |

Write these numbers down. You need them in the CiliaQ Editor and in CiliaQ. They are also listed at the end of the
`_CQP.txt` file.

In Fiji, the label above the image tells you what you see. Planes of a segmented channel start with `segm` (or
`segm labels` for ridge detection and expansion from seeds), followed by the original plane's label. CiliaQ v0.2.2
reads this mark and recognizes label channels.

Label channels (ridge detection, expansion from seeds) are shown with many colors, one per object. If an image has
more objects than its bit depth can number, the whole output image is converted to a higher bit depth, with all
values kept.

### `<name>_CQP.txt`: the report

A text file that you can open in any text editor. It contains:

- the date, the image name and **all settings** (this is what the Preparator reads when you load settings again);
- the **thresholds** that the automatic methods calculated, e.g. under "Hysteresis threshold(s) for channel 3" the
  low and the high threshold of each time step (985 and 4803). Compare them between images: a threshold far off from
  the others points to an unusual image;
- **mask metrics** per segmented channel: how many voxels were kept (count and %), and how many of them had an
  original intensity of 0;
- the list *Channels in output image* (see the table above);
- all **warnings, notes and errors** of this image;
- the Preparator and ImageJ versions. Report them in your methods section.

Keep the `_CQP.txt` with your data. It documents exactly how each image was segmented.

## Checking the result

Never take a segmentation on trust. Check a few images of every data set, and always the dimmest and the brightest
ones. The CiliaQ Editor sets up the view below for you, so you can also start the
[Editor](Tutorial-CiliaQ-Editor) just to look and then cancel. Or set it up yourself:

1. Open `<name>_CQP.tif` (*File › Open…*).
2. Open *Image › Color › Channels Tool…*, choose *Composite*, and tick only the segmented channel and its
   unsegmented copy.
3. Move the *c* slider to the unsegmented copy and click *More › Green* in the Channels Tool. Move to the segmented
   channel and choose *More › Magenta*.
4. With the segmented channel selected, open *Image › Adjust › Brightness/Contrast…* and pull the *Maximum* down to
   a few counts, so that every kept voxel is bright magenta. For the copy, lower only the *Maximum* until dim cilia
   are visible. Do not raise the *Minimum*: it hides dim signal.
5. Now: **magenta or white = in the mask; green alone = signal that the segmentation missed.**
6. Go through the planes with the *z* slider. For z-stacks, also look at the side views (*Image › Stacks › Orthogonal
   Views*): a cilium that stands upright looks like a dot from above but extends through several planes.

What to look for:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_tutorial_check_result.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_tutorial_check_result.png"
       alt="Four views of the same region: the original signal; a good result with every cilium covered; a too inclusive one with extra specks; a too strict one with green, uncovered parts of the cilia"></a>
</p>

<p align="center"><em>
How a result looks when you check it as described above: maximum projections of one region of a z-stack. Green: the
unsegmented copy. Magenta: the mask (every segmented voxel at full brightness). White: both.
<b>1. Unsegmented copy:</b> four cilia: a short bright one at the top, one with a dim middle below it, a dim one at
the bottom center and a bright one below that; a few small dots in the background.
<b>2. Good (hysteresis, Triangle / Otsu):</b> every cilium is covered completely, and nothing green is left along
them. Of the dots, only the bright one below the bright cilium is in the mask (as an object of its own). The magenta
rim shows that the mask is a little wider than the bright signal, mostly from the pre-blur. In the whole field: 15
objects.
<b>3. Too inclusive (Triangle alone):</b> the same cilia, plus background dots that became objects (upper right,
left, bottom left). In the whole field: 172 objects, most of them specks.
<b>4. Too strict (Otsu alone):</b> the masks are thin, the dim cilium at the bottom center is mostly green (missed),
and the cilium at the upper left breaks into two pieces. In the whole field: 22 objects.
Scale bar 5 µm. Preprocessing in all panels: pre-blur 2, subtract background 15; binary style, because this image has
a background of exactly 0 (see Segmentation style). Object counts as CiliaQ counts them (voxels that touch, also
diagonally, form one object). Cilia in ASC52telo cells, immunofluorescence, 0.07 µm per pixel, 0.70 µm between
planes. Image credit: Human Protein Atlas; image available from <a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a> (<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, crop, projections and
colors added.
</em></p>

**Ask these questions:**

- **Is every cilium found?** Green alone along a cilium means missed signal.
- **Is every cilium one piece?** A gap splits one cilium into two objects in CiliaQ.
- **Are two cilia joined?** Touching masks become one object (unless the channel is a label image).
- **How wide are the masks?** Much wider than the signal means CiliaQ measures larger volumes and longer lengths.
- **Are there specks?** Small extra objects in the background. A few are fine: CiliaQ removes objects below its
  minimum size, and you can exclude objects later. Hundreds point to a too inclusive setting.

## Which settings for my images?

There is no single best setting for all images. Use this section to pick a start, then check the result and adjust.

### Step 1: what do you want to measure?

| Goal | Start with | Why |
|---|---|---|
| Count cilia and measure their **length** | [Ridge detection](Ridge-detection-in-CiliaQ-Preparator) or [hysteresis](Hysteresis-threshold-in-CiliaQ-Preparator) | ridge detection follows the center line, so lengths are close to the real ones; hysteresis is simpler to set up |
| **Volume, width, shape** or **intensity inside the cilium** | [Hysteresis](Hysteresis-threshold-in-CiliaQ-Preparator), style *Keep intensities* | full-width masks that keep the intensities |
| Cilia that **touch or cross** | [Ridge detection](Ridge-detection-in-CiliaQ-Preparator) (thin lines) or [expansion from ridge seeds](Expansion-from-seeds-in-CiliaQ-Preparator) (full width) | both write label images, so touching cilia stay apart in CiliaQ v0.2.2 ([labels in CiliaQ](Label-images-and-joining-in-CiliaQ)) |
| **Basal bodies** | [Spot detection](Spot-detection-in-CiliaQ-Preparator) in a second channel | one point per basal body; then [basal body detection in CiliaQ](Basal-body-detection-in-CiliaQ) |

**Lengths depend on the method.** Wide masks give longer skeletons and thus longer lengths. Compare lengths only
between images segmented with the same method and settings.

### Step 2: what do your images look like?

For the preprocessing radii of every row, start from
[Choosing the radii for your pixel size](#choosing-the-radii-for-your-pixel-size); the last column names only what
differs.

| Your images | Method | Stack handling | Also consider |
|---|---|---|---|
| **2D ICC IF image** (cultured cells, one plane) | Hysteresis (Triangle / Otsu) | *input image is no stack* | Ridge detection for counts and lengths, or when cilia touch. |
| **3D ICC IF image** (z-stack of cultured cells) | Hysteresis (Triangle / Otsu), as in the recipe above | *maximum-intensity-projection* | Ridge detection with *2D in-focus plane* for lengths. |
| **3D tissue IF image** (dense, uneven, high background) | Hysteresis, or [Canny 3D](Canny-3D-in-CiliaQ-Preparator) for unevenly stained cilia; [LOCAL FRACTION](Fraction-thresholds-in-CiliaQ-Preparator) or [PHANSALKAR](Phansalkar-local-threshold-in-CiliaQ-Preparator) when brightness differs across the field | *maximum-intensity-projection*; *separate threshold for each slice* if brightness changes with depth (not for hysteresis) | A median filter of 1. Expect some hand editing. Touching cilia: ridge detection or expansion from ridge seeds. |
| **Low resolution** (cilia only 1–3 pixels wide) | Hysteresis or ridge detection | as above | Median off, blur at most 1. Or upscale the images 2–3× in Fiji first and choose the radii for the upscaled image (see the [Q&A on the Home page](https://github.com/hansenjn/CiliaQ/wiki#qa-question-and-answer)). |
| **Time-lapse** | as above for the image type | as above | Tick *Threshold every time step independently* if the stain bleaches. |
| **Background of exactly 0** (common with photon-counting detectors) | any | as above | Use a **binary** segmentation style (see [Segmentation style](#segmentation-style)); avoid *Divide by Background*. |

### Step 3: what goes wrong?

| Problem in your images | What helps | Where to read more |
|---|---|---|
| **Dim cilia** next to bright ones; dim cilia missing or broken | hysteresis with an inclusive low threshold (e.g. Triangle); *Divide by Background*; Canny 3D | [Hysteresis](Hysteresis-threshold-in-CiliaQ-Preparator), [Canny 3D](Canny-3D-in-CiliaQ-Preparator) |
| **Unevenly stained cilia** (bright and dim stretches) | a stronger pre-blur (up to about half the cilium width); hysteresis or Canny 3D; in CiliaQ v0.2.2, join pieces across small gaps | [Joining in CiliaQ](Label-images-and-joining-in-CiliaQ) |
| **High background** or other stained structures (cell bodies, mitotic spindles) | *Subtract Background* with a radius several times the cilium width; a stricter high threshold | [Hysteresis](Hysteresis-threshold-in-CiliaQ-Preparator); remove what remains in the [CiliaQ Editor](Tutorial-CiliaQ-Editor) |
| **Grainy, noisy images**; many specks | a median filter of 1 and a pre-blur (see [Choosing the radii](#choosing-the-radii-for-your-pixel-size)) | the method pages, "If the result is not right" |
| **Brightness differs across the field** | *LOCAL FRACTION* or *PHANSALKAR* | [Fraction](Fraction-thresholds-in-CiliaQ-Preparator), [PHANSALKAR](Phansalkar-local-threshold-in-CiliaQ-Preparator) |
| **Touching or crossing cilia** merge into one object | ridge detection or expansion from ridge seeds (label images) | [Ridge detection](Ridge-detection-in-CiliaQ-Preparator), [labels in CiliaQ](Label-images-and-joining-in-CiliaQ) |
| **Standing cilia** (pointing up through the planes; dots from above) | check the side views; a 3D method keeps them as one object through the planes; for ridge detection use *2D in-focus plane* or *3D* | [Ridge detection](Ridge-detection-in-CiliaQ-Preparator), section Z-stacks. CiliaQ's length of an upright cilium is less reliable. |

### Step 4: test, then keep the settings

1. Run two or three typical images, including the dimmest and the brightest.
2. Check them as in [Checking the result](#checking-the-result).
3. Change **one setting at a time** and compare (use the output name with date, so earlier results stay).
4. When the result is good, keep the settings for the **whole data set**, all conditions alike. Load them from the
   `_CQP.txt` of the good run ([next section but one](#using-the-settings-of-an-earlier-run)).

## If the result is not right

| What you see | Try |
|---|---|
| The output is empty or looks random | Check `Channel Nr`. Check the notifications and the threshold in the `_CQP.txt`. |
| Many specks in the background | A stricter method or high threshold; pre-blur 2; median 1. |
| Cilia broken into pieces | A more inclusive method or low threshold; pre-blur 2-3; a larger *Subtract Background* radius. |
| Dim cilia missing | A more inclusive method; *Divide by Background*; hysteresis instead of a single threshold. |
| Masks much wider than the cilia | A stricter method or low threshold; less blur; a smaller pre-blur. |
| Close cilia joined into one object | Less blur; a stricter low threshold; ridge detection or expansion from seeds (labels). |
| The ends of cilia are cut off | The *Subtract Background* radius is too small: make it larger. |
| Large areas become foreground | *Divide by Background* on a zero background, or a CUSTOM threshold of 0: use *Subtract Background*, enter a real threshold. |
| Holes in the masks; note "... have an original intensity of 0" | Use a binary segmentation style. |
| Results differ from those of an earlier Preparator version | Expected for some settings in v0.2.1 (see its release notes). Do not mix results of different versions. |

The page of each method ends with its own "If the result is not right" table.

## Using the settings of an earlier run

Every `_CQP.txt` holds the full settings of its run. To use them again, e.g. for the next images of your data set:

1. Start the Preparator. Under `Preferences`, choose *load preferences from existing CiliaQ Preparator metadata file*.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_preferences-menu.png"><img width="573" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_preferences-menu.png"
       alt="The start dialog with the Preferences menu open: manually enter preferences, load preferences from existing CiliaQ Preparator metadata file"></a>
</p>

2. Press OK and pick the `_CQP.txt` file of the good run. (If you pick the `_CQP.tif` by mistake, the Preparator
   takes the `_CQP.txt` next to it.)
3. The settings are used as they are; the channel dialogs do not open. The output name and *Keep computer awake* come
   from the start dialog. The number format comes from the file (files of v0.2.1 and later save it).

A file that cannot be read completely (e.g. cut off or edited by hand) is refused, with the problem named. Settings
files of versions from v0.0.6 on can be loaded. A file of a version before v0.2.1 loads with a note: some results of
v0.2.1 can differ, so do not merge results of different versions. Settings that did not exist in the older version
keep their defaults; if one of them matters (e.g. for hysteresis in time-lapse images), a dialog asks for it.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_older-settings-note.png"><img width="677" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/prep_v021_older-settings-note.png"
       alt="The note shown when settings of CiliaQ Preparator v0.2.0 are loaded: results can differ; do not merge them with results of earlier versions"></a>
</p>

To see or change a loaded setting, open the `_CQP.txt` in a text editor and read it, then enter the settings by hand
in the dialogs.

## Many images and macros

For a data set, process all images with the same settings in one run: choose *multiple images* in the start dialog
and add the files in the multi-file manager, or open them all and choose *all images open in FIJI*. A failing image
does not stop the run: it gets an ERROR in the progress window, and the next image is processed. After the run, check
that every image has its `_CQP.tif`.

The Preparator can also run from an ImageJ macro, e.g. to process a folder, or on a server without a screen. The
easiest way to get the macro line: *Plugins › Macros › Record…*, run the Preparator once with your settings, and copy
the recorded line. Everything else is on [Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator). The menu
command contains the version (`CiliaQ Preparator v0.2.1`): after an update, change it in your macros.

## Next step

- **Correct the segmentation by hand (optional):** if a few cilia are broken, joined or falsely detected, fix them in
  the [CiliaQ Editor](Tutorial-CiliaQ-Editor). It needs the unsegmented copy. It works on masks (*Keep intensities*
  or binary), not on label images. Or consider instead to later remove them after CiliaQ analysis in your post results investigation, by inspecting what was wrongly detected and ignoring them (only if it is very few and you are sure these cilia don't influence or bias your results).
- **Measure the cilia:** run [CiliaQ](Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ) on the
  `_CQP.tif` (or the Editor's `_CQP_ed.tif`). In CiliaQ, enter the **segmented** channel as the *reconstruction*
  channel (the channel CiliaQ builds the cilia from), using the channel numbers of the `_CQP.tif`. The unsegmented
  copy can serve as an intensity channel. For a label channel (ridge detection,
  expansion from seeds), tick *Contains labels* in CiliaQ v0.2.2 (see
  [Label images and joining in CiliaQ](Label-images-and-joining-in-CiliaQ)). For spot channels of basal bodies, set
  CiliaQ's minimum basal body size to 1 voxel (see [Basal body detection](Basal-body-detection-in-CiliaQ)).

## Error messages

| Message | Reason | What to do |
|---|---|---|
| "Plugin canceled - no image open in FIJI!" | *active image* or *all open images* chosen, but no image is open | open the image, or choose *multiple images* |
| "... the active image had unsaved changes!" / "... is not saved as a file" | the image was changed, created or duplicated in Fiji | save it (*File › Save As › Tiff…*) and run again |
| "... file is an RGB - RGB images cannot be processed!" | a color picture instead of a multi-channel image | use the original microscope file |
| "... requires the 3D ImageJ Suite, which is not installed" | *HYSTERESIS threshold* or *CANNY 3D* without the 3D ImageJ Suite | install it (*Help › Update…*, *Manage update sites*, "3D ImageJ Suite") and restart Fiji |
| "Channel ... is configured twice." | the same channel number in two channel dialogs | each channel only once per run |
| A channel number larger than the image's channels (ERROR, image skipped) | wrong `Channel Nr` | check the channels of that image |
| "A CiliaQ Preparator run is already in progress in this Fiji." | a second run was started while one is working | wait, or use a second copy of Fiji |
| "This image was not processed - no output was written." | a problem with this image (the reason is in the same message) | read the reason; the other images are processed |
| Fiji runs out of memory | large stacks, especially with Canny 3D | give Fiji more memory (*Edit › Options › Memory & Threads…*) or crop the image |

Something else? Ask on the [CiliaQ discussions forum](https://github.com/hansenjn/CiliaQ/discussions) or report it on
the [CiliaQ Preparator issue tracker](https://github.com/hansenjn/CiliaQ_Preparator/issues).

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example images on this page
come from the ciliated cell lines section of the Human Protein Atlas and are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, single channels were taken from the original z-stacks and processed: cropped, projected, and
overlaid with the results and object colours.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
