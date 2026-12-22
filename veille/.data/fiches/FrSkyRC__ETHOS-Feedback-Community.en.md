# FrSkyRC/ETHOS-Feedback-Community

> **Bug tracker** for the Ethos firmware of FrSky radio transmitters, for their users.

## The problem
The manufacturer needs well-described reports to fix the firmware.

## What it actually does
Serves as an issue tracker, with a wiki and manuals in several languages.
Also hosts Lua scripts, CSV and JSON translations, help files and audio files.
These resources are consumed by the embedded system.

## How it is wired
```mermaid
flowchart TD
  A["README.md et issues"] --> B["lua/frsky/"]
  B --> C["lua/modules/"]
  D["translations/ethos/"] --> B
  E["audio/"] --> B
  F["help/"] --> B
```

## Trying it
No documented command.

## Cost and gotchas
Free, but you need a FrSky radio running Ethos; no declared license.

## What it is not
It is not the firmware source code.
Requests other than bugs are to be avoided.

## Alternatives
None named in the README.

## For you
Skip, as it only concerns radio-controlled model pilots.
