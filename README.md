# NEXUS 50 — Moto Edge 40 Edition

A native Android launcher prototype for the Motorola Edge 40. Visual direction: **matte graphite + titanium + restrained orange**, with raised, dimensional icon surfaces. No nebula palette and no glossy/glass finish.

## Included in this repository
- Android Studio / Gradle project
- Launcher HOME intent and app-list screen
- Live clock and date
- Search/filter for installed apps
- App launch from the app list
- GitHub Actions workflow at `.github/workflows/build-apk.yml`

## Upload to GitHub from a phone
1. Download this ZIP and extract it.
2. In the GitHub repository, choose **Add file → Upload files**.
3. Upload the *contents* of the extracted `NEXUS50_MotoEdge40_GitHub` folder, not the ZIP itself.
4. Ensure the hidden `.github/workflows/build-apk.yml` file is included. If Android's file picker hides `.github`, enable **Show hidden files** or create the workflow file directly on GitHub using the path `.github/workflows/build-apk.yml`.
5. Commit to the `main` branch.
6. Open **Actions** → **Build NEXUS 50 for Moto Edge 40**. The push to `main` should also trigger it automatically.
7. When the workflow succeeds, open its run and download the artifact named `NEXUS50-Moto-Edge40-debug-apk`.

## Build details
- Application ID: `com.nexus50.moto`
- Minimum Android: API 26
- Compile/target SDK: 35
- Android Gradle Plugin: 8.7.3
- Cloud workflow uses Java 17 and Gradle 8.9

## Honest status
This is source code plus a cloud-build workflow. It has **not yet been compiled or tested on a physical Moto Edge 40**. The first build is a debug APK for private testing, not a signed release. The app drawer currently displays Android-provided app icons; custom matte 3D icon assets and launcher polish are planned follow-up work. `QUERY_ALL_PACKAGES` is used for a conventional full app drawer; Google Play distribution is subject to package-visibility policy.
