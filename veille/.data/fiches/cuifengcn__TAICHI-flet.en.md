# cuifengcn/TAICHI-flet

> **Windows application in Chinese** bringing together media, online reading, small tools and AI features.

## The problem
Wallpapers, music, novels, videos and share searches are scattered across many sites.
The application gathers them into a single desktop interface.

## What it actually does
Flet interface: `ui.py` mounts the screens in `views`, each calling a module in `methods` to fetch images, music or novels.
Adds chat, image and video generation through third-party models, and Windows automation by natural language.
Side tools: PDF to Word, OCR, TTS, background removal.
The README states that the source code is no longer synchronised; only the installers are updated.

## How it is wired
```mermaid
flowchart TD
  UI["ui.py"] --> MAIN["views/main.py"]
  MAIN --> MOUNT["views/mountain.py"]
  MAIN --> RAIN["views/rain.py"]
  MAIN --> IMM["views/immortality.py"]
  MOUNT --> IMG["methods/getimages.py"]
  RAIN --> MUS["methods/getmusics.py"]
  IMM --> BOOK["methods/getbooks.py"]
```

## Trying it
No command documented. The Windows installer is downloaded from the moshangwangluo.com site.

## Cost and gotchas
Login required for AI, billed in points; a VIP subscription unlocks sources and tools (3 devices at most).
The distributed binary can no longer be verified from the repository.

## What it is not
It is no longer an up-to-date open source project, despite the MIT licence displayed.
The legality of the aggregated content (music, novels, films) is not documented.

## Alternatives
None named in the README.

## For you
Skip: an opaque binary and content aggregation, with nothing reusable for data or AI work.
