# zhaoolee/ChineseBQB

> **Collection of Chinese stickers** sorted by theme, with an open index, for messaging apps and the curious.

## The problem
Finding and sharing scattered Chinese stickers takes time.

## What it actually does
The README announces 5871 images spread over 114 categories downloadable as ZIP.
Python scripts regenerate the README and a Hugo site.
A catalog and an image index are published as open data.
A React subproject adds text to images, with OCR and GIF export.

## How it is wired
```mermaid
flowchart TD
  CAT["dossiers BQB"] --> UR["update_readme.py"]
  UR --> RD["README.md"]
  CAT --> BS["build_site.py"]
  BS --> VS["verify_site.py"]
  CAT --> PD["publish_downloads.py"]
  MA["maker/src/App.tsx"] --> OC["maker/src/lib/ocr.ts"]
```

## Trying it
```bash
git clone --depth 1 https://github.com/zhaoolee/ChineseBQB
```

## Cost and gotchas
Free, but a bulky image repository.
No declared license and images taken from works or public figures: rights not guaranteed.

## What it is not
Not an annotated and validated dataset for training, despite the README's suggestion.
Some categories are political or sensitive.

## Alternatives
- F-loat/ChineseBQB-client: WeChat mini-program to browse the collection from a phone.

## For you
Skip: the unclear image rights rule out using it as a serious training corpus.
