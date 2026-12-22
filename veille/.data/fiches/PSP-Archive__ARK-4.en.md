# PSP-Archive/ARK-4

> Custom **firmware** for PSP and PS Vita, for console and homebrew enthusiasts.

## The problem
The official firmware does not allow launching homebrew and plugins.

## What it actually does
Loaders modify the system at startup, then modules handle ISO images, game patches and the menu. Offers temporary or permanent installation and online updates.

## How it is wired
```mermaid
flowchart TD
  L["loader/live et perma"] --> R["loader/rebootex"]
  R --> S["core/systemctrl"]
  S --> I["core/inferno"]
  S --> V["core/vshctrl"]
  S --> G["core/stargate"]
  C["common/"] --> S
```

## Trying it
No documented command: copy the ARK folders to the memory card then launch ARK Loader.

## Cost and gotchas
Risk of bricking the console, no warranty. PS Vita requires firmware 3.60 to 3.74 and native access.

## What it is not
No longer maintained: development has moved to ARK-5. It is not an emulator.

## Alternatives
ARK-5: official successor.

## For you
Skip: an archived repository for an old console, unrelated to data or AI.
