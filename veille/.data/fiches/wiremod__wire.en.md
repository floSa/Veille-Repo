# wiremod/wire

> A **Garry's Mod addon** adding programmable entities connected by wires.

## The problem
The base game does not let you create circuits or programmable machines.

## What it actually does
Adds wireable entities, tools and effects.
Provides Expression2 example scripts and GPU and CPU chips.
Available in stable and canary versions on the Workshop.

## How it is wired
```mermaid
flowchart TD
  A["autorun/wire_load.lua"] --> W["lua/wire"]
  W --> E["lua/entities"]
  E --> M["models"]
  E --> S["sound"]
  P["lua/weapons"] --> W
  X["data_static/expression2"] --> E
```

## Trying it
In `steamapps/common/Garrysmod/garrysmod/addons`:
```bash
git clone https://github.com/wiremod/wire
```

## Cost and gotchas
Requires Garry's Mod, a paid game. Installing through the Workshop avoids git.

## What it is not
Not a standalone game or a real electronics tool. The extras are in a separate repository.

## Alternatives
None named: AdvDupe2 and Wire Extras are add-ons.

## For you
Skip: game modding, unrelated to your work.
