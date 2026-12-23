# AutoPulse MY — Android APK Builder (Capacitor + GitHub Actions)

This folder wraps your **AutoPulse MY** web app (`www/index.html`) into a standalone installable Android `.apk` using **Capacitor** and **GitHub Actions**—no Android Studio or local Java/SDK setup needed.

## Files Included
- `www/index.html` — Your AutoPulse MY web app
- `package.json` — Capacitor dependencies (`@capacitor/core`, `@capacitor/cli`, `@capacitor/android`)
- `capacitor.config.json` — App ID (`com.autopulse.my`), name (`AutoPulse MY`), and HTTPS WebView scheme
- `.github/workflows/build-apk.yml` — Automated cloud build that adds Android, injects `INTERNET` + GPS location permissions, and builds the `.apk`

## How to Get Your APK

1. **Create a GitHub repository** (or use your existing AutoPulse repo).
2. **Upload/push all files in this folder** to the root of the repo (`main` branch), making sure the hidden `.github/workflows/build-apk.yml` file is included.
   - If uploading via the GitHub website, drag-and-drop might skip hidden `.github` folders. Instead, push with Git, or create `.github/workflows/build-apk.yml` via **Add file → Create new file** on GitHub.
3. Open the **Actions** tab in your GitHub repository.
4. Click the **Build AutoPulse MY APK** workflow run (it starts automatically on push, or click **Run workflow**).
5. Wait ~3–5 minutes for the build to turn green.
6. Under **Artifacts**, download **`AutoPulse-MY-APK`**, unzip it, and you will get **`app-debug.apk`**.
7. Transfer `app-debug.apk` to your Android phone, tap it, allow **Install unknown apps** if prompted, and install.

## Notes
- **Updating your app later:** Whenever you edit `www/index.html` and push to `main`, GitHub Actions automatically builds a new `.apk`.
- **Firebase Auth:** Email/Password sign-in works out of the box inside Capacitor's WebView (`https://localhost`). If you ever add Google Sign-In later, add `localhost` to **Firebase Console → Authentication → Settings → Authorized domains**.
- **GPS Station Finder:** The workflow automatically adds `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` permissions to `AndroidManifest.xml` so Android will prompt for location access.
