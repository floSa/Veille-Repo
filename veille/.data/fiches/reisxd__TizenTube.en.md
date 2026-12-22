# reisxd/TizenTube

> **Module for Samsung TVs** that removes YouTube ads and adds SponsorBlock.

## The problem
The YouTube app on TVs shows ads and sponsored segments.

## What it actually does
An injected script (`mods/userScript.js`) blocks ads, skips sponsors, sets the speed and adds DeArrow and picture-in-picture.
Works through TizenBrew or as a standalone app.

## How it is wired
```mermaid
flowchart TD
  S["service.js"] --> U["mods/userScript.js"]
  I["injector.js"] --> U
  U --> C["config.js"]
  U --> F["features/adblock.js"]
  U --> UI["ui/ui.js"]
  F --> P["utils/Player.js"]
```

## Trying it
No command documented in the README: follow the installation guide.

## Cost and gotchas
Ad blocking may violate YouTube's terms.
A YouTube or TV update may break the module.

## What it is not
It is not an app for Android TV.

## Alternatives
- TizenTube Cobalt: the variant for Android TV.

## For you
Skip it: living-room comfort unrelated to data or AI.
