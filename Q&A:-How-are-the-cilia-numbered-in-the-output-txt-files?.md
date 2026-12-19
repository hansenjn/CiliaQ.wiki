# How are the cilia numbered in the output txt-files?
<p align="center">
<i>Answer provided by Lilian Fu, in July 2021.</i>
</p>

You may find the labelling of detected cilia in the output images confusing at first glance but understanding how CiliaQ assigns number IDs to each cilium might help. Since we are working with stacks of images that create a three-dimensional space CiliaQ scans the images along the three axes. For each image slice, it will first look for ciliary objects along the x-, then the y- and finally the z-axis. The detected cilia are numbered in that order.

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/162587562-126f131b-44d6-4581-bed0-1eaf4911cc54.png"><img src="https://user-images.githubusercontent.com/27991883/162587562-126f131b-44d6-4581-bed0-1eaf4911cc54.png"></a>
   <br>
   <i>Extracted image from an examplary ..._CQ_RP.tif file.</i>
</p>

**Update for CiliaQ v0.2.0 and later:**
- The IDs of excluded cilia (e.g. at the image border) do not appear in the results table, so the IDs in the table can have gaps.
- With a segmented basal body channel, basal bodies without a cilium can get rows of their own; in an image without time steps, their IDs follow those of the cilia.
- From v0.2.2 on: pieces that are joined (*Join pieces closer than*) keep the ID of their first piece. In a label image, the ID is CiliaQ's own number in the order above, not the label value.
- In a time-lapse image, one ID stands for one cilium in all time steps.
