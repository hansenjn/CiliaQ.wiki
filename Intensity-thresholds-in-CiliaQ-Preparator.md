An *intensity threshold* is the simplest way to segment cilia: every pixel that is brighter than one brightness value,
the **threshold**, counts as part of a cilium; every darker pixel counts as background. CiliaQ Preparator can take this
value from you (*CUSTOM threshold*) or calculate it from the image with one of the 17 **automatic methods** of ImageJ,
such as *Triangle*, *Otsu* or *Li*. This page explains how these methods find their threshold, how they differ on an
image of cilia, how the threshold is applied to z-stacks and time-lapse images, and what the option *Automatic
threshold from the full 16-bit histogram* changes.

**Use a standard threshold when** your cilia are clearly brighter than the background everywhere in the image, and they
are stained evenly. It is fast, easy to check, and the same threshold method can be applied to all images of a data
set. **Consider another method when** one threshold is either too strict for the dim cilia or too inclusive for the
background: [hysteresis](Hysteresis-threshold-in-CiliaQ-Preparator) combines a strict and an inclusive threshold,
[Canny 3D](Canny-3D-in-CiliaQ-Preparator) follows the edges of unevenly stained cilia, and
[PHANSALKAR](Phansalkar-local-threshold-in-CiliaQ-Preparator) or
[FRACTION](Fraction-thresholds-in-CiliaQ-Preparator) adapt to brightness that differs across the field.

**Metaphorical explanation:** think of the image as a landscape in which brightness is height. The cilia are narrow,
high ridges; the background is a lowland with small hills of noise. A threshold floods the landscape with water up to
one level: everything that sticks out of the water belongs to a cilium. If the water level is too low, the hills of
the background stick out too, and the result is full of specks. If it is too high, the low parts of dim cilia are under
water, and those cilia break into pieces or disappear. The automatic methods are different rules for choosing the
water level from the shape of the landscape.

## How an automatic threshold works

All automatic methods look only at the **histogram** of the image: a count of how many pixels have which brightness.
In an image of cilia, almost all pixels belong to the background, so the histogram has one large peak of dark pixels.
The few pixels of the cilia form a long, flat tail towards bright values. Each method applies its own rule to this
histogram and returns one brightness value, the threshold. The positions of the pixels in the image play no role.

ImageJ, and thus CiliaQ Preparator, does not use all 65,536 grey values of a 16-bit image for this. By default, it
first sorts the pixels into **256 bins** between the darkest and the brightest pixel and calculates the threshold from
these 256 counts (see the figure below, bottom right). All histograms in the method figures further down show these
256 bins. CiliaQ Preparator can also use all grey values; see
[the option "Automatic threshold from the full 16-bit histogram"](#the-option-automatic-threshold-from-the-full-16-bit-histogram)
below.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_histogram.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_histogram.png"
       alt="The whole field and an inset, displayed min to max and contrast enhanced, and the histogram of the whole field as all 16-bit grey values and as ImageJ's 256 bins"></a>
</p>

<p align="center"><em>
<b>Top:</b> the whole field after preprocessing (pre-blur 2, Subtract Background 15), as the maximum projection of
the z-stack with the inset enlarged for better visualization
(figures below show the inset but compute on the whole field of view). We show the maximum projection to better
display the cilia even when they span several planes.
The image look-up-table (= what color/brightness each pixel value is assigned to) for the first two panels is set up to display the darkest to the brightest pixel (0 to 31,402).
The third panel shows the same part with enhanced contrast oversaturating the top pixels (above intensity 4,734) for better visibility, as in the other figures on this page.
In this panel, the pixels of two of the 256 bins (see histograms) are coloured to show where the pixels from these bins lie in the
image: cyan (grey values 920 to 1,042) and orange (2,392 to 2,514), which both lie at the cilium-background interface.
<b>Bottom:</b> the histogram of the whole field. <b>Left:</b> all grey values of the 16-bit image, one bin per value.
<b>Right:</b> the same pixels sorted into the 256 bins that ImageJ uses for automatic thresholds. The two coloured
bars are the bins coloured in the image. The grey bar under each axis shows the look-up-table in the top left panels. The tall bars on the left are the background; the long, flat tail holds the cilia and a few bright
dots.
Image: Cilia in ASC52telo cells, immunofluorescence, 2048 × 2048 px, 14 planes, 0.07 µm per pixel, 0.70 µm between planes.
Image credit: Human Protein Atlas; image available from
<a href="https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular">v25.proteinatlas.org</a>
(<a href="https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg">direct link</a>),
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cilia channel only, projection, histograms and
colours added.
</em></p>

Over the past decades, many different methods have been developed to automatically determine the threshold from the image histogram.
CiliaQ Preparator offers the 17 methods implemented in ImageJ (see [the next section](#the-17-automatic-methods)).
To explain how such methods work, we look at three examples in more detail: *Triangle*, *Otsu* and *MinError*.

### Triangle: the largest gap below a line

*Triangle* draws a straight line from the top of the background peak to the brightest end of the histogram. It then
looks for the bin in which the histogram lies farthest from this line, measured orthogonally to it, and sets the
threshold there (by the conventions of ImageJ's code, two bins further). The *Triangle* method is very well suited for the kind of histogram that is often found in cilia images: one large peak and one long tail of few bright pixels.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_triangle.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_triangle.png"
       alt="The Triangle construction on the histogram, and the pixels above the Triangle threshold"></a>
</p>

<p align="center"><em>
<b>Left:</b> the histogram from the background peak to the brightest pixel (dark grey: the counts; light grey: the
same counts on a log scale, where the tail becomes visible), the line (green), the largest gap (orange) and the
threshold (red, 985). The box enlarges the first 16 bins. <b>Right:</b> pixels with intensities above the threshold are marked in magenta. Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### Otsu: the two most different groups

*Otsu* slides over the image histogram trying every possible threshold. For each threshold, the pixels are distributed into a dark and a bright group and *Otsu*
calculates how different the two groups are by calculating how far apart their intensity means are, weighted by how many pixels
each group holds (orange line in figure below). *Otsu* then chooses the threshold at which the two groups differ the most (the highest point of the orange curve in the figure below). *Otsu* works best when the objects and
the background each make up a larger part of the image. Because in our cilia images, the dark group is often huge and the bright
group tiny, *Otsu* is often perceived as rather strict as it drops fainter cilia regions and often traces only the bright parts of the cilia.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_otsu.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_otsu.png"
       alt="The histogram split into a dark and a bright group, the curve of how different they are, and the pixels above the Otsu threshold"></a>
</p>

<p align="center"><em>
<b>Left:</b> the histogram (log scale), split at the threshold into the dark group (blue) and the bright group
(magenta); the triangles above the plot mark the mean brightness of the two groups split by the threshold. The orange curve shows how different
the two groups are for every possible threshold. The chosen threshold (red, 4,803) lies at its highest point. <b>Right:</b> pixels with intensities above the threshold are marked in magenta.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### MinError: where two bell curves cross

*MinError* assumes that the histogram is made of two bell curves (Gaussian curves / Normal distributions), one for the background and one for the objects (i.e., the cilia).
*MinError* fits two bell curves to the histogram and puts the threshold where they cross, i.e. where a pixel is equally likely to
belong to either group. In many cilia images, the cilia are far too few to form a bell curve of their own. The fitted
"bright" curve therefore covers the right flank of the background peak, the two curves cross inside the background,
and the threshold segments much of the background.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_minerror.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_minerror.png"
       alt="The two fitted bell curves on the darkest bins of the histogram, and the pixels above the MinError threshold"></a>
</p>

<p align="center"><em>
<b>Left:</b> A histogram region of the darkest 24 of the 256 bins (linear scale) is shown with the fitted bell curves of the dark group (blue) and the bright group (magenta) overlaid, and the threshold (red, 246) marked where they cross. <b>Right:</b> pixels with intensities above the threshold are marked in magenta.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

### The three methods side by side

On the same histogram, the three thresholds lie far apart, and so do the results. Which threshold suits your
measurement depends on your images; the figure in the next section shows all 17 methods on this image.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_compare.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_compare.png"
       alt="The three thresholds on the histogram of the whole field, and what each keeps in the inset"></a>
</p>

<p align="center"><em>
<b>Top:</b> the thresholds of <i>MinError</i>, <i>Triangle</i> and <i>Otsu</i> marked on the histogram of the whole field. <b>Bottom:</b> pixels with intensities above the threshold are marked in magenta, showing what each method detects as foreground, i.e., cilia.
Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

Note: In CiliaQ Preparator, the threshold is calculated on the image **after preprocessing** (median filter, blur, background subtraction; see the [CiliaQ Preparator tutorial](Tutorial-CiliaQ-Preparator#preprocessing-steps-1-to-5)). The preprocessing therefore changes the histogram and with it the threshold. Only the
decision which pixels belong to the cilia is taken on the preprocessed image: with the segmentation style *Keep
intensities*, the saved pixels keep their original intensities.

### Across multiple images

All automatic methods calculate the threshold anew for every image, from that image's histogram. The histogram, in
turn, depends on what the image contains: the more cilia an image holds, and the denser they lie, the larger the
bright tail becomes compared with the background peak. The same method can therefore give a different threshold on an
image with few cilia than on an image with many, even when the cilia themselves are equally bright. Some methods react
more strongly to this than others.

This matters most for the images at the extremes of your data set: an image with very few cilia, or one with
exceptionally many, can be segmented worse than a typical image with the same method. When you choose a method:

- **Test it on the extremes,** not only on typical images: include the image with the fewest and the one with the
  most cilia, as well as the dimmest and the brightest.
- **Compare the thresholds** between images: each report (`_CQP.txt`) lists the threshold calculated for every image.
  A threshold far off from the others points to an image to look at.

### If your background is zero

When using some microscopes, for example those with photon-counting detectors, or a setting that includes a
detector offset, the background can be exactly 0.
*Subtract Background* (channel settings), and cropped, masked or stitched images, also
create large areas of exactly 0. All these pixels fall into the first bin of the histogram and form a huge peak there.
Several automatic methods then put the threshold at 0 or close to it, so that all background pixels above 0 count as
foreground. This may be fine, if you have only fine cilia covered by non-zero pixels. However, it may also mean that cilia
become wide objects or you detect some background pixels that were not removed but just exceeded the zero intensity.

- **Check the thresholds** in the report (`_CQP.txt`): a threshold of 0 or close to 0 points to a problem.
- **Choose the segmentation style with care.** With *Set intensities above thresholds to maximum possible intensity
  value*, a threshold of 0 turns the whole background into one large object. CiliaQ Preparator warns about this only
  for a *CUSTOM threshold* of 0; for automatic methods, check the mask metrics in the report (`_CQP.txt`): a share of
  kept voxels close to 100 % shows it. See also [Segmentation style](Tutorial-CiliaQ-Preparator#segmentation-style).
  Use *Keep intensities above threshold*, or *Set intensities above thresholds to max unless 0 after preprocessing*, which always keeps pixels that are 0 as background.
- **Compare methods on such images:** methods that look at the shape of the histogram above the zero peak (e.g.
  *Triangle*) can cope better than methods that average over all pixels (e.g. *Mean*), but test this on your images.

### If an image contains no cilia

An automatic method always returns a threshold, even for an image without any cilia. It then splits the background
itself into a darker and a brighter part, and the brightest noise pixels, specks or stained cell bodies become
"cilia". No automatic histogram method can tell that an image is empty: it only sees the histogram, and the histogram of an
empty image still has a brighter end.

This matters most where it hurts the measurement: in conditions with few or no cilia, e.g. a knock-out that
prevents ciliogenesis or a treatment that removes cilia. An automatic threshold then
finds objects in every image, and the condition seems to have cilia that do not exist, often many small, dim ones.

- **Include images with few or no cilia when you choose your settings,** and check the result on them as carefully
  as on images with many cilia.
- **Use one fixed threshold** (*CUSTOM threshold*) when your data set contains such conditions. You can automatically
  determine it on images with cilia in your data set by reading from their `_CQP.txt` reports and then calculate their
  median or average, then apply this value as a fixed threshold to the entire data set,
  so an empty image gives no or only a few objects smaller than cilia.
- **Compare the thresholds** in the reports (`_CQP.txt`): an empty image usually gets a much lower threshold than
  images with cilia. This lets you find empty images, and leave them out, before you run CiliaQ.
- **Remove what remains in CiliaQ:** a minimum cilium size removes small specks (see the
  [CiliaQ tutorial](Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ)), and with a segmented basal body channel,
  *Remove* can exclude objects without a basal body (see   [Basal body detection in CiliaQ](Basal-body-detection-in-CiliaQ)).
- **CiliaQ Preparator does not warn** about empty images for these methods. Only a plane or time step in which all
  pixels have the same value is noted (and left empty with hysteresis).

## The 17 automatic methods

Fiji's [Auto Threshold page](https://imagej.net/plugins/auto-threshold) describes every method with its original publication and shows all of them on example images.

The methods differ in what they assume about the histogram. Most of them were written for images in which the
objects and the background each cover a large part of the image and form two peaks. In images of cilia, the cilia
cover less than 1 % of the pixels, so there is only one peak. This is why the methods give very different thresholds
on the same image (see the figure below), and why some of them fail on such images.

| Group | Methods | Idea |
|---|---|---|
| Two groups of pixels | *Otsu*, *IsoData*, *Default*, *IJ_IsoData*, *Li*, *MinError*, *Moments* | Split the histogram into a dark and a bright group that are each as uniform as possible, or whose averages are as far apart as possible. *Default* and *IJ_IsoData* are ImageJ's own variants of *IsoData*. |
| Two peaks | *Intermodes*, *Minimum* | Smooth the histogram until only two peaks remain, and put the threshold between them (*Intermodes*: in the middle; *Minimum*: at the lowest point). With only one real peak, the result can be anywhere. |
| Information (entropy) | *MaxEntropy*, *RenyiEntropy*, *Yen*, *Huang*, *Shanbhag* | Choose the threshold for which the dark and the bright part of the histogram carry the most information, or blur the boundary between them the least. |
| Simple statistics | *Mean*, *Percentile* | The average brightness of the image (*Mean*), or the brightness that half of the pixels exceed (*Percentile*, which assumes that half of the image is foreground). |
| Shape of the histogram | *Triangle* | The point where the background peak turns into the tail (see *Triangle* above). Made for images with one large background peak and few bright pixels. |

The default of CiliaQ Preparator is *RenyiEntropy*, which often comes out quite strict on cilia. Definitely optimize settings
and don't just proceed with the default.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_methods.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_methods.png"
       alt="The image after preprocessing and the result of each of the 17 automatic methods, sorted from the most inclusive to the strictest threshold"></a>
</p>

<p align="center"><em>
All 17 methods on the same image. The first panel shows the image after preprocessing; the other panels show each
method, sorted from the lowest to the highest threshold, with the threshold and the part of the whole field above it.
<b><i>Huang, Mean, MinError, Percentile</i> (246)</b> and <b><i>Default, IJ_IsoData, IsoData</i> (369):</b> the threshold
lies inside the background peak, so the background noise is segmented too (36 % and 9 % of the field).
<b><i>Shanbhag</i> (616):</b> the cilia and many specks. <b><i>Triangle</i> (985) and <i>Li</i> (1,724):</b> the cilia
and a few round dots; the dim cilium in the lower middle is still whole. <b><i>Otsu</i> (4,803) and <i>Moments</i>
(4,926):</b> only the bright cores of the cilia; the dim cilium is mostly lost. <b><i>MaxEntropy, RenyiEntropy, Yen</i>
(7,266), <i>Intermodes</i> (13,792) and <i>Minimum</i> (25,245):</b> only the brightest parts of the brightest cilia.
Preprocessing and the image as in the figure above. Image credit: Human Protein Atlas, CC BY 4.0, as above.
</em></p>

**What the figure shows about cilia images in general:** methods that expect two groups of similar size often put the
threshold inside the background peak or far out in the tail. Methods that look at where the background ends
(*Triangle*) or that tolerate a small foreground (*Li*) tend to suit cilia better. But the best method depends on the
staining, the noise and the preprocessing, so test it on your own images.

## Finding a method for your images

1. **Set the preprocessing first** (see the
   [CiliaQ Preparator tutorial](Tutorial-CiliaQ-Preparator#choosing-the-radii-for-your-pixel-size)), because it
   changes the histogram and therefore every automatic threshold.
2. **Look at all methods at once in Fiji.** Apply the same preprocessing to a typical image by hand (*Process ›
   Filters › Gaussian Blur…*, *Process › Subtract Background…*), make the maximum projection (*Image › Stacks ›
   Z Project…*, *Max Intensity*), and run *Image › Adjust › Auto Threshold* with the method *Try all* and *White objects
   on black background* ticked. It shows the result of every method side by side.
3. **Check single methods in the Threshold dialog** (*Image › Adjust › Threshold…*): choose the method and tick *Dark
   background*. The red area shows what is above the threshold. CiliaQ Preparator v0.2.1 calculates exactly the
   threshold that this dialog shows for the projection.
4. **Choose the method that keeps the dim cilia whole with the fewest specks.** Specks that are much smaller than a
   cilium can be removed later in CiliaQ with its minimum cilium size.
5. **If no single method works,** but one is too inclusive and another too strict, use them together in the
   [hysteresis threshold](Hysteresis-threshold-in-CiliaQ-Preparator): the inclusive one as the low threshold, the
   strict one as the high threshold.
6. **Run CiliaQ Preparator on two or three typical images,** including the dimmest and the brightest, and check the
   results (see [Checking the result](Tutorial-CiliaQ-Preparator#checking-the-result)).

**CUSTOM threshold:** a fixed brightness value that you enter yourself (*If 'CUSTOM threshold' was selected, specify
threshold here*). It applies to the preprocessed image and is the same for every image and every plane. Use it when you
have determined a good value, e.g. in the Threshold dialog, and want to apply exactly this value to images that were
all acquired and preprocessed in the same way. An automatic method instead adapts the threshold to each image.

## Z-stacks and time-lapse images: stack handling

In a z-stack, the menu *Stack handling* decides from which pixels the automatic threshold is calculated. The threshold
is then applied to every plane.

| Stack handling | The threshold is calculated from | Use it when |
|---|---|---|
| *apply threshold determined in a maximum-intensity-projection* (the default) | the maximum projection of the stack | most z-stacks: every cilium is represented with its brightest values, and the background peak becomes smaller since all the background planes contribute fewer pixels to the histogram  |
| *apply threshold determined in the stack histogram* | all voxels of all planes together | rarely useful unless you have a densely ciliated tissue: the many planes with only background pull most methods towards low thresholds |
| *apply a separate threshold for each slice* (new in v0.2.1) | each plane on its own | the brightness changes strongly with depth, e.g. in thick tissue. Not possible with hysteresis and expansion from seeds, which connect objects through the planes: they use the stack histogram instead, with a note. |
| *input image is no stack* | the first plane only | single 2D images |

For time-lapse images, all time steps are pooled for the threshold unless you tick *Threshold every time step
independently*. Tick it when the staining bleaches or the brightness changes over time; leave it off when the
brightness itself is part of what you measure.

## The option "Automatic threshold from the full 16-bit histogram"

Most microscope images are 16-bit images: their pixels can have 65,536 brightness values. ImageJ, and thus CiliaQ
Preparator by default, does not calculate automatic thresholds from all 65,536 values. It first sorts the pixels into
**256 bins** between the darkest and the brightest pixel of the image and calculates the threshold from these 256
counts. In the image above, the brightest pixel has the value 31,402, so each bin is 123 brightness values wide.
The threshold can only fall on the edge of a bin, and everything inside one bin is treated alike.

Since v0.2.1, the option *Automatic threshold from the full 16-bit histogram (advanced, automatic thresholds only)*
calculates the threshold from all 65,536 values instead. It applies to plain automatic thresholds, to the two
thresholds of hysteresis, and to the thresholds of expansion from seeds.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_16bit.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/threshold_16bit.png"
       alt="The histogram in 256 bins and in all 65,536 values, with the RenyiEntropy and Li thresholds of each, and the four results"></a>
</p>

<p align="center"><em>
The same image (as above) with the usual histogram and with the full 16-bit histogram. Both brightness axes are cut at
8,000 of the 31,402 grey values (the usual histogram shows its first 65 of 256 bins); above 8,000 lies only the thin
tail, beyond all four thresholds. <b>Usual histogram (left):</b> the whole background peak falls into the first two bins, which are
each 123 values wide. <b>Full 16-bit histogram (right):</b> the background peak is visible in
detail; it lies around 200. <b><i>RenyiEntropy</i></b>, the default method of CiliaQ Preparator, gains from the option:
with the usual histogram, its threshold of 7,266 keeps only the brightest cores of the cilia (0.05 % of the field);
with the full histogram, 1,552 keeps all cilia, including the dim one in the lower middle (0.23 %). <b><i>Li</i></b> is
harmed: it moves from 1,724, which kept all cilia, to 297, into the background peak, and segments a fifth of the field
(21 %). The option therefore changes the threshold of each method differently: test it with your method if you cannot find a good threshold. Image credit:
Human Protein Atlas, CC BY 4.0, as above.
</em></p>

On the image of the figures, the option changed the methods as follows:

| Method | Usual histogram (256 bins) | Full 16-bit histogram |
|---|---|---|
| *Triangle* | 985 | 709 |
| *Otsu* | 4,803 | 4,670 |
| *Default*, *IJ_IsoData* / *IsoData* | 369 | 4,664 / 4,669 |
| *Li* | 1,724 | 297 |
| *Moments* | 4,926 | 132 |
| *MaxEntropy*, *RenyiEntropy* / *Yen* | 7,266 | 1,552 / 1,660 |
| *Mean*, *MinError* / *Percentile* | 246 | 239 / 211 |

**When to use the option:** when a few very bright pixels stretch the range so much that the background and the dim
cilia share the first few bins, as in the image above (each bin 123 values wide, the whole background in two bins).
Some methods then find a much better threshold with the full histogram (here *RenyiEntropy*, *MaxEntropy* and *Yen*),
others a worse one (here *Li* and *Moments*). Test the option with the method you chose; *Triangle* and *Otsu* changed
little here.

**Things to know about the option:**
- It has no effect on 8-bit images, on images that are 32-bit after *Divide by Background*, and on other CiliaQ Preparator
  methods (e.g., CUSTOM threshold, Canny 3D, ridge detection, spot detection, PHANSALKAR, FRACTION), where the Preparator
  notifies you about this.
- *Intermodes* and *Minimum* often find no threshold on 65,536 values. CiliaQ Preparator detects this, uses the usual
  histogram instead, and gives a note.
- *Huang* is very slow with the option (about a minute per plane), and *Shanbhag* can be slow too.
- In Fiji's Threshold dialog, the same calculation is used when you tick *16-bit histogram*.

## Things to watch

- **A background of exactly 0:** see [If your background is zero](#if-your-background-is-zero).
- **Results across Preparator versions.** v0.2.1 gives exactly the threshold of ImageJ's Threshold dialog. Earlier
  versions (v0.0.2 to v0.2.0) gave a threshold one bin lower when they ran on ImageJ 1.54g (October 2023) or later,
  so slightly more foreground. Do not pool results of v0.2.1 with results of earlier versions that used the maximum
  projection, a separate threshold for each slice, or *input image is no stack*; the stack histogram is not affected.
- **One threshold for a whole data set?** An automatic method calculates a new threshold for every image. This adapts to
  differences in brightness, but it can also hide real differences: if a treatment makes the cilia brighter, a method
  that adapts to the brightness may partly cancel the effect. If all images were acquired in the same way, compare the
  thresholds in the reports (_CQP.txt) between images and conditions; for a fixed value, use *CUSTOM threshold* (see
  also [Across multiple images](#across-multiple-images) and [If an image contains no cilia](#if-an-image-contains-no-cilia)).

## Macro

In a macro, write the method name as the value of `c1-method`, e.g.:

```
c1-method=[Triangle] c1-stack=[apply threshold determined in a maximum-intensity-projection]
```

Add `c1-16-bit-histogram` for the full 16-bit histogram and `c1-separate-timesteps` to threshold every time step
independently. For a CUSTOM threshold: `c1-method=[CUSTOM threshold] c1-custom-thr=<value>`. The full list of keys is
on the page [Macros in CiliaQ Preparator](Macros-in-CiliaQ-Preparator). The best way to generate a macro string is to
use FIJI's inbuilt macro recorder: Open *Plugins › Macros › Record…*, run the CiliaQ Preparator once with the settings you want, and copy the recorded line. It contains all keys needed to reproduce the run.

## Image credits

Image credit: Human Protein Atlas ([proteinatlas.org](https://www.proteinatlas.org)). The example image on this page
comes from the ciliated cell lines section of the Human Protein Atlas and is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- ASC52telo cells, from the TNPO1 page (antibody HPA073832): image available from [v25.proteinatlas.org](https://v25.proteinatlas.org/ENSG00000083312-TNPO1/subcellular) ([direct link to the image](https://images.proteinatlas.org/73832/2177_D12_84_blue_red_green.jpg)).

For the figures, the cilia channel was taken from the original z-stack and processed: preprocessed, projected, cropped,
and overlaid with the results; the histograms were calculated from the projection.

**Reference:** Hansen et al. (2025). Intrinsic heterogeneity of primary cilia revealed through spatial proteomics.
*Cell*. [doi:10.1016/j.cell.2025.08.039](https://doi.org/10.1016/j.cell.2025.08.039)
