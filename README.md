<p align="center"><img src="docs/logo.png" width="260" alt="Cilia Detect-inator logo"></p>

# Cilia Detect-inator for Fiji

Finds primary cilia in fluorescence images, measures their length, and lets you fix mistakes by hand.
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
5. Make sure its box is ticked. Click **Apply and Close**, then **Apply Changes** (it downloads about 180 MB).
6. **Restart Fiji.**

You now have **Plugins › Cilia › Cilia Detect-inator**. Future improvements arrive through Fiji's normal **Help › Update...**

---

## 2. Try it (about 2 minutes)

**No data at hand?** Start the tool and click **Or try the example image**: a synthetic test image opens, ready to run.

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
   - *Cilia channel:* the channel with your cilia stain (e.g. ARL13B, acetylated tubulin).
   - *Pixel size:* read from the file. If it says **missing**, type the size of one pixel in µm (from your microscope settings, e.g. `0.065`). This matters: a wrong pixel size gives wrong lengths and missed cilia.
   - Press **Find cilia**. The first run takes a few seconds longer while the model loads.
4. **Step 2, Check**: an image named *Cilia check* opens (the maximum projection of your stack) with a numbered outline around each cilium. The same numbers appear in the list on the right.

<p align="center"><img src="docs/colour_key.png" width="760" alt="Colour key: yellow cilium, magenta cut by the image edge, red removed by you, cyan added by you, grey outside your length range"></p>

<p align="center"><img src="docs/result_image.png" width="460" alt="Example result: numbered outlines on the example image; number 1 removed (red), 6 selected in the list (white), 16 added by hand (cyan)"><br>
<sub>Example result: #1 removed (red), #6 selected in the list (white), #10 and #14 shorter than the 2 µm limit (grey), #16 drawn by hand along a faint cilium (cyan).</sub></p>

   - **Wrong one?** Click it on the image, or press *Remove* beside it in the list. *Restore* brings it back.
   - **Missed one?** Pick a line tool in the Fiji bar (freehand or segmented line) and draw along the cilium. It is added when you let go. *Delete* beside it in the list removes it again.
   - **Undo** steps back through every change.
   - Click a row in the list to highlight that cilium on the image (white).
   - **Length limits (optional):** *Keep lengths from [ ] to [ ] µm* leaves out anything shorter or longer, e.g. small specks or long fibres that are not cilia. They turn grey, are not counted, and appear in the table as `filtered`. *Keep anyway* overrides it for one cilium. Empty boxes mean no limit; the values are remembered and also used in folder mode.
5. **Step 3, Save**: press **Save results**. Next to your image you get:
   - `<image>_cilia.csv`: one row per cilium, numbered as on the image, with its length in µm and its status (kept, removed, filtered, added by hand)
   - `<image>_cilia_outlines.zip`: the outlines (open in Fiji's ROI Manager)
   - `<image>_cilia.png`: a picture with the outlines drawn on
   - `<image>_cilia_corrections/`: your corrections (useful to us for improving the detector)

**Many images at once:** *More options › Run on a folder of images...*. Choose the folder and the cilia channel; results go to a `cilia_results` folder inside it, plus `all_images_summary.csv` (number of cilia and median length per image). Check a few images by hand first.

---

## 3. Is it working well on my images?

Check the outlines on 2–3 of your images before trusting the numbers:

- **It finds things that are not cilia** (long fibres, bright dots, cell edges): remove them, save, and tell us which kind of image.
- **Tubulin stains** (acetylated or other tubulin): if the microtubules inside the cells are stained too, pieces of them can be outlined as cilia. The December 2026 model does this more often than the previous one. Check these images closely, or use a marker such as ARL13B if you have it.
- **Updated from an earlier version?** The new model finds more cilia, so counts change. Do not mix results from the two versions in one experiment; run all images again.
- **It misses obvious cilia**: check the channel and the pixel size first. Then add the missed ones, save, and send us the image and the corrections folder.
- **Lengths** are measured on the maximum projection, so cilia tilted in z come out a little shorter than in 3D.
- The detector was trained mostly on 60–100× confocal images of cultured cells and tissue sections. Other magnifications and stains work but should be checked more carefully.

---

## 4. Problems?

| What you see | What to do |
|---|---|
| No *Cilia* entry in the Plugins menu | The update site was not applied, or Fiji was not restarted. Repeat step 1. |
| *"cannot be updated because it is read-only"* | Your Fiji is in a locked folder. Download your own copy from fiji.sc. |
| *Pixel size: missing* | Your file has no calibration. Type the pixel size in µm. |
| A file does not open | Open it once with *File › Import › Bio-Formats*, then start the detector. |
| Very slow (over a minute) | Normal for very large tiled scans; try a cropped region first. |

Questions, or images where it works badly: open an issue at https://github.com/juglab/cilia-detector-fiji/issues

---

*This repository is the Fiji update site itself (plugin, ONNX Runtime 1.20.0 under the MIT licence, the detector model, and a synthetic example image). You do not need to download anything from it by hand. All pictures on this page are of the synthetic example image.*
