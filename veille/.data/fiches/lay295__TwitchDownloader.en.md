# lay295/TwitchDownloader

> Downloads Twitch VODs, clips and chats and renders chat as video.

## The problem
Archiving a stream with its chat is not offered in any simple way.

## What it actually does
Downloads VODs and clips; exports chat as JSON, HTML or text.
Renders chat as video with BTTV, FFZ and 7TV emotes.
WPF interface on Windows and cross-platform CLI over a shared library.

## How it is wired
```mermaid
flowchart TD
  PR["Program.cs"] --> MD["DownloadVideo.cs"]
  PR --> MC["RenderChat.cs"]
  MW["MainWindow.xaml"] --> VD["VideoDownloader.cs"]
  MD --> VD
  MC --> CR["ChatRenderer.cs"]
  VD --> TH["TwitchHelper.cs"]
  CD["ChatDownloader.cs"] --> TH
```

## Trying it
```bash
./TwitchDownloaderCLI ffmpeg --download
./TwitchDownloaderCLI videodownload --id <vod-id-here> -o out.mp4
```

## Cost and gotchas
Free, MIT, FFmpeg required. Building requires the .NET 10 SDK; respecting copyright and Twitch's terms is on you.

## What it is not
No official graphical interface on Linux or macOS.
Not a chat analysis tool.

## Alternatives
- twitch-downloader-gui: Linux interface around the CLI.

## For you
Worth watching: the JSON chat export can serve as a corpus, subject to the terms of use.
