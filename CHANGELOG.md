# Release notes

## 0.41 (29 December 2026)

- Batch Export and the command line now detect and merge bracketed exposures automatically.
- Fewer dark outlines around moving subjects in HDR panoramas.
- More reliable alignment in telephoto sweeps and more even colour and brightness across joins.
- Use **Save Portable Copy** to share an editable project with all its photos.

## 0.40.1 (23 December 2026)

- Added safeguards for original photos when saving projects and workspaces.
- Widefold checks the crop and rebuilds the preview from the saved alignment when you reopen a project.

## 0.40 (23 December 2026)

- **Find Panoramas** groups photos from a folder. Save the workspace and pick up where you left off.
- Crop a sweep, switch projections or adjust perspective without stitching again.
- Mask out unwanted details, recover HDR highlights and revisit earlier edits in **Edit History**.
- Send photos from Lightroom Classic and return the panorama beside the originals with the optional plug-in. Lightroom desktop also works through **Local** folders.
- Widefold and the Classic plug-in are available in English, Finnish and German.

## 0.33 (20 December 2026)

- Adjust exposure, shadows and white balance in **Light & Colour** without stitching again.
- Apply the same adjustments to a batch or choose **Auto for each panorama**.
- Smoother joins in HDR sweeps and faster previews for smaller sets of RAW photos.
- **Automatic** now recognizes RAW stills from the original Kandao QooCam and the QooCam 8K.

## 0.31.1 (18 December 2026)

- **Automatic** now opens finished 360° panoramas when the metadata confirms a full sphere.
- More consistent JPEG colours in batch exports.
- Widefold checks each RAW exposure before merging an HDR bracket.
- Moved projects now distinguish between photos with the same filename.

## 0.31 (17 December 2026)

- Widefold now recognizes HDR and Handheld HDR DNGs from the Ricoh THETA Z1 and keeps more detail in highlights and shadows.
- More dual-fisheye photos stitch into full 360° panoramas.
- Cleaner joins across wires, railings and nearby objects. Two-photo panoramas are less likely to cut off a moving subject.

## 0.27 (13 December 2026)

- Stitch panoramas from just two overlapping photos.
- Widefold now detects HDR brackets and asks whether to merge them.
- Fewer kinks in window frames and railings. Moving subjects are less likely to disappear or appear twice at a seam.
- Use **Find Connected Photos** to recover a panorama when some shots won’t align.

## 0.22 (8 December 2026)

- In **Automatic** and **Sphere** modes, Widefold now matches star patterns when it can’t align night photos on the first pass.

## 0.21 (8 December 2026)

- Save capture, HDR, alignment and export settings with **File → Save Settings
  Template…**. Load the same template for another panorama or a batch.
- Use **File → Batch Export…** to export capture folders, saved projects or
  standalone 360° stills to one output folder. Saved projects keep their
  alignment, brush edits and framing.
- In Terminal, use `template create` to save a `.widefoldtemplate` file and
  `batch --template` to export several panoramas with it. Templates work in
  both the app and Terminal. [Command-line example](README.md#batch-export-from-terminal)

## 0.19.6 (7 December 2026)

First public release for Mac.

- Stitch overlapping DSLR and phone photos into horizontal sweeps or full
  spheres. Automatic can work from the images or use a compatible sensor log.
- Open dual-fisheye stills and HDR brackets from supported Ricoh and Insta360
  cameras, or explore a panorama stitched in a Nikon KeyMission 360.
- Inspect joins in the preview, level a full sphere with Auto Straighten and
  choose the midpoint before exporting.
- Save JPEG and 16-bit TIFF panoramas. HDR captures can also be exported as
  OpenEXR, 32-bit TIFF or a gain-map JPEG on supported versions of macOS.
