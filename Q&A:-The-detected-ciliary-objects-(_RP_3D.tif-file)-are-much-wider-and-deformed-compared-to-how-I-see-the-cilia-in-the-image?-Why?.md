Question: "The detected ciliary objects (`..._RP_3D.png` or `..._RP_3D.tif` file) are much wider and deformed compared to how I see the cilia in the image. Skeleton measurements seem inaccurate. Why and how to fix it?"

This question relates to an image acquired with a fluorescence microscopy (non-confocal!):

<p align="center">
   <b>Example views of the submitted 3D image (DAPI = blue, Cilia = green), and the output files for the 3D object and the 3D skeleton:</b>
   <br>
   <a href="https://github.com/user-attachments/assets/5003c869-871b-4f81-97bb-f63e980763b7"><img src="https://github.com/user-attachments/assets/5003c869-871b-4f81-97bb-f63e980763b7" width=1000></a>
   <br>
   <i>Settings for CiliaQ Preparator: default settings but Canny3D as segmentation method.</i>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>

<p align="center">
   <b>Montage showing all planes (plane position noted on bottom center) for a selected region of the submitted 3D image (DAPI = blue, Cilia = green):</b>
   <br>
   <br>
   <a href="https://github.com/user-attachments/assets/96dafcee-563d-47a9-98f2-95a471fe7b88"><img src="https://github.com/user-attachments/assets/96dafcee-563d-47a9-98f2-95a471fe7b88" width=1000></a>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>



<p align="center">
<i>Answer provided on June 2024 based on a Question submitted by Email.</i>
</p>

***

## Reason for error:

The reason for the faulty detection of ciliary objects and lengths relates to sub-optimal segmentation settings for epifluorescence images. Epifluorescence microscopy images typically also contain off-focus blur in the focal planes where the cilia are not present, which with default or common segmentation settings leads to the inclusion of off-focus blurring as part of the cilium (see the montage figure above, where the off-focus blurring in the planes where the cilia are out of focus are visible).

## Solution

To get rid of the off-focus-blur in the image before generating the masks and thereby, avoid that the off-focused cilium is included in the cilium mask, I tried different subtract background radii manually (Process > Subtract Background) on the original cilia channel. Such a method could also be setup in CiliaQ Preparator, if it works to remove it. I found out that with a radius of 5 px you remove the off-focus blur but keep the sharp cilia in the sharpest plane. As seen in the screenshot below, the off-focus blur disappears in the processed image and the cilia remain only present where they are sharpest. When applying such a small radius in background subtraction, not only background but any objects wider than 10 px in diameter (5 px radius times two) are removed, which removes also widened up off-focus images of cilia.

<p align="center">
   <b>Left: Original channel, Right: After background subtraction with 5 px:</b>
   <br>
   <a href="https://github.com/user-attachments/assets/1451b5a7-4df1-4377-aa05-0abe313f10e8"><img src="https://github.com/user-attachments/assets/1451b5a7-4df1-4377-aa05-0abe313f10e8" width=1000></a>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>

The disadvantage of the Subtract Background method is that it will increase the risk of cilia being detected as multiple individual fractions and not as a continuous cilium (under the circumstance that ciliary labeling is not continuous and spotty as in the present image). Thus to better connect the spotty cilia to a single-cilium object, I will use an additional Gaussian Blur preprocessing of 1 px after the background subtraction. See screenshot below; You barely see a difference but it connects the cilia already a bit better. You can even go higher with the blur in case you will find cilia split up in multiple objects in the final CiliaQ results.

<p align="center">
   <b>Left: Original channel, Right: After Gaussian Blur filter - sigma 1 px:</b>
   <br>
   <a href="https://github.com/user-attachments/assets/1903cf8b-8874-4919-8a34-891185cd9dd5"><img src="https://github.com/user-attachments/assets/1903cf8b-8874-4919-8a34-891185cd9dd5" width=1000></a>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>

I next applied these processing steps that I tested manual (Subtract Background, Gaussian Blur) in CiliaQ Preparator to process the images. These two settings can be set up in CiliaQ Preparator as follows:

<p align="center">
   <a href="https://github.com/user-attachments/assets/dd83eca4-8111-4897-be57-59b332da5040"><img src="https://github.com/user-attachments/assets/dd83eca4-8111-4897-be57-59b332da5040" width=600></a>
</p>

This setting will do what I did manually above - before segmenting the channel with Canny 3D. In the resulting CQP file you can see that it now does no longer have the off focus blur in the segmentation mask and the off-focus artifacts in the segmentation masks are gone.
In this screenshot here you see just the ciliary channel displayed using the Image > Color > Channels tool. And I increased brightness contrast to better display it. You see on the left the CQP file generated by you (without the preprocessing steps activated in CiliaQ Preparator), on the right you see the mask in the CQP file generated with my setting above.

<p align="center">
   <b>Screenshots from the CQP.tif output from CiliaQ Preparator run without Subtract Background and Gaussian Blur (Left) or with the Subtract Background (5 px) and Gaussian Blur (1 px) preprocessing (Right). Arrows mark examples where segmentation is erroneous due to off-focus blur.</b>
   <br>
   <a href="https://github.com/user-attachments/assets/aa8b7b17-8484-4f48-b13c-1d8bb5829c91"><img src="https://github.com/user-attachments/assets/aa8b7b17-8484-4f48-b13c-1d8bb5829c91" width=1000></a>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>

Next, I sent this new CQP file to CiliaQ under the same settings that you had (30 voxel variant - you could go for a higher voxel number to further remove the too small cilia spots that may represent debris and not cilia). In the resulting output files I see that the skeleton, which represents the length better follows the original cilia (which is probably also the case in 3D).

<p align="center">
   <b>Left: Original image as max intensity projection for reference. Right: Old output Skl 3D file (no Subtract Background or Gaussian Blur used for pre-segmentation image processing) that shows how length is measured.</b>
   <br>
   <a href="https://github.com/user-attachments/assets/e4f9bf39-1864-4d54-b792-7aaa59f0fa7e"><img src="https://github.com/user-attachments/assets/e4f9bf39-1864-4d54-b792-7aaa59f0fa7e" width=1000></a>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>


You can see that often the skeleton and thus length measures do not correctly follow the cilia (they follow some extra kinks in beginning and end).
Now with the new setting that works better:

<p align="center">
   <b>Left: Original image as max intensity projection for reference. Right: New output Skl 3D file (where Subtract Background and Gaussian Blur were used for pre-segmentation image processing) that shows how length is measured.</b>
   <br>
   <a href="https://github.com/user-attachments/assets/23fb767e-d5a5-49c2-a746-e02926342095"><img src="https://github.com/user-attachments/assets/23fb767e-d5a5-49c2-a746-e02926342095" width=1000></a>
   <br>
   <i>Credit for microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>

And this is due to the better and more correct cilium detection without distraction from off focus blur:

<p align="center">
   <b>Left: Old RP_3D.tif output. Right: New, improved RP_3D.tif output.</b>
   <br>
   <a href="https://github.com/user-attachments/assets/f4673bcf-f3e8-4aca-84ad-44c6cd7e9079"><img src="https://github.com/user-attachments/assets/f4673bcf-f3e8-4aca-84ad-44c6cd7e9079" width=1000></a>
   <br>
   <i>Credit for original microscopy image: &copy; Gadadhar lab, 2024.</i>
</p>


This analysis now features much more precise length estimates.

---

<p align="center">
   <b>Please note that the exact values for the subtract background and Gaussian blur are dependent on the image. Consider optimizing this for your individual image as shown above.</b>
</p>

---

## Update for CiliaQ Preparator v0.2.1 and CiliaQ v0.2.2 (December 2026)

Since this answer was written, CiliaQ Preparator has new options that help with off-focus blur.

**How to choose the Subtract Background radius for your images.** The radius is given in pixels, so the right value
depends on how large one pixel is in your image. First measure the width of a cilium in your image, in pixels (draw a
line across a cilium in Fiji and read its length). For most images, a radius of about three times this width is a good
start. If off-focus blur remains, lower the radius step by step, down to a little more than the width of a cilium.
The off-focus blur is much wider than the sharp cilium, so a small radius removes more of the blur and keeps the
cilium. In the image above, 5 px worked. But the smaller the radius, the more it also removes dim parts of the cilia,
and where two cilia cross, it can make them merge into one object. So test the radius on a part of your image that
contains dim and crossing cilia. The [CiliaQ Preparator tutorial](https://github.com/hansenjn/CiliaQ/wiki/Tutorial-CiliaQ-Preparator#choosing-the-radii-for-your-pixel-size)
explains how to choose all preprocessing radii from the width of your cilia.

**Ridge detection: each cilium only in the plane where it is in focus.** Ridge detection traces cilia as thin lines. If the Ridge detection's z method *2D in-focus plane* (the default) is selected, each point of a cilium is only kept in
the plane where the cilium is in focus and blurred light of the same cilium in the planes above and
below is ignored. The blur therefore no longer becomes part of the cilium, and the cilium is a thin line that follows its center,
which gives lengths closer to hand-traced ones. See
[Ridge detection in CiliaQ Preparator](https://github.com/hansenjn/CiliaQ/wiki/Ridge-detection-in-CiliaQ-Preparator),
section *Z-stacks*.

**When the blurred image lies beside the cilium.** In some microscopes, the blurred image of a cilium in the planes
below or above its focus is shifted sideways. Ridge detection can then find a second, dimmer line beside the
cilium in out-of-focus planes. Switch on the *copy rule* of ridge detection to remove such copies, or analyse only the
sharpest plane of the stack as a 2D image, if you only see flat-lying cilia in your image. See *Out-of-focus copies* in the section
*Clean-up rules* of the
[ridge detection page](https://github.com/hansenjn/CiliaQ/wiki/Ridge-detection-in-CiliaQ-Preparator#clean-up-rules).

**Upright cilia.** A cilium that stands upright in the stack is blurred along z in any microscope, because the planes
lie farther apart than the pixels and because optically the resolution in z is worse than in xy resulting in more blurring in z of an object that is at the diffraction limit, i.e., a cilium, than in xy. CiliaQ's length of such cilia is less reliable than that of cilia lying flat; see
the [CiliaQ tutorial](https://github.com/hansenjn/CiliaQ/wiki/Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ).