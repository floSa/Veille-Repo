# Nxer/Twist-Space-Technology-Mod

> Unofficial **expansion mod** for players of the GTNH Minecraft modpack.

## The problem
GT New Horizons players want to add their own ideas for machines and content while keeping the modpack balanced.

## What it actually does
The mod adds content to GTNH, with parameters adjustable in a configuration file. Releases match each version of the modpack; only the recent branch is maintained.

## How it is wired
```mermaid
flowchart TD
  deps["dependencies.gradle"] --> build["build.gradle"]
  repos["repositories.gradle"] --> build
  build --> src["src/main"]
  upd["lang_comment_updater.kts"] --> lang["fichiers .lang en et zh"]
  lang --> src
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need the GTNH modpack at the matching version. After updating, reset `GregTech.lang` and `TwistSpaceTechnology.cfg`.

## What it is not
It is not an official GTNH mod, and the README asks you not to talk about it on the official forums.

## Alternatives
None named in the README.

## For you
Skip: video game content, with nothing transferable to data work.
