# Publish the customized tvOS Launcher on GitHub

This repository is prepared for GitHub upload. The source ZIP is not an installable Android app; GitHub Actions will build the APK.

## 1. Create the repository

1. Sign in at https://github.com/new
2. Create a repository named `tvOS-Launcher-Custom`.
3. Choose Public if you want the release download to be accessible without signing in. Review the project's license and confirm you have the right to redistribute the source before making it public.
4. Do not initialize the repository with a README, license, or `.gitignore` because those files are already included.

## 2. Upload the project

1. Download and extract this ZIP on a computer.
2. Open the new repository and choose **Add file → Upload files**.
3. Upload the *contents* of the extracted `tvOS-Launcher-2.3.0` folder (including the hidden `.github` folder), not the ZIP file itself.
4. Commit the upload to the `main` branch.

If GitHub's browser uploader does not show hidden files, use GitHub Desktop or Git to upload the folder so `.github/workflows/build-apk.yml` is included.

## 3. Build the APK on GitHub

1. Open the repository's **Actions** tab.
2. Select **Build Android TV APK**.
3. Choose **Run workflow** and run it on `main`.
4. Wait for the workflow to finish successfully.
5. Open the completed run and download the `tvos-launcher-apk` artifact. It contains `tvos-home.apk`.

The workflow installs JDK 17 and Android SDK platform 34/build-tools 34.0.0, then runs the project's `build.sh` script.

## 4. Publish a release for Downloader

After a successful build, create and push a version tag such as `v2.3.0-custom` (or create a GitHub Release using that tag). The workflow runs for `v*` tags and automatically attaches `tvos-home.apk` to the GitHub Release.

Use the APK asset's **Download** link, not the repository ZIP or source-code ZIP, in Downloader on the TV.

## Important signing note

The workflow creates a development/debug-signed APK unless a private release keystore is configured. A debug-signed APK can be sideloaded, but it generally cannot update an installation signed with a different key. Keep the same private signing key for future updates; never commit a keystore or its password to this repository.

## APK size

The requested goal is approximately 8 MB, not a requirement to pad the APK to exactly 8 MB. The actual APK size is only known after GitHub completes the build. The workflow prints its size and SHA-256 checksum in the build log. If it exceeds the target, optimize the resources/code and rebuild rather than adding artificial padding.
