# Sectio

Sectio is a sheet-metal flat-pattern design tool. The existing application is maintained in the root `index.html`; the desktop and Android builds package that same application.

## Download Sectio\n\n**Get the latest Windows installer (.exe) and Android APK from [GitHub Releases](https://github.com/klien-exe/section/releases/latest).**\n\nThe installers are published directly on the repository Releases page after each successful build.\n\n## Build installers

GitHub Actions builds the Windows installer and Android APK automatically on pushes to the default branch, or manually from **Actions → Build Sectio for Windows and Android → Run workflow**.

When the run completes, download:
- **Sectio-Windows-Installer** — Windows NSIS installer (.exe).
- **Sectio-Android-APK** — Android debug APK for testing.

## Notes

- Windows installer is unsigned; Windows may show an unknown-publisher warning.
- Android output is a debug-signed APK for testing, not a Play Store release.
- The build does not require Python or locally installed Android Studio.
- The original sheet-metal app source is kept intact in `index.html`.


Build workflow configuration was refreshed to check out the `main` branch explicitly and avoid requiring a lockfile for npm caching.
