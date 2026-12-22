# marwan/quranwbw

> **SvelteKit application** for reading and listening to the Quran word by word, with translations and tafsir.

## The problem
Studying the text word by word requires audio, transliteration and morphology in one place.

## What it actually does
Serves pre-generated JSON files from a CDN, with no on-demand API for the main data.
Adds semantic search via Kalimat and tafsirs via an external API.
Routes load the views and components; a service worker accompanies them.

## How it is wired
```mermaid
flowchart TD
  app["src/app.html"] --> rts["src/routes"]
  rts --> views["src/views"]
  views --> comp["src/components"]
  comp --> utils["src/utils"]
  comp --> data["src/data"]
  sw["service-worker.js"] --> app
```

## Trying it
```bash
npm install
npm run dev
npm run build
```

## Cost and gotchas
Free. The data depends on the author's private CDN. No declared license.

## What it is not
It is not a dataset: the data is served separately.
Development is irregular.

## Alternatives
No alternative named in the README for the application; QUL is cited for obtaining data.

## For you
Skip it: the idea of static JSON on a CDN is good but well known.
