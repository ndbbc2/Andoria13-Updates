# Andoria13 Updates

Public release feed for the **Andoria13** Android video editor (`com.tqs.studio`).

This repository is for distribution only. Application source code remains in [ndbbc2/TikTokQualityStudio-Android](https://github.com/ndbbc2/TikTokQualityStudio-Android).

## How updates are delivered

- `latest.json` is the public update manifest consumed by the app.
- Each published version has a GitHub Release containing the complete signed APK (used for first installs and safe fallback) and, when it is meaningfully smaller, a BSDIFF4 binary delta from the preceding version.
- The app verifies the installed base APK, each patch, the reconstructed APK size and SHA-256, the package name, and the signing certificate before handing the APK to Android's package installer.
- Delta patches are applied locally. Android installs a complete APK; it does not install a patch file directly.
- The app falls back to the full APK whenever a compatible delta chain is unavailable or a patch fails validation.

## Release assets

Release tags use `andoria13-v<versionCode>`. The release workflow publishes the manifest to `latest.json` only after the release assets have been uploaded and verified.

No APK or delta is currently published. The first updater-enabled APK is a full installation; subsequent versions can use deltas.
