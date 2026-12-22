# hayase-app/interface

> **SvelteKit interface** of Hayase, a torrent-based anime streaming application.

## The problem
Hayase needs an interface to search for, track and play content.

## What it actually does
The routes display home, search, player and settings.
The components and the player call the anilist, auth and torrent modules.
The project states that it hosts no content.

## How it is wired
```mermaid
flowchart TD
  LAY["+layout.svelte"] --> APP["app routes"]
  APP --> UI["components/ui"]
  APP --> PLY["components/ui/player"]
  PLY --> MOD["modules"]
  SW["service-worker"] --> LAY
```

## Trying it
```bash
pnpm i
pnpm run dev
pnpm run build
```

## Cost and gotchas
Node 20 or newer and `pnpm`.
The legality of content downloaded by torrent is the user's responsibility.

## What it is not
Not the full application, only its interface components.
Nor a source of content.

## Alternatives
Not documented.

## For you
Skip: a hobby frontend with nothing for data or AI, and a legal risk around the content.
