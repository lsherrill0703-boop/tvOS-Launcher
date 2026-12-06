# Compact source package and APK size notes

- The original APK provided with this project is 7,181,955 bytes (about 6.85 MiB).
- The earlier 40 MB ZIP was a source archive, not an APK. It included roughly 29 MB of English/Turkish screenshots and large upscaled artwork files.
- This compact source archive omits the documentation screenshot galleries (`screenshots_en/`, `screenshots_tr/`, and `docs/images/`). Runtime assets, Java source, resources, build scripts, and text documentation are retained.
- The two custom icons are stored as lossless WebP at their original uploaded pixel dimensions (Settings 644x383; App Store 1665x990), rather than being artificially enlarged to 3840x2304. Android supports WebP on the project's minimum API level.
- The existing Navigate.ogg, Click.ogg, and Back.ogg files were already present in the original APK; this package retains them.

The compact ZIP size is not the installed APK size. A rebuilt APK size must be measured after a successful Android SDK build. No APK was generated in this environment because Android SDK build-tools 34.0.0 and platform android-34 are not installed.
