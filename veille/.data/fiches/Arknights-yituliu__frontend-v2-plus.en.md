# Arknights-yituliu/frontend-v2-plus

> **Vue front end** of a Chinese calculator site for players of the game Arknights.

## The problem
Optimising materials and bases in Arknights requires tedious calculations.

## What it actually does
Offers pages for material recommendations, operator surveys and tools such as a pull planner.
The Vue pages rely on `src/utils` for the calculations and on `src/api` for the server.
Everything is built by Vite and served by `server.js`.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.js"] --> APP["src/App.vue"]
  APP --> PAGES["src/pages"]
  PAGES --> UTIL["src/utils"]
  PAGES --> API["src/api/BASE_URL.js"]
  VITE["vite.config.js"] --> MAIN
  SRV["server.js"] --> DK["Dockerfile"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Documentation in Chinese. The licence is not identified. The old domain was shut down by the police, according to the README.

## What it is not
It is neither the backend nor the game.
The project refuses mirroring on Gitcode.

## Alternatives
No alternative named in the README.

## For you
Skip: calculators for a mobile game, nothing reusable for data.
