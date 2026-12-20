# How to find an appropriate segmentation method for my data sets (Example 3)?
See also a similar Q&As here: 
* [How to find an appropriate segmentation method for my data sets (Example 1)?](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets%3F)
* [How to find an appropriate segmentation method for my data sets (Example 2)?](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-How-to-find-an-appropriate-segmentation-method-for-my-data-sets-(2)%3F#how-to-find-an-appropriate-segmentation-method-for-my-data-sets-example-2)

This small Q&A shows how to optimize settings to detect cilia from background for an example image submitted by a user. 

User question:
_Hi, Thank you for creating the CiliaQ plugin! It is a fantastic tool that is tremendously useful for my research. Subtract background (10pix), Gaussian blur (0.5pix), and RenyiEntropy thresholding based on max projection has worked really well for most of my dataset, but it seems to be missing some very thin flat cilia in a few of my images. I’ve tried Canny3D and Hysteresis thresholding approaches without success. I wondered if you have any suggestions based on the particular characteristics of the example image I attached. (I am running the algorithm on image stacks but have attached a max projection here to make it small enough to upload).
Thanks so much!_

Image submitted by the user:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197263364-fa9e13dc-109d-4ed7-8f4c-4f53721d3091.png"><img src="https://user-images.githubusercontent.com/27991883/197263364-fa9e13dc-109d-4ed7-8f4c-4f53721d3091.png" width=680></a>
   <br>
   <i>Note: Reuse / reprint of this image is not permitted!</i>
</p>

In the following, I document how I searched for and optimized the settings for an exemplary image from a CiliaQ User.

<p align="center">
<i>Answer provided on 21st of October 2022.</i>
</p>

***

Hi, thank you very much! I am happy to help you find better settings. 

I have looked at your images and tried a few things. I am not sure whether I have found the best possible settings but I will shortly explain what I selected and why. 

First of all, I focused at distinguishing the cilia from background. To explore how we can optimize the Subtract Background function to the image I opened it in FIJI, split the channel (Image > Color > Split Channels), zoomed into a challenging region and then went to Process > Subtract Background..., checked the preview option and looked at the image region depending on which radius in px I select.

I noticed that when I decrease the radius from 10 to 5 pixels I still get all the cilia, since they are smaller than 10 px in width, but get rid of more background (focus on region down in image).

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264089-e7876a2b-b0dd-4a67-bdbf-81ea8b274350.png"><img src="https://user-images.githubusercontent.com/27991883/197264089-e7876a2b-b0dd-4a67-bdbf-81ea8b274350.png" width=450></a>
   <a href="https://user-images.githubusercontent.com/27991883/197264771-c5d37fb5-e313-429b-8bb8-875a45995eb5.png"><img src="https://user-images.githubusercontent.com/27991883/197264771-c5d37fb5-e313-429b-8bb8-875a45995eb5.png" width=450></a>
   <br>
   <i>Verifying how subtracting the background with a 10 px (left) or 5 px (right) radius changes the image.</i>
</p>

You may further optimize the radius but I then went for 5 px since I found it to be good. I next pressed OK to apply it and then looked at the image and the Gaussian Blur option. If you look at the very weakly labeled cilia, you can see that a challenge is that their signal is very noisy:

**More general note (December 2026):** the radius of 5 px worked for this image. The right radius depends on the pixel size of your images and on the width of your cilia. We now provide more guidance under section [Choosing the radii for your pixel size](https://github.com/hansenjn/CiliaQ/wiki/Tutorial-CiliaQ-Preparator#choosing-the-radii-for-your-pixel-size) in the CiliaQ Preparator tutorial for how to choose it for your images.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264794-40b15b7f-3f8e-44f4-a203-b69e25869a8a.png"><img src="https://user-images.githubusercontent.com/27991883/197264794-40b15b7f-3f8e-44f4-a203-b69e25869a8a.png" width=380></a>
</p>

Their labeling seems to be interrupted along the cilium which will later make it hard to detect them from background and may lead into detection of one cilium as multiple fragments. We can increase a bit the LUT to better see this (Image > Adjust > Brightness / Contrast and drag down the maximum).

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264813-8959b68b-ec54-4406-a17c-e63679a66019.png"><img src="https://user-images.githubusercontent.com/27991883/197264813-8959b68b-ec54-4406-a17c-e63679a66019.png" width=400></a>
</p>

Now let's launch a manual blur option and see what radius is good as a blur: Process > Filters > Gaussian Blur. Check the preview option and take a look how different blur radii look:

* The CiliaQ default 0.5 px is hardly closing gaps in the cilium labeling in this image:
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264840-ee13c02f-bd9a-4e90-9f74-044bb922186e.png"><img src="https://user-images.githubusercontent.com/27991883/197264840-ee13c02f-bd9a-4e90-9f74-044bb922186e.png" width=400></a>
</p>
* Using 1 px improves this. At the same time we see that the background noise also gets reduced which makes the cilium better distinguishable from the background as a consistent object.
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264860-1ce8b9de-6e3b-40b9-b791-d97ad8969eca.png"><img src="https://user-images.githubusercontent.com/27991883/197264860-1ce8b9de-6e3b-40b9-b791-d97ad8969eca.png" width=400></a>
</p>
* Using 2 px makes it even more smooth
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264880-3d7e96a7-2b5d-4b8f-8154-ad41d857fefe.png"><img src="https://user-images.githubusercontent.com/27991883/197264880-3d7e96a7-2b5d-4b8f-8154-ad41d857fefe.png" width=400></a>
</p>
* When setting too high values at some point you cannot see the cilia any more, which is clearly too much then (e.g. 5 px)
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264894-5ab24a3b-4181-493b-8355-44f45175c2a3.png"><img src="https://user-images.githubusercontent.com/27991883/197264894-5ab24a3b-4181-493b-8355-44f45175c2a3.png" width=400></a>
</p>

Based on these observations I think that a blur value between 1 and 2 might perform relatively good. Note that the blur also widens the cilium a bit compared to the original image, which is however no problem if you only want to extract ciliary length or use intensity parameters for the centreline or the 10% highest pixels in the cilium. However, this may dilute a bit the overall intensity signals you may measure in cilia with CiliaQ later, if you go higher with the blur. But since that applies to all cilia more or less equally I usually do not consider this enlargement of the ciliary mask a problem.

For this example I set it to 1 and pressed OK.

Now we can test different thresholds. Go to Image > Adjust Threshold... Now you have a dialog where you can see how different thresholds perform.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197264923-de11ed09-31ed-497e-bd0e-3f07bbaaf103.png"><img src="https://user-images.githubusercontent.com/27991883/197264923-de11ed09-31ed-497e-bd0e-3f07bbaaf103.png" height=400></a>
   <a href="https://user-images.githubusercontent.com/27991883/197264938-dc31e199-21ec-4a85-bfe5-926f2e159461.png"><img src="https://user-images.githubusercontent.com/27991883/197264938-dc31e199-21ec-4a85-bfe5-926f2e159461.png" height=400></a>
</p>

<p align="center">
  
</p>

You can see that we get all cilia and a little bit more background with Li. With Otsu we get not the whole cilium but all cilia and no background. So this speaks for using a hysteresis threshold combining Otsu and Li (I decided that also based on looking at the whole image, so please have a look at the whole image as well if you look into such optimizations).

Based on these observations I decided to test the following setting for your image in CiliaQ Preparator:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197265019-6e03c80c-a663-4c8f-8b2c-e376dd129921.png"><img src="https://user-images.githubusercontent.com/27991883/197265019-6e03c80c-a663-4c8f-8b2c-e376dd129921.png" width=400></a>
</p>

And in the hysteresis threshold dialog:
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197265039-865893a9-5379-43b7-897a-45f04dfb1807.png"><img src="https://user-images.githubusercontent.com/27991883/197265039-865893a9-5379-43b7-897a-45f04dfb1807.png" width=330></a>
</p>

I also ran the same setting with a Gaussian Blur of 2 px to see what is better, a Gaussian blur of 1 or 2 px.

Let's explore the results and open the output CQP.tif files. I then colored the segmented channel in cyan (Image > Color > Channels Tool, select More > Cyan there). Now we can well see what the plugin detected (Left: Gaussian Blur 1 px. Right: Gaussian Blur 2 px):

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/197265077-cdc311f2-8556-47fc-a3ae-69c081cb3e3d.png"><img src="https://user-images.githubusercontent.com/27991883/197265077-cdc311f2-8556-47fc-a3ae-69c081cb3e3d.png" width=800></a>
</p>

This looks pretty good to me for detecting low-signal and high-signal cilia. Unfortunately we also pick up some background structures but these are to me even by eye hard to distinguish from cilia. Are these cilia? I can't tell. If these are not cilia, I would recommend to still use this settings and then later in CiliaQ Editor remove them (or check their IDs in CiliaQ output files and remove their IDs from the CiliaQ results in the post-hoc analysis).

When comparing the image for a 1 px to a 2 px blur, you can see that the 2 px blur smooths a bit too much and thus we miss one cilium in this image with the 2 px blur (compare upper left in images). Thus, 1 px seems to be even better than 2 px. One may be able to optimize this even more and could also try 1.5 px or testing whether a different threshold than Otsu picks up more cilia while not picking up the image background.

**Update for CiliaQ v0.2.2 and CiliaQ Preparator v0.2.1:** for dim, gappy cilia that break into fragments, CiliaQ v0.2.2 can join the pieces of a cilium across a small gap (*Join pieces closer than*, see [Label images and joining in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Label-images-and-joining-in-CiliaQ#joining-the-pieces-of-a-cilium)), and CiliaQ Preparator v0.2.1 offers [ridge detection](https://github.com/hansenjn/CiliaQ/wiki/Ridge-detection-in-CiliaQ-Preparator), which traces thin, dim filaments along their center line. Note though that both methods require individual optimization or apply only to certain conditions (e.g., joining pieces only works if the gaps in the cilium segmentation are smaller than the distance between neighboring cilia).