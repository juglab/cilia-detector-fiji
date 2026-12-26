<p align="center"><img src="docs/logo.png" width="260" alt="Cilia Detect-inator logo"></p>

# Cilia Detect-inator for Fiji

Finds primary cilia in fluorescence images, measures their length, and lets you fix mistakes by hand.
**Made for ARL13B-type cilia stains.** There is also a separate model for tubulin stains (acetylated tubulin), as a **test version**: see [Tubulin stains](#tubulin-stains-test-version).
Works on 2D images and z-stacks. Runs on any computer's CPU (Mac, Windows, Linux): no GPU, no Python, no account.

<p align="center"><img src="docs/panel_2_result.png" width="760" alt="The Cilia Detect-inator window: steps on the left, a numbered list of all cilia on the right"></p>

---

## 1. Install (once, about 5 minutes)

1. **Get Fiji** from https://fiji.sc and unzip it somewhere you can write to (e.g. your Desktop or Documents).
   A Fiji installed by IT in a locked folder cannot add plugins; if Fiji says *"cannot be updated because it is read-only"*, download your own copy.
2. Start Fiji. Go to **Help › Update...** and wait until it finishes checking.
3. Click **Manage update sites** (bottom left).
4. Click **Add Unlisted Site**. In the new row, type:
   - **Name:** `Cilia Detect-inator`
   - **URL:** `https://juglab.github.io/cilia-detector-fiji/`
5. Make sure its box is ticked. Click **Apply and Close**, then **Apply Changes** (it downloads about 340 MB).
6. **Restart Fiji.**

You now have **Plugins › Cilia › Cilia Detect-inator**. Future improvements arrive through Fiji's normal **Help › Update...**

---

## 2. Try it (about 2 minutes)

**No data at hand?** Start the tool and click **Or try the example image**: a synthetic test image opens, ready to run.

**Demo 1: find the cilia**

<p align="center"><img src="docs/demo_run.gif" width="760" alt="Demo: choose the image and channels, press Find cilia, and every cilium gets a numbered outline"></p>

**Demo 2: check, correct, save**

<p align="center"><img src="docs/demo_check.gif" width="760" alt="Demo: Show next jumps to short objects without a basal body, remove them, draw a missed cilium, save"></p>

(Demos: the real tool on a synthetic image, sped up.)

<table><tr>
<td width="50%" valign="top"><img src="docs/panel_1_start.png" alt="Step 1: choose the image, channel and pixel size"></td>
<td width="50%" valign="top"><img src="docs/panel_1b_running.png" alt="While it runs: progress bar with time left"></td>
</tr><tr>
<td valign="top"><b>Step 1.</b> Pick the image and the channel with your cilia stain. The pixel size is read from the file.</td>
<td valign="top">While it runs you see the progress and the time left.</td>
</tr></table>

1. **Open your image** in Fiji as usual (drag the file onto the Fiji bar). `.tif`, `.czi`, `.nd2`, `.lif`, `.oir`, `.ims` all work.
2. Start **Plugins › Cilia › Cilia Detect-inator**. One window opens with three steps.
3. **Step 1, Choose image**
   - *Image:* your open image is already picked (or use *Open...*, or *Or try the example image*).
   - *Cilia channel:* the channel with your cilia stain.
   - *Cilia stain and model:* pick what fits your stain, then keep the same choice for the whole experiment. Try it on one control image first.
     - *ARL13B: standard*: start here for ARL13B-type stains.
     - *ARL13B: find more short cilia*: if short, real cilia are missed. It finds more of them, but may also outline more bright dots.
     - *Tubulin: test version*: for acetylated tubulin. Please read [Tubulin stains](#tubulin-stains-test-version) first.
   - *Nucleus channel (optional):* pick your DAPI/Hoechst channel to also get cilia per 100 nuclei. Use it to compare conditions stained and imaged the same way; it is not the percentage of ciliated cells.
   - *Basal body channel (optional):* pick your basal body stain (e.g. gamma-tubulin, CEP164) if you have one. Short objects without a basal body nearby are then marked *please check* (see step 2). Without this channel nothing is marked. With the tubulin model it works differently: outlines without a basal body at one end are removed.
   - *Pixel size:* read from the file. If it says **missing**, type the size of one pixel in µm (from your microscope settings, e.g. `0.065`). This matters: a wrong pixel size gives wrong lengths and missed cilia.
   - Press **Find cilia**. The first run takes a few seconds longer while the model loads.
4. **Step 2, Check**: an image named *Cilia check* opens (the maximum projection of your stack) with a numbered outline around each cilium. The same numbers appear in the list on the right.

<p align="center"><img src="docs/colour_key.png" width="760" alt="Colour key: yellow cilium, magenta cut by the image edge, red removed by you, cyan added by you, grey outside your length range, orange please check"></p>

<p align="center"><img src="docs/result_image.png" width="460" alt="Example result: numbered outlines on the example image; number 1 removed (red), 6 selected in the list (white), 16 added by hand (cyan)"><br>
<sub>Example result: #1 removed (red), #6 selected in the list (white), #14 shorter than the 2 µm limit (grey), #16 drawn by hand along a faint cilium (cyan).</sub></p>

   - **Wrong one?** Click it on the image, or press *Remove* beside it in the list. *Restore* brings it back.
   - **Missed one?** Pick a line tool in the Fiji bar (freehand or segmented line) and draw along the cilium. It is added when you let go. *Delete* beside it in the list removes it again.
   - **Orange = please check** (only with a basal body channel): short objects, under 1.5 µm, with no basal body nearby. Some are real cilia, some are only bright dots. *Show next* jumps to each one; press *Keep* or *Remove*. You can skip this: they stay counted as cilia, and the results also give the number without the unchecked ones.
   - **Undo** steps back through every change.
   - Click a row in the list to highlight that cilium on the image (white).
   - **Length limits (optional):** *Keep lengths from [ ] to [ ] µm* leaves out anything shorter or longer, e.g. small specks or long fibres that are not cilia. They turn grey, are not counted, and appear in the table as `filtered`. *Keep anyway* overrides it for one cilium. Empty boxes mean no limit; the values are remembered and also used in folder mode, which tells you before it starts and writes the limit in the `note` column.
5. **Step 3, Save**: press **Save results**. Next to your image you get:
   - `<image>_cilia.csv`: one row per cilium, numbered as on the image, with its length in µm and its status (kept, removed, filtered, added by hand)
   - `<image>_cilia_summary.csv`: one row for the image (number of cilia, median length, cilia per 100 nuclei if you chose a nucleus channel, any warning, how many are still to check, and the number of cilia without those)
   - `<image>_cilia_outlines.zip`: the outlines of the kept cilia, including your corrections (open in Fiji's ROI Manager)
   - `<image>_cilia.png`: a picture with the outlines drawn on
   - `<image>_cilia_corrections/`: your corrections (useful to us for improving the detector)
   - `<image>_CQP.tif` and `<image>_CQP_settings.txt`, only if you tick *Also save a file for CiliaQ*: your final cilia in a form [CiliaQ](https://github.com/hansenjn/CiliaQ) can open directly, to measure stain intensity and more. Skip CiliaQ Preparator; the settings file lists what to enter. The image is flat (2D), so cilia tilted in z come out shorter than in 3D, and CiliaQ's lengths depend on its blur setting. Works in folder mode too.

**Many images at once:** *More options › Run on a folder of images...*. Choose the folder, the cilia channel and (optional) the nucleus and basal body channels. Put each condition in its own subfolder to compare them. Results go to a `cilia_results` folder inside it, with `all_images_summary.csv` (one row per image, including any warning) and `per_condition_summary.csv` (one row per subfolder). Check a few images by hand first.

---

## 3. Is it working well on my images?

Check the outlines on 2–3 of your images before trusting the numbers:

- **It finds things that are not cilia** (long fibres, bright dots, cell edges): remove them, save, and tell us which kind of image.
- **Bright dots:** very short, bright ARL13B dots can be counted as cilia, above all with *ARL13B: find more short cilia*. A basal body channel helps to find them (orange, *please check*).
- **Tubulin stains:** do not use the two ARL13B models on them, because they outline many microtubules. Choose *Tubulin: test version* and read the section below.
- **Updated from an earlier version?** The ARL13B models changed on 24 December 2026 (twice that day), so counts change. Do not mix results from two versions, or from two choices of *Cilia stain and model*, in one experiment; run all images again. The `model` column in the tables says which one was used.
- **It misses obvious cilia**: check the channel and the pixel size first. Then add the missed ones, save, and send us the image and the corrections folder.
- **Lengths** are measured on the maximum projection, so cilia tilted in z come out a little shorter than in 3D.
- The detector was trained mostly on 60–100× confocal images of cultured cells and tissue sections. Other magnifications should be checked more carefully.

### Tubulin stains (test version)

Tubulin also stains microtubules, and short pieces of them look like cilia. This model is therefore less accurate than the ARL13B ones. If you can choose the stain, use ARL13B.

We tested it on public images from a lab the model had never seen (BioImage Archive S-BIAD1044: mouse 3T3 cells, acetylated tubulin, no basal body channel), against that lab's own hand marks:

- it found **69%** of the 322 marked cilia
- it left **92%** of the 593 cells marked as having no cilium clean

What this means for you:

- **Only compare conditions** stained and imaged the same way. Do not report the count as the true number or percentage of cilia.
- **Add a basal body channel if you have one** (e.g. gamma-tubulin, CEP164, CEP170). Outlines without a basal body at one end are then removed. This takes out many false ones, but also some real cilia. If the basal body stain is noisy, the tool warns you: do not trust that image.
- **Use the same setup for all images:** always with, or always without, the basal body channel.
- **Known limits:** only one new lab and cell type were tested. In conditions where many cells had cilia, more of the cells without one got a false outline (about 1 in 5, from only 62 cells). Only acetylated tubulin was tested this way.
- **Look at the outlines** on a few images of each condition before using the numbers.

---

## 4. Problems?

| What you see | What to do |
|---|---|
| No *Cilia* entry in the Plugins menu | The update site was not applied, or Fiji was not restarted. Repeat step 1. |
| *"cannot be updated because it is read-only"* | Your Fiji is in a locked folder. Download your own copy from fiji.sc. |
| *Pixel size: missing* | Your file has no calibration. Type the pixel size in µm. |
| A file does not open | Open it once with *File › Import › Bio-Formats*, then start the detector. |
| Very slow (over a minute) | Normal for large images; the time left is shown. For very large tiled scans, try a cropped region first. |
| Fiji ran out of memory or froze on a large image | Fixed on 25 December 2026: large images now need about 6 to 7 GB instead of up to 28 GB, with the same results. Run *Help › Update...* |

Questions, or images where it works badly: open an issue at https://github.com/juglab/cilia-detector-fiji/issues (or contact Aman Kukde, MAIAS, Human Technopole).

---

*This repository is the Fiji update site itself (plugin, ONNX Runtime 1.20.0 under the MIT licence, the detector model, and a synthetic example image). You do not need to download anything from it by hand. All pictures and demos on this page use synthetic images.*
