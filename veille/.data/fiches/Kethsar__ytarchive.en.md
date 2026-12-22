# Kethsar/ytarchive

> **Command-line tool** that records a YouTube live stream from its beginning.

## The problem
A live stream that has already started, or is later deleted, is lost if you do not record it from the start.

## What it actually does
It downloads the audio and video fragments, can wait for a scheduled stream or monitor a channel, resume a download, then assemble with FFmpeg.

## How it is wired
```mermaid
flowchart TD
  C["netscape_cookies.go"] --> M["main.go"]
  M --> Y["ytcfg.go"]
  M --> P["player_response.go"]
  P --> I["Info.go"]
  M --> U["yt_ump.go"]
  M --> F["FFmpeg"]
```

## Trying it
```bash
go install github.com/Kethsar/ytarchive@dev
ytarchive -w https://www.youtube.com/watch?v=CnWDmKx9cQQ 1080p60/best
```

## Cost and gotchas
FFmpeg required, and `--potoken` is almost mandatory with cookies.
Too many threads causes 401 errors, and monitoring fills up the disk.

## What it is not
It is not a downloader for regular videos (VOD).
Use must respect rights and YouTube's terms.

## Alternatives
- yt-dlp: recommended by the author for VODs, actively maintained.

## For you
Skip in favour of yt-dlp, because maintenance has been stalled for a year and the PO token makes usage fragile.
