# SehatX — Android App Build Package (Capacitor)

This package contains the finalized **SehatX** single-file app (`www/index.html`) along with app icons, `manifest.json`, Capacitor config, and an automated **GitHub Actions** workflow to compile the installable **`.apk`** file without installing Android Studio.

## Option 1: Build APK via GitHub Actions (Recommended — No Local Setup)
1. Unzip this folder and upload all files (including `.github/workflows/build-apk.yml`) to a new **GitHub repository**.
2. Go to the repository's **Actions** tab.
3. Click **Build SehatX Android APK** → **Run workflow**.
4. Wait ~3–5 minutes for the build to finish.
5. Download **`SehatX-debug-apk`** from the workflow **Artifacts** section, unzip it, and install `app-debug.apk` on your Android phone.

## Option 2: Build Locally with Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Then in Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Included Features
- Luxury **Matte Carbon Black, Platinum & Champagne Gold** 3D interface
- Coach **Amarjeet kr. Singh** portrait, bio, achievements & contact (`+91 9324871429`)
- **285 unique exercises** across 12 categories (multi-goal tagging + Compound/Isolation/Cardio/Mobility filters + zero-dead-end fallback)
- **Standard calorie ranges + manual entry** & **Customized Goal** with live auto-updating macro chart
- **7-Day Diet Plan & Weekly Workout Plan** with in-app preview modal, jsPDF export, Print/Save PDF, Copy, and WhatsApp share
