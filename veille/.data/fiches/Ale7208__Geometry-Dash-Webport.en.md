# Ale7208/Geometry-Dash-Webport

> **Unofficial browser port** of Geometry Dash, playable without installation.

## The problem
Playing the game on a device where you cannot install it.

## What it actually does
`index.html` embeds the game; a service worker caches the files for offline use after a first load. URL parameters set resolution, proxy, saving and debugging.

## How it is wired
```mermaid
flowchart TD
  DOC["README.md"] --> HTML["index.html"]
  HTML --> LOAD["premier chargement"]
  SW["sw.js"] --> CACHE["cache hors ligne"]
  LOAD --> CACHE
  CACHE --> PLAY["lancement du niveau"]
```

## Trying it
No command: open the official URL given in the README, or `index.html`.

## Cost and gotchas
A browser with JSPI. Online levels go through the project's proxy servers; imitator domains are possible.

## What it is not
It is not authorised by RobTop Games, which remains the owner of the game and its assets; no licence is declared.

## Alternatives
No alternative named in the README.

## For you
Skip: an unauthorised port of a commercial game, legal risk and no data or AI value.
