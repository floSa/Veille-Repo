# pipipi-pikachu/PPTist

> **Web presentation editor** close to PowerPoint, to embed into your own products.

## The problem
Building a slide editor in a web application takes months.

## What it actually does
Edits text, images, shapes, charts, tables, media and formulas, then presents.
Imports (advertised fidelity about 85%) and exports PPTX, JSON, images, PDF.
AI generation from templates, data schema documented in AI_PPT_SCHEMA.md.

## How it is wired
```mermaid
flowchart TD
  ED["views/Editor"] --> CV["Editor/Canvas"]
  CV --> EL["components/element"]
  CV --> HK["hooks"]
  HK --> ST["store"]
  ED --> SV["services"]
  ED --> SC["views/Screen"]
```

## Trying it
```bash
npm install
npm run dev
```
Then open http://127.0.0.1:5173/.

## Cost and gotchas
Node 20 minimum. AGPL-3.0: code must be published, even as a web service, or a paid commercial license.
The AI model and the backend are yours to provide.

## What it is not
Not a ready-to-use service nor a complete AI generator. The PPTX round trip is not lossless.

## Alternatives
None named in the README.

## For you
Watch it: a serious base for editing decks produced by an LLM, if the AGPL suits you.
