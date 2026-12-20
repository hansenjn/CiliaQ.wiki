# How to find an appropriate segmentation method for my data sets (Example 2)?
See also a similar Q&A for a different image here: 
* [How to find an appropriate segmentation method for my data sets (Example 1)?](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets%3F)
* [How to find an appropriate segmentation method for my data sets (Example 3)?](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-Finding-better-segmentation-settings-(Example-3))

<p align="center">
<i>Answer provided on 7th of April 2021.</i>
</p>

CiliaQ Preparator offers multiple methods to perform image segmentation:
1. Segmentation based on a standard intensity threshold (e.g. determined by an automatic algorithm) ([guide](https://github.com/hansenjn/CiliaQ/wiki/Intensity-thresholds-in-CiliaQ-Preparator))
2. Using a hysteresis threshold ([guide](https://github.com/hansenjn/CiliaQ/wiki/Hysteresis-threshold-in-CiliaQ-Preparator))
3. Using a custom developed method that we coined “Canny3D” and that employs edge detection ([guide](https://github.com/hansenjn/CiliaQ/wiki/Canny-3D-in-CiliaQ-Preparator))

**Update**: From v0.2.1 on, CiliaQ Preparator offers more methods, each with a guide in this wiki: [ridge detection](https://github.com/hansenjn/CiliaQ/wiki/Ridge-detection-in-CiliaQ-Preparator), [spot detection](https://github.com/hansenjn/CiliaQ/wiki/Spot-detection-in-CiliaQ-Preparator) (basal bodies), [expansion from seeds](https://github.com/hansenjn/CiliaQ/wiki/Expansion-from-seeds-in-CiliaQ-Preparator), the [Phansalkar local threshold](https://github.com/hansenjn/CiliaQ/wiki/Phansalkar-local-threshold-in-CiliaQ-Preparator) and [fraction thresholds](https://github.com/hansenjn/CiliaQ/wiki/Fraction-thresholds-in-CiliaQ-Preparator).

In the following, I document how I searched for and optimized the settings for an exemplary confocal image stack of cilia in a tissue.

***

First, take a look at your image, in particular to the channel that you want to segment (you can do this in the maximum projection of the image): Extract the channel that you use for cilia reconstruction (= that you want to segment) by the command Image > Duplicate, and enter the channel number of the respective channel. Via Image > Adjust > Brightness/Contrast you can drag down the maximum displayed value to better see cilia with weak intensity levels.

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2001.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2001.png" width=600></a>
   <br>
   <i>Maximum-intensity-projection image of the image.</i>
</p>

CiliaQ Preparator detects the pixels=voxels belonging to the cilium using intensity threshold or edge detection methods. In either case, this means, that the intensities of the cilia compared to the background are relevant for the "segmentation" process. When looking at this image in this context, the following challenge emerges for segmentation with CiliaQ Preparator: 

The ciliary intensity level largely varies, which makes it difficult to apply an intensity threshold to separate cilia and background, because you may find a threshold that works to separate a subset of cilia from background but not all cilia or you will be able to detect all cilia but at the same time also detect background structures as cilia.
One can try this out: Go to Image > Adjust > Threshold and test different automated threshold methods (which you can also select in CiliaQ Preparator in the settings dialog). Such methods use one intensity threshold for the entire image. It becomes apparent that an intensity threshold that can well detect dimmer cilia will at the same time also detect a lot of the background staining. To conclude, you cannot directly apply such a threshold because intensity levels are too heterogeneous among cilia and among different image regions.

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2002.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2002.png" width=600></a>
   <br>
   <i>Thresholded image. By selecting "Otsu" in the dialog called by Image > Adjust > Threshold, the threshold algorithm "Otsu" was used to automatically determine an intensity threshold value that may well separate foreground (which in this case represents cilia) and background. The threshold value can be read from the dialog ("32"). The consequence of applying this threshold is automatically visualized in the image. Red indicates pixels whose intensity level lies at or above the threshold of 32 and which, thus, are considered "ciliary" pixels. Black indicates pixels whose intensity level lies below the threshold of 32 and which, thus, are considered "non-ciliary" or "background" pixels. Because the intensity level of cilia and some background structures is similar, the threshold could not separate cilia from background and thus yielded also many "ciliary" pixels that represent background structures. At the same time, some cilia were incompletely detected.</i>
</p>

This problem can be solved by using additional image processing steps before segmentation. Such steps (i.e. Subtract Background, Divide by Background, Gaussian Blur) are also offered in CiliaQ Preparator and thus can be automatically performed before segmentation in CiliaQ Preparator. In the image here a Subtract Background step makes sense as it may equalize the intensity differences between regions and may remove background staining and/or labeling of the cell soma. Because structures other than cilia are generally wider than the filamentous cilia, applying a background subtraction with a small radius can remove the wider structures while keeping small ones like the cilia. 

To search for a good radius for background subtraction, you can visualize the effect of different subtract background radiuses manually as follows: 
1. Go to the Brightness and Contrast Window and press "Reset" to remove the labeling from the intensity threshold.
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2003.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2003.png" width=120></a>
   <br>
   <i>Brightness & Contrast window in ImageJ. Click the "Reset" button to remove a labeling by intensity threshold. You may then need to adapt the maximum again to make dim cilia structures visible.</i>
</p>
2. Go to Process > Subtract background.... A dialog will show up. When enabling the "preview" checkbox in the dialog, you may see live how the intensities in your image would change according to the radius entered in the "Rolling ball radius" field
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2004.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2004.png" width=600></a>
   <br>
   <i>Check the "Preview" checkbox to live update the effect of Background Subtraction in the image while modifying the "Rolling ball radius".</i>
</p>

When decreasing the radius to 5 pixels you can see that the cellular labeling vanishes while cilia that are narrower than 5 pixels hardly vanish:
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2005.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2005.png" width=600></a>
   <br>
   <i>Adjusting the "Rolling ball radius" to 5 pixels.</i>
</p>

However, there will be still large intensity differences among cilia, which can make analysis difficult. By further decreasing the radius you may even be able to decrease intensity differences between cilia:
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2006.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2006.png" width=600></a>
   <br>
   <i>Adjusting the "Rolling ball radius" to 1 pixel.</i>
</p>

To better see this, one can apply the "Subtract Background" method with a radius of 1 pixel and then adjust the displayed maximum in the B&C window: you can see that basically only cilia are left now:
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2007.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2007.png" width=600></a>
   <br>
   <i>Adjusting the maximum in the B&C window allows to better appreciate the effect of a Background Subtraction with a "Rolling ball radius" of 1 pixel.</i>
</p>

> **Note (December 2026):** the radii in this answer worked for this image. The right radius depends on the pixel size of your images and on the width of your cilia, and a very small radius, such as 1 pixel, can also remove dim parts of the cilia. Further information on how to choose the radius for your image can be found in section [Choosing the radii for your pixel size](https://github.com/hansenjn/CiliaQ/wiki/Tutorial-CiliaQ-Preparator#choosing-the-radii-for-your-pixel-size) of the CiliaQ Preparator tutorial.

Now we have removed the background, but some cilia look "gappy". Bridging such gaps is possible by employing a Gaussian Blur - which is also available as a setting in CiliaQ Preparator. To manually perform this go to Process > Filters > Gaussian Blur. You can also use a "Preview" checkbox in the Gaussian Blur dialog to live update the image based on the radius you set. This allows you to adjust and select an optimal radius.

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2008.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2008.png" width=350></a>
   <br>
   <i>Applying a Gaussian Blur.</i>
</p>

Now, after finding two methods to improve the image before segmentation, we still need to find a good threshold method. You can play around with threshold methods again using the function Image > Adjust > Threshold, and see how different methods perform. You will find methods that pick up too much background still and others that pick up to few of the cilium. For example, the "Triangle" method reveals almost all cilia but detects also background structures while the "Otsu" method reveals almost exclusively pixels coming from cilia but also misses parts of some cilia. 

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2009.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2009.png" width=600></a>
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2010.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2010.png" width=600></a>
   <br>
   <i>Testing different intensity-threshold methods for the background-subtracted and blurred image. The Triangle method reveals almost all cilia but detects also background structures. The Otsu method reveals almost exclusively pixels coming from cilia but also misses parts of some cilia. </i>
</p>

In such cases a hysteresis threshold can be helpful (see CiliaQ publication (https://doi.org/10.1140/epje/s10189-021-00031-y) to read what it means). In more simple words, with the hysteresis threshold, one can use the too harsh threshold to find cilia and the too low threshold to detect the entire cilium. 

Unfortunately, it is not trivial to visualize the hysteresis method manually. But you can simply test it by running it accordingly in CiliaQ Preparator. We open again the original image stack for which we explored settings and run it in CiliaQ Preparator:

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2011.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2011.png" width=400></a>
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2012.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2012.png" width=800></a>
   <br>
   <i>Setting up CiliaQ Preparator to perform the Subtract Background method and the Gaussian Blur to improve the image before segmentation. We enter the radiuses for the two methods according to what we found best during the manual testing procedure described above.</i>
</p>

In the hysteresis threshold method we then select the threshold methods that we found good to detect all cilia pixels while also background structures (low threshold) and to purely detect cilia pixels exclusively / with high fidelity (high threshold):

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2013.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2013.png" width=600></a>
   <br>
   <i>Setting up the Hysteresis threshold method in CiliaQ Preparator.</i>
</p>

In the CQP.tif file produced by CiliaQ Preparator, you can assess cilia detection as explained in the user guide under CiliaQ Editor.

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2014.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2014.png" width=600></a>
   <br>
   <i>Output file of CiliaQ Preparator employing a hysteresis threshold - To obtain the shown image, a maximum projection of the output stack was created, only the segmented and the raw channel were selected in the channels tool (Image > Color > Channels tool, set to "Composite" mode, check only the segmented and the raw channel), the segmented channel was colored in Cyan (select with the bar below the image the segmented Channel and in the channels tool, go to More > Cyan) to better see the detected cilia, and Brightness&Contrast were slightly adjusted for both channels.</i>
</p>

It becomes apparent that with this methodology we are able to detect most of the cilia, but some are still sparsely detected only.

Lastly, we can try the Canny3D method employing Edge detection. Unfortunately, this method cannot directly be tested manually, but one can test this by running the image in CiliaQ Preparator. So we open the 3D image for which we explored settings now and run it in CiliaQ Preparator. This time we do enter only the subtract background method because the Blur is also applied in Canny3D anyways (and can be set in the Canny3D dialog):
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2015.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2015.png" width=500></a>
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2016.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2016.png" width=500></a>
   <br>
   <i>Setting up CiliaQ Preparator to employ "Canny3D" for edge detection.</i>
</p>

When assessing the output image by Canny3D we see that you were able to detect all cilia with that method. However, a little bit of background structures were detected as well (orange circle). These, however, can be easily removed using CiliaQ Editor later.

<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2017.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2017.png" width=600></a>
   <br>
   <i>Output file of CiliaQ Preparator employing Canny3D - To obtain the shown image, a maximum projection of the output stack was created, only the segmented and the raw channel were selected in the channels tool (Image > Color > Channels tool, set to "Composite" mode, check only the segmented and the raw channel), the segmented channel was colored in Cyan (select with the bar below the image the segmented Channel and in the channels tool, go to More > Cyan) to better see the detected cilia, and Brightness&Contrast were slightly adjusted for both channels.</i>
</p>

## Conclusions from this search for good CiliaQ Preparator settings for the image stack: 
For the present image it is really hard to find a good segmentation method for all cilia because cilia and background are so heterogeneous and intensity levels of cilia and background structures largely overlap. In the end one needs to decide which bias is better to take - in any case, to be precise, one will have to perform a little bit of editing with CiliaQ Editor. One can either use the hysteresis based threshold method and manually add cilia pixels that are not detected by using CiliaQ Editor or one can use the Canny 3D method and remove incorrectly as-cilia-detected structures (orange circle in image above).

What one also needs to consider in this image is that in cases where a lot of cilia are closeby (green circle), one may not be able to automatically separate adjacent cilia. This is the case with either of the two methods and requires editing. If you can distinguish the cilia by eye, you may separate them by correcting the mask in CiliaQ Editor. But with Canny 3D you will run much more into these issues because it segments the cilia as broader structures than most intensity-threshold bases methods due to detecting and including the edges of the cilia. Thus, using Canny3D, one more likely fuses adjacent cilia.

More specifically, for a structure like this (left picture below), CiliaQ will fuse all pixels into one "ciliary object" because they are adjacent. If you do not wish that this is happening, you will have to remove pixels in CiliaQ Editor to make it look like this (right picture below) so that it will be detected as three individual cilia:
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2018.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2018.png" width=200></a>
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2019.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2019.png" width=200></a>
   <br>
   <i>Left: before editing. Right: after editing.</i>
</p>

**Update for CiliaQ Preparator v0.2.1 and CiliaQ v0.2.2:** touching cilia can now also be kept apart without editing: ridge detection and expansion from seeds in CiliaQ Preparator give every cilium its own value (a label image), and CiliaQ reads it with *Contains labels* (see [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ)). For images whose brightness varies across the field (see the second note below), the [Phansalkar local threshold](https://github.com/hansenjn/CiliaQ/wiki/Phansalkar-local-threshold-in-CiliaQ-Preparator) and LOCAL FRACTION ([fraction thresholds](https://github.com/hansenjn/CiliaQ/wiki/Fraction-thresholds-in-CiliaQ-Preparator)) can help as they determine the threshold locally and set the threshold locally in a user-defined subregion.

Finally, two last notes:
* Of course, before accepting the settings as good for a data set one should look into multiple images.
* An alternative method to circumvent the heterogeneity of intensity differences between regions in an image may be to first crop the image into multiple images by regions. E.g. if you have one region with generally higher intensity level than another you may to consider to split the stack into multiple regions (e.g. by using rectangular ROIs and the Image > Crop function in ImageJ, saving the different regions as individual image stacks, and running them separately in the CiliaQ pipeline).