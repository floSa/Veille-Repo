# balakethelock/SuperAPI

> **Addon for the vanilla WoW client** linking a companion mod to the original interface.

## The problem
The features added by the mod are not accessible in the default interface.

## What it actually does
Adds a minimap icon for settings (autoloot, field of view, sounds, targeting circle), mouseover on unit frames, item charges and spell links in chat.

## How it is wired
```mermaid
flowchart TD
  TOC["SuperAPI.toc"] --> LUA["SuperAPI.lua"]
  LUA --> ACE["AceAddon-2.0"]
  LUA --> HOOK["AceHook-2.1"]
  LUA --> OPT["SuperAPIOptions.lua"]
  OPT --> DB["AceDB-2.0"]
  OPT --> DD["Dewdrop-2.0"]
```

## Trying it
No command documented.

## Cost and gotchas
Free. Assumes the companion mod; with the Vanilla Tweaks quickloot, the autoloot options are inverted. No license.

## What it is not
It is not the mod itself.

## Alternatives
- balakethelock/SuperAPI_Castlib: complementary cast bar module.

## For you
Skip: game addon, unrelated to data or AI work.
