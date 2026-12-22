# mhogomchungu/media-downloader

> Qt **graphical interface** for yt-dlp, gallery-dl, aria2c and other download tools.

## The problem
Media download tools are used from the command line, which is off-putting for batches and playlists.

## What it actually does
Drives command-line tools, yt-dlp by default, added as extensions.
Offers presets, simultaneous, batch and playlist downloads.
Manages playlist subscriptions.
Interface translated into several languages.

## How it is wired
```mermaid
flowchart TD
  WIN["src/mainwindow.cpp"] --> BAS["basicdownloader.cpp"]
  WIN --> BAT["batchdownloader.cpp"]
  BAS --> ENG["src/engines.cpp"]
  BAT --> ENG
  JSON["extensions/yt-dlp.json"] --> ENG
  ENG --> YT["engines/yt-dlp.cpp"]
  ENG --> ARIA["engines/aria2c.cpp"]
```

## Trying it
```bash
git clone https://github.com/mhogomchungu/media-downloader && cd media-downloader
chmod +x build_linux.sh
./build_linux.sh
```

## Cost and gotchas
Free. Internet access is required on first launch to fetch yt-dlp. Too many simultaneous downloads can get you banned. Some Windows antivirus programs flag it, and the macOS packages are not notarised.

## What it is not
It is not a download engine: all the work is done by the tools it drives. The right to use the content remains your responsibility.

## Alternatives
No alternative named in the README.

## For you
Ignore: to build a dataset, calling yt-dlp in a script reproduces better than a graphical interface.
