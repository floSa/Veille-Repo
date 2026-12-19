# franciscoBSalgueiro/en-croissant

> Free, cross-platform chess GUI for analyzing games and preparing repertoires.

## The problem
Analyzing your games with several engines, managing large databases and reviewing your openings takes several separate tools.

## What it actually does
Imports your games from lichess.org and chess.com, analyzes with any UCI engine, manages databases of millions of games with position search, trains a repertoire with spaced repetition, installs engines and databases.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["lichess / chess.com"] --> B["En Croissant (Tauri)"]
  C["Moteurs UCI"] --> B
  B --> D["Bases de parties"]
  B --> E["Répertoire"]
```

## Trying it
```bash
git clone https://github.com/franciscoBSalgueiro/en-croissant
cd en-croissant
pnpm install
pnpm build
```
Output is in `src-tauri/target/release`.

## Cost and gotchas
Free. Building requires the Tauri prerequisites and pnpm (so Node, plus Tauri's Rust toolchain). GPL-3.0 license. 231 open issues. The README provided is short.

## What it is not
Not a chess engine: it drives them. Not an online service.

## Alternatives
No alternative named in the README.

## For you
Ignore: excellent chess software, but unrelated to data, AI or MLOps.
