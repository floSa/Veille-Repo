# Lumon-Industries/Macrodata-Refinement

> **Web game** that reproduces the number sorting from the series Severance.

## The problem
No practical need: it is a playful homage to a work of fiction.

## What it actually does
Displays a grid of numbers; you spot groups and put them into five bins until the file is refined.
Rendered with CRT shaders, installable offline.

## How it is wired
```mermaid
flowchart TD
  IX["index.html"] --> SK["sketch.js"]
  SK --> MD["macrodata.js"]
  MD --> DA["data.js"]
  SK --> CF["crt.frag.glsl"]
  IX --> MF["manifest.json"]
  MF --> SW["service-worker.js"]
```

## Trying it
No documented command; the README points to the lumon-industries.com site.

## Cost and gotchas
Free. Last push early 2025, with no licence.

## What it is not
Not a data processing tool despite its name.

## Alternatives
- None cited in the README.

## For you
Skip: entertainment; at best an example of a CRT shader in p5.
