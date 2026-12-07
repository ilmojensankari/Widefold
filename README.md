<img src="Widefold.png" width="128" alt="Widefold app icon">

# Widefold

<sub>by ilmojensankari</sub>

Drop a set of overlapping photos into Widefold to stitch a panorama on your Mac.
It can put together a horizontal sweep, a full sphere shot in several rows,
or a still from a dual-fisheye camera. A compatible phone sensor log can help
with alignment, but the photos alone are enough to get started.

## Download and install

[Download Widefold 0.19.6 for Mac](https://github.com/ilmojensankari/Widefold/releases/download/v0.19.6/Widefold-0.19.6-universal.dmg).
Open the DMG and drag **Widefold** to **Applications**. It runs on Apple silicon
and Intel Macs with **macOS 14 Sonoma or later**. The app and DMG are signed
with Developer ID and notarized by Apple.

The [release page](https://github.com/ilmojensankari/Widefold/releases/tag/v0.19.6)
also has the SHA-256 checksum. GitHub's automatic source archives contain the
documentation and app icon.

## Getting started

1. Drag the photos from one panorama into the window, or press **⌘O** to pick
   a folder. Leave **Capture** on **Automatic** for the first stitch.
2. Check the preview. On a full sphere, drag in **Explore** to look around.
   Pay particular attention to nearby objects that cross a join. If a pair of
   photos disagree, **Seam Review** lets you see both sides.
3. In the inspector, use **Auto Straighten** to level a full sphere or adjust
   **Tilt** and **Roll** yourself. **Midpoint** chooses the center of the image
   and also works on horizontal sweeps.
4. Press **⌘E** to export. Choose **Suggested** for a size based on the
   originals, **Preview** for the displayed size, or **Custom** to enter a
   width. Keep the originals available until the export is finished.

## Cameras and HDR

Widefold reads JPEGs and camera RAW files that macOS can develop. For a Ricoh
Theta Z1 or a supported Insta360 camera, open the original still with both
lens circles visible. A full-size Nikon KeyMission 360 JPEG is already stitched
in the camera and can go straight into **Explore**.

For a bracketed dual-fisheye shot, drop the exposures from one viewpoint
together. For a bracketed DSLR sweep, set **HDR Stills** to the number of
exposures per view. You can export a standard JPEG or 16-bit TIFF, or keep the
merged HDR range in OpenEXR or 32-bit TIFF. HDR JPEG with a gain map is
available on macOS 15 or later.

For UPF files from a Panono camera, use [Panono Stitcher](https://github.com/ilmojensankari/Panono-stitcher).

## Support development

If Widefold has helped with a shoot, you can support development on
[Ko-fi](https://ko-fi.com/ilmojensankari) or use one of the addresses below.
**Support Widefold** in the app also lets you scan a QR code or copy an address.

### Monero (XMR)

```text
8C6LRW2iD14HB7XT4VjM8BYQUA8jG8H1Xd5utWVkoTQTBu2gQoknfRjjWqawMCTThW4AmKHKNUQ9qhZbFiQ6K2dm8LZXyma
```

### Bitcoin (BTC)

```text
bc1qyhy8dfel5j2r4kpjfnqgswp4hkn6vfwvckzwpw
```

## Privacy and license

Widefold processes your photos on your Mac. Personal use is free. Photographers
and studios can deliver and sell finished panoramas, including for paid client
work. Bundling Widefold or its stitching engine into a commercial product
requires written permission from ilmojensankari.

[Privacy](PRIVACY.md) · [License](LICENSE.txt) · [Third-party notices](ThirdPartyNotices.txt) · [Release notes](CHANGELOG.md)

Copyright © 2026 ilmojensankari. All rights reserved.
