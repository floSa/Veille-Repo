# Asmor/5e-monsters

> D&D 5e **encounter builder** (Kobold Fight Club), for game masters.

## The problem
Balancing an encounter and finding monsters across several books takes time at the table.

## What it actually does
An AngularJS app with screens for encounter building, combat tracking and players.
Loads monsters from Google sheets and saves state locally.
Accepts personal content through a Google sheet published to the web.

## How it is wired
```mermaid
flowchart TD
  A["index.html"] --> B["app/app.module.js"]
  B --> C["app/app.routes.js"]
  C --> D["app/encounter-builder"]
  C --> E["app/battle-tracker"]
  D --> F["monsters.service.js"]
  F --> G["sheet-loader.service.js"]
  D --> H["encounter.service.js"]
```

## Trying it
```bash
npm install
npm run start
npm run build-css
```

## Cost and gotchas
Free. Personal content requires a Google account.
The maintainer no longer accepts user-submitted content.

## What it is not
It is neither a source of official rules nor an active project: last push in 2022.

## Alternatives
None named in the README.

## For you
Outside the professional field, skip unless you run D&D games.
