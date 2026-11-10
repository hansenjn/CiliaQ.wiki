# Step 3 - CiliaQ - Detecting and quantifying cilia from the segmented image
Here we provide an overview about the third step in the CiliaQ workflow: using the "CiliaQ" plugin to quantify the segmented image and retrieve results for all cilia in the image.

CiliaQ reconstructs the ciliary objects based on the image prepared by CiliaQ Preparator and CiliaQ Editor, quantifies them, and visualizes the results.

<p align="center">
<i>Tutorial written by Muskan Gupta and Jan N. Hansen in December 2021.</i>
</p>

***

<p align="center">
   <i>Do you want to take this tutorial as a video? 
   <br><b>No</b>: Just scroll down to read the written tutorial.
   <br><b>Yes</b>: <a href="https://youtu.be/5xMBitze0wA">Watch it on YouTube</a>
   </i>
   <br><br>
   <a href="https://youtu.be/5xMBitze0wA"><img src="https://img.youtube.com/vi/5xMBitze0wA/hqdefault.jpg" width=200px></a>
</p>

***

## Setting up CiliaQ
Use CiliaQ to analyze the “_CQP.tif” image from CiliaQ Preparator or, if the CQP image has been edited, the “_CQP_ed.tif” image from CiliaQ Editor with CiliaQ.

To launch CiliaQ, go to Plugins > CiliaQ > CiliaQ... in your FIJI / ImageJ.

A first dialog will pop up for adjusting more general settings:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171730462-0db402d3-43bd-47a9-8f97-eae9bb28cd1c.png">
</p>

In the following we explain what each setting in dialog means:

---

**Process:**
There are 3 options available.

**A)** Multiple Images: If you select this option, the multiple images dialog will pop up as soon as you have finished setting all analysis parameters in the dialogs and will allow you to create a list of files to be processed.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171730923-77208c69-9a2e-49d6-956f-67cd0beb4584.png">
</p>

All you need to do is adding your files to the list which you can do in two ways: 
- Select files individually.
- Select files by pattern - select a folder and list those files from the folder that match a certain file name pattern.

By either method you will generate a list of files.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171731520-e49fc1c0-9bd8-4741-8d00-4ff6dbe135ca.png">
</p>

By start processing the analysis will start.

**B)** Active image in FIJI: This option will provide you the opportunity to process only the currently opened front-most image in FIJI.

**C)** All images open in FIJI: Here all the images that are open in FIJI will be processed, one after the other.

Note: Generally, when subjecting multiple images to CiliaQ Preparator, the plugin will process the images one after the other. This “batch-processing” is particularly helpful for large data sets, as it allows you to run, e.g., 100 images just by one click and then, as no further user interaction is required, you can spend the time while the images are processed with something else.

---

**Calibration settings:** If the image does not contain any calibration information, check the check box “manually calibrate image” and enter the calibration information for all images to be analysed.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171732656-8f68abef-00dc-4b32-8a51-5025c0b738bb.png">
</p>

Note: You can check the calibration information for an opened active image in FIJI via Image > Properties. If the image is calibrated you see a unit like “micron” written (if it is not calibrated, there will be "pixel" written).

<p align="center">
   <i>Properties dialog for a calibrated image (left) and an uncalibrated image (right).</i>
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/171732948-a85f6e10-5568-44d3-849f-00ca785885bd.png">
   <img src="https://user-images.githubusercontent.com/27991883/171733230-1b8243e8-ae9b-47b4-b319-9a6bfc38b99f.png">
</p>

Alternatively, you can see whether the image is calibrated in the status bar of an opened image on the top of the image window:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171733658-481fa12f-8b9f-49a1-b96d-3918e6319505.png">
</p>

---

**Detection settings:** There are 2 options available.
A) Manually enter preferences: If you select this option, you can enter preferences manually in a second dialog that pops up after confirming this dialog.
B) Load preferences from existing CiliaQ Preparator metadata file: 

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171733895-c21c8edc-f0c8-46ce-83dd-dad6af5181d0.png">
</p>


Both ways are explained below:

**A)** Manually enter preferences: If you select this option, you can enter preferences manually in a second dialog that pops up after confirming this dialog.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171734081-8c0d208f-26d8-4c5c-81a5-c8402c2c38e1.png">
</p>

* **Intensity quantifications:** Set here whether you want to quantify any intensity values or cilia coverage in additional channels of the multi-channel image:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171734432-70e41979-b3c4-4f83-8378-f0bcb33d18ff.png">
</p>

* **Basal stain:** If a channel in your image provides a basal stain, check and specify the channel number:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171734679-cdb809c3-1660-49ba-9a0d-58ab7292202a.png">
   <br>
   <br>
   <i>Note: The intensity information from basal stain is used to orient the output intensity profiles from base to tip.</i>
</p>

* **Channel specification:** Specify here what can be found in which channel of the image.
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171735382-88cb4478-17ea-4d7f-b157-2e0aeb01de31.png">
   <br>
   <i>The setting shown in this image means that<br>The first channel (segmented channel): contains cilia labeling and serves for reconstructing the cilia.<br>The second channel: quantified for intensities and referred to in the output files as intensity “A”<br>The third channel: quantified for intensities and referred to in the output files as intensity “B”</i>
</p>

* Note: Here, the channel position in the “_CQP.tif” or “CQP_ed.tif” image need to be specified – do not specify the position here that corresponds to the channel position in the raw microscopy file! If you are not sure, which channel is which channel nr in the CQP.tif file, have a look at the CQP.txt file and you will find a list which channel from the raw image file has ended up in which channel in the CQP.tif file.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171736254-998c8453-331a-41a9-b3df-af15b1007ff5.png">
</p>

* **Object detection / connection:**  The increase range function ![checkbox](https://user-images.githubusercontent.com/27991883/171736609-19b10943-1270-47ff-8746-a001587b9a92.png) determines which mode is used to connect adjacent voxels to form a cilium object. 
   * If the box is checked, CiliaQ will connect a voxel in the image to all direct (blue voxels in image below) and diagonally adjacent voxels (orange voxels in image below) to form a cilium object.
   * If the box is not checked, diagonally adjacent voxels (orange in image below) will not be connected but only directly adjacent voxels (blue).
   * ![10](https://user-images.githubusercontent.com/27991883/171736850-a8619808-f533-4bb6-b30f-d807f4ec0e2e.png)
   * The “increase range” function is helpful when the image features a bad signal-to-noise-ratio or when cilia are incompletely labeled and contain small gaps in labeling. 
   * However, the “increase range” function also features the disadvantage that noise voxels can be added to cilium objects and can cause erroneous length detection.
   * Example:

<p align="center">
   Segmented channel (white: positive, “ciliary” voxels, black: background voxels):
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/171737537-7ab7cf17-bf24-47be-9292-64ac0ee5773e.png">
   <br>
   Detected cilium object when “increase range” option is selected:
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/171737534-3244603a-b30b-4a18-99c2-e00e9c1df5df.png">
   <br>
   Detected cilium object when “increase range” option is not selected:
   <br>
   <img src="https://user-images.githubusercontent.com/27991883/171737532-094b3470-fbfb-4423-a9d5-2b0875acd956.png">
   <br>
   Image sources: Hansen, et al. CiliaQ: a simple, open-source software for automated quantification<br>of ciliary morphology and fluorescence in 2D, 3D, and 4D images. <i>Eur. Phys. J. E_ 44, 18</i> (2021).<br><a href="https://doi.org/10.1140/epje/s10189-021-00031-y">doi: 10.1140/epje/s10189-021-00031-y</a>. Licensed under <a href=https://creativecommons.org/licenses/by/4.0/>CC BY 4.0</a>.
</p>

* **Noise filtering:** Estimate the minimum size of a cilium: All cilium objects containing less voxels than the minimum specified here will be considered as noise and removed from the image: ![](https://user-images.githubusercontent.com/27991883/171737802-16fcc869-2cd8-4fd0-92c4-efc8413bb710.png)

* **Removing incomplete objects at the image borders:** CiliaQ allows to exclude objects that do not lie completely within the imaged field of view. Objects contacting the image borders in x, y, and z are automatically removed if the following option is set as follows:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171739120-ed7a4e19-d6ac-468c-8464-23d07e34ec24.png">
</p>

* Note: In case you are analysing a **2D image**, change the exclude option to “cilia touching x or y borders”, because otherwise no cilia will be analyzed as any object will be interpreted as touching the z border:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171739031-7e59e8ab-eaad-45b9-82b0-8935932154e4.png">
</p>

* **Segmented intensity channels:** CiliaQ allows to analyze channels as “intensity A” or “intensity B” channels that are segmented like the reconstruction channel. This allows to determine the overlap of the ciliary 3D object with objects in these segmented intensity channels. To this end, CiliaQ also offers to perform noise removal and specify whether obejcts detected in additional channels than the reconstruction channel shall be detected with or without the “increase range” function:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171739377-732b70b7-34ae-4e9c-91db-b64eb64adbc4.png">
</p>

* Note: Leave the ”minimum size of intensity regions (for A and B)” at 1 if you do not provide segmented intensity channels.

* **Skeleton-based results:** Skeletonization is used to determine the ciliary center line. The skeleton determines the length of the cilium and intensity profiles along the central track (“skeleton”) of the cilium. To avoid that the skeleton gets side branches or additional kinks (falsifying the results), a Gauss filter is applied before skeletonization to smoothen the surface of the ciliary object. The Gauss filter should be used when length estimations do not properly work (e.g. skeletons show side kinks or >1 branches).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171739609-a05f86e7-e532-41ee-a217-f803f61ee50c.png">
</p>

* Note: Usually, a Gauss filter is applied only in XY and at sigma values of 1 or 2. Make sure you use the identical sigma value for all data from the same dataset. Total length values might slightly vary among results from different sigma (see also Fig. 1 of the original CiliaQ publication).

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/162586419-af173e9e-9210-4cfc-81c1-0cbdf795edb8.png" width=600px>
   <br>
   Source: Hansen, et al. CiliaQ: a simple, open-source software for automated quantification<br>of ciliary morphology and fluorescence in 2D, 3D, and 4D images. <i>Eur. Phys. J. E_ 44, 18</i> (2021).<br><a href="https://doi.org/10.1140/epje/s10189-021-00031-y">doi: 10.1140/epje/s10189-021-00031-y</a>. Licensed under <a href=https://creativecommons.org/licenses/by/4.0/>CC BY 4.0</a>.
</p>

* **Tangent and curvature calculation:**  CiliaQ calculates and outputs the tangent vector and the local curvature for each ciliary point. 
   * How are tangents determined and curvatures calculated?
      * For each ciliary skeleton point: the tangent is formed as the vector from the point at a specific arc length distance upstream on the cilium to the point at a specific arc length distance downstream on the cilium. The tangent vector is then normalized to a length of unity. This specific distance of the point for which the tangent vector is calculated to the points used to calculate the tangent vector is set here.
      * ![Setting](https://user-images.githubusercontent.com/27991883/171740429-9eb11f09-3afa-4f8c-90c9-c5fc492f5c25.png)
      * Tangent vectors up- and downstream of the point of interest are used to determine the curvature. The distance between the two points used is defined by the parameter setting, as well.     
   * Note: The parameters tangent vector and curvature are relevant only for specific applications in the physics community – so if you apply CiliaQ for standard applications, leave the setting at the default value.


**B)** Load preferences from existing CiliaQ file: 

* If you select this option, you can select a CiliaQ output file later (ending “..._CQ.txt”) to import settings: a second dialog will pop up after confirming this dialog to select the metadata file.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171741168-ba637783-f459-44f2-b262-ac13835ad6e7.png">
   <img src="https://user-images.githubusercontent.com/27991883/171741090-519d5a84-698c-41ba-a8f0-66b248ce9f18.png">
</p>

* After loading, the Log window will pop up and display the loaded preferences. It allows you to assure loading worked correctly.
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171741106-b7795369-4888-4505-be17-553b9bdc45a3.png">
</p>

* Note: If you open a file from a CiliaQ analysis with CiliaQ versions before v0.1.4, you are requested by another dialog to add the missing parameter for tangent and curvature calculation. 

---

**Output settings**  allow to retrieve more output files or to add a data suffix in the output file names.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171741530-42e53fc1-4ed0-46d5-9846-6eafe1cf87df.png">
</p>

* **Save date in output file names:** It is helpful in avoiding that a CiliaQ analyses overwrites already existing CiliaQ results files from a different CiliaQ analysis on the same image. Example: If you want to compare the CiliaQ results obtained by different settings.

* **Save result images for each individual cilium:** It creates a folder containing stack images for each detected cilium. Example: Folder name = name of the analysed image name + suffix “_CQ”.
   * It is necessary to check this option if you want to look at individual cilia in time-lapse images, as for time-lapse images the common output files will just give averaged results for all cilia. However, if you select this option, you get output files for individual cilia in time lapse images as well. If you did not use time-lapse images, the common output files provide all information for each cilium separately and there is no need to activate this checkbox for standard applications.

* **Save 3D visualizations for each individual cilium:** It saves 3D visualizations for each individual cilium in the same folder as result images for each individual cilium. Example: Folder name = name of the analyzed image name + suffix “_CQ”
   * Note: 3D visualizations can slow down the analysis pipeline because their generation is time-consuming. If you analyze many cilia and create a 3D projection for each cilium this will take very long.

* **Save 3D visualizations for whole image:** 
   * If 3D visualization of the noise-filtered reconstruction channel is done, then the file will be saved as filename + suffix "_CQ_RP_3D.tif”
   * If 3D visualization of the detected skeletons is done, then the file will be saved as filename + suffix "_CQ_SKL_3D.tif”

* **Output number format:** Decide between the number format of US (0.00) or Germany (0,00). Note: If you use excel for further data analysis, select this depending on how your excel shows digits.
--- 

## CiliaQ Output Files
All output files from CiliaQ for a given input image are saved in the directory of the input image and contain the name of the analysed input image plus the suffix “_CQ” and, eventually, extra-suffixes depending on the type of output file.
  
CiliaQ always outputs the following files: 
* Filename + suffix "_CQ.txt": A tab-delimited text file containing the analysis settings and results 
* Filename + suffix "_CQ_RP.tif": A copy of the input image after noise filtering the reconstruction (and, if applicable, the intensity region) channel(s). This image also contains labels of the detected cilia objects (labels correspond to the column ID in the output text files. This allows you to easily relate analysis results from the text file to a specific cilium in the image.
* Filename + suffix "_CQ_SKL.tif": An Image (stack) showing the detected skeletons, labelled with the analysis IDs of the respective cilium objects. 
* Filename + suffix "_CQs.txt": A tab-delimited text file containing only the results lines from the file with suffix _CQ.txt, without table caption. Retrieve the caption for that table from the table in the file with suffix _CQ.txt.

--- 

To learn more about the **CiliaQ Outputs**, visit the [next tutorial](https://github.com/hansenjn/CiliaQ/wiki/CiliaQ-Output-Parameters).

--- 

Questions? Suggestions? Let us know at the [CiliaQ Discussions forum](https://github.com/hansenjn/CiliaQ/discussions) or via email: jan.hansen (at) uni-bonn.de

