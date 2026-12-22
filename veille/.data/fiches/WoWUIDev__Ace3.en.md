# WoWUIDev/Ace3

> **Lua framework** for developing World of Warcraft addons: lifecycle, saving, configuration.

## The problem
Every addon reimplements events, saved variables, options and communications.

## What it actually does
`LibStub` loads versioned modules; `AceAddon` manages the lifecycle.
`AceEvent`, `AceDB`, `AceComm` and `AceTimer` provide the services.
`AceConfig` produces option windows with `AceGUI`.

## How it is wired
```mermaid
flowchart TD
  LS["LibStub.lua"] --> AA["AceAddon-3.0"]
  AA --> EV["AceEvent-3.0"]
  AA --> DB["AceDB-3.0"]
  AC["AceConfig-3.0"] --> CD["AceConfigDialog-3.0"]
  CD --> GU["AceGUI-3.0"]
  TS["tests/runall.sh"] --> AA
```

## Trying it
No command documented. Reference the wanted libraries in `.pkgmeta` through the WoWAce SVN.

## Cost and gotchas
Free. The CurseForge SVN remains the source of truth, not this GitHub repository. Licence to be checked.

## What it is not
It is not an addon usable on its own.
It is not a framework outside World of Warcraft.

## Alternatives
No alternative named in the README.

## For you
Skip: game addon development, with no link to data.
