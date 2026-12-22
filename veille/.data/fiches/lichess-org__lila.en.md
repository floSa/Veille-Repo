# lichess-org/lila

> **Online chess server** in Scala that runs lichess.org, for contributors.

## The problem
Running millions of games in real time requires an asynchronous server, distributed analysis and search.

## What it actually does
Manages games, tournaments, simuls, studies, forums, teams, puzzles and APIs. Analysis via fishnet and Stockfish, games in MongoDB indexed by Elasticsearch, WebSocket in a separate server connected through Redis.

## How it is wired
```mermaid
flowchart TD
  P["Joueur"] --> H["Routes HTTP"]
  H --> G["Game.scala"]
  G --> M["MongoDB"]
  WS["Service WebSocket"] --> R["Redis"]
  H --> A["Analyser.scala"]
  A --> F["FishnetApi.scala"]
  S["AnySearch.scala"] --> ES["Elasticsearch"]
```

## Trying it
```bash
./lila.sh
run
```

## Cost and gotchas
Free, AGPL-3.0. The development environment (Scala, MongoDB, Redis) is described in the wiki; the JVM is not in the list of prerequisites.

## What it is not
Not a turnkey chess server to deploy at home. The production architecture described dates from July 2022.

## Alternatives
Not documented.

## For you
Skip it as a tool, but its public PGN database is worth remembering as a data source.
