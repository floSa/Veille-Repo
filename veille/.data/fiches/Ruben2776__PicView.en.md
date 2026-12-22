# Ruben2776/PicView

> **Free image viewer for Windows and macOS**, with batch conversion and resizing.

## The problem
System viewers handle some formats poorly and do not convert in batches.

## What it actually does
Opens WEBP, AVIF, HEIC, PSD, SVG, CBZ and CBR archives.
Gallery, cropping, renaming, EXIF data, conversion, compression and batch thumbnails.
Written in C# with Avalonia, compiled with NativeAOT; the README claims it collects no data.

## How it is wired
```mermaid
flowchart TD
  CORE["src/PicView.Core"] --> AV["src/PicView.Avalonia"]
  AV --> W["PicView.Avalonia.Win32"]
  AV --> M["PicView.Avalonia.MacOS"]
  FF["picview_ffmpeg.c"] --> CORE
  T["src/PicView.Tests"] --> CORE
  ADR["docs/adr"] -.-> AV
```

## Trying it
```bash
scoop bucket add extras
scoop install extras/picview
winget install picview
brew install picview
```

## Cost and gotchas
Free, donations requested. The licence is not identified by GitHub: read it before reusing the code.

## What it is not
Not an image editor nor a dataset annotation tool. No Linux package documented.

## Alternatives
None named in the README.

## For you
Skip as a technical building block: it is a desktop comfort, not a scriptable data preparation tool.
