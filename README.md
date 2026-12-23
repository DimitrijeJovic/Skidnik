<p align="center">
  <img src="screenshots/icon.png" alt="Skidnik" width="80" />
</p>

<h1 align="center">Skidnik</h1>

<p align="center">
  An ad-free native Android video and audio downloader built around a single Share → Skidnik flow, with lossless remuxing, local storage, and no accounts.
</p>

> **Showcase repository.** Source code, compiled binaries, and private backend services are not published.

## Why I built it

I wanted to save a video or a song from the share menu in one tap, without ads, dark patterns, or an app that quietly re-encodes everything into a worse file. Skidnik does one thing: it takes a link, picks the best matching streams, and saves a clean file to a folder I chose. Downloading, remuxing, tagging, and history all run locally on the phone.

Skidnik `v1.0.2` is built natively in Kotlin and Jetpack Compose for Android 10+ (`arm64-v8a`, ~54.7 MB signed release APK, most of which is the bundled Python and FFmpeg runtime), as part of the same personal app family as [Roknik](https://github.com/DimitrijeJovic/Roknik), [Trošnik](https://github.com/DimitrijeJovic/Trosnik), [Zvuknik](https://github.com/DimitrijeJovic/Zvuknik), [Beleznik](https://github.com/DimitrijeJovic/Beleznik), and [Družnik](https://github.com/DimitrijeJovic/Druznik).

## Preview

Every app preview below uses Blender Foundation open movies as sample content and an embedded diagonal watermark. The interface is in Serbian. Images are published for portfolio review only and may not be copied, cropped, redistributed, or reused without written permission.

<p align="center">
  <img src="screenshots/mobile-home.png" alt="Home screen with an active download, its progress, and completed audio and video items" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-share-video.png" alt="Share sheet in Video mode with 1080p quality and AAC audio selected" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-share-audio.png" alt="Share sheet in Audio mode with the six output formats expanded and Original selected" width="210" />
</p>

<p align="center"><sub>Download queue and history · Share sheet for video · Share sheet for audio</sub></p>

<p align="center">
  <img src="screenshots/mobile-settings.png" alt="Settings with download folder, default quality, SponsorBlock, and download archive" width="210" />
  &nbsp;&nbsp;
  <img src="screenshots/mobile-engine.png" alt="Settings with yt-dlp engine version, app update check, and battery optimization" width="210" />
</p>

<p align="center"><sub>Storage and default quality · Engine and app updates</sub></p>

<p align="center">
  <img src="screenshots/brand-preview.png" alt="Skidnik icon set with the main S-to-arrow mark, alternative mark, Android 13+ themed icon, and color palette" width="860" />
</p>

## Key features

- **Share → Skidnik:** Share a link from another app and a compact bottom sheet opens with the last used choices, so a typical download is one tap. Links can also be pasted directly in the app.
- **480p to 2K video without re-encoding:** Choose `480p`, `720p`, `1080p`, or `2K`. The selected video and audio streams are stream-copied into MP4 or MKV, vertical clips keep their full resolution, and AV1 is used only when the phone has a hardware decoder.
- **Six audio formats:** `Original` (default), `Opus`, `M4A (AAC)`, `FLAC`, `WAV`, and `MP3 320 kbps`. `Original` keeps the source audio untouched; metadata is embedded automatically, along with a 1:1 cover in every format that supports one.
- **Queue that survives interruptions:** Parallel downloads with pause, resume, and cancel from the app or the notification. The queue is stored on the device, waits for a connection, and continues after the process is stopped.
- **SponsorBlock and download archive:** Optional removal of sponsored segments by category, and an archive that prevents downloading the same item twice, with a *download anyway* option.
- **Local storage you control:** Save to `Downloads/Skidnik` or any folder picked through the Android system picker, with no broad storage permission.
- **Clear failure reasons:** Live streams, DRM-protected content, rate limits, missing space, and sign-in requirements are recognized and explained instead of failing with a raw error.
- **Deliberately small scope:** No ads, no accounts, no playlists, and no embedded browser.

## Architecture and security

- **Native Kotlin and Jetpack Compose (60/120 Hz and battery optimized):** Room is the single source of truth, Hilt provides dependencies, and WorkManager runs a foreground service only while something is downloading. There is no periodic work or polling when the queue is empty, and progress animates in the draw phase only.
- **Bundled download engine:** `yt-dlp`, Python, FFmpeg, and QuickJS run as local processes. Exact stream selection is done in tested Kotlin code instead of relying on the order returned by a site, and the engine can be updated from Settings without a new APK.
- **Input and process hardening:** Shared text is length-limited, links to local and private network addresses are rejected, URLs are passed after an argument separator, and output files are accepted only from the task's own work folder.
- **Privacy and hardening:** `android:allowBackup="false"`, `usesCleartextTraffic="false"`, immutable pending intents, R8 shrinking, and private updates over HTTPS without redirects, verified against a SHA-256 checksum before installation.
- **Automated verification:** Covered by **143 JUnit tests** spanning stream selection, command building, queue concurrency, storage permissions, URL validation, error classification, and update integrity, with zero Android Lint errors.

## Stack and tools

| Layer | Technologies |
|---|---|
| Language & UI | Kotlin, Jetpack Compose (Material 3), Coroutines, StateFlow |
| Download engine | `youtubedl-android` (`yt-dlp`, Python 3, QuickJS), FFmpeg |
| Background work | WorkManager, foreground service (`dataSync`), `NotificationCompat` |
| Local storage | Room (SQLite), Jetpack DataStore, MediaStore, Storage Access Framework |
| Dependency injection | Hilt |
| Private release pipeline | Cloudflare Workers, Cloudflare R2, Cloudflare D1, automated PowerShell release script |
| Quality & testing | JUnit 4 (143 automated tests), Android Lint, R8 release shrinking |

## Responsible use

Skidnik is a personal project intended for content you own or have permission to save. It does not bypass DRM. Copyright law and the terms of each site remain the responsibility of the user.

## Privacy

Skidnik keeps links, history, and files on the device and never requires an account. Full details on local storage, permissions, and network access are in [PRIVACY.md](PRIVACY.md).

## License

Copyright (c) 2026 Dimitrije Jović. All rights reserved. See [LICENSE](LICENSE). Third-party components such as `yt-dlp`, `youtubedl-android`, and FFmpeg remain under their own licenses.
