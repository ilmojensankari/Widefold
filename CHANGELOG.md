# Release notes

## 0.22 (8 December 2026)

- **Automatic** and **Sphere** can use matching star patterns when the usual
  alignment can’t connect a dark set of photos. A successful first pass keeps
  its original alignment.
- Widefold stitched four 21-photo night captures that 0.21 couldn’t connect.
  Check foreground joins on longer shoots, especially where branches cross
  the sky. [Test photographs by Joachim Broser](https://github.com/joachim-broser/opencv-starry-sky-panorama-stitcher/tree/e0be6e00115e6ed17a459f74950e0df6ea88f14c)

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
