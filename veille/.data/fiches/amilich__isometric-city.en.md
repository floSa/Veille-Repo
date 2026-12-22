# amilich/isometric-city

> Isometric city-building and theme park web games on canvas.

## The problem
Studying an isometric engine without a game library requires a complete example.

## What it actually does
Native HTML5 Canvas rendering with depth sorting, vehicle traffic, pedestrians and an economy.
Building placement, saving multiple cities, touch interface.
Written in TypeScript with Next.js 16.

## How it is wired
```mermaid
flowchart TD
  CFG["next.config.js"] --> APP["src/app"]
  APP --> COMP["src/components"]
  COMP --> LIB["src/lib"]
  COMP --> HK["src/hooks"]
  COMP --> G["src/games"]
  LIB --> EX["public/example-states"]
```

## Trying it
```bash
git clone https://github.com/amilich/isometric-city.git
cd isometric-city
npm install
npm run dev
```

## Cost and gotchas
Node 18 or later. Playable online at iso-city.com.

## What it is not
Not a reusable game engine or a realistic urban simulator.

## Alternatives
None named in the README.

## For you
Skip: a web game, unrelated to data or MLOps.
