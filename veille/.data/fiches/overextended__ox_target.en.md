# overextended/ox_target

> **Targeting-based interaction system for FiveM and RedM game servers.**

## The problem
Players on a server need to interact with entities and zones, without scripts overwriting each other.

## What it actually does
Targeting of the world, entities and zones, with nested menus.
Checks groups and items according to the framework.
Partial compatibility with qtarget.

## How it is wired
```mermaid
flowchart TD
  F["fxmanifest.lua"] --> M["client/main.lua"]
  M --> A["client/api.lua"]
  M --> S["client/state.lua"]
  Q["compat/qtarget.lua"] --> A
  M --> W["web/js/main.js"]
  W --> O["createOptions.js"]
```

## Trying it
No command documented: download `ox_target.zip` from the latest release.

## Cost and gotchas
Free (MIT). Requires a FiveM or RedM server.

## What it is not
Not a game nor a complete server framework.
qtarget compatibility is only partial.

## Alternatives
- qtarget: the predecessor, with which compatibility is partial.

## For you
Skip: a game server resource, unrelated to your line of work.
