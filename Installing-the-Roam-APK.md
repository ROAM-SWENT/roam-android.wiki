# Downloading and Installing the Roam APK

The latest APK is built automatically by GitHub Actions on every update to the `M2` milestone branch. This page explains how to find and install it on your Android phone.

## Getting the APK from GitHub Actions

> **Note:** You must be logged into a GitHub account to download artifacts from GitHub Actions.
> 
>**Shortcut:** the most recent stable build will be available here once built:
> [Build APK – latest M2 run](https://github.com/ROAM-SWENT/roam-android/actions/runs/43305354939/artifacts/13983437220)
>
> If this link points to an older run, follow the steps below to grab the newest one.

1. Open the [Roam repository on GitHub](https://github.com/ROAM-SWENT/roam-android).
2. Click the **Actions** tab (top bar).
3. In the left sidebar, select **Build APK** under "All Workflows".
4. Filter by branch **M2** (or click the topmost run on `M2` with a green checkmark).
5. On the workflow run page, scroll down to the **Artifacts** section at the bottom.
6. Click **Roam-M2-APK** to download the `.zip` archive containing `app-debug.apk`.
7. Extract `app-debug.apk` and open it on your phone (or transfer it from your computer).

## Installing on your Android phone

1. **If an earlier version of Roam is already installed, uninstall it first:**
   **Settings → Apps → Roam → Uninstall**.
   *(Android may refuse to update over an older build signed with a different key, showing "App not installed".)*
2. Tap the `app-debug.apk` file on your device.
3. If prompted, grant permission to install unknown apps from your file browser / browser:
   **Settings → Apps → Special app access → Install unknown apps** → toggle allow.
4. If Google Play Protect displays a prompt stating the app is from an unknown developer, tap **More details → Install anyway**.
5. Launch Roam and sign in with your Google account.

## Milestone 2 Highlights

- **Explore & Saved Monuments**: Interactive map view, monument markers, and photo card details.
- **Collection & Real-Time Search**: Saved tourist guides with instant keyword and typo-tolerant search, plus favorite filters.
- **Social & Friends**: Search unique usernames, send/accept friend requests, and manage friends.
- **French Localization**: Complete French translation and in-app language switcher under Settings (English / Français).
- **Dark Mode**: Complete system and in-app theme support across all screens.
- **Offline Reliability**: Graceful offline detection, offline action gating, and local caching.