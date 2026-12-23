# Privacy Policy

**Updated:** 2026-12-23

## Overview

Skidnik runs locally on your Android device. It does not use accounts, advertising, or third-party analytics. Links, titles, download history, and downloaded files stay on your phone.

## Local storage and permissions

- **Downloaded files:** Saved to `Downloads/Skidnik` through Android `MediaStore`, or to a folder you pick through the Android Storage Access Framework. Skidnik does not request broad storage access and does not scan your files.
- **Queue, history, and settings:** Stored in the app's private storage on the device.
- **Notifications:** Used for download progress, its controls, and the result.
- **Install packages:** Used only to hand a verified Skidnik update to the Android package installer, which always asks for your confirmation.
- **No cloud backup:** Android Auto Backup (`android:allowBackup`) is disabled.

## Network access

1. **Downloads you start:** The device connects directly to the site behind the link. Links are not sent to a Skidnik server.
2. **Download engine updates:** The `yt-dlp` engine is updated from its official GitHub releases.
3. **SponsorBlock (off by default):** When enabled, the SponsorBlock service is queried for segments of the video being downloaded.
4. **Private release updates:** Private builds check a self-hosted release endpoint using a randomly generated per-install ID, device model, app version, and launch count. Downloaded APK packages are verified against their SHA-256 checksum. Automatic checks can be turned off in Settings.

Skidnik does not permit cleartext HTTP for its own requests (`usesCleartextTraffic="false"`).

## Deleting data

Uninstalling Skidnik removes its database, settings, and temporary files. Files you downloaded remain in the folder you chose.

## Contact

Dimitrije Jović ([GitHub](https://github.com/DimitrijeJovic))
