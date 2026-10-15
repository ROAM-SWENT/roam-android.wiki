# Downloading and Installing the Roam APK

The latest APK is built automatically by GitHub Actions. This page explains how to find and
install it on your Android phone.

## Getting the APK from GitHub Actions

> **Note:** You must be logged into a GitHub account to download the app.

> **Shortcut:** the most recent stable build is available here:
> [Build APK – latest M1 run](https://github.com/ROAM-SWENT/roam-android/actions/runs/38802610847/artifacts/12004558189)
>
> If this link points to an older run, follow the steps below to grab the newest one.

1. Open the [repository on GitHub](https://github.com/ROAM-SWENT/roam-android).
2. Click the **Actions** tab (top bar, next to Insights).
3. In the left sidebar, select **Build APK** under "All Workflows".
4. Click the **topmost run** in the list — it is the most recent build.
   Make sure it has a green ✓ (a red ✗ means the build failed).
5. On the run page, scroll down to the **Artifacts** section.
6. Download **Roam-M1-APK**. This downloads a `.zip` file containing `app-debug.apk`.
7. Unzip it on your computer and transfer `app-debug.apk` to your phone
   (or download the zip directly on your phone and extract it there).

## Installing on your Android phone

1. **If Roam is already installed on the device, uninstall it first.**
   Settings → Apps → Roam → Uninstall.
   This is required: previous builds may be signed differently, and Android will refuse
   to update over them with the unhelpful message *"App not installed."*
2. Tap the `app-debug.apk` file on your phone.
3. When asked, allow installs from your file manager:
   **Settings → Apps → Special access → Install unknown apps** →
   allow the app you opened the APK with (e.g. Files, Chrome).
4. Google Play Protect may warn that the app is not from the Play Store.
   This is expected for a development build: tap **More details → Install anyway**.
5. Open Roam and sign in with your Google account.

## Known issues

- **Dark mode is not yet supported.** If your phone is in dark mode, some text and
  backgrounds may have poor contrast or be hard to read. This is a known issue that will
  be addressed after M1 — please keep your phone in light mode for the best experience.