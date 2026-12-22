# Ozz-Modding/FS25_RedTape

> **Farming Simulator 25 mod** adding regulations, aid schemes and taxes for players.

## The problem
The game simplifies the administrative constraints of running a farm.

## What it actually does
Three systems: policies scored in points, optional schemes with rewards, taxes on profits with loss carry-forward.
Extensions of the game's classes feed an information collector.
Other mods can register their financial statistics for taxation.

## How it is wired
```mermaid
flowchart TD
  MD["modDesc.xml"] --> RT["src/RedTape.lua"]
  RT --> PS["PolicySystem.lua"]
  RT --> TX["TaxSystem.lua"]
  RT --> SS["SchemeSystem.lua"]
  FE["FarmExtension.lua"] --> IG["InfoGatherer.lua"]
  IG --> PS
  PS --> MR["gui/MenuRedTape.lua"]
```

## Trying it
No documented installation commands. Only the Lua call `RTTaxSystem.registerTaxStatistic` is described for mod authors.

## Cost and gotchas
You need Farming Simulator 25. The README still announces a test group and an upcoming release.

## What it is not
It is not a real accounting tool.
Without a licence, no presumption that the code may be reused.

## Alternatives
No alternative named in the README.

## For you
Skip: a game mod in development, with no value for data or AI.
