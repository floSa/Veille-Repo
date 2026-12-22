# Grokitach/Stalker_GAMMA

> **Survival modpack** for the free game STALKER Anomaly, aimed at players.

## The problem
Assembling and updating hundreds of compatible mods by hand is long and fragile.

## What it actually does
Overhauls the game's economy, healing, combat, AI and graphics.
Downloads each module from ModDB or GitHub and installs it through Mod Organizer 2.
The visible code mostly covers lighting, effects and HDR shaders.

## How it is wired
```mermaid
flowchart TD
  R(("Moteur Anomaly")) -.-> PBR["pbr_brdf.h"]
  R -.-> SS["effets screen-space"]
  R -.-> ACES["ACES.H"]
  ACES --> LMT["ACES_LMT.h"]
  R -.-> HDR["hdr10.h"]
  PBR --> SET["pbr_settings.h"]
```

## Trying it
No documented command: follow the wiki guide or the Discord guide.

## Cost and gotchas
Free; the Anomaly base game is standalone and free. GOG's one-click install requires owning one of the original games.

## What it is not
It is not an official GSC Game World product.
It is not the game itself.

## Alternatives
Grokitach/Dragons-Dogamma: the same approach applied to Dragon's Dogma 2.

## For you
Skip, since it is game content with nothing to reuse in data or AI.
