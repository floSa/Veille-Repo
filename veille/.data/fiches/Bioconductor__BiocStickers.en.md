# Bioconductor/BiocStickers

> **Collection of hexagonal stickers** for Bioconductor packages and events.

## The problem
Package visuals are scattered and come in mixed formats.

## What it actually does
Keeps one folder per package with an image, a README and sometimes the R script or source drawing.
Provides GIMP and Inkscape templates and a tutorial.
Sets rules: size, resolution, transparency, licence.

## How it is wired
```mermaid
flowchart TD
  CT["CONTRIBUTING.md"] --> RM["README.md"]
  RM --> DE["DESeq2"]
  RM --> GR["GenomicRanges"]
  RM --> EV["events"]
  TP["gimp_template.xcf"] --> DE
  TU["Tutorial"] --> TP
```

## Trying it
No command documented.

## Cost and gotchas
The licence varies per sticker; CC0 applies by default according to the README.
Files limited to 500 KB.

## What it is not
Not an R package or an analysis tool.
No automatic generation here.

## Alternatives
- hexSticker: R package for creating your own sticker in code.

## For you
Skip: community images, nothing for data or AI work.
