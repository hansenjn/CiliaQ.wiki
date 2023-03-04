<p align="center">
<i>Answer provided on 4th of March 2023.</i>
</p>

---

By default CiliaQ is set to "additionally exclude cilia touching x or y or z borders". Since in a 2D image all objects "touch" the z borders as it has just one plane, CiliaQ by default will exclude all cilia from the results file. The results file then looks e.g. as follows:

<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222919406-ada5f896-a0da-4af5-9750-6d86201c0db2.png" width=680>
</p>


To circumvent exclusion of all cilia make sure that you modify the settings of the CiliaQ plugin to "exclude cilia touching x or y borders" only:
<p align="center">
   <img src="https://user-images.githubusercontent.com/27991883/222919143-06c880c8-f021-44d5-996e-34e65342836f.png">
</p>

In turn, you will obtain results for all cilia in the image (except for those touching x or y borders). Alternatively, if desired to not exclude cilia touching x or y borders either, you may also select "additionally exclude nothing" to obtain results in 2D images.

---

Note that the Q&A that you just read is similar to the following Q&A, which you may also want to read:
- [After CiliaQ analysis, some cilia are labeled with grey numbers in the 3D output file. For these cilia, no results appear in the output files. How can I retrieve the results for these cilia?](https://github.com/hansenjn/CiliaQ/wiki/Q&A:-After-CiliaQ,-results-for-cilia-labeled-grey-in-the-3D-output-images-are-not-output.-Why%3F)
