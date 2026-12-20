Question: "Once I have finished running my images through CiliaQ, some of the cilia turn out grey in the 3D output file and I cannot see results for their IDs in the text-files provided. Do you know of a way to make sure all of the cilia are recognised?"

<p align="center">
<i>Answer provided on 06th of August 2021.</i>
</p>

***

This problem relates to the following setting in CiliaQ:
<p align="center">
   <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20Exclude%20settings.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20Exclude%20settings.png" width = 600></a>
   <br>
   <i>Exclude options provided in the CiliaQ settings dialog.</i>
</p>

By default "additionally exclude ... cilia touching x or y or z borders" is selected. This means that all detected 3D objects that touch the x,y, or z borders of the stack are excluded in the output. The numbers appearing in white/grey in the output 3D files have been touching the stack borders and thus been excluded. The numbers appearing in green in the 3D image are those that do not touch x,y, or z borders and thus are also reported in the output txt files.
<p align="center">
   <p align="center">
      <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20RP_3D.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20RP_3D.png" width = 400></a>
      <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20SKL_3D.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20SKL_3D.png" width = 400></a>
      <br>
      <i>Example 3D output files from CiliaQ, showing ciliary masks / skeletons labeled with green and white / grey IDs. Green IDs refer to cilia that do not touch stack borders and white/grey IDs refer to cilia that touch the stack borders and thus, are excluded from results txt-files under default settings. For example, the cilium with ID 13 was excluded because it touches the y border of the image. The cilium with ID 1 was excluded because it touches the z border of the image.<br>Original image provided by (c) J.N.Hansen.</i>
</p>

Side note: CiliaQ considers cilia as touching the z borders of the images if parts of the ciliary mask are lying in the first or last slice of the image stack.
<p align="center">
   <p align="center">
      <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20ed.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-08-06%20CiliaQ%20ed.png" width = 400></a>
      <br>
      <i>Exemplary ...CQP_ed.tif image created in the CiliaQ workflow. Only the channel revealing the ciliary segmentations (cyan) is displayed. The first slice image is displayed, showing that some ciliary masks are touching the z border (arrows). Original image provided by (c) J.N.Hansen.</i>
</p>

If you want to retrieve results also for cilia that touch the z borders, you can select "additionally exclude... cilia touching x or y borders". Then also cilia touching z borders will be reported in the output files.

**Update for CiliaQ v0.2.0 and later:**
- With a segmented basal body channel, the setting *Remove* in the basal-body dialog can exclude cilia without a basal body (the default removes cilia without basal bodies and basal bodies without cilia). These cilia also get white / grey IDs in the 3D images. From v0.2.2 on, the header of the `_CQ.txt` file counts them separately (`# cilia excluded by the BB filter:`). See [Basal body detection in CiliaQ](https://github.com/hansenjn/CiliaQ/wiki/Basal-body-detection-in-CiliaQ).
- In a 2D image, CiliaQ ignores the z border by itself (see [this Q&A](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-When-I-run-CiliaQ-on-a-2D-image,-the-results-files-are-missing-results.-Why%3F)).
- In the `_CQ_RP.tif` file, the colours differ from the 3D images: there, the IDs of excluded cilia are yellow and those of reported cilia white. So a white / grey ID means "excluded" in the 3D images, but "reported" in the `_CQ_RP.tif` file.