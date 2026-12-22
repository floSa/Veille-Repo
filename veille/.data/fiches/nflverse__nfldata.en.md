# nflverse/nfldata

> **NFL datasets in CSV and R analysis scripts for statistics enthusiasts.**

## The problem
Clean, analysis-ready NFL data is tedious to gather.

## What it actually does
Provides games, draft picks, trades and teams in CSV, with R scripts that produce charts and statistics. `DATASETS.md` describes the tables. A beginner tutorial is pointed out.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> DS["DATASETS.md"]
  DS --> GM["data/games.csv"]
  DS --> DP["data/draft_picks.csv"]
  PL["code/plays.R"] --> PF["code/plays-functions.R"]
  PF --> GM
  WP["code/wpchart.R"] --> GM
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. No declared license: reuse is not clearly authorised. The code relies on nflscrapR, predecessor of nflfastR.

## What it is not
It is not an API or an installable R package. Covers American football only.

## Alternatives
No comparison; the README credits nflfastR and nflscrapR.

## For you
Keep an eye on it as a practice dataset for sports modelling, subject to the license.
