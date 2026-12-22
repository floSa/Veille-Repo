# kgar/foundry-vtt-tidy-5e-sheets

> **Foundry VTT module** offering more readable and extensible D&D 5e character sheets.

## The problem
The default sheets poorly organise inventory, spells and actions during play.

## What it actually does
Replaces the sheets for characters, monsters, vehicles, groups, encounters and items.
Sorting, filters, custom sections and themes.
Written in Svelte and TypeScript, with an API for other modules.

## How it is wired
```mermaid
flowchart TD
V["vite.config.ts"] --> M["src/main.svelte.ts"]
M --> S["src/sheets"]
S --> C["src/components"]
S --> R["src/runtime"]
M --> F["src/features"]
MJ["public/module.json"] --> L["public/lang"]
```

## Trying it
No command: install from Foundry with the `module.json` URL from the releases.

## Cost and gotchas
Foundry VTT and the dnd5e system required; the version must keep up with the system's.
Some premium modules require a compatibility module.

## What it is not
Not a catch-all for every feature.
Not standalone outside Foundry.

## Alternatives
None named in the README.

## For you
Skip it, unless you play tabletop RPGs on Foundry, since nothing serves data work.
