# EllyVR/VRCVideoCacher

> **Application that makes YouTube videos reliable and caches them in VRChat and Resonite.**

## The problem
Changes in how YouTube delivers content make video playback fail in these virtual worlds.

## What it actually does
Replaces the game's `yt-dlp.exe` with a relay to the application, which fetches or restreams the video and keeps it in a disk cache. It relies on the user's YouTube cookies, offers a dashboard and updates itself. Windows and Linux.

## How it is wired
```mermaid
flowchart TD
  STUB["yt-dlp.exe stub"] --> PROG["Program.cs"]
  PROG --> DL["VideoDownloader.cs"]
  DL --> CACHE["CacheManager.cs"]
  UI["Views et ViewModels"] --> CACHE
  APP["App.axaml"] --> UI
  CACHE --> STUB
```

## Trying it
No command documented in the README, apart from the `--nogui` option mentioned for the headless mode.

## Cost and gotchas
Providing your YouTube cookies exposes the account: the README advises a secondary account. Without Premium, ads cause a startup delay.

## What it is not
It is not a general-purpose downloader. Automated access to YouTube remains subject to its rules and may break with any change.

## Alternatives
None named in the README.

## For you
Skip, since it is a convenience tool for virtual reality, without a license and handling account cookies.
