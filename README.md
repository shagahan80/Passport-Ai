# Passport AI (Android starter project)

An Android Studio Kotlin project for selecting a portrait, using on-device ML Kit Selfie Segmentation to replace the background with white, creating a standard-size crop, and saving a PNG.

## Build
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync and install any requested SDK components.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press Run. To make an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Included sizes
- 35 x 45 mm (413 x 531 px at approximately 300 DPI)
- 2 x 2 inch (600 x 600 px at 300 DPI)
- 3.5 x 4.5 cm (413 x 531 px)
- 4 x 6 inch (1200 x 1800 px)

## Important limitations
- This is a starter version, not a certified passport-photo compliance tool. Requirements vary by country and authority.
- Segmentation quality depends on lighting, pose, hair edges, and image quality. Review every result before official use.
- The current crop is center-crop; it does not automatically detect eyes or enforce head-height/face-position rules.
- It preserves the source pixels as much as possible and composites the segmented subject onto white. It does not reshape or beautify the face.
- A4 multi-copy print layout, camera capture, manual crop/position controls, and country-specific templates are not included in this first build.
