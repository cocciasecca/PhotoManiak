# PhotoManiak

A native Android gallery for photos and videos stored on Infomaniak kDrive. Browse selected folders in a timeline ordered by capture date, without moving or reorganizing your files.

**[Download](https://github.com/cocciasecca/PhotoManiak/releases)** · Android 8.0+ · English interface

## FOSS and nonFOSS editions

Starting with **0.7.2**, each release offers two APKs from the same project:

| | PhotoManiak FOSS | PhotoManiak nonFOSS |
|---|---|---|
| Gallery, folders, sharing, Favorites, Archive, albums, and appearance settings | Yes | Yes |
| Google Cast | No | Yes |
| Proprietary Google libraries included in the APK | No | Yes — Google Cast SDK |
| Google Play services needed | No | Only for Cast |

From 0.8.0, download `PhotoManiak-<version>-FOSS.apk` for the FOSS edition or `PhotoManiak-<version>-nonFOSS.apk` for Google Cast support. Both use the same app ID and signing certificate: install either over your existing version to keep your account and preferences, or switch editions at the same/newer version. They cannot be installed side by side. Settings shows the installed edition.

PhotoManiak's own code is [MIT licensed](LICENSE); dependencies retain their own licenses. The nonFOSS APK contains proprietary Google SDKs and is not fully FOSS. Version 0.7.1 and earlier Cast releases only provided that edition. F-Droid availability is not yet promised.

## Connect your kDrive

1. Install the APK from [Releases](https://github.com/cocciasecca/PhotoManiak/releases).
2. Create a personal API token in [Infomaniak Manager](https://manager.infomaniak.com/v3/ng/accounts/token/list) with the **drive** scope.
3. Enter the token and your kDrive ID, found in the kDrive web address after `/drive/`.
4. Open **Folders**, select the folders to include, and tap **Show my library**. Subfolders are included automatically; you can exclude individual subfolders.

### Where are my folders?

The folder picker may show **Private** and **Common documents** at the top level:

- **Private** is your personal space. Start here to find the folders you normally browse or upload to in your personal kDrive space on the website.
- **Common documents** is the shared space. Files uploaded through the browser into that shared space will be here instead.

You can include multiple folders from the spaces your account can access. Each user connects their own account; never share your API token.

## Features

- Capture-date timeline using photo/video metadata, with filename and file-date fallbacks.
- Photo zoom, swipe navigation, video playback, and original-file sharing.
- **Photo viewer → More options → Slideshow:** choose 3, 5, 10, or 30 seconds per photo. During playback, use **Slideshow options → Random photos / Exit slideshow**. Videos are skipped; the current timeline or album supplies the photos.
- Favorites, Archive, and virtual albums, with optional [collection synchronization through kDrive](docs/COLLECTIONS.md).
- Small, Medium, or Large thumbnails; System, Light, or Dark appearance; preset, wallpaper, or custom colors.
- A scrollable **Info** panel with date source, file path, and available GPS coordinates, camera, and dimensions.
- Multiple selection for sharing or deletion. **Delete moves originals to the kDrive trash after confirmation**, affecting the files on kDrive too.
- [Google Cast](docs/CAST.md) in the nonFOSS edition: show photos and videos on a compatible TV on the same Wi-Fi network. Keep the app open while casting.

PhotoManiak does not upload photos or videos. Virtual albums do not move originals. Optional collection sync only writes its own metadata folder and JSON files.

## Before you start

During the initial scan, the toolbar offers **Pause / Play** and shows **Refresh** while capture dates are being read. A manual pause persists across app restarts. Play and a fresh app launch during an unfinished, unpaused initial scan check selected folders for new files before continuing to read missing dates. Completed metadata for unchanged files is reused. New files appear as their listing pages arrive, with provisional dates while capture metadata is pending. Incremental refresh runs on app startup after the initial scan finishes. Scanning pauses in the background and resumes from the saved position when you return to the same running app. Progress is saved after each listing page and metadata result, including across app restarts. Temporary network failures are retried with backoff. Manually paused initial scans resume only with Play; later stopped scans resume with Refresh. Regular refresh checks selected folders and reads capture dates only for new, changed or unfinished files. Use **Settings → Full refresh** to reread all capture dates. The first scan and full refresh can take time and use mobile data while reading capture metadata. Sharing downloads the full original. Supported formats depend on kDrive thumbnails and your device's codecs; account access depends on your plan and permissions.

Release APKs are currently development builds signed with a debug key. Credentials are encrypted on the device; signing out clears local account data and settings.

## Build

Requires JDK 17, Android SDK Platform 35, and Build Tools 35.0.0. Set `ANDROID_HOME` or `sdk.dir` in `local.properties`.

```sh
./gradlew :app:testFOSSDebugUnitTest :app:lintFOSSDebug :app:assembleFOSSDebug
./gradlew :app:testNonFOSSDebugUnitTest :app:lintNonFOSSDebug :app:assembleNonFOSSDebug
```

APKs are written to `app/build/outputs/apk/FOSS/debug/` and `app/build/outputs/apk/nonFOSS/debug/`. Device-test tasks are `:app:connectedFOSSDebugAndroidTest` and `:app:connectedNonFOSSDebugAndroidTest`; run them separately because both editions share an app ID. See [editions and dependency checks](docs/EDITIONS.md).

Release tags (`v*`) trigger GitHub Actions to build, test, sign, and publish both APKs. The distribution certificate remains the same as earlier releases.

## More details

[Changelog](CHANGELOG.md) · [Collection sync](docs/COLLECTIONS.md) · [Cast](docs/CAST.md) · [Project notes](docs/PROJECT.md) · [Verification](docs/VERIFICATION.md)

Independent app, not affiliated with Infomaniak. Inspired by [kPhotos](https://github.com/mateocarciu/kPhotos) and [Immich](https://github.com/immich-app/immich).

Update checks use the public GitHub Releases API at most once a day on app startup. You can disable automatic checks or check manually in Settings. No kDrive token or photos are sent to GitHub; GitHub receives normal connection information such as your IP address. On first launch, choose whether to download the matching FOSS/nonFOSS APK automatically and open the Android installer, or only receive an in-app notice with a browser link. You can change your choice in Settings. Android requires confirmation to install an update and may ask you to allow installs from PhotoManiak.
