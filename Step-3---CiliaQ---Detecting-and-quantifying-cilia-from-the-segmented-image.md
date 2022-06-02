# Step 3 - CiliaQ - Detecting and quantifying cilia from the segmented image
Here we provide an overview about the third step in the CiliaQ workflow: using the "CiliaQ" plugin to quantify the segmented image and retrieve results for all cilia in the image.

CiliaQ reconstructs the ciliary objects based on the image prepared by CiliaQ Preparator and CiliaQ Editor, quantifies them, and visualizes the results.

<p align="center">
<i>Tutorial written by Muskan Gupta and Jan N. Hansen in December 2021.</i>
</p>

***

## Setting up CiliaQ
Use CiliaQ to analyze the “_CQP.tif” image from CiliaQ Preparator or, if the CQP image has been edited, the “_CQP_ed.tif” image from CiliaQ Editor with CiliaQ.

To launch CiliaQ, go to Plugins > CiliaQ > CiliaQ... in your FIJI / ImageJ.

A first dialog will pop up for adjusting more general settings:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/171730462-0db402d3-43bd-47a9-8f97-eae9bb28cd1c.png">
</p>

### Settings in the first dialog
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
![10](https://user-images.githubusercontent.com/27991883/171736850-a8619808-f533-4bb6-b30f-d807f4ec0e2e.png)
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

---
<p align="center">
<i>Tutorial is still under construction - to be continued soon...</i>
</p>
