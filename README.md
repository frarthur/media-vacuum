<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# MediaVacuum

Windows desktop app that wraps [yt-dlp](https://github.com/yt-dlp/yt-dlp) to download videos, playlists and channels. Paste a URL, review the queue with thumbnails and sizes, then download each item with its own progress. `yt-dlp.exe` and `ffmpeg` are managed by the app when needed.

![MediaVacuum](IMAGES/app_screen_v02.png)

## Features

- Queue first: a URL is analysed before anything is downloaded
- Playlists and channels with per-item progress and sizes
- Video and audio presets, custom yt-dlp format selector
- Embedded thumbnails, clean filenames, light and dark themes
- Five languages: English, French, Spanish, German, Russian
- Explorer context menu and automatic updates

## Requirements

- Windows x64
- .NET 9 SDK to build from source
- A JavaScript runtime (Deno, Node, Bun or QuickJS) for YouTube; Deno can be downloaded from the settings

## Installation

Download the latest `MediaVacuum.exe` from [Releases](https://github.com/frarthur/media-vacuum/releases/latest) and run it. It is a single self-contained executable, no installer needed.

From source:

```powershell
dotnet run --project src/MediaVacuum
```

## Usage

1. Paste a video, playlist or channel URL and click **Add to queue**.
2. Review the list and uncheck items you do not want.
3. Click **Download**.

Command line:

```powershell
MediaVacuum.exe --install                 # add the Explorer context menu
MediaVacuum.exe --uninstall               # remove it
MediaVacuum.exe --folder "C:\Media" --url "https://..."
```

`.\publish.ps1` builds the single-file executable and its zip. Settings, logs, downloaded binaries and caches live under `%LOCALAPPDATA%\MediaVacuum`.

## License

MIT
