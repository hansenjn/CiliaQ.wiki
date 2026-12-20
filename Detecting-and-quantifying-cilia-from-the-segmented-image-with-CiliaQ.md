Here we provide an overview about the third step in the CiliaQ workflow: using the "CiliaQ" plugin to quantify the segmented image and retrieve results for all cilia in the image.

CiliaQ reconstructs the ciliary objects based on the image prepared by CiliaQ Preparator and CiliaQ Editor, quantifies them, and visualizes the results.

<p align="center">
<i>Tutorial written by Muskan Gupta and Jan N. Hansen in December 2021. Updated for CiliaQ v0.2.2 in December 2026.</i>
</p>

***

<p align="center">
<i>Prefer a video? <a href="https://youtu.be/5xMBitze0wA">Watch the video tutorial on YouTube</a>.
   Note though that it was made with an earlier version. Colors, layouts,  and buttons may differ and more functions have been added, but the ideas are the same. After watching the video, also read this page.</i>
   <br><br>
   <a href="https://youtu.be/5xMBitze0wA"><img src="https://img.youtube.com/vi/5xMBitze0wA/hqdefault.jpg" width=200px></a>
</p>

***

## Setting up CiliaQ
Use CiliaQ to analyze the “_CQP.tif” image from CiliaQ Preparator or, if the CQP image has been edited, the “_CQP_ed.tif” image from CiliaQ Editor with CiliaQ.

To launch CiliaQ, go to Plugins > CiliaQ > CiliaQ v0.2.2 in your FIJI / ImageJ (the menu entry carries the version number).

After an update, a *What's new* dialog lists the changes of the new version once. Read it: some changes alter results, so do not pool results of different CiliaQ versions. Tick *Do not show this again until the next update* to silence it.

A first dialog will pop up for adjusting more general settings:
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171730462-0db402d3-43bd-47a9-8f97-eae9bb28cd1c.png"><img src="https://user-images.githubusercontent.com/27991883/171730462-0db402d3-43bd-47a9-8f97-eae9bb28cd1c.png"></a>
</p>

In the following we explain what each setting in the dialog means:

---

**Process:**
There are 3 options available.

**A)** Multiple Images: If you select this option, the multiple images dialog will pop up as soon as you have finished setting all analysis parameters in the dialogs and will allow you to create a list of files to be processed.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171730923-77208c69-9a2e-49d6-956f-67cd0beb4584.png"><img src="https://user-images.githubusercontent.com/27991883/171730923-77208c69-9a2e-49d6-956f-67cd0beb4584.png"></a>
</p>

All you need to do is adding your files to the list which you can do in two ways: 
- Select files individually.
- Select files by pattern - select a folder and list those files from the folder that match a certain file name pattern. Subfolders are searched too. A file matches if its name contains the pattern; `*` stands for any text, and an empty pattern selects every file. Example: to analyze the output images of CiliaQ Preparator, enter `_CQP*.tif`. If the folder also holds the results of an earlier CiliaQ run (e.g. `..._CQP_CQ_RP.tif`), enter `_CQ_` as the pattern of files to exclude them, since they otherwise can match, too.

By either method you will generate a list of files.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171731520-e49fc1c0-9bd8-4741-8d00-4ff6dbe135ca.png"><img src="https://user-images.githubusercontent.com/27991883/171731520-e49fc1c0-9bd8-4741-8d00-4ff6dbe135ca.png"></a>
</p>

By start processing the analysis will start.

**B)** Active image in FIJI: This option will provide you the opportunity to process only the currently opened front-most image in FIJI.

**C)** All images open in FIJI: Here all the images that are open in FIJI will be processed, one after the other.

Note: Generally, when subjecting multiple images to CiliaQ, the plugin will process the images one after the other. This “batch-processing” is particularly helpful for large data sets, as it allows you to run, e.g., 100 images just by one click and then, as no further user interaction is required, you can spend the time while the images are processed with something else. If you want to automate large CiliaQ runs and run multiple files in parallel on a server, you can use CiliaQ headless and call it via macros - further guidance is available on the wiki page explaining how to [run CiliaQ from a macro](https://github.com/hansenjn/CiliaQ/wiki/Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ#running-ciliaq-from-a-macro).

---

**Calibration settings:** If the image does not contain any calibration information, check the check box “manually calibrate image” and enter the calibration information for all images to be analysed.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171732656-8f68abef-00dc-4b32-8a51-5025c0b738bb.png"><img src="https://user-images.githubusercontent.com/27991883/171732656-8f68abef-00dc-4b32-8a51-5025c0b738bb.png"></a>
</p>

Note: You can check the calibration information for an opened active image in FIJI via Image > Properties. If the image is calibrated you see a unit like “micron” written (if it is not calibrated, there will be "pixel" written).

<p align="center">
   <i>Properties dialog for a calibrated image (left) and an uncalibrated image (right).</i>
   <br>
   <a href="https://user-images.githubusercontent.com/27991883/171732948-a85f6e10-5568-44d3-849f-00ca785885bd.png"><img src="https://user-images.githubusercontent.com/27991883/171732948-a85f6e10-5568-44d3-849f-00ca785885bd.png"></a>
   <a href="https://user-images.githubusercontent.com/27991883/171733230-1b8243e8-ae9b-47b4-b319-9a6bfc38b99f.png"><img src="https://user-images.githubusercontent.com/27991883/171733230-1b8243e8-ae9b-47b4-b319-9a6bfc38b99f.png"></a>
</p>

Alternatively, you can see whether the image is calibrated in the status bar of an opened image on the top of the image window:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171733658-481fa12f-8b9f-49a1-b96d-3918e6319505.png"><img src="https://user-images.githubusercontent.com/27991883/171733658-481fa12f-8b9f-49a1-b96d-3918e6319505.png"></a>
</p>

---

**Detection settings:** There are 2 options available.
A) Manually enter preferences: If you select this option, you can enter preferences manually in a second dialog that pops up after confirming this dialog.
B) Load preferences from an existing CiliaQ results file (ending "..._CQ.txt"), e.g. to repeat the settings of an earlier analysis: 

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171733895-c21c8edc-f0c8-46ce-83dd-dad6af5181d0.png"><img src="https://user-images.githubusercontent.com/27991883/171733895-c21c8edc-f0c8-46ce-83dd-dad6af5181d0.png"></a>
</p>


Both ways are explained below:

**A)** Manually enter preferences: If you select this option, you can enter preferences manually in a second dialog that pops up after confirming this dialog. From v0.2.2 on, this dialog has five sections: *Cilia*, *Intensity measurements*, *Basal bodies (BBs)*, *Skeleton-based results* and *Time-lapse*. They are explained below in this order.

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/CiliaQ_v022_detection-preferences.png"><img width="700" alt="The detection preferences of CiliaQ v0.2.2" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/CiliaQ_v022_detection-preferences.png"></a>
</p>

**Cilia (mask, reconstruction channel)**

* **Channel:** the channel of the segmented cilia (the "reconstruction channel"). Every voxel above 0 belongs to a cilium.
* **Contains labels (intensity value = cilium ID)**, new in v0.2.2: tick this if the channel is a *label image*, in which every cilium has its own value, e.g. from ridge detection or expansion from seeds in CiliaQ Preparator v0.2.1. Then only voxels with the same value form one cilium, so touching cilia stay apart. Leave it off for a normal segmentation (a mask). CiliaQ does not tick it by default, but it notes when CiliaQ Preparator marked the channel as labels and the box is off. Read more: [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ).


* **Increase range for connecting:** this setting determines which mode is used to connect adjacent voxels to form a cilium object (in a label image: adjacent voxels with the same value). 
   * If the box is checked, CiliaQ will connect a voxel in the image to all direct (blue voxels in image below) and diagonally adjacent voxels (orange voxels in image below) to form a cilium object.
   * If the box is not checked, diagonally adjacent voxels (orange in image below) will not be connected but only directly adjacent voxels (blue).
   * [![10](https://user-images.githubusercontent.com/27991883/171736850-a8619808-f533-4bb6-b30f-d807f4ec0e2e.png)](https://user-images.githubusercontent.com/27991883/171736850-a8619808-f533-4bb6-b30f-d807f4ec0e2e.png)
   * The “increase range” function is helpful when the image features a bad signal-to-noise-ratio or when cilia are incompletely labeled and contain small gaps in labeling. 
   * However, the “increase range” function also features the disadvantage that noise voxels can be added to cilium objects and can cause erroneous length detection.
   * Example:

<p align="center">
   Segmented channel (white: positive, “ciliary” voxels, black: background voxels):
   <br>
   <a href="https://user-images.githubusercontent.com/27991883/171737537-7ab7cf17-bf24-47be-9292-64ac0ee5773e.png"><img src="https://user-images.githubusercontent.com/27991883/171737537-7ab7cf17-bf24-47be-9292-64ac0ee5773e.png"></a>
   <br>
   Detected cilium object when “increase range” option is selected:
   <br>
   <a href="https://user-images.githubusercontent.com/27991883/171737534-3244603a-b30b-4a18-99c2-e00e9c1df5df.png"><img src="https://user-images.githubusercontent.com/27991883/171737534-3244603a-b30b-4a18-99c2-e00e9c1df5df.png"></a>
   <br>
   Detected cilium object when “increase range” option is not selected:
   <br>
   <a href="https://user-images.githubusercontent.com/27991883/171737532-094b3470-fbfb-4423-a9d5-2b0875acd956.png"><img src="https://user-images.githubusercontent.com/27991883/171737532-094b3470-fbfb-4423-a9d5-2b0875acd956.png"></a>
   <br>
   Image sources: Hansen, et al. CiliaQ: a simple, open-source software for automated quantification<br>of ciliary morphology and fluorescence in 2D, 3D, and 4D images. <i>Eur. Phys. J. E</i> 44, 18 (2021).<br><a href="https://doi.org/10.1140/epje/s10189-021-00031-y">doi: 10.1140/epje/s10189-021-00031-y</a>. Licensed under <a href=https://creativecommons.org/licenses/by/4.0/>CC BY 4.0</a>.
</p>

* **Minimum cilium size [voxel]:** Estimate the minimum size of a cilium: All cilium objects containing fewer voxels than the minimum specified here will be considered as noise and removed from the image. Note that a cilium traced by ridge detection (a thin line) has far fewer voxels than a full-width mask: check this value when you change the segmentation method.

* **Join pieces closer than [calibrated unit] (0 = off)**, new in v0.2.2: a gap in the staining or in the segmentation can split one cilium into pieces. Pieces whose closest voxels lie within this distance (in the image's unit, e.g. µm) become one cilium, and its skeleton is bridged across the gap, so the length runs through it. In a label image, only pieces with the same label join. A piece smaller than the minimum cilium size joins only a piece of at least that size, so specks cannot chain into long objects. Start with about the largest gap you see inside a cilium (often 0.3-1 µm), and check that no two neighboring cilia are joined. A value below 0 switches joining off (a line in the Log window says so; the run goes on). Read more: [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ#joining-the-pieces-of-a-cilium).

* **Removing incomplete objects at the image borders:** CiliaQ allows to exclude objects that do not lie completely within the imaged field of view. Objects contacting the image borders in x, y, and z are automatically removed if the following option is set as follows:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171739120-ed7a4e19-d6ac-468c-8464-23d07e34ec24.png"><img src="https://user-images.githubusercontent.com/27991883/171739120-ed7a4e19-d6ac-468c-8464-23d07e34ec24.png"></a>
</p>

* Note on **2D images**: in an image with one plane, every object touches the z border. From v0.2.0 on, CiliaQ therefore switches the two options that look at the z border to “cilia touching x or y borders” for 2D images, with a note. In earlier versions, change the option yourself, because otherwise no cilia will be analyzed.

**Intensity measurements**

* **Measure A, Measure B, Channels A | B:** CiliaQ can measure the intensities in up to two further channels of the image, called “A” and “B” in the output files, e.g. the stain of a protein of interest. Tick the channels you want to measure and enter their channel numbers.

* Note: Here, the channel position in the “_CQP.tif” or “CQP_ed.tif” image need to be specified – do not specify the position here that corresponds to the channel position in the raw microscopy file! If you are not sure, which channel is which channel nr in the CQP.tif file, have a look at the CQP.txt file and you will find a list which channel from the raw image file has ended up in which channel in the CQP.tif file.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171736254-998c8453-331a-41a9-b3df-af15b1007ff5.png"><img src="https://user-images.githubusercontent.com/27991883/171736254-998c8453-331a-41a9-b3df-af15b1007ff5.png"></a>
</p>

* Measure intensities in an unsegmented channel, e.g. the copy that CiliaQ Preparator keeps with *Include also an unsegmented copy of the channel*. The values of a label image or of a binary mask are no intensities (from v0.2.2 on, CiliaQ notes it when channel A or B holds a single value).

* **Segmented intensity channels:** CiliaQ allows to analyze channels as “intensity A” or “intensity B” channels that are segmented like the reconstruction channel. This allows to determine the overlap of the ciliary 3D object with objects in these segmented intensity channels. To this end, CiliaQ also offers to perform noise removal (*Minimum size [voxel] (relevant if segmented, 1 = off)*) and to choose whether objects in channels A and B are connected with or without the “increase range” function (*Increase range for connecting (relevant if segmented)*).

* Note: Leave the minimum size for A and B at 1 if you do not provide segmented intensity channels.

**Basal bodies (BBs)**

* **BB stain** and **Channel:** if a channel of your image shows the basal bodies, choose how CiliaQ uses it:
   * *not available - ignore channel ID specified below*: no basal body channel.
   * *available - use channel to orient cilia*: the end of each cilium nearer to the basal body stain is its base, so the intensity profiles run from base to tip.
   * *segmented - detect and quantify BBs from channel (set-up detection in next dialog)*: the channel is segmented, e.g. with spot detection in CiliaQ Preparator v0.2.1. CiliaQ detects each basal body, pairs it with a cilium, measures it, and can remove cilia without a basal body. A second dialog asks for the details; its *Help* button opens [Basal body detection in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Basal-body-detection-in-CiliaQ). From v0.2.2 on, this also works in time-lapse images (the basal bodies are tracked).

* **Skeleton-based results** (*Determine skeleton-based results*, *Gauss sigma before skeletonization XY | Z (0 = off)*): Skeletonization is used to determine the ciliary center line. The skeleton determines the length of the cilium and intensity profiles along the central track (“skeleton”) of the cilium. To avoid that the skeleton gets side branches or additional kinks (falsifying the results), a Gauss filter is applied before skeletonization to smoothen the surface of the ciliary object. The Gauss filter should be used when length estimations do not properly work (e.g. skeletons show side kinks or >1 branches).

* Note: Usually, a Gauss filter is applied only in XY and at sigma values of 1 or 2. Make sure you use the identical sigma value for all data from the same dataset. Total length values might slightly vary among results from different sigma (see also Fig. 1 of the original CiliaQ publication).

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/162586419-af173e9e-9210-4cfc-81c1-0cbdf795edb8.png"><img src="https://user-images.githubusercontent.com/27991883/162586419-af173e9e-9210-4cfc-81c1-0cbdf795edb8.png" width=600px></a>
   <br>
   Source: Hansen, et al. CiliaQ: a simple, open-source software for automated quantification<br>of ciliary morphology and fluorescence in 2D, 3D, and 4D images. <i>Eur. Phys. J. E</i> 44, 18 (2021).<br><a href="https://doi.org/10.1140/epje/s10189-021-00031-y">doi: 10.1140/epje/s10189-021-00031-y</a>. Licensed under <a href=https://creativecommons.org/licenses/by/4.0/>CC BY 4.0</a>.
</p>

* **Smooth the skeleton path over the reference distance (length, profiles, tangents)**, new in v0.2.2, on by default: the skeleton runs from voxel to voxel, so its path can zigzag, depending on the image resolution and noise level of the image, most of all between the planes of a z-stack. Think of a ramp drawn on squared paper: counted square by square along its steps, it comes out too long; measured along the slope, it is right. Smoothing measures along the slope: the path is smoothed over the *reference distance* (see below) before the length, the bending index, the intensity profiles, the tangents and the curvature are computed. In tests, tilted cilia were measured 21-26 % too long without smoothing, and within -1 to +6 % with it (medians). Keep the reference distance at about 1 µm: a larger distance also smooths real bends, so curved cilia get shorter. Switch smoothing off only to compare with results of v0.2.1 or older, which had no smoothing, and do not pool lengths measured with and without it.

* Note: the length of **cilia that stand upright** (along z) is less reliable. In a z-stack, the planes lie farther apart than the pixels, so the skeleton of an upright cilium shrinks to a short stub, and its mask is longer than the cilium by the blur of the microscope along z. This is too large extent due to how light spreads in the microscope (in the z direction all points are blurred more by the point spread function than in xy) and can for now not be compensated by CiliaQ. If you have only standing cilia, you could consider using the *Maximum span* parameter (see the [output parameters](https://github.com/hansenjn/CiliaQ/wiki/CiliaQ-Output-Parameters)) instead of the length measurement and carefully validate that it gives correct results.

* **Tangent and curvature calculation:**  CiliaQ calculates and outputs the tangent vector and the local curvature for each ciliary point. 
   * How are tangents determined and curvatures calculated?
      * For each ciliary skeleton point: the tangent is formed as the vector from the point at a specific arc length distance upstream on the cilium to the point at a specific arc length distance downstream on the cilium. The tangent vector is then normalized to a length of unity. This specific distance of the point for which the tangent vector is calculated to the points used to calculate the tangent vector is set here.
      * The setting is called *Reference distance (curvature, smoothing) [calibrated unit]*. From v0.2.2 on, the same distance also sets how much the skeleton path is smoothed (see above).
      * Tangent vectors up- and downstream of the point of interest are used to determine the curvature. The distance between the two points used is defined by the parameter setting, as well.     
   * Note: The parameters tangent vector and curvature are relevant only for specific applications in the physics community. Since the reference distance also sets the skeleton smoothing (from v0.2.2 on), keep it at the default value of 1 µm for standard applications.

**Time-lapse (leave at default for non-timelapse images)**

* **Link cilia across time by:** how CiliaQ finds a cilium of one time step (frame) again in the next one.
   * *classic pixel-based frame connection* (the default, as before v0.2.2): a cilium continues a cilium of the frame before that it overlaps. Good for cilia that move less than their own width per frame.
   * *linear assignment (frame-to-frame)*, new in v0.2.2: the cilia of two frames are paired so that the distances add up to the smallest total, measured between their basal bodies if both have one, else between their centers. Use it for cilia that move farther or touch each other, and for label images of CiliaQ Preparator.
   * *by label ID (the same label in every frame)*, new in v0.2.2: for label images whose labels stay the same over time, e.g. from a tracking tool. It needs *Contains labels*. Do not use it for label images of CiliaQ Preparator: they are numbered anew in every frame (CiliaQ notes it).
* **Max tracking distance [calibrated unit]:** for linear assignment only: the largest distance a cilium may move between two frames.
* **Max frame gap [frames]**, new in v0.2.2: how many frames a cilium may be missing and still stay one cilium (classic and linear assignment; with label ID for basal bodies only). 0 = as before v0.2.2: a cilium that is missing in one frame becomes two cilia.
* Read more: [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ#time-lapse-linking-cilia-across-time).


**B)** Load preferences from existing CiliaQ file: 

* If you select this option, you can select a CiliaQ output file later (ending “..._CQ.txt”) to import settings: a second dialog will pop up after confirming this dialog to select the metadata file.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171741168-ba637783-f459-44f2-b262-ac13835ad6e7.png"><img src="https://user-images.githubusercontent.com/27991883/171741168-ba637783-f459-44f2-b262-ac13835ad6e7.png"></a>
   <a href="https://user-images.githubusercontent.com/27991883/171741090-519d5a84-698c-41ba-a8f0-66b248ce9f18.png"><img src="https://user-images.githubusercontent.com/27991883/171741090-519d5a84-698c-41ba-a8f0-66b248ce9f18.png"></a>
</p>

* After loading, the Log window will pop up and display the loaded preferences. It allows you to assure loading worked correctly.
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171741106-b7795369-4888-4505-be17-553b9bdc45a3.png"><img src="https://user-images.githubusercontent.com/27991883/171741106-b7795369-4888-4505-be17-553b9bdc45a3.png"></a>
</p>

* Note: If you open a file from a CiliaQ analysis with CiliaQ versions before v0.1.4, you are requested by another dialog to add the missing parameter for tangent and curvature calculation.

* Note: If you open a file of a CiliaQ version before v0.2.2, a dialog asks for the settings that are new in v0.2.2: the time-lapse connection (default: as before v0.2.2) and the skeleton smoothing (off, so the lengths are those of the earlier version; tick it for the lengths of v0.2.2). The other new settings keep their defaults (no label mode, join gap 0 = off).

* Note: From v0.2.2 on, you can also choose an output image instead of the results file: CiliaQ then loads the settings file of its own run of that image (e.g. "X_CQP_CQ.txt" for "X_CQP.tif"), never the "_CQP.txt" of CiliaQ Preparator. A damaged settings file stops with an error that names the line. 

---

**Output settings**  allow to retrieve more output files or to add a data suffix in the output file names.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/171741530-42e53fc1-4ed0-46d5-9846-6eafe1cf87df.png"><img src="https://user-images.githubusercontent.com/27991883/171741530-42e53fc1-4ed0-46d5-9846-6eafe1cf87df.png"></a>
</p>

* **Save date in output file names:** It is helpful in avoiding that a CiliaQ analyses overwrites already existing CiliaQ results files from a different CiliaQ analysis on the same image. Example: If you want to compare the CiliaQ results obtained by different settings.

* **Save result images for each individual cilium:** It creates a folder containing stack images for each detected cilium. Example: Folder name = name of the analysed image name + suffix “_CQ”.
   * For time-lapse images, you do not need this option to get the results of each cilium in each time step: CiliaQ always writes them, one file per cilium ("CQ_C<n>.txt" in the folder filename + "_CQ"), next to the averages over time in the "_CQ.txt" file (see below). This option adds an image of each cilium. For standard applications, there is no need to activate this checkbox.

* **Save 3D visualizations for each individual cilium:** It saves 3D visualizations for each individual cilium in the same folder as result images for each individual cilium. Example: Folder name = name of the analyzed image name + suffix “_CQ”
   * Note: 3D visualizations can slow down the analysis pipeline because their generation is time-consuming. If you analyze many cilia and create a 3D projection for each cilium this will take very long.

* **Save 3D visualizations for whole image:** 
   * If 3D visualization of the noise-filtered reconstruction channel is done, then the file will be saved as filename + suffix "_CQ_RP_3D.png” (static images) or "_CQ_RP_3D.tif” (timelapse images).
   * If 3D visualization of the detected skeletons is done, then the file will be saved as filename + suffix "_CQ_SKL_3D.png" (static images) or "_CQ_SKL_3D.tif” (timelapse images).

* **Output number format:** Decide between the number format of US (0.00) or Germany (0,00). Note: If you use excel for further data analysis, select this depending on how your excel shows digits.
--- 

## CiliaQ Output Files
All output files from CiliaQ for a given input image are saved in the directory of the input image and contain the name of the analysed input image plus the suffix “_CQ” and, eventually, extra-suffixes depending on the type of output file.
  
CiliaQ always outputs the following files: 
* Filename + suffix "_CQ.txt": A tab-delimited text file containing the analysis settings and results 
* Filename + suffix "_CQ_RP.tif": A copy of the input image after noise filtering the reconstruction (and, if applicable, the intensity region) channel(s). This image also contains labels of the detected cilia objects (labels correspond to the column ID in the output text files. This allows you to easily relate analysis results from the text file to a specific cilium in the image.
* Filename + suffix "_CQ_SKL.tif": An Image (stack) showing the detected skeletons, labelled with the analysis IDs of the respective cilium objects. 
* Filename + suffix "_CQs.txt": A tab-delimited text file containing only the results lines from the file with suffix _CQ.txt, without table caption. Retrieve the caption for that table from the table in the file with suffix _CQ.txt.
* Filename + suffix "_CQl.txt" (with skeleton-based results): one row per point of each cilium's skeleton, from base to tip, with its position, arc length, tangent, curvature and the intensities of channels A and B (the intensity profiles).

CiliaQ writes these files when they apply:
* Filename + suffix "_CQ_log.txt" (new in v0.2.2): the notes and errors of this image, as the progress window shows them during the run (or the console when CiliaQ runs headless), e.g. that a 2D setting was switched, that a label channel is read without label mode, or which macro settings took their default. It is written only if there is at least one note; then a line below the results table of the "_CQ.txt" file names it. Read it before you use the results to identify potential errors.
* For time-lapse images: a folder named filename + "_CQ" with one file per cilium, "CQ_C<n>.txt" (n = the cilium's ID), with its results in every time step. The "_CQ.txt" file then gives the averages over time. See the [output parameters](https://github.com/hansenjn/CiliaQ/wiki/CiliaQ-Output-Parameters#time-lapse-images).

--- 

## Running CiliaQ from a macro

From v0.2.2 on, every setting of CiliaQ can be given in an ImageJ macro. So you can analyze a folder of images with the same settings, or run CiliaQ headless, e.g. on a server without a screen.

**The easiest way: record the command.** Open *Plugins › Macros › Record…*, run CiliaQ once with the dialogs and the settings you want, and copy the recorded line. It contains every setting. With the default settings it reads:

```
run("CiliaQ v0.2.2", "save-3D-whole-image number-format=[US (0.00...)] reconstruction-channel=1 measure-intensity-A channel-A=2 measure-intensity-B channel-B=3 minimum-cilium-size=10 increase-range-cilia join-gap=0.0 exclude=[cilia touching x or y or z borders] minimum-size-intensity=1 increase-range-intensity skeleton gauss-xy=2.000000 gauss-z=0.000000 distance-curvature=1.000000 smooth-skeleton tl-tracking=[classic pixel-based frame connection] max-tracking-distance=5.000000 max-frame-gap=0 showgui");
```

**The command name contains the version** (`CiliaQ v0.2.2`). After an update of CiliaQ, change it in your macros.

**How CiliaQ reads the options:**
- A macro analyzes the active (front) image, whatever the *process* setting. The image must be saved as a file, since the results are saved next to it.
- **Flags** (keys without a value, e.g. `skeleton`, `smooth-skeleton`, `increase-range-cilia`, `label-mode-cilia`, `save-3D-whole-image`) are on when they are written and off when they are left out, also those that are on by default in the dialog. So **a macro without `smooth-skeleton` runs without skeleton smoothing**: macros recorded with v0.2.1 keep their lengths that way, and a macro written by hand needs the flag to get the lengths of the dialog.
- **A key with a value that is missing** takes its default, and a note names it for each image (in the progress window or the console, and in the image's `_CQ_log.txt`). Write every value you rely on, or record the line.
- **Choices** (e.g. `exclude=[…]`, `tl-tracking=[…]`) must match a value of the dialog exactly, including upper and lower case. A value that matches nothing stops the macro with an error that lists the valid values.
- **Numbers that cannot work** stop the run with an error that names them, e.g. a negative Gauss sigma or distance. One exception: a negative `join-gap` only switches joining off, with a line in the Log window, and the run goes on.
- **Macros recorded with v0.2.1** run as before (a missing `max-frame-gap` gives 0, the time-lapse connection of v0.2.1, with a note), with one exception: a missing `increase-range-basal-body` now means off, like every other flag (v0.2.1 kept it on).
- A macro cannot load a settings file: to repeat an earlier analysis, use its recorded line.

**Processing a folder in FIJI** (with a screen):

```
dir = getDirectory("Choose a folder");
list = getFileList(dir);
setBatchMode(true);
for (i = 0; i < list.length; i++) {
	if (!endsWith(list[i], "_CQP.tif")) continue;	// only the output images of CiliaQ Preparator
	open(dir + list[i]);
	run("CiliaQ v0.2.2", "...");	// paste your recorded settings in place of ...
	close("*");
}
setBatchMode(false);
```

For images edited with CiliaQ Editor, change `_CQP.tif` to `_CQP_ed.tif`. The results are saved next to each image.

**Processing a folder headless** (without a screen): use the same loop, with the folder from the command line and an exit at the end:

```
dir = getArgument();	// the folder, written after the macro path on the command line
if (dir == "") {
	print("Write the image folder after the macro path.");
	eval("script", "System.exit(0);");
}
if (!endsWith(dir, "/") && !endsWith(dir, File.separator)) dir = dir + File.separator;
list = getFileList(dir);
for (i = 0; i < list.length; i++) {
	if (!endsWith(list[i], "_CQP.tif")) continue;
	open(dir + list[i]);
	run("CiliaQ v0.2.2", "...");	// paste your recorded settings in place of ...
	close("*");
}
eval("script", "System.exit(0);");	// Fiji does not always exit by itself headless
```

Start it as described on [Macros in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Macros-in-CiliaQ-Preparator#processing-a-folder-headless-without-a-screen). Headless, CiliaQ writes its progress and notes to the console. Judge success by the output files: check that every image has its `_CQ.txt`, and read the `_CQ_log.txt` files.

**Help from an AI assistant:** the [CiliaQ LLM Kit](https://github.com/hansenjn/CiliaQ-LLM-Kit) gives an AI assistant the settings and macro keys of the CiliaQ tools, so it can suggest settings and write and check macro commands.

---

To learn more about the **CiliaQ Outputs**, visit the [next tutorial](https://github.com/hansenjn/CiliaQ/wiki/CiliaQ-Output-Parameters).

--- 

Questions? Suggestions? Let us know at the [CiliaQ Discussions forum](https://github.com/hansenjn/CiliaQ/discussions) or via email: jan.hansen (at) uni-bonn.de

