# midudev/la-velada-web-oficial

> Official Astro **website** of La Velada, a boxing evening between streamers.

## The problem
Presenting the fights, participants and ticketing of the event to the public.

## What it actually does
Fight and boxer pages fed by constants, predictions with a database and Twitch authentication, archives of past editions. Astro, TypeScript, Tailwind stack.

## How it is wired
```mermaid
flowchart TD
  I["index.astro"] --> S["src/sections"]
  B["boxeadores/[id].astro"] --> C["src/consts"]
  P["pronosticos.astro"] --> A["api/predictions.ts"]
  A --> L["lib/predictions.ts"]
  L --> D["lib/database.ts"]
  A --> AU["lib/auth.ts"]
```

## Trying it
```bash
git clone https://github.com/midudev/la-velada-web-oficial.git
pnpm install
pnpm run start
```

## Cost and gotchas
Authentication requires a Twitch application; the remote database needs an Astro Studio project.

## What it is not
Not a generic event template: the content is specific to La Velada.

## Alternatives
not documented

## For you
Ignore: an event website, useful at most as an example Astro project.
