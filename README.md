# Photo Studio Pro (Android)

A professional, offline-first Android photo editor build based on the open-source **Flow Photo Editor v1.6** project.

## Editing features

- 269 built-in 3D LUT colour looks
- Exposure, contrast, highlights, shadows, whites, blacks, warmth, vibrance and more
- Tone curves and selective HSL colour grading
- Local masks and brush-based selective effects
- Grain, dehaze, sharpening and noise reduction
- Crop, perspective, rotate and transform
- Text, stickers, borders and layered editing
- Spot removal, recipes, histogram and batch export
- Undo/redo, before/after compare and high-quality export
- Offline editing; the upstream app does not request Internet permission

## Build your APK

1. Open the **Actions** tab in this repository.
2. Select **Build Photo Studio Pro APK**.
3. Tap **Run workflow** and confirm.
4. Open the completed run and download **Photo-Studio-Pro-APK** under Artifacts.

The workflow checks out the upstream Flow v1.6 source, applies the Photo Studio Pro app label and Android application ID, then builds a debug APK using the included Gradle wrapper.

## Upstream project and licence

This app is based on [jaivedpereira/flow](https://github.com/jaivedpereira/flow), release **v1.6**. The upstream source is licensed under **GNU GPL-3.0**. Its copyright and licence notices are retained in the build source. This repository's build workflow downloads the upstream source at build time; it does not claim authorship of that upstream editor engine.

Upstream source: https://github.com/jaivedpereira/flow/tree/v1.6
Upstream licence: https://github.com/jaivedpereira/flow/blob/v1.6/LICENSE

## Important

This is a community build with app branding changes, not an official release from the Flow author. The app is not affiliated with Adobe Lightroom or Picsart.
