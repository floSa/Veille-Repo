# nilaoda/N_m3u8DL-CLI

> **m3u8 downloader** on the command line for Windows, in maintenance mode.

## The problem
Retrieving a segmented, sometimes encrypted HLS stream and then stitching it back by hand is tedious.

## What it actually does
It parses the playlist, downloads segments in parallel and decrypts them in AES-128.
FFmpeg or a binary merge produces mp4 or ts.
It resumes downloads and records live streams in beta.

## How it is wired
```mermaid
flowchart TD
  PG["Program.cs"] --> PA["Parser.cs"]
  PA --> DM["DownloadManager.cs"]
  DM --> DW["Downloader.cs"]
  DW --> DC["Decrypter.cs"]
  DM --> FF["FFmpeg.cs"]
  DM --> HL["HLSLiveDownloader.cs"]
```

## Trying it
No installation command documented. Stated usage:
```bash
N_m3u8DL-CLI <URL|JSON|FILE> [OPTIONS]
```

## Cost and gotchas
Free, based on .NET Framework, so not portable. Check you have the right to download the content.

## What it is not
It does not decrypt Youku or "balloon cloud".
This is no longer the version that evolves.

## Alternatives
- nilaoda/N_m3u8DL-RE: cross-platform successor, to prefer for any new use.

## For you
Skip it: a video tool in maintenance, replaced by its successor and outside your scope.
