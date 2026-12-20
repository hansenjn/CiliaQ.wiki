Question: "For some cilia, I obtain no cilium length value, with the # of found skeletons value equal to 0. Why? And how to fix it? Should I include those NA values as 0 length?"

<p align="center">
<i>Answer provided on 11th of January 2023 based on <a href="https://github.com/hansenjn/CiliaQ/discussions/7#discussioncomment-4658272">a Question in the CiliaQ Discussion forum</a>.</i>
</p>

***

The problem with these cilia is that they are spherical. CiliaQ uses skeletonization of the cilium object to determine the length and because skeletonizing a sphere yields a point, the results has no length value.

Let's first look at why CiliaQ uses skeletonization:
* In CiliaQ, the length of the cilium is determined based on the skeleton of the ciliary "mask". This is valid since cilia have a width that lies at the diffraction limit - thus, their appearance of a cilium in light-based microscopy images appears "blurred", even at a very good "scanning" rate / with a very good camera that allows you to reach pixel widths below the wavelength of light (e.g., 0.05 µm). Consequentially, the actual length of the cilium corresponds only to the central line of a ciliary "appearance"/ segmentation mask:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/211896521-50ddba45-9c66-4d64-aa43-0391f0e7905e.png"><img src="https://user-images.githubusercontent.com/27991883/211896521-50ddba45-9c66-4d64-aa43-0391f0e7905e.png"></a>
</p>

* Deriving the skeleton and using that as the length measurement has also a second advantage. It makes the analysis less sensitive to the segmentation method selected by a user. For different segmentation methods you may detect wider or narrower ciliary masks (e.g. wide masks with Canny3D since it includes the edges of the appearing cilium, while narrower masks with a harsh threshold algorithm like "RenyiEntropy") - however, the skeleton is almost the same even when applying it to images generated with different segmentation methods.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/211897565-90d3c824-63d0-42fd-a9cb-d4fed8989901.png"><img src="https://user-images.githubusercontent.com/27991883/211897565-90d3c824-63d0-42fd-a9cb-d4fed8989901.png"></a>
</p>

* If one would go with the length measurements from begin of a mask to end of a mask the measurement would be very sensitive to different segmentation methods and easily biased by the segmentation method.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/211900763-06aa49e4-dd7b-44fb-9584-a8013d405d14.png"><img src="https://user-images.githubusercontent.com/27991883/211900763-06aa49e4-dd7b-44fb-9584-a8013d405d14.png"></a>
</p>

* Now if we see a "mask" for a cilium that is like a sphere the skeleton will be a point and thus has no length:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/211897788-b9c463fc-b4f2-4f81-b4f9-be98529f14a8.png"><img src="https://user-images.githubusercontent.com/27991883/211897788-b9c463fc-b4f2-4f81-b4f9-be98529f14a8.png"></a>
</p>

Of course in reality the "spherical" cilium might have a length. Such "spherical" cilia structures in the image may relate to:
- In the case of analyzing a 2D image in CiliaQ (no different z planes, e.g., acquiring an epifluorescent image or only one confocal plane, or analyzing a maximum intensity projection of a stack): the sphere cilium may be only a cross-section through the actual cilium or it may relate (in non-confocal microscopy) to a "standing" cilium (a cilium aligning with the imaging axis = the z axis = the objective). 
- In case you analyze a 3D image: It could be that it relates to a cilium at the edge of the stack and thus you see only a fraction of it - or it could be an extremely short cilium (few nm or hundreds of nm long), such as a ciliary "stub" (e.g. emerging from a degrading, shedding off, or forming cilium, which your marker of choice labels only as a "point" that appears as a spherical mask in CiliaQ after segmentation).

In any case, it makes sense to include these cilia into a quantification. To do so, one may either include them with a length of zero or one may just add to all cilia in the experiment (those that give length values and those that give zero length values) a fixed value corresponding to one pixel length or less (e.g., 0.1 µm). It is justifiable since the "spherical" zero-length may actually refer to a ciliary length below the diffraction limit. This addition of a fixed value to all cilia will not bias the data but instead improve the possibility to compare different groups.

**Update for CiliaQ v0.2.0 and later:**
- With a segmented basal body channel, such cilia do get a length: CiliaQ then takes the straight distance from the basal body to the center of the cilium object. In v0.2.0 and v0.2.1, the same happened when a cilium gave more than one skeleton; from v0.2.2 on, such a cilium gets no length as a precaution to avoid length estimation that are imprevise. So with basal bodies, check `# of found skeletons`: if it is 0, the length is this straight line.
- The skeleton depends much less on the segmentation method than the extent of the mask, but it is not entirely independent of it: in the tests for the method pages of this wiki, wider masks gave slightly longer lengths (see, e.g., [Canny 3D](https://github.com/hansenjn/CiliaQ/wiki/Canny-3D-in-CiliaQ-Preparator#sigma) and [Fraction thresholds](https://github.com/hansenjn/CiliaQ/wiki/Fraction-thresholds-in-CiliaQ-Preparator#the-fraction-f-from-wide-masks-to-broken-cilia)). However, cilia are similarly affected if images are processed with the same setting, allowing direct comparison for measurements from images processed with the same method and settings. In conclusion, compare lengths only between images that were segmented with the same method and settings.
- From v0.2.2 on, the column *Maximum span* gives a size for every object, also without a skeleton: the largest distance between two of its voxels (0 for an object of one voxel). For a round object it is about its diameter, i.e. the width of its blurred appearance, not the length of the cilium.