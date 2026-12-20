CiliaQ Preparator can run from an ImageJ macro, e.g. to process a folder of images with the same settings, or
headless on a server. This page explains how the Preparator reads macro options. The settings themselves are
explained on the page of each method (links at the end).

## The easiest way: record the command

Open *Plugins › Macros › Record…*, run CiliaQ Preparator once with the settings you want, and copy the recorded line.
From v0.2.1 on, the line contains every value needed to repeat the run, with full precision. For example:

```
run("CiliaQ Preparator v0.2.1", "process=[active image in FIJI] output=[save as filename + suffix 'CQP'] number-format=[US (0.00...)] segmentation-style=[Keep intensities above threshold (creates a background-removed image)] channels=1 c1-nr=3 c1-duplicate c1-median=1.000 c1-preblur=2.000 c1-subtract-bg=15.000 c1-method=[HYSTERESIS threshold] c1-hyst-low=[Triangle] c1-hyst-high=[Otsu] c1-stack=[apply threshold determined in the stack histogram]");
```

**The command name contains the version** (`CiliaQ Preparator v0.2.1`). After an update of the Preparator, change
it in your macros, and check the settings against the new version.

**Results can differ from earlier versions:** The same macro can give slightly different masks in v0.2.1 than in
earlier versions. Automatic thresholds that are determined in each slice, in the maximum-intensity projection, or in
2D images are now the same as those shown in ImageJ's Threshold dialog. With ImageJ 1.54g or later, earlier
versions of CiliaQ Preparator determined these thresholds one histogram bin lower
(see the [release notes of v0.2.1](https://github.com/hansenjn/CiliaQ_Preparator/releases/tag/v0.2.1)
for this and other changes). When you load a settings file of an earlier version in the dialog, CiliaQ Preparator
shows a note about this; when you run a macro, it does not. Therefore, do not pool results obtained using v0.2.1 with results obtained using earlier versions in one analysis.

## How the command is built

- **General keys:** `process=`, `output=`, `number-format=`, `segmentation-style=`, `channels=` (the number of
  channels to segment) and the flag `keep-awake`.
- **Per segmented channel**, keys with the prefix `c<n>-`: `c1-` for the first channel you segment, `c2-` for the
  second, and so on. **`<n>` counts the segmented channels; it is not the channel number in the image.** `c<n>-nr=`
  gives the image channel. To segment image channels 2 and 4: `channels=2 c1-nr=2 … c2-nr=4 …`.
- **Preprocessing:** a step is on when its key is given (`c1-median=1`, `c1-preblur=2`, `c1-subtract-bg=15`,
  `c1-divide-bg=3`, `c1-blur=0.5`) and off when it is left out.
- **The unsegmented copy:** write `c1-duplicate` (keep a copy of the channel next to the segmented one, e.g. for
  intensity measurements in CiliaQ or for the CiliaQ Editor) or `c1-no-duplicate`. **A macro with neither keeps no
  copy**, as macros written for earlier versions expect, and gets a warning.
- **The method's own settings** follow its method key, e.g. `c1-method=[RIDGE DETECTION (filaments)] c1-ridge-width=6`.
  The keys of each method are listed on its page.

## How the options are read

- **A missing key takes its default.** No dialog opens, so write every setting you rely on.
- **Flags** are written alone (`c1-duplicate`) or as `c1-duplicate=true` / `c1-duplicate=false`. Any other value is
  read as off, with a warning.
- **Choices** match exactly first, then as a unique part of an allowed value, then the same ignoring case: `[otsu]`
  and `[custom threshold]` work.
- **A value that matches nothing,** or a part that matches several values, is replaced by the default, and a
  **warning names the key**. Warnings appear in the progress window (in the console when headless) and in the section
  "Warnings, notes and errors" of the `_CQP.txt` report. Check them after a run: a typo such as `c1-method=[Otzu]` otherwise
  only shows as an unexpected image.
- **Numbers:** a decimal comma is read as a dot (`0,5` = 0.5); text that is no number is replaced by the default,
  with a warning. **Values that cannot work** (e.g. a ridge width of 0) are refused before the run, with the reason,
  and the macro ends there: in a folder macro at the first image, since with the same settings no image could succeed.
- **A problem of one image** (e.g. a channel without signal, or an image smaller than the ridge filter) skips that
  image: the log gives an ERROR and "This image was not processed - no output was written.", and the macro goes on with
  the next image. After a folder run, check that every image has its `_CQP.tif`.
- `process=[active image in FIJI]` processes the front image, `process=[all images open in FIJI]` every open image.
  *multiple images (open multi-task manager)* needs the dialog of the multi-file manager: a macro that asks for it
  processes the front image, with a warning.

## Reusing the settings of an earlier run

Every run writes its settings into the `_CQP.txt` file next to the output. To apply them to another image:

```
run("CiliaQ Preparator v0.2.1", "process=[active image in FIJI] settings=[/path/to/image_CQP.txt]");
```

All segmentation settings then come from the file. Other keys are not read, and a warning names them; `process=`,
`output=` and `keep-awake` still apply. A `_CQP.tif` given by mistake is replaced by the `_CQP.txt` next to it. A file
that cannot be read completely (cut off, an unknown method name, a value that is no number) is refused with the
problem named, and the macro ends there. Do not write such files by hand.

## Processing a folder in FIJI (not headless, with screen)

```
dir = getDirectory("Choose a folder");
list = getFileList(dir);
setBatchMode(true);
for (i = 0; i < list.length; i++) {
	if (!endsWith(list[i], ".tif") || indexOf(list[i], "_CQP") >= 0) continue;	// skip the Preparator's own output (also with the date)
	open(dir + list[i]);
	run("CiliaQ Preparator v0.2.1", "process=[active image in FIJI] settings=[/path/to/good_settings_CQP.txt]");
	close("*");
}
setBatchMode(false);
```

The output (`_CQP.tif` and `_CQP.txt`, with `_CQP_<date>` if `output=` asks for the date) is saved next to each
image. The macro skips every file with `_CQP` in its name, so a second run does not process the output of the first.


## Processing a folder headless (without a screen)

Headless, no dialog can open, so the macro gets the folder from the command line:

```
dir = getArgument();	// the folder, written after the macro path on the command line
if (dir == "") {	// without a folder, getFileList would read the wrong place
	print("Write the image folder after the macro path.");
	eval("script", "System.exit(0);");
}
if (!endsWith(dir, "/") && !endsWith(dir, File.separator)) dir = dir + File.separator;
list = getFileList(dir);
for (i = 0; i < list.length; i++) {
	if (!endsWith(list[i], ".tif") || indexOf(list[i], "_CQP") >= 0) continue;	// skip the Preparator's own output (also with the date)
	open(dir + list[i]);
	run("CiliaQ Preparator v0.2.1", "process=[active image in FIJI] settings=[/path/to/good_settings_CQP.txt]");
	close("*");
}
eval("script", "System.exit(0);");	// Fiji does not always exit by itself headless
```

Run it with the folder after the macro path (in quotes if it contains spaces):
- With the new Fiji launcher (`fiji-linux-x64`, `fiji-windows-x64.exe`, …):
  `fiji-linux-x64 --headless /path/run.ijm /path/to/images`
- With the old one (`ImageJ-linux64`, …): `ImageJ-linux64 --headless --console -macro /path/run.ijm /path/to/images`

The wrong form can end without doing anything and without an error, so test it first with a macro that only contains
`print("Argument: [" + getArgument() + "]");`. It should print your folder. Empty brackets mean the folder did not
reach the macro; nothing printed means the macro did not run.

Judge success by the output files, not by the exit code, since a run that fails can still end without an error code:
check that every image has its `_CQP.tif`, and open a few of them to check the segmentation.

## File formats other than .tif

The example macros on this page are tested with .tif files only and process only files ending in .tif. For other
formats, change .tif in the macro to their ending (e.g. .czi, .nd2), since otherwise the macro ends without processing
anything and without an error.

`open()` reads formats such as .czi or .nd2 through Bio-Formats. This can open the Bio-Formats import dialog, which
stops a folder run and fails headless. A file with several series also opens as several images, and
`process=[active image in FIJI]` processes only the front one. In these cases, use a Bio-Formats Importer command
instead of `open(dir + list[i]);`. To get this command with your import settings, start the macro recorder
(*Plugins › Macros › Record…*), open one image with *Plugins › Bio-Formats › Bio-Formats Importer*, and copy the
recorded line into the macro in place of `open(dir + list[i]);`. Then replace the file path after `open=`, together
with the brackets around it if the recorder wrote them, with `[" + dir + list[i] + "]`. For example:

```
run("Bio-Formats Importer", "open=[" + dir + list[i] + "] color_mode=Default view=Hyperstack stack_order=XYCZT");
```

Test the command on one file before a folder run, especially headless.

## Help from an AI assistant

The [CiliaQ LLM Kit](https://github.com/hansenjn/CiliaQ-LLM-Kit) gives an AI assistant (in a chat, or as a coding
agent) the settings, macro keys and rules of each CiliaQ tool, so it can suggest settings for your images and write
and check macro commands. You can check its suggestions on your own images or use it to try different settings and
optimize them for your image set.

## The method pages

[Hysteresis threshold](Hysteresis-threshold-in-CiliaQ-Preparator) ·
[Canny 3D](Canny-3D-in-CiliaQ-Preparator) ·
[Ridge detection](Ridge-detection-in-CiliaQ-Preparator) ·
[Spot detection](Spot-detection-in-CiliaQ-Preparator) ·
[Expansion from seeds](Expansion-from-seeds-in-CiliaQ-Preparator) ·
[Phansalkar local threshold](Phansalkar-local-threshold-in-CiliaQ-Preparator) ·
[Fraction thresholds](Fraction-thresholds-in-CiliaQ-Preparator)
