# ![CiliaQ](https://github.com/hansenjn/CiliaQ/blob/master/Webfiles/20200618%20CiliaQ%20Logo%20Small.png?raw=true) Wiki
Welcome to the CiliaQ wiki! Do you want to learn how to apply CiliaQ, how it works, or troubleshoot? Follow one of our [tutorials](https://github.com/hansenjn/CiliaQ/wiki#tutorials) and see our [Q&A section](https://github.com/hansenjn/CiliaQ/wiki#qa-question-and-answer) below.

_Please note that the CiliaQ wiki is continuously revised and extended._

# Tutorials
Since 2026, you can get help from an AI assistant with the [CiliaQ LLM Kit](https://github.com/hansenjn/CiliaQ-LLM-Kit).

We have created written up-to-date tutorials here in the wiki and had created video tutorials a few years ago, hosted on our [CiliaQ YouTube Channel](https://www.youtube.com/channel/UCnox6ECmgSnw4HeT7Ig3s7A). The written tutorials and the method guides below describe the current versions (CiliaQ Preparator v0.2.1, CiliaQ Editor v0.0.4, CiliaQ v0.2.2). The videos were made with earlier versions: the dialogs look different and some functions were not yet implemented, but the core concepts are similar.

## The CiliaQ workflow in steps
1. Installing the software and getting an overview about the CiliaQ workflow
    - To install CiliaQ follow [this guide](https://github.com/hansenjn/CiliaQ/wiki/Installing-CiliaQ)
    - You can also watch [this partially outdated video tutorial on YouTube](https://youtu.be/Dd2OI5pnf5w)
        - Note: Since we generated the video, a new and better way to install the ImageJ 3D Suite has become available. Please follow the [guide](https://github.com/hansenjn/CiliaQ/wiki/Installing-CiliaQ) for installing CiliaQ. The video tutorial, however, also introduces CiliaQ and thus, may still be helpful.
2. CiliaQ Preparator - automatically segmenting cilia from background
    - [Tutorial](https://github.com/hansenjn/CiliaQ/wiki/Tutorial-CiliaQ-Preparator): from your own image to a segmentation, with a guide to choosing a method
    - Settings-specific guides:
        - How [intensity thresholds](https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator) work: the automatic methods (Triangle, Otsu, ...), how to choose one, stack handling, and the full 16-bit histogram.
        - Why, when, and how to use [hysteresis threshold in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Hysteresis-threshold-in-CiliaQ-Preparator).
        - Why, when, and how to use [Canny 3D in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Canny-3D-in-CiliaQ-Preparator).
        - Why, when, and how to use [ridge detection in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Ridge-detection-in-CiliaQ-Preparator) (filaments such as cilia, from v0.2.1 on).
        - Why, when, and how to use [spot detection in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Spot-detection-in-CiliaQ-Preparator) (basal bodies, from v0.2.1 on).
        - Why, when, and how to use [expansion from seeds in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Expansion-from-seeds-in-CiliaQ-Preparator) (touching objects, from v0.2.1 on).
        - Why, when, and how to use the [Phansalkar local threshold in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Phansalkar-local-threshold-in-CiliaQ-Preparator) (from v0.2.1 on).
        - Why, when, and how to use [fraction thresholds in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Fraction-thresholds-in-CiliaQ-Preparator) (from v0.2.1 on).
        - How to run CiliaQ Preparator [from macros](https://github.com/hansenjn/CiliaQ/wiki/Macros-in-CiliaQ-Preparator).
    - Extended tutorials:
        - How to find good CiliaQ Preparator settings for your data set? Learn how you **optimize CiliaQ Preparator settings** to your image by following us while we search for good CiliaQ Preparator settings to obtain a good segmentation of cilia and background (Note that these were developed with an older version of CiliaQ Preparator that did not include newer methods like Ridge detection or local threshold methods):
             - [Example 1: A 2D image acquired from cilia on cultured cells](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets%3F)
             - [Example 2: A 3D image acquired from cilia on cells in a tissue](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets-(2)%3F#how-to-find-an-appropriate-segmentation-method-for-my-data-sets-example-2)
             - [Example 3: A 3D image acquired from cilia in cell culture whose intensity largely varied (high background signals, low signal to noise ratio)](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-Finding-better-segmentation-settings-(Example-3))

3. CiliaQ Editor - editing segmentations
    - [Tutorial](https://github.com/hansenjn/CiliaQ/wiki/Tutorial-CiliaQ-Editor)
4. CiliaQ - detecting and quantifying cilia from the segmented image and visualizing results
    - [Tutorial](https://github.com/hansenjn/CiliaQ/wiki/Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ)
    - New functions from CiliaQ v0.2.2 on:
        - [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ): keep touching cilia apart, join the pieces of a broken cilium, and link cilia across time.
        - [Basal body detection in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Basal-body-detection-in-CiliaQ): detect basal bodies, pair them with cilia, and track them in time-lapse images.
        - [Running CiliaQ from a macro](https://github.com/hansenjn/CiliaQ/wiki/Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ#running-ciliaq-from-a-macro), e.g. for a folder of images or on a server without a screen.
5. Understand the parameters and interpret the results with your own custom workflow or using CiliaQ Explorer
    - Read the [tutorial on CiliaQ output parameters](https://github.com/hansenjn/CiliaQ/wiki/CiliaQ-Output-Parameters), which describes where to find them in the output file, how they are calculated, and how they can be interpreted.
    - Additionally, in 2025, we introduced CiliaQ Explorer, which can help you simply explore your results and perform quality control as well as statistics on them. For more details read [Burgdorf et al., 2025](https://doi.org/10.1016/j.xpro.2025.104128) and see the [CiliaQ Explorer github repository](https://github.com/burgdorfd/CiliaQ-Explorer).

## Learning CiliaQ analysis - run an example data set
Try analyzing images with CiliaQ with our [example data sets](https://github.com/hansenjn/CiliaQ/tree/master/Examples/), providing images with instructions on how to analyze them.

# Q&A: Question And Answer
We provide Questions & Answers for commonly asked questions to help you perform and optimize your CiliaQ analysis. If you want to submit additional questions of common interest, please let us know (e.g. by e-mail to: jan.hansen (at) uni-bonn.de).

## Q&As for image generation
### How should I set up my microscope for creating images for CiliaQ analysis?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-should-I-set-up-my-microscope-for-creating-images-for-CiliaQ-analysis%3F).

### Should I use (non-confocal) epifluorescence microscopy or confocal microscopy?
Read [this related wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-should-I-set-up-my-microscope-for-creating-images-for-CiliaQ-analysis%3F).

### Should I use 2D or 3D imaging?
Read [this related wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-should-I-set-up-my-microscope-for-creating-images-for-CiliaQ-analysis%3F).

### Do I need to preprocess my data for CiliaQ analysis (export as .tif, split channels)?
No, thanks to FIJI's inbuilt bioformats tool, CiliaQ can directly process raw microscopy files (e.g., .lif, .nd2, .czi) or .tif files. CiliaQ can process multi-channel, multi-z-plane (multi-slice), and/or multi-frame (time point) stacks and analyze cilium intensity across multiple channels in the image. It is optimal to run CiliaQ right on those raw files.

## Q&As for installations and troubleshooting technical errors
### How to install a specific version of a CiliaQ plugin?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-install-a-specific-version-of-a-CiliaQ-plugin%3F)
### How to solve that the Plugin Installer throws a java.io.FileNotFoundException during installation of the CiliaQ plugins?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-solve-that-plugin-installer-throws-FileNotFoundException-during-installation-of-the-CiliaQ-plugins%3F)
### How to solve java.lang.NullPointerException in CiliaQ Preparator?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-solve-java.lang.NullPointerException-in-CiliaQ-Preparator%3F)

## Q&As for improving and understanding analyses with CiliaQ
### Most of my analyzed cilia show more than one branch - does this mean tracking of the cilia is incorrect?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-Most-of-my-analyzed-cilia-show-more-than-one-branch---what-does-it-mean%3F).

### After CiliaQ analysis, some cilia are labeled with grey numbers in the 3D output file. For these cilia, no results appear in the output files. How can I retrieve the results for these cilia?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-After-CiliaQ,-results-for-cilia-labeled-grey-in-the-3D-output-images-are-not-output.-Why%3F).

### How are the cilia numbered in the output txt-files?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-are-the-cilia-numbered-in-the-output-txt-files%3F).

### Touching cilia are fused / detected as one object. How can I keep them apart?
From CiliaQ Preparator v0.2.1 and CiliaQ v0.2.2 on: segment the cilia with ridge detection or expansion from seeds in CiliaQ Preparator. These methods give every cilium its own value (a label image). In CiliaQ, make sure to activate the checkbox *Contains labels* for that channel since otherwise labels will not be kept apart if they touch. Read [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ).

### One cilium comes out as several pieces. How can I join them?
From CiliaQ v0.2.2 on, *Join pieces closer than* joins the pieces of a cilium across a small gap, and its length runs across the gap. Note though that increasing the radius for joining can also fuse adjacent neighboring cilia and requires fine-tuning and careful validation of settings. Read [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ#joining-the-pieces-of-a-cilium).

### How can I run CiliaQ from a macro, e.g. for a folder of images or on a server?
From CiliaQ v0.2.2 on, every setting can be given in a macro, and CiliaQ also runs headless (without a screen). Read [Running CiliaQ from a macro](https://github.com/hansenjn/CiliaQ/wiki/Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ#running-ciliaq-from-a-macro). For CiliaQ Preparator, read [Macros in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Macros-in-CiliaQ-Preparator).

### Which automatic threshold method should I choose?
There is no method that works best for every image. Read [Intensity thresholds in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator): it explains how the methods find their threshold, shows all 17 on one image of cilia, and describes how to choose one for your images. Note that the default method, *RenyiEntropy*, is often rather strict on images of cilia.

### Some images of my data set have very few or no cilia. What should I watch out for?
If you use an automatic threshold method, note that an automatic threshold method calculates a threshold for every image, even for an image without cilia, and then segments background as "cilia". Read [Across multiple images](https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator#across-multiple-images) and [If an image contains no cilia](https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator#if-an-image-contains-no-cilia).
For other methods, like Ridge detection or spot detection, also consider that empty images can be wrongly segmented if automatic determination of parameters is applied (see the corresponding method pages).

### How and when could I use a manual threshold in CiliaQ Preparator?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-and-when-could-I-use-a-manual-threshold-in-CiliaQ-Preparator%3F).

### When I run CiliaQ on a 2D image I cannot see a single cilium in the output results files. Why?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-When-I-run-CiliaQ-on-a-2D-image,-the-results-files-are-missing-results.-Why%3F).

### For some cilia, I obtain no cilium length value, with the # of found skeletons value equal to 0. Why? And how to fix it?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-Some-cilia-have-no-cilium-length-value.-Why%3F) (This answer also provides insight into how the cilium length is measured and why the cilium length measurements by CiliaQ may be a little bit shorter than manual measurements).

### The detected ciliary objects (```_RP_3D.tif``` file) are much wider and deformed compared to how I see the cilia in the image? Why?
Read [this wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-The-detected-ciliary-objects-(_RP_3D.tif-file)-are-much-wider-and-deformed-compared-to-how-I-see-the-cilia-in-the-image%3F-Why%3F).

### I am using non-confocal epifluorescence microscopy and get wrong length estimates. What could be the reason?
Read [this related wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-The-detected-ciliary-objects-(_RP_3D.tif-file)-are-much-wider-and-deformed-compared-to-how-I-see-the-cilia-in-the-image%3F-Why%3F) to see how to deal with off-focus blur in such images and set appropriate segmentation settings.

### What should I consider when I analyze images from a non-confocal fluorescent microscope?
Read [this related wikipost](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-The-detected-ciliary-objects-(_RP_3D.tif-file)-are-much-wider-and-deformed-compared-to-how-I-see-the-cilia-in-the-image%3F-Why%3F) to see how to deal with off-focus blur in such images and set appropriate segmentation settings.

### What segmentation style should I use?
CiliaQ Preparator offers three segmentation styles (the third from v0.2.1 on):

<p>
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/02d_channel-settings_segmentation-style-menu.png"><img width="700" alt="The three segmentation styles of CiliaQ Preparator v0.2.1" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/02d_channel-settings_segmentation-style-menu.png" /></a>
</p>

Which one should I use when?

#### Use "Keep intensities above threshold" when you want to measure marker intensity values
The advantage of using the option "Keep intensities above threshold" is useful to preserve intensity information in the mask that can be quantified by CiliaQ. To assess the output mask, you will however need to adjust the Look Up Table, since for the detected cilia the intensity information is kept in the mask (you can do that by opening the image in CiliaQ Editor or manually in ImageJ/FIJI, see [Example](https://github.com/hansenjn/CiliaQ/tree/master/Examples/MEF%20SAG-treated) for how to do that manually).

#### Use the option creating a "binary image" if you don't need marker intensity measures, your background intensity level in the image is actually "0", or you use Leica microscopes with HyD detectors
If you don't need to read intensity information from the "reconstruction" / "marker" channel, you could use the "binary image" option, which makes it easier for you to scrutinize the mask generated by CiliaQ Preparator.
Also, if your image background values are actually "0" (e.g., when using microscopes with noise-free detectors, such as Leica HyD detectors), you should use a "binary image" option, since otherwise gaps in the marker staining may not be included in the mask if they have a zero intensity value. What a zero background does to automatic thresholds is explained in [If your background is zero](https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator#if-your-background-is-zero).

#### Use "Set intensities above thresholds to max unless 0 after preprocessing" when large parts of your image are "0" and the threshold can be 0 or lower (from v0.2.1 on)
This option also creates a binary image. The difference to the other binary option is that voxels with an intensity of 0 after preprocessing always remain background, even if the threshold is 0 or lower. With the other binary option, such a threshold would turn the entire zero background into foreground, i.e., into one large object. Use this option when large areas of your image are exactly 0, e.g., the black borders of a stitched, cropped or masked image, or the background after *Subtract Background*.

For channels segmented with ridge detection, spot detection or expansion from seeds, the segmentation style does not change the output values. Ridge detection always writes for each detected object its own unique identifier number into the image's pixel values (generating a so-called "label image"). Spot detection marks each spot with a single voxel, which get's the maximum possible pixel value (generating a binary image). For expansion from seeds, generating a label image, the third segmentation style can still matter when expanding the objects: voxels that are 0 after preprocessing would be kept out of the object extent if the third segmentation style was selected (see [Expansion from seeds](https://github.com/hansenjn/CiliaQ/wiki/Expansion-from-seeds-in-CiliaQ-Preparator)). For all other channels of the same image, the segmentation style applies as usual.

### How can I clean CiliaQ output data (e.g., delete false-positives such as mitotic spindles or cytokinetic bridges)?
Since Summer 2025, there is an additional plugin available that assists you in "cleaning" CiliaQ output files, i.e., removing false positives such as mitotic spindles or cytokinetic bridges in images resulting from stainings for acetylated tubulin as a cilia marker. The plugin was developed by the Pazour lab. Check out their publication for more details: 

> Jeffrey J Anuszczyk, Michael W Stuck, Thibaut Eguether, Gregory J Pazour. DeleteROI for Cleaning CiliaQ Output of Non-ciliary Contamination. *MicroPubl Biol*. **2025**. Aug 14:2025. DOI: [10.17912/micropub.biology.001670](https://dx.doi.org/10.17912/micropub.biology.001670)

### How can I simply explore CiliaQ output files and summarize results?
In 2025, we additionally introduced CiliaQ Explorer, a python based software to load CiliaQ output files, run automatic quality control, and create first overview plots and statistics. For more details see the STAR Protocols publication introducing CiliaQ Explorer:
> Burgdorf D, Yüksel S, Sieckmann K, Hansen JN, Wachten D, Jurisch-Yaksi N. Protocol for measuring cilium length using 3D confocal fluorescence microscopy, CiliaQ software, and a quality control pipeline. *STAR Protoc*. **2025** Oct 8;6(4):104128. doi: [10.1016/j.xpro.2025.104128](https://doi.org/10.1016/j.xpro.2025.104128).

### My image has a low resolution and thus, my cilia are only 1–3 pixels wide and often break into pieces in CiliaQ. How can we improve this?
At low resolution (e.g. tissue scans at about 1 µm per pixel) a cilium is only 1–3 pixels wide and 2-15 pixels long. **Upscaling the images 2–3× before the Preparator can help** (*Image › Scale…*, bilinear or bicubic interpolation, all planes). Upscaling adds no information, but it gives the detectors more pixels across each cilium to "better connect" cilia. Consider adjusting all scale dependent parameters (e.g., radii, diameters) in CiliaQ Preparator and CiliaQ accordingly for the upscaled image, and
check under *Image › Properties* that the pixel size was scaled too, so CiliaQ's µm values stay right. Memory and run
time grow with the pixel count (9× in 2D at 3×).


