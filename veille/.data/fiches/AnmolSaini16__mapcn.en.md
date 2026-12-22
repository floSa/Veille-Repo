# AnmolSaini16/mapcn

> **React map components** on MapLibre GL and Tailwind, in the shadcn/ui style.

## The problem
Integrating a clean map into a React application requires wiring up MapLibre, themes and controls.

## What it actually does
Provides composable map, markers, popups, routes and controls, with light and dark themes.
Ready-to-use blocks, such as a store locator, are distributed through a shadcn registry.
The default basemap is CARTO with OpenStreetMap data.
A skill teaches a coding agent how to use it.

## How it is wired
```mermaid
flowchart TD
  MP["registry/map.tsx"] --> BL["blocks"]
  MP --> RJ["registry.json"]
  RJ --> PR["public/r/map.json"]
  MP --> DOC["app/docs"]
  BS["build-skill.ts"] --> SK["SKILL.md"]
```

## Trying it
```bash
npx skills add AnmolSaini16/mapcn
```
This command installs the agent skill; the one for the components is not in the extracted README.

## Cost and gotchas
CARTO is free up to 1 million tiles per month for commercial use, 5 million otherwise, with attribution.
API keys are required for raster basemaps and might become so for vector ones.

## What it is not
Neither a GIS nor a map engine: MapLibre does the rendering.
The free code does not cover the tiles.

## Alternatives
No alternative named in the README.

## For you
Worth watching to dress up a geographic demo in React; configure your own basemap before production.
