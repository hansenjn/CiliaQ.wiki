Since v0.2.2, CiliaQ can read a segmented channel in two ways:

- as a **mask** (as in earlier versions): every voxel above 0 belongs to a cilium, and voxels that touch each other
  form one cilium;
- as a **label image**: every object carries its own value (1, 2, 3, …, its *label*), and only voxels with the **same
  value** form one cilium. So **two cilia that touch stay two cilia.**

**Use label mode when your segmentation already tells the cilia apart**, e.g. the output of
[ridge detection](Ridge-detection-in-CiliaQ-Preparator) or
[expansion from seeds](Expansion-from-seeds-in-CiliaQ-Preparator) in CiliaQ Preparator, or a label image from another
tool (e.g. Cellpose, ilastik or a tracking tool). If you read such an image as a mask, CiliaQ joins touching cilia into
one object again and uses the label values as if they were intensities.

A second new option, **joining**, puts the pieces of one cilium back together when a gap in the staining or in the
segmentation has split it.

**Metaphorical explanation:** Think of the segmented image as a map of islands. A **mask** only says "land" or
"water", so two islands whose coasts touch become one island. A **label image** gives every island its own name, so
touching islands keep their names and stay two islands. **Joining** builds bridges: two pieces of land that are closer
to each other than the gap are counted as one island (in a label image, only pieces with the same name).

**Requirements:** CiliaQ v0.2.2. Joining needs a calibrated image, since the gap is given in the image's unit (e.g.
µm). If needed, set the voxel size under *Image › Properties…* before you run CiliaQ.

## Label images

### How CiliaQ reads them

1. **Each label value is one object.** Voxels with the same value that touch each other form one cilium (with
   *Increase range for connecting*, also voxels that touch only diagonally). Neighbouring voxels with different values
   belong to different cilia.
2. **A label in several pieces.** If the voxels of one label do not touch each other, CiliaQ first treats each piece as
   a cilium of its own, and the log says so ("… label(s) lie in several pieces and are analysed as separate cilia").
   This happens, e.g., where the ridge detection of CiliaQ Preparator lets one filament pass under another one, or, in
   *3D*, where one filament meets the side of another one at the same depth: the voxels of the other filament cut the
   label of the first one into two pieces, although both pieces carry the same label (see the figure below). To put
   such pieces back together, use joining (see below), which in a label image only joins pieces with the same label.
   For crossing filaments such as flagella, always set a join gap above 0 (about 1 µm). Keep the gap small, though:
   two different cilia that happen to share a label value (e.g. because labels are numbered anew in every frame of a
   time-lapse) are also joined if they lie within the gap.
3. **The minimum cilium size, the exclusion of cilia at the image borders and every result** then work per object, as
   for masks.
4. **Intensities:** label values are not intensities. In label mode, the intensity columns of the reconstruction
   channel give the label values, which carry no biological information. Measure intensities in an unsegmented channel
   (channel A or B), e.g. in the copy that CiliaQ Preparator keeps with *Include also an unsegmented copy of the
   channel*.
5. **Surface:** in label mode, the surface of a cilium also counts the faces where it touches a cilium with another
   label. So the surface of a cilium does not change when another cilium touches it.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/label_pieces_3D.png"><img src="https://raw.githubusercontent.com/wiki/hansenjn/CiliaQ/figures/label_pieces_3D.png"
       alt="A T of two filaments in 3D: the top bar is one label, cut in two by the stem; CiliaQ counts two cilia with join gap 0 and one with a join gap of 1 µm"></a>
</p>

<p align="center"><em>
A label in two pieces, in a synthetic image segmented with CiliaQ Preparator's ridge detection (<i>3D</i>).
<b>(a)</b> The input: a horizontal bar and a stem that ends on its side.
<b>(b)</b> The labels as CiliaQ Preparator writes them: the bar is one label (one colour) on both sides of the stem,
but the voxels of the stem lie between the two halves, so the label of the bar is in two pieces that do not touch.
<b>(c)</b> CiliaQ with a join gap of 0 analyses each piece as a cilium of its own (green and red; the gap is ringed;
a cross marks each cilium): 8 cilia in all, and the log notes that a label lies in several pieces.
<b>(d)</b> With a join gap of 1 µm, CiliaQ joins the two pieces of the same label, and the bar is one cilium again (7
in all). Pieces of different labels are never joined.
</em></p>

### Getting started

1. **Make the label image**, e.g. with *RIDGE DETECTION* or *EXPANSION from seeds* in CiliaQ Preparator. CiliaQ
   Preparator marks the channel as a label channel in the saved image: its slice labels start with "segm labels ".
2. In CiliaQ, choose that channel under *Cilia* and tick **Contains labels (intensity value = cilium ID)**. In a
   macro, write `label-mode-cilia`.
3. If your basal-body channel holds labels too (e.g. from expansion from spot seeds), tick **BB channel contains
   labels** in the basal-body dialog. In a macro, write `label-mode-basal-body`.
4. Leave the other settings as for masks. One thing to keep in mind is the **minimum cilium size** (in voxels): a
   label image from ridge detection holds thin lines, one to a few voxels wide, so its cilia have far fewer voxels than
   in a full-width mask. In our test on ICC IF z-stacks (0.07 µm / px, 0.7 µm / z-slice), most cilia of 4-8 µm had about 140-290 voxels
   (110-460 in all), so a minimum cilium size of about 100 voxels would have suited these images. For your own images,
   start with the default of 10 voxels and raise it to just below the size of the smallest real cilia.

### Notes that CiliaQ gives

CiliaQ checks how a channel was marked by CiliaQ Preparator and what it contains, and notes possible mistakes in the
progress window and in the log file (`<name>_CQ_log.txt`):

- **A label channel read without *Contains labels*:** CiliaQ notes that the channel was marked as labels by CiliaQ
  Preparator, so touching cilia would merge. For images from other tools, CiliaQ notes "Label image without label
  mode?" when most cilia each hold one constant value.
- ***Contains labels* on a channel that CiliaQ Preparator marked as a plain segmentation:** label mode would split
  its cilia.
- ***Contains labels* on an intensity channel:** label mode splits such a channel into many tiny pieces of single
  intensity values, and a note says how many of the pieces are smaller than the minimum cilium size. Untick *Contains
  labels*.
- ***Contains labels* on a binary mask** (one value for all cilia): label mode changes no object, and a note says that
  the channel holds a single value. The same note appears for a label image with only one object, e.g. a CiliaQ
  Preparator image with one filament per frame, which carries the label 1 in every frame; you can ignore it then.

Images from other tools carry no mark of CiliaQ Preparator, so check the setting yourself for them.

**In our test** on 29 ICC IF z-stacks (segmented with ridge detection), the label
images gave the same cilia with and without label mode on 28 of the 29 stacks. On the stack with the most planes (42),
two cilia touched, and without label mode they were counted as one cilium (19 instead of 20 cilia). Label mode makes
a difference where cilia touch or cross, e.g. in dense fields or with long flagella.

## Joining the pieces of a cilium

The setting *Join pieces closer than [calibrated unit] (0 = off)* is found under *Cilia*. Two pieces are joined when
their closest voxels lie within the gap. In a mask, any two pieces can be joined; in a label image, only pieces with
the same label. Joined pieces form one cilium, and its skeleton is bridged across the gap, so the length runs through
the gap.

**The size rule:** a piece that is smaller than the *Minimum cilium size* is only joined to a piece that is at least
that large. Small specks can therefore still join a cilium, but they cannot join each other. Without this rule, the
many specks of a noisy mask would chain together into a few huge objects. If you want small pieces to join each other,
lower the minimum cilium size.

### Choosing the gap

- **Too small:** the pieces of a broken cilium stay apart, so one cilium is counted as two short cilia.
- **Too large:** neighbouring cilia, or a cilium and specks near it, become one object, so lengths grow and cilia are
  lost from the count.
- **Start with about the largest gap that you see inside a cilium** in your images (often 0.3-1 µm), and check that no
  two neighbouring cilia are joined.

**What joining does on different segmentations:**

- **Label images** (ridge detection, expansion from seeds): only pieces with the same label are joined, so joining
  never puts two cilia together. Use it to put back together the pieces of a label (see above).
- **Clean masks** (e.g., hysteresis or Canny 3D): joining changes little. Use it to repair the cilia that you see
  broken.
- **Masks with many specks** (e.g., a single threshold): joining chains the specks onto the cilia, and the cilia get
  longer the larger the gap. **Raise the minimum cilium size first:** specks can then no longer chain together; only a
  speck right next to a cilium can still join it, and the rest are removed. Or clean the mask in CiliaQ Preparator.

**Very noisy masks can take very long.** In a test on a mask with about 39,000 pieces (a crop of 512 × 512 pixels and
12 planes), a gap of 1 µm chained 35,000 of the pieces into one object, and its skeleton took more than an hour. CiliaQ
notes during the run when one object holds more than 20 pieces, and when joining takes longer than about a minute. If
you see these notes, stop the run, and lower the gap, raise the minimum cilium size, or clean the mask.

## Time-lapse: linking cilia across time

Under *Time-lapse*, the setting *Link cilia across time by* decides how CiliaQ follows each cilium from frame to frame:

| Connection | How it works | Settings | Use it for |
|---|---|---|---|
| **classic pixel-based frame connection** (default) | A cilium in one frame continues a cilium of an earlier frame if the two overlap, i.e. share at least one voxel position. | *Max frame gap* | cilia that move less than their own width per frame and do not touch each other |
| **linear assignment (frame-to-frame)** | The cilia of each frame are paired one to one with the cilia tracked so far, so that the distances between the pairs are as small as possible. The distance is measured between the basal bodies if both cilia have one, otherwise between the centres of the cilia. | *Max tracking distance* (in the image's unit, e.g. µm), *Max frame gap* | cilia that move farther, touch other cilia, or come from label images of CiliaQ Preparator |
| **by label ID (the same label in every frame)** | All voxels with one label value are one cilium, in every frame and at any distance. | needs *Contains labels*; *Max frame gap* applies only to basal bodies | label images whose labels stay the same over time, e.g. from a tracking tool |

**Max frame gap** is the number of frames in which a cilium may be missing (e.g. out of focus) and still continue the
same track. With the default of 0, a cilium that is missing in one frame becomes two tracks, as in earlier versions.
The classic connection links by overlap at the same position, so a cilium that moves more than its own width while it
is missing is not linked, whatever the gap.

**"By label ID" needs labels that stay the same across time.** CiliaQ Preparator numbers its labels anew in every time
step, so label 3 in one frame and label 3 in the next frame are not necessarily the same cilium. Link the label images
of CiliaQ Preparator with linear assignment. CiliaQ notes it if you choose "by label ID" for a channel that CiliaQ
Preparator marked as labels.

**"By label ID" also needs *Contains labels*.** The dialog refuses "by label ID" without it. A macro or a loaded
settings file runs on, but CiliaQ then links the frames by overlap instead and adds a note. On a binary mask, "by label
ID" would link every cilium into one object, since all cilia carry the same value (a note says so).

**"By label ID" with a label in several pieces:** if one label lies in several pieces in a frame, the pieces are
pooled into one cilium. Pieces that are farther apart than the join gap get no skeleton bridge, so that cilium may have
no length in that frame, and a note says so. Raise the join gap if this happens.

**Do not use the classic connection for label images either.** It links pieces by overlap, whatever their label. Two
touching cilia then become one object for the whole time-lapse as soon as their border moves by one pixel in one
frame.

## Macro

The keys of these options are listed below; a full command contains more keys. The easiest way to get a correct macro
command is to record it: open *Plugins › Macros › Record…*, run CiliaQ once with the settings you want, and copy the
recorded line.

| Key | Value |
|---|---|
| `label-mode-cilia` | on/off option: the cilia channel holds labels |
| `label-mode-basal-body` | on/off option: the basal-body channel holds labels |
| `join-gap=` | the gap in the image's unit; 0 = off |
| `tl-tracking=` | `[classic pixel-based frame connection]`, `[linear assignment (frame-to-frame)]` or `[by label ID (the same label in every frame)]` |
| `max-tracking-distance=` | linear assignment: the largest distance a cilium may move between frames, in the image's unit |
| `max-frame-gap=` | the number of frames a cilium may be missing; 0 = as in earlier versions |

For example, label images of CiliaQ Preparator's ridge detection, with a join gap of 1 µm and linear assignment:
```
label-mode-cilia join-gap=1.0 tl-tracking=[linear assignment (frame-to-frame)] max-tracking-distance=5.0 max-frame-gap=0
```

## If the result is not right

| What you see | Try |
|---|---|
| Two touching cilia are one object | Tick *Contains labels* if the channel holds labels. Otherwise, separate the cilia in CiliaQ Preparator (ridge detection or expansion from seeds). |
| One cilium is counted as two pieces | One label lies in several pieces, or a mask has a gap: set *Join pieces closer than* to about the size of the gap. |
| Lengths grew after joining, or neighbouring cilia are one object | The gap is too large, or specks are chained onto the cilia: lower the gap, and raise the minimum cilium size. |
| The run takes very long, and a note says that an object holds more than 20 pieces | The mask is too noisy for this gap: stop the run, lower the gap, or clean the mask. |
| A time-lapse links unrelated cilia | For the label images of CiliaQ Preparator, do not use "by label ID": use linear assignment. |
| In a time-lapse of label images, two touching cilia are one object | Use linear assignment, not the classic connection, which links by overlap whatever the label. |
| A cilium that moves fast is split into several tracks | Use linear assignment and raise *Max tracking distance*; raise *Max frame gap* if the cilium disappears for a frame. |
| A note says that the channel holds a single value | Expected for a binary mask, or for a label image with only one object per frame. For a mask with several cilia, untick *Contains labels*. |
