# Library Manager — Build Android APK on GitHub

This repository is pre-configured to build an installable Android `.apk` automatically using **GitHub Actions** + **Capacitor** (no Android Studio needed).

## How to Get Your APK

1. Create a new repository on [GitHub](https://github.com/new) (for example, `library-manager-app`).
2. Unzip and upload **all files and folders** from this package into the root of your repository — make sure `.github/workflows/build-apk.yml` is included.
3. Open your repository on GitHub and click the **Actions** tab.
4. Wait for the **Build Android APK** workflow to finish (takes about 3–5 minutes).
   - If it didn't start automatically, click **Build Android APK** on the left → **Run workflow**.
5. Click the completed run, scroll down to **Artifacts**, and download **`library-manager-apk`**.
6. Unzip it on your Android phone and install `app-debug.apk` (allow *Install unknown apps* if prompted).

## Included Files
- `www/index.html` — Redesigned, bug-free app with smooth animations & modern colors
- `www/sw.js` — Fixed offline Service Worker with proper caching
- `www/manifest.json` — Fixed PWA manifest with 192px & 512px icons
- `www/icon-192.png` & `www/icon-512.png` — App icons
- `capacitor.config.json` & `package.json` — Android wrapper config
- `.github/workflows/build-apk.yml` — Automatic cloud APK builder
