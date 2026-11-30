# రామాయణం — Android App

An offline Telugu Ramayanam app with all 7 kandas. It needs no internet and asks for no permissions; the fonts are bundled.

## Option 1 — Android Studio (on your computer)
1. Install Android Studio (free): https://developer.android.com/studio
2. File → Open → choose this `RamayanamApp` folder. Wait for "Gradle sync" to finish.
3. Build → Build App Bundle(s) / APK(s) → **Build APK(s)**.
4. Click **locate** in the popup. The file is `app/build/outputs/apk/debug/app-debug.apk`.
5. Copy it to your phone and open it (allow "Install unknown apps" when asked).

## Option 2 — GitHub (no software to install)
1. Create a new repository on github.com and upload everything in this folder, including the hidden `.github` folder. If your computer hides that folder, use "Add file → Create new file" on GitHub, name it `.github/workflows/build-apk.yml` and paste in the contents of that file.
2. Open the **Actions** tab. The "Build Ramayanam APK" job runs automatically (about 3–5 minutes).
3. Open the finished run and download **Ramayanam-APK** under Artifacts. Unzip it to get `app-debug.apk`.

## Editing content
All text lives in `app/src/main/assets/index.html` (the arrays `K`, `C` and `Q` in the script at the bottom). Change it and rebuild.

## Publishing on Play Store
Use Build → Generate Signed App Bundle in Android Studio, create your own signing key, and keep it safe.
