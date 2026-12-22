# VincentGarreau/particles.js

> JavaScript **library** that draws configurable animated particles on a canvas.

## The problem
Hand-coding an interactive animated background is repetitive.

## What it actually does
Reads a JSON configuration: number, colour, shape, links, movement.
Reacts to hover and click (attraction, repulsion, adding).
A demo and an online generator let you export the configuration.

## How it is wired
```mermaid
flowchart TD
  H["demo/index.html"] --> P["particles.js"]
  H --> A["demo/js/app.js"]
  A --> J["particles.json"]
  J --> P
  A --> S["stats.js"]
```

## Trying it
```bash
npm install particles.js
bower install particles.js --save
```

## Cost and gotchas
Free, MIT. Last push in March 2024, 363 open issues.

## What it is not
A purely decorative effect, not a data visualisation library.

## Alternatives
None named in the README.

## For you
Decoration with no value for data work, and barely maintained any more.
