# asadahimeka/pixiv-viewer

> **Third-party web viewer** for Pixiv, for browsing illustrations, manga and novels.

## The problem
Browsing and downloading Pixiv works with more options than the original interface.

## What it actually does
Vue 2 application and PWA: search, rankings, multi-format downloads, novel reading.
Manga translation with local detection, OCR and inpainting via ONNX, translation by a third-party LLM.
Several configurable APIs and image mirrors.

## How it is wired
```mermaid
flowchart TD
  VIEWS["src/views"] --> API["src/api"]
  API --> DB["localDb.js"]
  VIEWS --> SHI["shinobu/index.js"]
  SHI --> PIPE["pipeline detect ocr inpaint"]
  PIPE --> ONNX["onnx-worker.js"]
```

## Trying it
```bash
pnpm install
pnpm serve
pnpm build
```

## Cost and gotchas
Self-hosting requires an API (HibiAPI or pxve-api) and an image proxy. Translation goes through an LLM provider. Commercial use excluded according to the disclaimer.

## What it is not
Not an official Pixiv product.
Rights to the works remain with their authors.

## Alternatives
- journey-ad/pixiv-viewer: the original project.

## For you
Skip as an application; the in-browser ONNX chain is the only thing worth a look if you do client-side inference.
