# nilaoda/N_m3u8DL-RE

> **Command-line downloader for DASH, HLS and MSS streams, live or on demand.**

## The problem
A segmented stream requires reading the manifest, fetching hundreds of fragments and then merging them.
Live streaming complicates matters further.

## What it actually does
Parses the manifest, filters tracks by regex, downloads in parallel with retries, then merges and muxes.
Records live streams with catch-up, handles subtitles and decrypts with keys supplied by the user.
Configuration file and PowerShell completion.

## How it is wired
```mermaid
flowchart TD
  PG["Program.cs"] --> EX["StreamExtractor.cs"]
  EX --> HLS["HLSExtractor.cs"]
  EX --> DASH["DASHExtractor2.cs"]
  EX --> DM["DownloadManager"]
  DM --> DL["Downloader"]
  DM --> CR["Crypto"]
  DM --> UT["Util merge et mux"]
  UT --> BIN["ffmpeg et mkvmerge"]
```

## Trying it
```bash
N_m3u8DL-RE "https://example.com/video.m3u8" --cookies "cookies.txt"
N_m3u8DL-RE channels.m3u --live-record-limit 00:03:00
N_m3u8DL-RE doctor
```

## Cost and gotchas
FFmpeg, mkvmerge or mp4decrypt to be supplied depending on use.
Only download content you have rights to; the author disclaims all liability.

## What it is not
Not a tool that finds decryption keys, nor a graphical interface.
Main documentation in Chinese, separate English version.

## Alternatives
None cited in the README.

## For you
Handy for building a legal audio or video corpus to transcribe; otherwise no role in an MLOps pipeline.
