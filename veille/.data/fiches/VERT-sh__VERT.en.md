# VERT-sh/VERT

> **File converter** in the browser through WebAssembly, to avoid uploading to the cloud.

## The problem
Online converters require sending your files to a third party and limit their size.

## What it actually does
It converts images, audio and documents locally, with over 250 formats advertised.
Svelte interface, Web Workers and WASM modules including pandoc.
Video can go through a `vertd` server daemon, which is self-hostable.

## How it is wired
```mermaid
flowchart TD
  NX["Nginx"] --> UI["SvelteKit UI"]
  UI --> PW["workers/pandoc.ts"]
  UI --> VW["workers/vips.ts"]
  PW --> WASM["WASM"]
  VW --> WASM
  UI --> VD["vertd"]
```

## Trying it
No command in the README; a vert.sh instance exists and the documentation covers Docker.

## Cost and gotchas
Free. Video on the official instance is processed server-side, so not entirely local.
AGPL-3.0 if you modify and expose the service; the architecture also mentions Plausible.

## What it is not
It is not a command-line tool for batches in a pipeline.
Not a guarantee of total confidentiality for video.

## Alternatives
No alternative named in the README.

## For you
Worth watching: interesting to host internally to convert sensitive documents without handing them to a third party.
