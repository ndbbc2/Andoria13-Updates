# Andoria13 Updates

Public release feed for the **Andoria13** Android video editor (`com.tqs.studio`).

This repository is for distribution only. Application source code remains in [ndbbc2/TikTokQualityStudio-Android](https://github.com/ndbbc2/TikTokQualityStudio-Android).

## How updates are delivered

- `latest.json` is the public update manifest consumed by the app.
- Each published version has a GitHub Release containing the complete signed APK (used for first installs and safe fallback) and, when compact enough, a BSDIFF4 binary delta from the preceding version. A delta is published only when it is **10 MiB or smaller** and no more than **20%** of the complete APK; otherwise the release uses the full APK path. The threshold is based on the measured BSDIFF4 output, not just the size of the source-code change.
- The app verifies the installed base APK, each patch, the reconstructed APK size and SHA-256, the package name, and the signing certificate before handing the APK to Android's package installer.
- Delta patches are applied locally. Android installs a complete APK; it does not install a patch file directly.
- The app falls back to the full APK whenever a compatible delta chain is unavailable or a patch fails validation.

## Release assets

Release tags use `andoria13-v<versionCode>`. The release workflow publishes the manifest to `latest.json` only after the release assets have been uploaded and verified.

The first updater-enabled release (1003) and the following release (1004) were published as complete APKs. Run 1004's measured binary delta was 8,883,676 bytes, above the earlier 3 MiB cutoff, so the full fallback was used. New releases use the updated 10 MiB / 20% rule; each release still retains its complete APK as a safe fallback.
