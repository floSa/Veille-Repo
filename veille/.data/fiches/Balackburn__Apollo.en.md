# Balackburn/Apollo

> **AltStore source** redistributing Apollo for Reddit with the Apollo-Reborn tweak on iOS.

## The problem
The Apollo application can no longer be installed through the usual channels.
A sideloading source that follows the tweak's updates is needed.

## What it actually does
The repository publishes four JSON sources compatible with AltStore, SideStore and Feather: standard, without extensions, GLASS, and the combination of both.
The IPAs are the official Apollo-Reborn builds, copied into the repository's releases.
Python scripts regenerate the JSON from the manifests, and a small Vite site presents them.

## How it is wired
```mermaid
flowchart TD
  cfg["config.json"] --> bm["scripts/build_manifest.py"]
  rm["release-manifest.json"] --> bm
  bm --> uj["update_json.py"]
  uj --> apps["apps.json"]
  uj --> glass["apps_glass.json"]
  uj --> noext["apps_noext.json"]
  idx["index.html"] --> main["src/main.js"]
```

## Trying it
No command documented: add one of the sources in AltStore, SideStore or Feather.

## Cost and gotchas
Free, but sideloading depends on an Apple developer account; the variant without extensions consumes fewer App IDs with a free account.
The GLASS variants require iOS 26 or later.

## What it is not
It is not the Apollo project nor Christian Selig's, and it is not the tweak's repository: it only distributes.
Apollo-Reborn now publishes its own site and its own sources.

## Alternatives
- Apollo-Reborn: for the tweak's official sources and bug reports.

## For you
Unrelated to data or AI, and redistributing an application with no declared license yields nothing reusable.
