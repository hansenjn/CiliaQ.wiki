CiliaQ Preparator segments the cilia automatically. Even with good settings, a few mistakes can remain: a cilium
broken into two pieces, two cilia joined into one, or a structure that is not a cilium. CiliaQ Editor lets you fix
such mistakes by hand, before CiliaQ measures the cilia. It records every change you make.

<p align="center">
<i>Written tutorial for CiliaQ Editor v0.0.4, December 2026, based on an earlier draft by Lilian Fu.</i>
</p>

***

<p align="center">
   <i>Prefer a video? <a href="https://youtu.be/MJYeIk_jsCw">Watch the video tutorial on YouTube</a>.   
   Note though that it was made with an earlier version. Colors, layouts,  and buttons may differ and more functions have been added, but the ideas are the same. After watching the video, also read this page.</i>
   <br><br>
   <a href="https://youtu.be/MJYeIk_jsCw"><img src="https://img.youtube.com/vi/MJYeIk_jsCw/hqdefault.jpg" width=200px></a>
</p>

***

**On this page**
1. [When to edit, and when not](#when-to-edit-and-when-not)
2. [Before you start](#before-you-start)
3. [Quick start](#quick-start)
4. [Opening the image and starting the Editor](#opening-the-image-and-starting-the-editor)
5. [The editing window](#the-editing-window)
6. [Editing](#editing)
7. [Saving](#saving)
8. [Next step: CiliaQ](#next-step-ciliaq)
9. [Editing as part of your method](#editing-as-part-of-your-method)
10. [If something goes wrong](#if-something-goes-wrong)

## When to edit, and when not

Think of the Editor as an **eraser and a pencil** for the stencil that the Preparator cut. With the eraser you
remove voxels from the mask; with the pencil you add voxels back, taking their brightness from the original image.

A few words that this page uses:

- **Segmented channel (mask):** the channel of the `_CQP.tif` in which the Preparator kept only the cilia; everything
  else is 0.
- **Unsegmented copy:** an untouched copy of the same channel, which the Preparator adds when you tick *Include also
  an unsegmented copy of the channel*.
- **Selection (ROI, "region of interest"):** an outline that you draw on the image with one of Fiji's selection
  tools.
- **Slice (plane):** one image plane of a z-stack. **Frame:** one time point of a time-lapse.
- **Voxel:** one dot of a 3D image (a "3D pixel").

**Edit only what is clearly wrong, and as little as possible.** Every edit is a decision made by you, not by a rule
that the computer applies to all images alike. Too many edits can bias your data. So:

- **If the same mistake appears in many cilia or many images, improve the segmentation instead.** Go back to the
  [CiliaQ Preparator tutorial](Tutorial-CiliaQ-Preparator) and its section *Which settings for my images?*. Editing
  is for the few mistakes that remain.
- **Some mistakes have other fixes that need no editing:**
  - small specks: CiliaQ's minimum cilium size removes them;
  - cilia touching the image border: CiliaQ can exclude them;
  - a falsely detected object: keep it, and exclude its ID from your results after CiliaQ. Or use the plugin
    DeleteROI by the Pazour lab (see the Q&A *How can I clean CiliaQ output data* on the
    [Wiki home](https://github.com/hansenjn/CiliaQ/wiki#qa-question-and-answer));
  - a cilium broken into pieces: CiliaQ v0.2.2 can join pieces across a small gap
    ([Joining in CiliaQ](Label-images-and-joining-in-CiliaQ#joining-the-pieces-of-a-cilium));
  - touching cilia: segment them as a label image with ridge detection or expansion from seeds
    ([Label images in CiliaQ](Label-images-and-joining-in-CiliaQ)).
- **Be consistent.** Decide beforehand what you correct and how, and do the same for every image of the data set.

## Before you start

1. **CiliaQ Editor is installed together with CiliaQ** (see [Installing CiliaQ](Installing-CiliaQ)). It is in the
   menu *Plugins › CiliaQ › CiliaQ Editor v0.0.4*.
2. **You need the `_CQP.tif` of CiliaQ Preparator, with an unsegmented copy of the segmented channel.** If you did
   not tick *Include also an unsegmented copy of the channel*, run the Preparator again with it ticked. The Editor
   copies voxels from that copy when you add them, and you need it to see where the real cilia are.
3. **The segmented channel must be a mask:** made with the style *Keep intensities above threshold* or one of the
   binary styles. **Label images** (ridge detection, expansion from seeds) **cannot be edited**: the Editor stops with
   "editing prohibited". For label images, change the Preparator settings or use CiliaQ's options instead.
4. **Find the two channel numbers** in the `_CQP.tif`. Open the `_CQP.txt` that belongs to it and look at the end,
   under *Channels in output image*. Example:

   ```
   Channels in output image:
   Channel 1:	previous channel 1
   Channel 2:	previous channel 2
   Channel 3:	previous channel 3 (segmented)
   Channel 4:	previous channel 3
   Channel 5:	previous channel 4
   ```

   Here the segmented channel is **3** and its unsegmented copy is **4**. The copy always comes right after the
   segmented channel.

## Quick start

1. Open `<name>_CQP.tif` with *File › Open…* or drag and drop the image into the FIJI status bar.
2. Start *Plugins › CiliaQ › CiliaQ Editor v0.0.4*.
3. Enter the segmented channel and its copy (e.g. 3 and 4). Press OK.
4. Zoom in. Go through the image piece by piece and plane by plane.
5. Draw a selection around a mistake with the *Freehand selection* tool, then press:
   **F1** to add it to the mask, **F2** to remove it from the mask in this plane, **F4** to remove it from all planes.
   **Ctrl+Z** undoes the last edit.
6. Press *finish analysis & save editings* and confirm.
7. Run CiliaQ on `<name>_CQP_ed.tif`, with the same channel numbers.

## Opening the image and starting the Editor

1. **Open the `_CQP.tif` from your disk** (*File › Open…*, or drag it onto the Fiji status bar). The Editor saves its output next to
   this file. Do not use an image that you created or duplicated in Fiji without saving it.
2. **Start the Editor:** *Plugins › CiliaQ › CiliaQ Editor v0.0.4*. This dialog opens:

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/editor_v004_settings-dialog.png"><img width="600" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/editor_v004_settings-dialog.png"
       alt="The settings dialog of CiliaQ Editor v0.0.4: segmented channel (2), unsegmented copy (3), add pixels even if intensity is 0, output image name"></a>
</p>

| Setting | What to enter | Default |
|---|---|---|
| Channel Nr of channel that is segmented / semi-binarized / binarized | the segmented channel of the `_CQP.tif` (the Editor writes into this channel) | 2 |
| Channel Nr of an unmodified/unsegmented copy of the same channel | its unsegmented copy (the Editor copies from this channel) | 3 |
| Add pixels to mask even if intensity is 0.0 in the unsegmented copy of the channel | see below; leave it off unless you need it | off |
| Output image name | see [Saving](#saving) | *save as filename + suffix '_ed'* |

The defaults (2 and 3) fit only an image whose cilia were in channel 2. **Always enter the numbers from your
`_CQP.txt`.** The Editor refuses channel numbers that do not exist and the same number in both fields.

**Add pixels to mask even if intensity is 0.0 in the unsegmented copy of the channel.** Normally, voxels that are 0 in
the copy are never added: adding them would add nothing to a mask that keeps intensities. Tick this only for images
whose background is exactly 0 (e.g. some photon-counting detectors), where a gap inside a cilium can be 0.

- In a *Keep intensities* mask, such voxels are written as 1.0, although their real value is 0. Intensity values that
  CiliaQ measures in this channel are then slightly wrong. Intensities of other channels are not affected.
- In a binary mask, they get the maximum value, like every other mask voxel.
- Leave it off if you want to combine the results with images edited by an earlier Editor version.

When you press OK, the Editor checks the pair of channels:

- In a **binary** segmented channel (only 0 and the maximum value), anything goes.
- Otherwise, every voxel above 0 in the segmented channel must have **the same value as in the copy**. If not, the
  Editor stops with "Plugin canceled because editing prohibited: pixel intensities in the segmented channel do not
  match the intensities in the unsegmented channel". This happens with a wrong pair of channels, a label image, or a
  segmented channel that was changed after the Preparator.

## The editing window

When editing starts, the Editor window opens next to your image. The Editor changes the display for editing:

- **Magenta:** the segmented channel. Its display range is set to 0-5, so every voxel in the mask is bright.
- **Green:** the unsegmented copy, from 0 to its 99.9th percentile, so dim cilia are visible.
- All other channels are hidden.

Where both overlap, the image looks **white or light pink: in the mask, and stained.** **Green alone** is stain that
is not in the mask (missed). **Magenta alone** is mask with little or no stain. Panel 2 of the figure in
[Checking the result](Tutorial-CiliaQ-Preparator#checking-the-result) shows how a good result looks in these
colors.

The **sliders** at the bottom of the Editor window change the display only, not the data: *Max* of the segmented
channel, and *Min* and *Max* of the copy. Lower the copy's *Max* to see dim signal. When you save or cancel, the
original colors come back.

The Editor window also shows the instructions and the number of *Editings performed*.

## Editing

### Finding the mistakes

1. **Zoom in** on one corner of the image: *Magnifying glass* tool (click to zoom in, right-click to zoom out), or
   place the mouse and press **+** / **-**. A small rectangle in the upper left corner of the image shows which part
   you see. Move around with the *Scrolling* tool (the hand), or hold the space bar and drag.
2. **Go through the planes** with the *z* slider below the image. A cilium can look broken in one plane and whole in
   the next.
3. **Work in a fixed order,** e.g. quarter by quarter of the image, so that you do not miss a region or check one
   twice.
4. The other channels can help you judge. A cilium usually sits next to a nucleus. To look at the nuclei, show their
   channel for a moment with *Image › Color › Channels Tool…*.

### The tools

First draw a selection on the image. The *Freehand selection* tool is best: you can follow the shape of a cilium
closely. Then use a button or its key (click on the image first, so that it receives the key):

| Button | Key | What it does |
|---|---|---|
| *add selection* | **F1** | adds every voxel inside the selection to the mask, **in the current plane only**. The voxels get their values from the copy. |
| *remove selection* | **F2** | removes every voxel inside the selection from the mask (sets it to 0), in the current plane only. |
| *add sel. to all slices* | **F3** | adds inside the selection in **every plane** of the current time point. |
| *remove sel. from all slices* | **F4** | removes inside the selection from every plane of the current time point. |
| *undo last editing* | **Ctrl+Z** | undoes the last edit. An F3 or F4 edit is undone as one step. There is no redo. |

All edits apply to the current time point only. In a time-lapse, correct each time point on its own.

**"Add" adds everything inside the selection, not only the cilium.** A loose selection around a gap also adds the dim
background around it, and the cilium gets wider. Draw tight selections. **F3 is rarely right for cilia:** it adds the
selection in every plane, also where there is only background, and makes a block that reaches through the whole
stack. **F4 is the quick way to delete an object** that is not a cilium, but check first that no real cilium lies
under the selection in another plane.

### Typical corrections

| Mistake | What to do | Watch out |
|---|---|---|
| **A false object** (debris, a stained cell body, a mitotic spindle) | draw around it, **F4** | other cilia under the selection in other planes are removed too |
| **A cilium broken into pieces** | a tight selection over the gap, **F1**, in every plane where the gap is | if the gap voxels are 0 in the copy, nothing is added (see the zero option) |
| **A dim part missing** | a tight selection over the missing part, **F1**, plane by plane | do not add the background around it |
| **Two cilia joined into one** | remove a line of voxels where they touch, **F2**, in **every plane** where they touch | the cut must be at least 2 voxels wide: with *Increase range for connecting* (on by default), CiliaQ also connects voxels that touch only diagonally, also across planes |

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2018.png"><img width="300" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2018.png"
       alt="Three cilia whose masks touch, so CiliaQ counts them as one object"></a>
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2019.png"><img width="300" src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/QA%202021-04-07%2019.png"
       alt="The same after editing: voxels removed where the cilia touched, so they are three objects"></a>
</p>

<p align="center"><em>
Separating touching cilia. <b>Left, before editing:</b> the masks of three cilia touch, so CiliaQ would count them as
one object. <b>Right, after editing:</b> a line of voxels was removed where they touched, so CiliaQ counts three
cilia. These images were made with an earlier Editor version, which used other colors: here the mask is cyan, the
unsegmented copy red, and both together white. In v0.0.4, the mask is magenta and the copy green.
</em></p>

**Before you save,** go through all planes once more and check each edit.

## Saving

Press **finish analysis & save editings** and confirm with *Yes*. The original colors come back, and the Editor saves
next to your `_CQP.tif` (here for `image_CQP.tif`):

| File | Content |
|---|---|
| `image_CQP_ed.tif` | the edited image, with all channels. This is the file for CiliaQ. |
| `image_CQP_ed.txt` | the record: date, image name, the two channel numbers, the zero option, the number of edits, and for each edit whether voxels were added or removed, in which plane and time point; the Editor version |
| folder `image_CQP_ed` | every selection you used, as ImageJ ROI files (`1_s7_t1_add.roi`, `2_s7_t1_rem.roi`, ...: edit number, plane, time point, added or removed). You can open them in Fiji's ROI Manager to see exactly what was changed. |

An edit with F3 or F4 is recorded once for every plane, and *Editings performed* counts it that way too.

**Output image name** (in the settings dialog):

- *save as filename + suffix '_ed'*: as above. **A file with the same name is overwritten,** e.g. when you edit the
  same image twice.
- *save as filename + suffix 'ed' + date*: `image_CQP_ed_261212_143005.tif` (yyMMdd_HHmmss), so earlier edits are
  kept.
- *overwrite input file*: replaces `image_CQP.tif`. Its record is saved as `image_CQP.txt`, which **replaces the
  Preparator's report** of that image. Avoid this choice unless you keep a backup.

To discard all edits, press **cancel analysis & discard editings** (red) and confirm. If you close the image window by
mistake while editing, the Editor asks whether to restore the image with all edits so far (if you had made any).

## Next step: CiliaQ

Run [CiliaQ](Detecting-and-quantifying-cilia-from-the-segmented-image-with-CiliaQ) on `<name>_CQP_ed.tif`:

- The channels are the same as in the `_CQP.tif`. Enter the **segmented** channel as the *reconstruction* channel.
  The unsegmented copy can serve as an intensity channel.
- In a mask edited with *Keep intensities*, added voxels carry their real intensities, so CiliaQ's intensity values
  stay correct (except for voxels added with the zero option, see above).
- The marks that CiliaQ Preparator v0.2.1 writes in the plane labels (`segm ...`) stay in the edited file.
- Keep the `_CQP.txt`, the `_CQP_ed.txt` and the ROI folder with your data.

## Editing as part of your method

- **Write down one criterion** for what counts as a mistake and how you correct it. Apply it to all images and all
  conditions alike.
- **Edit without knowing the condition** of each image if you can (e.g. with coded file names), to avoid unconscious
  bias.
- **Report it** in your methods: that masks were corrected by hand, your criterion, and how much was edited. The
  `_ed.txt` files give the number of edits per image.
- **Prefer fixes that apply to all images** where they work: better Preparator settings, CiliaQ's minimum size and
  border options, or excluding objects afterwards.

## If something goes wrong

| What happens | Reason | What to do |
|---|---|---|
| "No image open." | the Editor was started without an open image | open the `_CQP.tif` first |
| "The specified ... channel number ... is out of range." | a channel number larger than the number of channels | read the channel list at the end of the `_CQP.txt` |
| "Select different channels for the segmented and the unsegmented channel." | both fields hold the same number | enter the segmented channel and its copy |
| "Plugin canceled because editing prohibited: pixel intensities ... do not match ..." | a wrong pair of channels, a label image, or a segmented channel that was changed | enter the right pair; label images cannot be edited; run the Preparator again with the unsegmented copy |
| "Could not switch colors automatically since no composite image." | the image is not shown as a multi-channel composite | editing still works; set the colors yourself (*Image › Color › Channels Tool…*, *Composite*), or open the `_CQP.tif` again from disk |
| An error right after the dialog | the image was not opened from a file (e.g. a duplicate or projection made in Fiji) | save it, open it from disk, start again |
| A key does nothing | the image window does not have the focus | click on the image (with the selection tool), then press the key; or use the buttons |
| Nothing is added in a gap | the gap voxels are 0 in the copy | tick the zero option (and note what it does to intensities) |
| The image window was closed by accident | – | if you had made edits, the Editor offers to restore the image with all of them |

Something else? Ask on the [CiliaQ discussions forum](https://github.com/hansenjn/CiliaQ/discussions) or report it on
the [CiliaQ Editor issue tracker](https://github.com/hansenjn/CiliaQ_Editor/issues).
