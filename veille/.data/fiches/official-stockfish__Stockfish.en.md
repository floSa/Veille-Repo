# official-stockfish/Stockfish

> **Free UCI chess engine** that analyses positions, for players and developers.

## The problem
Analysing games accurately requires a powerful, open engine.

## What it actually does
Receives positions and commands through the UCI protocol and returns analysis and best move.
Multi-threaded search with a transposition table and optional Syzygy endgame tables.
Evaluates positions with an NNUE neural network.

## How it is wired
```mermaid
flowchart TD
  CL["Client UCI"] --> UCI["uci.cpp"]
  UCI --> ENG["engine.cpp"]
  ENG --> TH["thread.cpp"]
  TH --> SR["search.cpp"]
  SR --> MG["movegen.cpp"]
  SR --> EV["evaluate.cpp"]
  EV --> NN["nnue/network.cpp"]
```

## Trying it
```bash
cd src
make -j profile-build
```

## Cost and gotchas
Free, GPL v3: any redistribution must provide the sources. The `.nnue` network is embedded in the distributed binaries.

## What it is not
No graphical interface: you need a separate one.
Not a library to integrate without licence consequences.

## Alternatives
No alternative named in the README.

## For you
Skip unless you are interested in chess, but NNUE remains a fine example of CPU inference to study.
