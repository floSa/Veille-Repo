# Tyrrrz/YoutubeDownloader

> Desktop application to download YouTube videos, playlists and channels, for end users.

## The problem
Getting a YouTube video or playlist in the desired format requires command-line or dubious tools.

## What it actually does
Cross-platform graphical interface (Avalonia): paste a URL, a playlist, a channel or a search, choose quality and format. Embeds alternative audio tracks, subtitles and metadata (via MusicBrainz). Can log in to an account for private content. Relies on YoutubeExplode and FFmpeg.

## How it is wired
```mermaid
flowchart TD
  UI["YoutubeDownloader : vues et view-models"] --> SV["Services"]
  UI --> CR["YoutubeDownloader.Core"]
  CR --> RS["Resolving"]
  RS --> DL["Downloading"]
  DL --> TG["Tagging"]
  DL --> FF["FFmpeg.cs"]
  CR --> YX["YoutubeExplode"]
```

## Trying it
```bash
scoop install extras/youtubedownloader
yay -S youtubedownloader
```
Or download the stable version from the releases page.

## Cost and gotchas
Free, MIT, community-funded. The Scoop and AUR packages are community-maintained and may lag behind. The README imposes an implicit political statement of use. YouTube terms of service: not documented.

## What it is not
Not a library: it is a graphical application (the library is YoutubeExplode). Not a data/AI tool.

## Alternatives
YoutubeExplode, the library that powers the application, for programmatic use.

## For you
Ignore: a consumer utility; if you want to automate, YoutubeExplode is the relevant building block.
