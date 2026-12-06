# Customization changelog — tvOS Launcher 2.3.0

This ZIP contains the original source project plus the requested launcher customizations.

## Included source changes

- **Top-right status row:** the time glass pill and Control Center button remain visible. Network status, weather, refresh, search, and profile/avatar controls are hidden.
- **Control Center bottom shortcuts:** the bottom shortcut tiles use fixed square dimensions, are centered, and render as circular glass buttons instead of stretching into wide pills.
- **Navigation audio:** the bundled `Navigate.ogg`, `Click.ogg`, and `Back.ogg` assets are wired to D-pad movement, selection, Back, app launch, and return-to-home. Navigation sounds are enabled by default on a fresh install; a previously saved user preference is respected. These are the project's bundled tvOS-style sounds, not a claim that they are Apple's original proprietary sound files.
- **Settings tile:** uses the Settings artwork supplied by the user.
- **Google Play tile:** uses the App Store artwork supplied by the user; the underlying app remains Google Play (`com.android.vending`).
- **Artwork assets:** both supplied images are included as 3840 × 2304 PNG assets with 300-PPI metadata. They are downsampled to the launcher's 360 × 216 card bitmap at runtime. The Settings source image was 644 × 383 and the App Store source image was 1665 × 990, so upscaling does not recreate detail missing from the source images.

## Build and distribution

Run `bash build.sh` with JDK 17+, Android SDK platform `android-34`, and Android build-tools `34.0.0`. The build script outputs `build/tvos-home.apk`. Without a private release keystore, it creates a debug-signed development APK. For public distribution, build with a private release key and attach the resulting APK to a GitHub Release. Use the direct APK asset URL in Downloader on the TV.

## Validation status

The source edits and archive contents were checked. This environment does not have Android SDK build-tools or `android.jar`, so an APK could not be compiled or runtime-tested here. Test the APK on the target Android TV before distributing it.
