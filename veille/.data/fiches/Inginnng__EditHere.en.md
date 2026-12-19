# Inginnng/EditHere

> Screen annotation tool that gives an AI precise visual edits, with positions and screenshots.

## The problem
Describing "the second button on the right" or "the subtitle at the 3rd second" in writing is slow and ambiguous for an AI.

## What it actually does
You click, frame or move components on a screenshot or a video. The tool exports a JSON (coordinates, moves, timestamps) along with the original images. Groups of up to 64 pages, local OCR, an "AI解析" option that summarizes in text using your own API key.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Captures / vidéo"] --> B["EditHere"]
  B --> C["Annotations + Big Bang"]
  C --> D["JSON + images"]
  D --> E["Agent (skill + CLI)"]
  E --> F["Correction du code"]
```

## Trying it
```bash
edithere-cli annotate "<chemin du média>" --output "<chemin du JSON>"
```
Installation: Windows installer, macOS DMG or Linux AppImage from the Releases.

## Cost and gotchas
Free, but PolyForm Noncommercial license: commercial use is subject to the author's approval. macOS binaries not notarized, Linux in preview. The optional AI analysis consumes your provider quota. Individual student developer.

## What it is not
Does not modify your page's code or DOM and does not detect components semantically. It is not a video editor.

## Alternatives
No alternative named in the README.

## For you
To watch: useful for closing the loop on visual feedback with a coding agent, but the non-commercial license restricts use in a company.
