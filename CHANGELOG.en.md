# Changelog

[🇦🇷 Español](CHANGELOG.md) · 🇬🇧 **English**

All published versions, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[semantic versioning](https://semver.org/).

## [1.1.0] — 2026-12-22

- You can now choose the quality: pasting a link lists the ones available, grouped
  like on YouTube and with their fps (2160p60, 1080p, 720p…).
- Each one shows its resolution, fps, size and whether it needs converting.
- For playlists you choose a maximum quality for all the videos.
- The qualities show up in about 5 seconds instead of 15 (the first time takes longer).
- While looking up the qualities it shows a loader and holds the download.
- Fixes the flickering details during a download.
- Tells you when YouTube is limiting a video to 1080p.
- If you don't choose, it still downloads the best one.

## [1.0.2] — 2026-12-22

- Fixes downloads that YouTube was blocking with its bot check. Quality may be limited
  to 1080p on the affected videos.
- Bundles QuickJS, the JavaScript engine yt-dlp needs for YouTube.
- Looks each video up only once before downloading it.
- The bot check message no longer says the video is private.
- yt-dlp updated to 2026.12.12.

## [1.0.1] — 2026-11-20

- yt-dlp updated to 2026.10.26 to keep up with YouTube changes.
- Builds now always use the latest version of yt-dlp.

## [1.0.0] — 2026-11-20

First public release.

- Downloads in the highest quality available, 4K included.
- Delivers MP4 in H.264 or H.265, ready to edit in Premiere Pro.
- Converts only when needed, on the graphics card (NVIDIA, Intel or AMD) with automatic
  fallback to the CPU.
- Full playlist downloads.
- Real progress with speed, time remaining and a stop button.
- Auto-update: tells you when a new version is out and installs it by itself.

[1.1.0]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.1.0
[1.0.2]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.0.2
[1.0.1]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.0.1
[1.0.0]: https://github.com/aldomrodriguez/tube-downloader/releases/tag/v1.0.0
