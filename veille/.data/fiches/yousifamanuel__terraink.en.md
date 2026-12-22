# yousifamanuel/terraink

> **City map poster generator** from OpenStreetMap, with printable export.

## The problem
Producing a stylized, printable map normally requires a GIS tool and design work.

## What it actually does
Searches for a city or coordinates via Nominatim.
Applies a theme and per-layer styles with MapLibre.
Exports to PNG, PDF or layered SVG.
Deploys with Docker behind nginx.

## How it is wired
```mermaid
flowchart TD
  APP["src/App.tsx"] --> RED["posterReducer.ts"]
  LOC["nominatimAdapter.ts"] --> MAP["maplibreStyle.ts"]
  RED --> MAP
  RED --> CAN["renderer/canvas.ts"]
  CAN --> PNG["pngExporter.ts"]
  CAN --> PDF["pdfExporter.ts"]
```

## Trying it
```bash
bun install
bun run dev
docker compose up -d --build
```

## Cost and gotchas
AGPL-3.0 according to the README, with a trademark pending; tiles and geocoding come from third-party public services.
OpenStreetMap attribution required.

## What it is not
Not a spatial analysis tool.
Still in development.

## Alternatives
- MapToPoster (Ankur Gupta): inspiration project under MIT, cited in the README.

## For you
Worth watching: can serve to illustrate geographic data, but the AGPL blocks integration into a closed product.
