# How are the cilia numbered in the output txt-files? How can I find specific cilia in the output image more easily?
<p align="center">
<i>Answer provided by Lilian Fu, in July 2021.</i>
</p>

You may find the labelling of detected cilia in the output images confusing at first glance but understanding how CiliaQ assigns number IDs to each cilium might help. Since we are working with stacks of images that create a three-dimensional space CiliaQ scans the images along the three axes. For each image slice, it will first look for ciliary objects along the x-, then the y- and finally the z-axis. The detected cilia are numbered in that order.

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/162587562-126f131b-44d6-4581-bed0-1eaf4911cc54.png">
   <br>
   <i>Extracted image from an examplary ..._CQ_RP.tif file.</i>
</p>
