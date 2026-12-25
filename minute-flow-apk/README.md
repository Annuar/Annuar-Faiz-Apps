# MinuteFlow — Android APK Builder (Capacitor + GitHub Actions)

This folder wraps your existing **MinuteFlow** web app (`../minute-flow/index.html`) into a standalone installable Android `.apk` using **Capacitor** and **GitHub Actions**.

## Isolated Build & App Identity
- **App ID:** `com.annuarfaiz.minuteflow` (distinct from AutoPulse MY, Hafazan Tracker, and Productivity Tracker so all four install side-by-side).
- **Workflow:** `.github/workflows/build-minute-flow-apk.yml` — only runs on pushes touching `minute-flow/index.html`, `minute-flow-apk/**`, or the workflow file itself (or manually via **Run workflow**).
- **Single source of truth:** During the build, GitHub Actions copies `../minute-flow/index.html` into `minute-flow-apk/www/index.html`.
- **Artifact & APK name:** **`MinuteFlow-APK`** → **`MinuteFlow.apk`**.
- **Microphone Permission:** Automatically declares `INTERNET`, `RECORD_AUDIO`, and `MODIFY_AUDIO_SETTINGS` in `AndroidManifest.xml` so Android prompts for mic access when tapping **Record Audio**.
- **Custom app icon:** Includes custom indigo-to-violet (`#4F46E5` → `#7C3AED`) waveform & cyan dot launcher icons (`assets/android-icons/`, preview at `assets/icon.png`) for both adaptive (Android 8+ vector gradient background) and legacy rounded/square launchers.

## How to Get Your APK
1. Open the **Actions** tab on GitHub.
2. Select **Build MinuteFlow APK**.
3. Under **Artifacts**, download **`MinuteFlow-APK`**, unzip it, and install **`MinuteFlow.apk`** on your Android phone.

## Notes
- **On-device storage:** MinuteFlow stores your Gemini API key and meeting history strictly in `localStorage`. Updating the APK over the existing install preserves your data; uninstalling clears it.
- **Native PDF export:** Uses a custom Capacitor `NativePrint` plugin (`native/android/NativePrintPlugin.java`) backed by Android `PrintManager` so tapping **PDF** opens the native Android **Save as PDF / Print** dialog.
- **Native file export & share:** Uses `@capacitor/filesystem` + `@capacitor/share` so **TXT / MD / SVG / PNG** exports and **Share** open Android's native Share / Save sheet (save to Files, Drive, WhatsApp, Email, etc.).
- **Audio recording:** When you tap **Record Audio** the first time, allow the microphone permission prompt. Note that `MediaRecorder` keeps recording reliably while the app is open in the foreground; long background/locked-screen recordings may be paused by Android battery optimizations.
