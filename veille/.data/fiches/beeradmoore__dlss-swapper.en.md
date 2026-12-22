# beeradmoore/dlss-swapper

> **Windows tool to replace the DLSS, FSR and XeSS libraries of installed games.**

## The problem
Games sometimes ship an old version of these libraries, and replacing them by hand is risky.

## What it actually does
Discovers games from Steam, GOG, Epic, Ubisoft, Xbox and Battle.net, downloads or imports DLL versions, applies them and lets you restore the original.

## How it is wired
```mermaid
flowchart TD
  ui["GameGridPageModel.cs"] --> gm["GameManager.cs"]
  gm --> libs["IGameLibrary.cs"]
  gm --> game["Game.cs"]
  game --> db["Database.cs"]
  game --> dll["DLLManager.cs"]
  dll --> dl["FileDownloader.cs"]
```

## Trying it
```bash
winget install --id=beeradmoore.dlss-swapper -e
```

## Cost and gotchas
Windows 10 build 19041. A swap can prevent a game from starting. The README warns against sites imitating the project. GPL-3.0.

## What it is not
Does not add DLSS to a game that does not support it and guarantees no gain.

## Alternatives
No alternative named in the README.

## For you
Skip: a gamer's tool, of no interest for GPU work in AI.
