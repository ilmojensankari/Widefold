<img src="Widefold.png" width="128" alt="Widefold app icon">

# Widefold

<sub>by ilmojensankari</sub>

Widefold stitches overlapping photos into horizontal sweeps and full 360° panoramas on your Mac. You can use photos from a phone or an interchangeable-lens camera (DSLR or mirrorless). Widefold also opens dual-fisheye stills and merges HDR brackets.

## What Widefold can do

- Stitch 2 to 96 photos into horizontal sweeps or full 360° panoramas, including multi-row captures.
- Work with JPEG, HEIC, PNG, TIFF and supported RAW files.
- Automatically align and blend overlapping photos while reducing ghosting from moving subjects.
- Stitch dual-fisheye images with improved alignment for nearby objects.
- Merge bracketed exposures into HDR panoramas.
- Fine-tune seams by brushing in details from your preferred source photo.
- Adjust exposure, contrast, white balance and colour without stitching again.
- Save projects, reuse settings and export multiple panoramas in batches.
- Explore 360° panoramas and export individual views as regular photos.

## Download and install

[Download Widefold 0.33 for Mac](https://github.com/ilmojensankari/Widefold/releases/download/v0.33/Widefold-0.33.dmg). Open the DMG and drag **Widefold** to **Applications**. The app is signed and notarized for Apple silicon and Intel Macs running **macOS 14 Sonoma or later**.

## Getting started

1. Drag the photos for one panorama into the window or press **⌘O** to open their folder. Start with **Capture** set to **Automatic**. For a two-photo panorama, use the same camera, lens and zoom setting for both shots.
2. Check the preview. Use **Seam Review** to compare the photos at a join and **Inspect join…** to see it at export size. Drag in **Explore** to look around a full sphere.
3. Set **Midpoint** to choose the center. For a full sphere, use **Auto Straighten** or adjust **Tilt** and **Roll** yourself.
4. Open **Light & Colour** to adjust exposure, contrast and white balance. Try **Auto** for a starting point or click **Before** to compare with the original stitch.
5. Press **⌘E** to export. Choose **Suggested**, **Preview** or a **Custom** width. Keep the originals available until the export finishes.

If some photos won’t align, try **Find Connected Photos**. Check the coverage and choose **Use Group** to keep that selection.

For night photos, **Automatic** and **Sphere** can match star patterns. If you have a compatible phone sensor log, keep the original filenames and put `data.json` in the same folder.

## Cameras and HDR

Widefold opens JPEGs and camera RAW files that macOS can develop. For a Ricoh THETA Z1, Kandao QooCam, QooCam 8K or supported Insta360 camera, open the original still with both lens circles.

Open a finished 360° panorama, such as a Nikon KeyMission 360 JPEG, in **Automatic** to level or reframe it. If the file lacks full-sphere metadata, choose **Stitch Settings → Capture → Camera Panorama**.

For a **THETA Z1 HDR or Handheld HDR** shot, open the original DNG and leave **HDR Stills** on **Automatic**. The camera has already merged the exposures. You can leave the matching JPEG in the same folder.

For separate HDR exposures, keep each view’s photos together. Widefold can detect brackets and offer **Merge HDR** or **Use Separate Photos**. For batch export, set the number of exposures per view in a template or use a saved project.

JPEG and 16-bit TIFF include your **Light & Colour** edits. OpenEXR and 32-bit TIFF preserve the full HDR range without those edits. Gain-map JPEG export requires macOS 15 or later.

For Panono UPF files, use [Panono Stitcher](https://github.com/ilmojensankari/Panono-stitcher).

## Settings templates and batch export

Use **File → Save Settings Template…** to save capture, HDR, alignment, colour and export settings. Choose **File → Load Settings Template…** to reuse them. If photos are already open, click **Stitch Again**.

Choose **File → Batch Export…** (⇧⌘E) and add one folder per panorama, saved `.widefold` projects or individual 360° stills. Pick an output folder, use **Load Template…** if needed, then click **Export Batch**. Saved projects keep their alignment, brush edits and framing.

Under **Light & Colour…**, keep each project’s edits, apply the same settings to the whole batch or choose **Auto for each panorama**.

### Batch export from Terminal

Open Terminal in the folder containing your captures. This example saves a template for 2048-pixel-wide JPEGs and exports two panoramas to `Exports`. Replace `Room 1` and `Room 2` with your capture folder names.

```sh
widefold="/Applications/Widefold.app/Contents/MacOS/Widefold"
"$widefold" template create Web.widefoldtemplate --size 2048 --format jpeg
"$widefold" batch --template Web.widefoldtemplate --output "Exports" \
  "Room 1" "Room 2"
```

You can also use a `.widefoldtemplate` saved in the app. Add `--auto-light` to the batch command to adjust exposure and tone for each panorama. For a longer batch, use `--files-from captures.txt` in place of folder names. List one capture path per line, relative to the list file.

## Support development

To support Widefold, visit [Ko-fi](https://ko-fi.com/ilmojensankari) or choose **Support Widefold** in the app for Bitcoin and Monero addresses.

## Privacy and license

Widefold processes your photos on your Mac. Personal use is free. Photographers and studios can sell finished panoramas and deliver them to paying clients. Bundling Widefold or any of its proprietary components with a commercial product requires prior written permission from ilmojensankari.

[Privacy](PRIVACY.md) · [License](LICENSE.txt) · [Third-party notices](ThirdPartyNotices.txt) · [Release notes](CHANGELOG.md)

Copyright © 2026 ilmojensankari. All rights reserved.
