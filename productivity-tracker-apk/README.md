# Productivity Tracker — Android APK Builder (Capacitor + GitHub Actions)

This folder wraps your existing **Productivity Tracker** web app (`../productivity-tracker/index.html`) into a standalone installable Android `.apk` using **Capacitor** and **GitHub Actions** — using the **exact same Firebase project, Email/Password login, and Realtime Database** (`productivity-tracker-556c4`).

## Isolated Build & App Identity
- **App ID:** `com.annuarfaiz.productivitytracker` (distinct from AutoPulse MY and Hafazan Tracker so all three install side-by-side).
- **Workflow:** `.github/workflows/build-productivity-apk.yml` — only runs on pushes touching `productivity-tracker/index.html`, `productivity-tracker-apk/**`, or the workflow file itself (or manually via **Run workflow**).
- **Single source of truth:** During the build, GitHub Actions copies `../productivity-tracker/index.html` into `productivity-tracker-apk/www/index.html`.
- **Artifact & APK name:** **`Productivity-Tracker-APK`** → **`Productivity-Tracker.apk`**.
- **Custom app icon:** Includes custom slate-to-indigo gradient shield & emerald checkmark launcher icons (`assets/android-icons/`, preview at `assets/icon.png`) for both adaptive (Android 8+ vector gradient background) and legacy rounded/square launchers.

## How to Get Your APK
1. Open the **Actions** tab on GitHub.
2. Select **Build Productivity Tracker APK**.
3. Under **Artifacts**, download **`Productivity-Tracker-APK`**, unzip it, and install **`Productivity-Tracker.apk`** on your Android phone.

## Notes
- **Same Login & Database:** Capacitor serves the app over `https://localhost`, so the app's `file://` / `content://` guard passes cleanly and Firebase Email/Password sign-in + Realtime DB sync work out of the box.
- **CSV/Excel Exports:** Standard browser `<a download>` and SheetJS `XLSX.writeFile` downloads may not save directly to Android's Downloads folder inside WebView; if mobile export becomes important later, a Capacitor Filesystem/Share plugin can be added.
