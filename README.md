<img src="Widefold.png" width="128" alt="Widefold app icon">

# Widefold

<sub>by ilmojensankari</sub>

Widefold stitches overlapping DSLR or phone photos into horizontal sweeps and full 360° panoramas on your Mac. It also opens dual-fisheye stills and merges HDR brackets.

## Download and install

[Download Widefold 0.27 for Mac](https://github.com/ilmojensankari/Widefold/releases/download/v0.27/Widefold-0.27.dmg). Open the DMG and drag **Widefold** to **Applications**. The app is signed and notarized for Apple silicon and Intel Macs running **macOS 14 Sonoma or later**.

## Getting started

1. Drag the photos for one panorama into the window, or press **⌘O** to open their folder. For a two-photo panorama, use the same camera, lens and zoom setting for both shots. Start with **Capture** set to **Automatic**. If you have a compatible phone sensor log, keep the original filenames and put `data.json` in the same folder.
2. Check the preview. Use **Seam Review** to compare the photos at a join. Choose **Inspect join…** to see it at export size. For a full sphere, drag in **Explore** to look around.
3. Set **Midpoint** to choose the center of the panorama. For a full sphere, you can also level the horizon with **Auto Straighten** or adjust **Tilt** and **Roll** yourself.
4. Press **⌘E** to export. Choose **Suggested** for a size based on the originals, **Preview** for the displayed size, or **Custom** to enter a width. Keep the originals available until the export finishes.

If some photos won’t align, choose **Find Connected Photos** to preview which shots work together. Check the coverage and choose **Use Group** to keep that selection.

For night photos, **Automatic** and **Sphere** can match star patterns when the first pass can’t align the shots.

## Cameras and HDR

Widefold opens JPEGs and camera RAW files that macOS can develop. For a Ricoh Theta Z1 or a supported Insta360 camera, open the original still with both lens circles visible. A full-size Nikon KeyMission 360 JPEG opens directly in **Explore**.

For a dual-fisheye HDR bracket, open the exposures from one viewpoint together. For a bracketed sweep, keep each view’s exposures together. With **HDR Stills** on **Automatic**, Widefold offers **Merge HDR** or **Use Separate Photos** when it detects the sequence. For batch export, set the number of exposures per view in a template or use a saved project. Export as JPEG or 16-bit TIFF, or keep the HDR range in OpenEXR or 32-bit TIFF. Gain-map JPEG export requires macOS 15 or later.

For Panono UPF files, use [Panono Stitcher](https://github.com/ilmojensankari/Panono-stitcher).

## Settings templates and batch export

Use **File → Save Settings Template…** to save capture, HDR, alignment and export settings. Choose **File → Load Settings Template…** to reuse them. If photos are already open, click **Stitch Again**.

Choose **File → Batch Export…** (⇧⌘E) and add one folder per panorama, saved `.widefold` projects or individual 360° stills. Keep each HDR panorama’s exposures in the same folder. Pick an output folder, use **Load Template…** if needed, then click **Export Batch**. Saved projects keep their alignment, brush edits and framing.

### Batch export from Terminal

Open Terminal in the folder containing your captures. This example saves a template for 2048-pixel-wide JPEGs and exports two panoramas to `Exports`. Replace `Room 1` and `Room 2` with your capture folder names.

```sh
widefold="/Applications/Widefold.app/Contents/MacOS/Widefold"
"$widefold" template create Web.widefoldtemplate --size 2048 --format jpeg
"$widefold" batch --template Web.widefoldtemplate --output "Exports" \
  "Room 1" "Room 2"
```

You can also use a `.widefoldtemplate` saved in the app. For a longer batch, use `--files-from captures.txt` in place of folder names. List one capture path per line, relative to the list file.

## Support development

To support Widefold, visit [Ko-fi](https://ko-fi.com/ilmojensankari) or choose **Support Widefold** in the app for Bitcoin and Monero addresses.

## Privacy and license

Widefold processes your photos on your Mac. Personal use is free. Photographers and studios can sell finished panoramas and deliver them to paying clients. Bundling Widefold or its stitching engine into a commercial product requires written permission from ilmojensankari.

[Privacy](PRIVACY.md) · [License](LICENSE.txt) · [Third-party notices](ThirdPartyNotices.txt) · [Release notes](CHANGELOG.md)

Copyright © 2026 ilmojensankari. All rights reserved.
