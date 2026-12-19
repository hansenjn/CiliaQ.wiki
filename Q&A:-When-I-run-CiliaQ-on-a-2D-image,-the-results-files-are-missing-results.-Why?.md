<p align="center">
<i>Answer provided on 4th of March 2023.</i>
</p>

---

**Update for CiliaQ v0.2.0 and later:** CiliaQ now does this for you. In a 2D image, the options "cilia touching x or y or z borders" and "cilia touching x or y borders or whose thickest part is located at the z border" are switched to "cilia touching x or y borders", and CiliaQ posts a note (from v0.2.2 on also in the image's `_CQ_log.txt`). If the results of a 2D image are still empty, read the notes, and see [this Q&A](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-After-CiliaQ,-results-for-cilia-labeled-grey-in-the-3D-output-images-are-not-output.-Why%3F) for other reasons why cilia are excluded. The answer below applies to versions before v0.2.0.

By default CiliaQ is set to "additionally exclude cilia touching x or y or z borders". Since in a 2D image all objects "touch" the z borders as it has just one plane, CiliaQ by default will exclude all cilia from the results file. The results file then looks e.g. as follows:

<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/222919406-ada5f896-a0da-4af5-9750-6d86201c0db2.png"><img src="https://user-images.githubusercontent.com/27991883/222919406-ada5f896-a0da-4af5-9750-6d86201c0db2.png" width=680></a>
</p>


To circumvent exclusion of all cilia make sure that you modify the settings of the CiliaQ plugin to "exclude cilia touching x or y borders" only:
<p align="center">
   <a href="https://user-images.githubusercontent.com/27991883/222919143-06c880c8-f021-44d5-996e-34e65342836f.png"><img src="https://user-images.githubusercontent.com/27991883/222919143-06c880c8-f021-44d5-996e-34e65342836f.png"></a>
</p>

In turn, you will obtain results for all cilia in the image (except for those touching x or y borders). Alternatively, if desired to not exclude cilia touching x or y borders either, you may also select "additionally exclude nothing" to obtain results in 2D images.

---

Note that the Q&A that you just read is similar to the following Q&A, which you may also want to read:
- [After CiliaQ analysis, some cilia are labeled with grey numbers in the 3D output file. For these cilia, no results appear in the output files. How can I retrieve the results for these cilia?](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-After-CiliaQ,-results-for-cilia-labeled-grey-in-the-3D-output-images-are-not-output.-Why%3F)
