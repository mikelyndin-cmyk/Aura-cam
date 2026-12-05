# How to Build & Install AURA CAM (.apk) on Android

## Option 1: Build Without Installing Anything (GitHub Actions — ~2 Minutes)
1. Create a free repository on GitHub (public or private) and upload the unzipped contents of this folder (including `.github/workflows/build-apk.yml`).
2. Open the **Actions** tab in your GitHub repository — the **Build AURA CAM APK** workflow will run automatically (or click **Run workflow**).
3. Once it finishes, click the completed run and download **`aura-cam-debug-apk`** from **Artifacts**.
4. Transfer `app-debug.apk` to your Android phone, tap it, allow "Install unknown apps" if prompted, and open **AURA CAM**.

## Option 2: Build Locally in Android Studio
1. Unzip this folder and open it in **Android Studio** (Ladybug / 2024.2 or newer).
2. Wait for Gradle sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Grab the APK from `app/build/outputs/apk/debug/app-debug.apk` and install it on your phone.

## Features Included in the Native Android Wrapper
- **Real Rear & Front Camera Access**: Uses `WebViewAssetLoader` (HTTPS virtual origin) + runtime `CAMERA` and `RECORD_AUDIO` permissions so `getUserMedia()` accesses your phone's real cameras automatically on launch.
- **Direct Phone Gallery Saving**: Tapping **Download File** inside AURA Roll saves PNG photos to `Pictures/AuraCam` and WebM videos to `Movies/AuraCam` via Android's `MediaStore` API.
- **Default Camera App Registration**: Declares `STILL_IMAGE_CAMERA` and `VIDEO_CAMERA` intent filters so Android recognizes AURA CAM as a camera app.
