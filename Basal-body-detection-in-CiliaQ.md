CiliaQ can use a **basal body channel** in two ways:

- **To orient the cilia:** the end of a cilium that is nearer to the basal body stain is its base, so the intensity
  profiles along the cilium run from the base to the tip.
- **To detect and measure basal bodies:** CiliaQ finds every basal body in a segmented channel, pairs it with a cilium,
  reports its position and the intensities around it, and can remove cilia without a basal body (or basal bodies
  without a cilium) from the results.

**Use the second way when you want to count or measure basal bodies, or use them to filter the cilia**, e.g. to keep
only cilia that sit on a basal body, or to count cells that have a basal body but no cilium.

**A word on names.** CiliaQ calls every object that it finds in this channel a *basal body* (BB). Strictly, a basal
body is the mother centriole at the base of a cilium. In a cell without a cilium, the same stain marks the centrosome.
So what CiliaQ reports as a *basal body without a cilium* is a centrosome (or a false spot, see below). CiliaQ keeps
the name BB in its dialogs, macro keys and result columns, so that settings, macros and results stay comparable with
those of earlier versions.

**Metaphorical explanation:** Think of the cilia as boats and the basal bodies as moorings. CiliaQ ties the moorings
to the boats so that all ropes together are as short as possible, and no rope may be longer than a given length (the
*maximum distance*). So a mooring is usually tied to its nearest boat, unless another mooring lies even closer to that
boat. Each mooring is tied to at most one boat, and each boat to at most one mooring. A boat that is tied to a mooring
is measured from the mooring on, and its free end is the tip. Boats without a mooring, and moorings without a boat,
can be kept or sent away (the *Remove* setting).

**Requirements:** CiliaQ v0.2.2 (the basal body dialog and its *Help* button). The basal bodies must be segmented, e.g.
with [spot detection](Spot-detection-in-CiliaQ-Preparator) in CiliaQ Preparator. The image needs a calibration, since
the distances are given in µm.

## How it works in CiliaQ

1. **Find the basal bodies** in the segmented basal body channel. Voxels above 0 that touch each other form one basal
   body (with *Increase range for connecting*, also voxels that touch only diagonally). With *BB channel contains
   labels*, only voxels with the same value form one basal body. Objects smaller than the *minimum BB object size* are
   dropped. Each basal body is represented by its centre.
2. **Measure the distances.** For every pair of a basal body and a cilium, CiliaQ measures the distance from the centre
   of the basal body to the nearer end of the cilium's skeleton. If the cilium has no skeleton (e.g. because skeleton
   analysis is switched off), it measures to the nearest voxel of the cilium instead. A spot that lies along the
   cilium, e.g. faint basal body stain that a projection brings into one plane with the cilium, is therefore far from
   both ends and does not win against the basal body at the base.
3. **Pair them.** CiliaQ chooses the pairing for which the squared distances add up to the smallest total (the
   Hungarian method; squaring the distances favours close pairs): every basal body
   gets at most one cilium, and every cilium at most one basal body. A basal body and a cilium that are farther apart
   than the *maximum distance* are not paired.
4. **Use the pairs.** For a cilium with a basal body:
   - its **base is the skeleton end nearer to the basal body**, and the skeleton is extended from that end to the
     centre of the basal body. So the **length runs from the basal body to the tip**. In our test, this made the cilia
     0.9 µm longer than without the basal body (median of 189 cilia; at most 2.0 µm);
   - the results give the **position of the basal body**, and the intensities of channels A and B at its centre,
     within 1 µm of it (a sphere), and between 1 and 2 µm from it (a ring around the sphere). Planes outside the stack
     are left out. For a channel that is not measured, these cells stay empty, as every other cell of that channel.
5. **Remove** (optional) cilia without a basal body, basal bodies without a cilium, or both. A basal body without a
   cilium that is kept appears as a row of its own in the results, with empty cilium cells. In a time-lapse, *cilia
   without BBs* removes an object only if its cilium has a basal body in none of the frames. Two cilia that lie very
   close together (or are fused into one object) may leave one of them without a basal body, rather than giving it the
   basal body of its neighbour; with *cilia without BBs*, that cilium is removed.
6. **Time-lapse:** basal bodies are followed over time together with the cilia.
   - With the classic connection, they are linked by overlap, with the *max frame gap*.
   - With linear assignment, a cilium is linked to the cilium in the next frame with the smallest distance. The
     distance is measured between the centres of the basal bodies if both frames have a basal body, and otherwise
     between the centres of the cilia. The centre of a cilium moves when the cilium grows or shrinks (by half the
     change), so set the tracking distance from how far these points move between frames.
   - If a frame with only the basal body follows a frame with only the cilium, CiliaQ compares the basal body with the
     centre of the cilium, which lies about half a cilium away from its base. So a long cilium whose stain vanishes
     from one frame to the next can break into two tracks if the tracking distance is short.
   - An object keeps one basal body per frame, also in frames where its cilium is missing.

## Getting started with your images

1. **Segment the basal bodies in CiliaQ Preparator**, best with [spot detection](Spot-detection-in-CiliaQ-Preparator),
   which writes one voxel per basal body. Set its *minimum spot contrast* on your own images (see *Getting started* on
   the spot detection page). A lower contrast finds dimmer basal bodies, but also more false spots (see *The spot
   contrast of the basal bodies* below). **Keep an unsegmented copy of the channel** (*Include also an
   unsegmented copy of the channel*) if you want to measure basal body intensities, since the segmented channel holds
   the same value in every spot.
2. In CiliaQ, under *Basal bodies (BBs)*, choose **BB stain: segmented - detect and quantify BBs from channel (set-up
   detection in next dialog)** and the channel. A second dialog opens; its *Help* button opens this page.
3. **Minimum BB object size:** 1 voxel for spot detection (one voxel per spot). For basal bodies that were segmented
   with their full extent (e.g. by expansion from spot seeds, or by a threshold), set it below the size of your
   smallest basal body.
4. **BB channel contains labels:** tick it for label images (e.g. from *EXPANSION from seeds* with spot seeds), so that
   touching basal bodies stay apart. CiliaQ notes it if it reads a channel that CiliaQ Preparator marked as labels
   without this option.
5. **Max allowed distance:** start with the default of 2 µm, which is about the gap that you see between a basal body
   and the base of its cilium, plus a little. Check a few cilia in the results: does each basal body sit at the base of
   its cilium?
6. **Remove: choose on purpose.** The default, *cilia without BBs and BBs without cilia*, removes every cilium that
   gets no basal body. If not all basal bodies are found (e.g. dim ones), cilia are lost with them. To count all cilia,
   choose *nothing based on BB-cilia-linking*, and filter later in the results table.
7. **Run two or three typical images** and look at the results: the `_CQ.txt` columns *basalbody x / y / z center*
   (empty for a cilium without a basal body), and the overview images.

**What each setting means, in short:**

- **Minimum BB object size:** *the smallest object that counts as a basal body.*
- **Increase range for connecting:** *whether diagonal neighbours belong to the same basal body.*
- **BB channel contains labels:** *one value per basal body, so touching basal bodies stay apart.*
- **Assign:** *each basal body to the closest cilium* (the only option; CiliaQ chooses the pairs for all basal bodies
  together, as described in step 3 above).
- **Max allowed distance:** *the length of the rope*: how far a basal body may be from its cilium.
- **Remove:** *what happens to cilia and basal bodies without a partner.*

### The maximum distance

- Too small: basal bodies that sit a little away from the base of their cilium are not paired, and their cilia count as
  "without basal body".
- Too large: a basal body can be paired with a cilium of a neighbouring cell.
- **In our tests, 2 µm was a good distance setting**. Distances above 2 µm paired almost no further cilia:
  the cilia that still had no basal body had none detected nearby.
  Start with 2 µm and check a few pairs in the overview images: does each basal body sit at the base of its cilium? If
  your basal-body stain marks a structure further away from the cilium, a larger distance may be needed.
  However, given that a larger distance risks to mispair neighboring cilia when they are close or pair a cilium with
  a noisy spot and not a basal body, it is typically best to keep the distance as low as possible but as high as needed.

### The spot contrast of the basal bodies

How many cilia get a basal body also depends on how many basal bodies spot detection finds in CiliaQ Preparator.
**In our tests, a lower contrast than the default paired a basal body with somewhat more cilia, but most of the
additional spots it found were not basal bodies:** noise, small side spots next to a bright basal body, or the edge of
an artefact. These false spots mostly lie away from the cilia, so they appear as basal bodies without a cilium. So
choose the contrast by what you want to count:

- **You count basal bodies without a cilium** (e.g. to get the share of cells with a cilium = the ciliation rate): 
  keep the default contrast and potentially raise it to a stricter contrast. Check the unpaired basal bodies in a few images.
  At a too-low contrast, false spots inflate this count.
- **You only need a basal body for each cilium** (e.g. to keep only cilia that sit on a basal body, or to orient them):
  a slightly-too-permissive, lower contrast may pair all cilia most reliably.
  Check a few pairs, since a false spot near a cilium can be paired too.

The same holds for basal bodies from *expansion from spot seeds*. Measure the right contrast on your own images (see
the spot detection page).

Real "basal bodies without a cilium" are the centrosomes of cells without a cilium (see *A word on names* above).

## Settings

| Setting | What to enter | Default |
|---|---|---|
| BB stain | *not available - ignore channel ID specified below*; *available - use channel to orient cilia* (orientation only); *segmented - detect and quantify BBs from channel (set-up detection in next dialog)* (this page) | not available |
| Channel | the basal body channel in the output of CiliaQ Preparator | 4 |
| minimum BB object size [voxel] | the smallest basal body; 1 for spot detection | 1 |
| Increase range for connecting pixels to form a BB object | voxels that touch only diagonally belong to the same basal body | on |
| BB channel contains labels (one value per object) | tick for label images | off |
| Assign | each BB to closest cilium (the only option) | – |
| Max allowed BB-center-to-cilium-skeleton-end distance (calibrated units) | how far a basal body may be from its cilium, measured to the nearer end of the cilium's skeleton (to the nearest voxel of the cilium if it has no skeleton) | 2 |
| Remove | *nothing based on BB-cilia-linking*, *BBs without cilia*, *cilia without BBs*, or *cilia without BBs and BBs without cilia* | cilia without BBs and BBs without cilia |

## Things to watch

- **The default *Remove* setting drops cilia without a basal body.** Before you filter, check how many cilia have none:
  run with *Remove: nothing based on BB-cilia-linking* and look for empty *basalbody* cells.
- **The length includes the distance to the basal body.** With segmented basal bodies, a cilium is measured from the
  centre of its basal body (in our test 0.9 µm longer, median). Compare lengths only between analyses with the same
  basal body setting.
- **The segmented spot channel holds the same value in every spot,** so CiliaQ's intensities of the basal body channel
  are a constant, and CiliaQ notes this. Measure intensities in an unsegmented copy of the channel, as channel A or B.
- **Calibrate the image.** The distances and the 1 µm sphere and 1-2 µm ring are in µm. CiliaQ notes it when the 1 µm
  sphere spans fewer than 2 voxels, since the intensities around the basal body are then measured on very few voxels.
- **A basal body channel number below 1 or beyond the channels of the image** stops the analysis of that image with an
  error; in a batch, the next image is analysed.
- **A segmented channel as channel A or B** (e.g. the basal body channel itself, which holds one value in every
  object): its intensities are that constant, and its "compared to BG" values carry no information. CiliaQ notes it.
  Measure an unsegmented copy instead.

## Macro

The keys of the basal body settings are listed below; a full command contains more keys. The easiest way to get a
correct macro command is to record it: open *Plugins › Macros › Record…*, run CiliaQ once with the settings you want,
and copy the recorded line.

| Key | Value |
|---|---|
| `basal-stain-segmented` / `basal-stain-present` | on/off option: segmented basal bodies (this page) / orientation only |
| `channel-basal-stain=` | the channel |
| `minimum-basal-body-size=` | in voxels |
| `increase-range-basal-body` | on/off option; a macro without it switches it off |
| `label-mode-basal-body` | on/off option: the channel holds labels |
| `assign=` | `[each BB to closest cilium]` |
| `max-bb-to-cilium-distance=` | in the image's unit (e.g. µm) |
| `remove=` | `[nothing based on BB-cilia-linking]`, `[BBs without cilia]`, `[cilia without BBs]` or `[cilia without BBs and BBs without cilia]` |

For example, basal bodies from spot detection in channel 4, every cilium kept:
```
basal-stain-segmented channel-basal-stain=4 minimum-basal-body-size=1 increase-range-basal-body assign=[each BB to closest cilium] max-bb-to-cilium-distance=2 remove=[nothing based on BB-cilia-linking]
```

## If the result is not right

| What you see | Try |
|---|---|
| Many cilia without a basal body | The basal bodies were not found: lower the spot contrast in CiliaQ Preparator. Or the maximum distance is too small. |
| Cilia disappear when you use segmented basal bodies | *Remove* drops cilia without a basal body (the default): choose *nothing based on BB-cilia-linking*. |
| A basal body is paired with a cilium of another cell | Lower the maximum distance. |
| Touching basal bodies are one object | Segment them as labels (expansion from spot seeds) and tick *BB channel contains labels*. |
| No basal bodies are found | Set the minimum BB object size to 1 for spot detection; check the channel number and that the channel is segmented. |
| The basal body intensities are all the same value | The segmented spot channel holds one value: measure an unsegmented copy of the channel as channel A or B. |
| Lengths differ from an analysis without basal bodies | This is expected: the length runs to the centre of the basal body. |
