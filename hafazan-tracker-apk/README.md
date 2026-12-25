# Hafazan Tracker — Android APK Builder (Capacitor + GitHub Actions)

This folder wraps your existing **Hafazan Tracker** web app (`../hafazan-tracker/index.html`) into a standalone installable Android `.apk` using **Capacitor** and **GitHub Actions** — using the **exact same Firebase project, Email/Password login, and Realtime Database**.

## How It Works
- **Single source of truth:** During the build, GitHub Actions copies `../hafazan-tracker/index.html` into `hafazan-tracker-apk/www/index.html`. Any update you make to `hafazan-tracker/index.html` is automatically included in the next APK.
- **Same Login & Database:** Uses the same `firebaseConfig` (`hafazan-tracker-v2`) and Email/Password authentication inside Capacitor's HTTPS WebView (`https://localhost`). All records, exams, and profiles sync in real time with the web app.
- **Parent Share Links (APK fix):** Inside the APK, `window.location.origin` is `https://localhost`. The build workflow rewrites the parent share URL generator in the copied `www/index.html` so shared links point to `https://annuarfaiz.com/hafazan-tracker/?parent=...` instead of `localhost`.

## How to Get Your APK
1. Commit and push `hafazan-tracker-apk/` and `.github/workflows/build-hafazan-apk.yml` to `main` (or `master`).
2. Open the **Actions** tab on GitHub.
3. Wait for **Build Hafazan Tracker APK** to finish (~3–5 minutes).
   - It runs automatically on pushes touching `hafazan-tracker/**`, `hafazan-tracker-apk/**`, or the workflow file, and can also be triggered manually via **Run workflow**.
4. Under **Artifacts**, download **`Hafazan-Tracker-APK`**, unzip it, and you will get **`Hafazan-Tracker.apk`**.
5. Install `Hafazan-Tracker.apk` on your Android phone (allow **Install unknown apps** if prompted).

## Notes
- **Printing assessment slips:** In Android WebView, `window.open('', '_blank')` popups for printing may not open as cleanly as on desktop browsers; you may want to use the copy/share options or a Capacitor print/share plugin if printing from mobile becomes important.
- **Firebase Google Sign-In (if added later):** Current Email/Password login works out of the box. If you ever add Google Sign-In, add `localhost` to **Firebase Console → Authentication → Settings → Authorized domains** and configure native OAuth/SHA-1 if needed.
- **Custom app icon:** Includes custom emerald (`#006B54`) & warm gold (`#FFDF9E`) open Quran launcher icons (`assets/android-icons/`, preview at `assets/icon.png`) for both adaptive (Android 8+) and legacy rounded/square launchers.
