<img src="Widefold.png" width="128" alt="Widefold app icon">

# Widefold

<sub>by ilmojensankari</sub>

Widefold is a free Mac app that stitches overlapping photos into horizontal sweeps and full 360° panoramas. You can use photos from a phone or an interchangeable-lens camera (DSLR or mirrorless). Widefold can also stitch a full sphere from a single dual-fisheye photo taken with a Ricoh THETA Z1 or a supported Insta360 camera.

## What Widefold can do

- Stitch 2 to 96 photos, including multi-row captures. Use JPEG, HEIC, PNG, TIFF or supported RAW files.
- Group a folder of photos into panoramas and save them in one workspace.
- Stitch dual-fisheye stills and merge bracketed exposures into HDR panoramas.
- Reduce ghosting and use masks to choose which details to keep at a seam.
- Crop sweeps, switch projections and adjust perspective without stitching again.
- Fine-tune colour, levels and HDR highlights. Revisit earlier edits in **Edit History**.
- Explore a full sphere and export individual views as photos.
- Send photos from Lightroom Classic and return the panorama beside the originals.
- Reuse settings and export in batches from the app or Terminal.

## Download and install

[Download Widefold 0.41 for Mac](https://github.com/ilmojensankari/Widefold/releases/download/v0.41/Widefold-0.41.dmg) · [Optional Lightroom Classic plug-in](https://github.com/ilmojensankari/Widefold/releases/download/v0.41/Widefold-0.40-Lightroom-Classic.zip)

Open the DMG and drag **Widefold** to **Applications**. The app is signed and notarized for Apple silicon and Intel Macs running **macOS 14 Sonoma or later**.

Choose English, Finnish or German in **Widefold → Settings → Language**, then reopen Widefold.

## Getting started

1. Drag in overlapping photos or press **⌘O**. Start with **Capture** set to **Automatic**. For two photos, use the same camera, lens and zoom setting.
2. Check flagged joins in **Seam Review**. In **Inspect**, select a photo and brush over details with **Use This Photo** or **Exclude**.
3. Choose **Crop** to frame a sweep. Open **Adjust → Geometry** for projection, perspective and midpoint. For a full sphere, try **Auto Straighten**, **Tilt** or **Roll**.
4. Open **Adjust → Light & Colour**. Try **Auto** for a starting point. Click the clock to revisit an edit.
5. Press **⌘E** to export at **Suggested**, **Preview** or a **Custom** width. Keep the originals available.

To share an editable panorama, choose **File → Save Portable Copy…**. Widefold leaves local folder paths out of the project. The copy includes all the photos and their metadata, so check for location information before sharing.

For several panoramas, choose **File → Find Panoramas…** (⌥⌘O). Review the groups and check **Unassigned**. Use **Save Workspace** to pick up where you left off.

If alignment fails, try **Find Connected Photos** and **Use Group**. For night skies, **Automatic** and **Sphere** can match star patterns. For phone sensor logs, keep the original filenames and put `data.json` in the same folder.

## Cameras and HDR

For Ricoh THETA Z1, Kandao QooCam, QooCam 8K and supported Insta360 cameras, open the original still with both lens circles. RAW support depends on macOS.

Open finished spheres such as Nikon KeyMission 360 JPEGs in **Automatic**. If full-sphere metadata is missing, choose **Stitch Settings → Capture → Camera Panorama**.

For **THETA Z1 HDR or Handheld HDR**, open the DNG and leave **HDR Stills** on **Automatic**.

For bracketed photos, keep each view’s exposures together in the same order. With **HDR Stills** set to **Automatic**, Widefold asks before merging. **Batch Export** and the command line merge detected brackets automatically. Choose **Off** or use `--hdr off` to keep the exposures separate.

JPEG and 16-bit TIFF include your **Light & Colour** edits. OpenEXR and 32-bit TIFF preserve the full HDR range without those edits. Gain-map JPEG requires macOS 15 or later.

For Panono UPF files, use [Panono Stitcher](https://github.com/ilmojensankari/Panono-stitcher).

## Lightroom Classic

The plug-in is unchanged since Widefold 0.40. If it’s already installed, you can skip to step 3.

1. In Widefold, choose **File → Lightroom → Install Classic Plug-in…** and select the downloaded ZIP or the extracted `Widefold.lrplugin`.
2. Click **Show in Finder**. In Classic, choose **File → Plug-in Manager → Add** and select the copy Widefold just installed.
3. Select your photos in Classic and choose **File → Plug-in Extras → Stitch in Widefold…**. Choose **Lightroom edits** to carry over your adjustments or **Originals** to use the source files.
4. In Widefold, choose **Return to Lightroom → Save & Return**. Classic adds only the finished panorama to your catalog. You can stack it with the first photo.

## Lightroom desktop

In **Local**, open the folder containing your photos. In Widefold, choose **File → Lightroom → Lightroom CC…**, select the same folder and click **Watch Folder**. Export full-size, 16-bit sRGB TIFFs with **All Metadata** from Lightroom to **Widefold Exports**. After stitching, choose **Save Beside Originals**. By default, Widefold clears verified temporary TIFFs after saving.

## Settings templates and batch export

Choose **File → Save Settings Template…** to reuse settings. Load a template with **File → Load Settings Template…**, then click **Stitch Again** if photos are already open.

Choose **File → Batch Export…** (⇧⌘E). Add a folder per panorama, saved `.widefold` projects or individual 360° stills. Under **Light & Colour…**, keep each project’s edits, apply shared settings or choose **Auto for each panorama**. Pick a destination and click **Export Batch**.

### Batch export from Terminal

Open Terminal in your captures folder. Replace `Room 1` and `Room 2` with your folder names to export 2048-pixel-wide JPEGs.

```sh
widefold="/Applications/Widefold.app/Contents/MacOS/Widefold"
"$widefold" template create Web.widefoldtemplate --size 2048 --format jpeg
"$widefold" batch --template Web.widefoldtemplate --output "Exports" \
  "Room 1" "Room 2"
```

You can also load a template saved in Widefold. Add `--auto-light` for automatic adjustments or use `--files-from captures.txt` instead of folder names. List one path per line, relative to the list file.

## Support development

To support Widefold, visit [Ko-fi](https://ko-fi.com/ilmojensankari) or choose **Support Widefold** in the app for Bitcoin and Monero addresses.

## Privacy and license

Widefold processes your photos on your Mac. Personal use is free. Photographers and studios can sell finished panoramas and deliver them to paying clients. Bundling Widefold or any of its proprietary components with a commercial product requires prior written permission from ilmojensankari.

[Privacy](PRIVACY.md) · [License](LICENSE.txt) · [Third-party notices](ThirdPartyNotices.txt) · [Release notes](CHANGELOG.md)

Copyright © 2026 ilmojensankari. All rights reserved.
