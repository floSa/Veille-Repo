# ui-layouts/uilayouts

> Library of animated UI components (React, Tailwind) for web developers and designers.

## The problem
Building sites with creative interfaces means rewriting common animated components.

## What it actually does
Collection of components to copy into a project: R3F blob effect, image ripple, file upload, password field, cursor, Embla carousel, sparkles, drag and drop, animated timeline, buttons. Uses tailwindcss and motion (framer-motion). A "Labs" space gathers experiments.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  P["Projet React"] --> T["tailwindcss"]
  P --> M["motion"]
  P --> U["utils.ts : cn()"]
  P --> H["use-media-query.tsx"]
  U --> C["Composants UI-Layouts"]
  H --> C
```

## Trying it
```bash
npm install motion clsx tailwind-merge
```
Then add the `cn` function in `utils.ts` and the `useMediaQuery` hook, as provided in the README.

## Cost and gotchas
Free, MIT license. Tailwind must be installed separately, plus a few utility files to create by hand. One person behind the project.

## What it is not
Not a single npm package to import according to the README: components are fetched from the site. No API documentation in the README.

## Alternatives
No alternative named in the README.

## For you
Ignore: decorative front-end components, unrelated to data, AI or MLOps work (except to dress up a dashboard).
