# crazysmile-PhD/downkyicore

> Cross-platform Bilibili **video downloader** in .NET and Avalonia.

## The problem
Bilibili does not offer a simple way to keep videos, subtitles and danmaku offline.

## What it actually does
Analyses videos, collections, series, courses, favourites and history.
Downloads audio, video, covers, danmaku and subtitles over several connections with resume.
Merges with FFmpeg, bundled, and exports logs with cookies and credentials masked.

## How it is wired
```mermaid
flowchart TD
  D["DownKyi.Desktop"] --> A["DownKyi.Application"]
  A --> Dom["DownKyi.Domain"]
  I["DownKyi.Infrastructure"] --> A
  I --> C["DownKyi.Core"]
  D --> I
  T["Architecture.Tests"] --> D
```

## Trying it
```powershell
dotnet run --project .\DownKyi\DownKyi.csproj
```

## Cost and gotchas
Self-contained publish with .NET and FFmpeg. Compiling requires the .NET 10 SDK. Login is by QR code or session cookie, to be protected.

## What it is not
Not a content host. The content remains the property of its authors and the README restricts use to study.

## Alternatives
- 哔哩下载姬 (Windows version): the base this port derives from.

## For you
Skip: a consumer downloader, with rights questions for any use as a corpus.
