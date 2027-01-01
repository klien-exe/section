# Sectio — Windows and Android builds

This project wraps the supplied Sectio sheet-metal flat-pattern app for Windows and Android. The original app page is kept in `www/index.html`; its calculations and export interface are not rewritten.

## Build both apps with GitHub Actions

1. Upload the contents of this folder to the root of the GitHub repository `klien-exe/section` (keep the `.github/workflows` folder).
2. Open the repository's **Actions** tab and enable Actions if GitHub asks.
3. Run **Build Sectio for Windows and Android** using **Run workflow**, or push a commit to `main`.
4. Open the completed workflow run. Download both artifacts:
   - `Sectio-Windows-Installer` — contains `Sectio Setup ... .exe`.
   - `Sectio-Android-APK` — contains `app-debug.apk` (rename locally to `Sectio.apk` if desired).

## Local development

- `npm install`
- Windows: `npm run dist:win`
- Android: `npx cap add android`, then `npx cap sync android`; build `android/app` with Gradle.

## Build/signing notes

- The Windows installer is currently unsigned. Windows SmartScreen may show an unknown-publisher warning until the app is code-signed with a trusted certificate.
- The Android output is a debug-signed APK for direct testing/installing. It is not a Play Store release. A private release keystore is needed for a production release; never commit that keystore or its passwords to GitHub.
- GitHub Actions builds the two platforms in parallel. No local Python, Android Studio, or Windows build tools are required.
