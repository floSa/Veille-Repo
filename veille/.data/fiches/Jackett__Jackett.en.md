# Jackett/Jackett

> **A search proxy** translating media application queries to torrent trackers.

## The problem
Each application would have to write and maintain its own parser for each tracker.

## What it actually does
It receives Torznab or TorrentPotato requests, queries the trackers and parses HTML or JSON.
Indexers are coded or defined in YAML (Cardigann), with an internal cache.
FlareSolverr and OMDb can optionally be plugged in.

## How it is wired
```mermaid
flowchart TD
  CL["Sonarr / Radarr"] --> RC["ResultsController.cs"]
  RC --> IMS["IndexerManagerService.cs"]
  IMS --> BI["BaseIndexer.cs"]
  IMS --> CS["CacheService.cs"]
  BI --> CI["CardigannIndexer.cs"]
  CI --> TR["Trackers"]
```

## Trying it
```bash
git clone https://github.com/Jackett/Jackett.git
cd Jackett/src
dotnet publish Jackett.Server -f net9.0 --self-contained -r linux-x64 -c Debug
./Jackett.Server/bin/Debug/net9.0/linux-x64/jackett
```

## Cost and gotchas
Free, interface on port 9117; .NET needed. Too many requests can get you banned by the trackers.

## What it is not
Not a torrent client nor a content catalog.
The legality of searches depends on the content and the country.

## Alternatives
No alternative named in the README.

## For you
Skip it: its use is tied to torrent downloading, with no value for data or MLOps.
