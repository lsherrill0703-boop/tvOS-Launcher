# tvOS Launcher — customized build notes

This source tree is based on tvOS Launcher 2.3.0. The following UI/audio changes were applied for the requested TV home-screen layout:

- The top-right status row is reduced to the time glass pill and Control Center button. The network indicator, optional weather/refresh/search shortcuts, and profile avatar are hidden.
- The four bottom Control Center shortcuts retain a fixed square footprint and are centered, so their glass backgrounds render as circles instead of stretching into pills.
- Existing bundled Navigate, Click, and Back audio assets are used for D-pad movement, selection, Back, app entry, and return-to-home transitions.
- Navigation sounds default to enabled on a fresh install; the existing Settings toggle can disable them. Existing saved preferences are respected.

## Build

The project uses the included `build.sh` and requires JDK 17+, Android SDK platform `android-34`, and build-tools `34.0.0`. From this directory run:

```sh
bash build.sh
```

The output is `build/tvos-home.apk`. The build script creates a local debug-signed APK unless a release keystore is provided through the documented `RELEASE_KEYSTORE` environment variables. A debug-signed APK may not install as an in-place update over an existing release-signed installation.

## GitHub / Downloader

Push this project directory to a GitHub repository. To distribute the TV installer, build the APK and attach `build/tvos-home.apk` to a GitHub Release as a release asset. A Downloader app on the TV needs the direct URL to that APK release asset; the source ZIP or repository page is not itself an installable app.

## Build status for this handoff

Source edits are included in this ZIP. An APK was not generated in this environment because Android SDK build-tools `34.0.0` and platform `android-34` are not installed here.


## Custom Settings and Play Store artwork

The Settings and Google Play Store launcher cards now use the supplied artwork in `assets/app-logos/`. The PNG assets are packaged at their original uploaded dimensions using lossless WebP. The Settings source image is 644x383 pixels and the App Store source is 1665x990 pixels. The launcher scales these images to the card at runtime; artificial 4K upscaling would add file size without adding image detail. The Play Store tile intentionally displays the supplied Apple App Store artwork, as requested.

For browser-based GitHub publishing and automated APK builds, follow `GITHUB_UPLOAD_GUIDE.md`. The included workflow is `.github/workflows/build-apk.yml`.
