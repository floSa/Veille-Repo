# arthenica/ffmpeg-kit

> **FFmpeg wrapper** for mobile, desktop, Flutter and React Native applications, now retired.

## The problem
Embedding FFmpeg on each platform requires compiling and wrapping it.

## What it actually does
Provides build scripts, a per-platform API to launch FFmpeg and FFprobe, and prebuilt packages.
Several variants depending on the libraries included.
Development stopped, taken over by FFmpegKitNext as sources only.

## How it is wired
```mermaid
flowchart TD
  SH["android.sh"] --> F["scripts/"]
  F --> A["android lib"]
  F --> AP["apple/src"]
  A --> FL["flutter"]
  AP --> FL
  A --> RN["react-native/"]
```

## Trying it
No complete command documented; run the android.sh, ios.sh or linux.sh scripts according to the wiki.

## Cost and gotchas
LGPL-3.0, GPL-3.0 if the GPL libraries are enabled. Software patents may require royalties.

## What it is not
No longer maintained: officially retired.
Not a replacement for command-line FFmpeg on the server side.

## Alternatives
FFmpegKitNext: active continuation by the original author.

## For you
Skip: retired; for server-side video processing, plain FFmpeg is enough.
