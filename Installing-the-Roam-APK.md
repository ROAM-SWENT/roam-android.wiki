# Downloading and Installing the Roam APK

Roam debug APKs are built automatically by GitHub Actions — both as a rolling pre-release on every push to `main`, and as workflow artifacts on the `M3` milestone branch. This page explains how to download and install the app on your Android phone.

## Latest `main` build (GitHub Releases)

Every push to `main` publishes a debug APK directly to GitHub Releases (no `.zip` extraction required):

1. Open the [Latest `main` build release page](https://github.com/ROAM-SWENT/roam-android/releases/tag/latest-main).
2. Under **Assets**, tap `roam-debug-<commit>.apk` to download it to your phone.
3. Follow the installation steps below.

> **Note:** This is the latest development build from `main`. For the `M3` milestone build, see the GitHub Actions section below.

## Getting the `M3` build from GitHub Actions

> **Note:** You must be logged into a GitHub account to download artifacts from GitHub Actions.
>
> **Shortcut:** the most recent stable `M3` build will be available here once built:
> [Build APK – latest M3 run](https://github.com/ROAM-SWENT/roam-android/actions/runs/47129483805/artifacts/15734927484)
>
> If this link points to an older run, follow the steps below to grab the newest one.

1. Open the [Roam repository on GitHub](https://github.com/ROAM-SWENT/roam-android).
2. Click the **Actions** tab (top bar).
3. In the left sidebar, select **Build APK** under "All Workflows".
4. Filter by branch **M3** (or click the topmost run on `M3` with a green checkmark).
5. On the workflow run page, scroll down to the **Artifacts** section at the bottom.
6. Click **Roam-M3-APK** to download the `.zip` archive containing `app-debug.apk`.
7. Extract `app-debug.apk` and open it on your phone (or transfer it from your computer).

## Installing on your Android phone

1. **If an earlier version of Roam is already installed, uninstall it first:**
   **Settings → Apps → Roam → Uninstall**.
   *(Android may refuse to update over an older build signed with a different key, showing "App not installed".)*
2. Tap the downloaded `.apk` file on your device (`roam-debug-<commit>.apk` or `app-debug.apk`).
3. If prompted, grant permission to install unknown apps from your file browser / browser:
   **Settings → Apps → Special app access → Install unknown apps** → toggle allow.
4. If Google Play Protect displays a prompt stating the app is from an unknown developer, tap **More details → Install anyway**.
5. Launch Roam and sign in with your Google account.