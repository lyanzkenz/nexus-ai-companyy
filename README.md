# NEXUS AI COMPANY — Android APK (Offline-first)

This is the Android-wrapper project for the NEXUS AI COMPANY dashboard.

## What works offline
- Open the dashboard and view the built-in employee team.
- Create tasks, assign one of eight employee roles, and save results on the phone.
- Mark tasks complete, reopen them, delete completed tasks, and export task data as JSON.
- App data is stored in the app's local WebView storage (`localStorage`). It stays on that device and is not automatically synced to a server.

## Important AI limitation
The included offline employee engine is a **rule-based task assistant**, not a generative large language model (LLM). It produces structured starter plans and role-specific templates without internet. It does not search the web, execute code, or reason like ChatGPT.

A real local LLM needs an additional on-device inference runtime plus a compatible model file. Models can take several gigabytes, use substantial RAM/battery, and may run slowly or fail on lower-memory phones. This project does not silently download a model or claim that a full LLM is already installed.

## Free server / 24-7 limitation
No cloud server is included or running. Free hosting providers may sleep, impose usage limits, or change their free plans, so a free server cannot be guaranteed to stay online 24/7. The app's core local features do not depend on a server. A cloud sync/API service can be added later as an optional feature.

## Build APK using GitHub Actions (Android phone is enough)
1. Create a **private** repository on GitHub.
2. Upload the contents of this folder to the repository root (including `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab.
4. Choose **Build NEXUS Android APK** and tap **Run workflow**. Or push/commit to the `main` branch.
5. When the run completes, open it and download the artifact named `nexus-ai-company-debug-apk`.
6. Extract the artifact ZIP; it contains `app-debug.apk`. Install it on your Android device. Android may ask you to allow installation from that browser/file manager; only install the APK you built from your own repository.

The workflow builds a debug APK. It is suitable for personal testing, not Play Store publication.

## Local build (requires a computer with Android SDK)
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

## Data and privacy
- Tasks are stored locally in the app's private WebView storage.
- Clearing app data or uninstalling may erase locally stored tasks. Export data regularly if it matters.
- This prototype has no account system, cloud backup, or multi-device sync.
- Do not store passwords, payment details, or other sensitive information in tasks.

## Project files
- `www/`: offline-first app interface and local task engine.
- `capacitor.config.json`: Android app identity and web asset directory.
- `.github/workflows/build-apk.yml`: cloud build workflow that produces the APK.
