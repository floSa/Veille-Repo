# thsnkhn/harbor

> Native, local macOS **download manager** for HTTP, media and torrents.

## The problem
Download managers on Mac often require an account, a subscription or a web interface.
Links, media and torrents require separate tools.

## What it actually does
SwiftUI application: direct downloads, public media with a choice of format, magnets and `.torrent` files.
It handles a persistent queue, rate limits, watched folders, Quick Look and Sparkle updates.
A `harbor://` scheme lets you pass it a URL.

## How it is wired
```mermaid
flowchart TD
  APP["HarborApp.swift"] --> C["DownloadCenter"]
  EXT["Extension Safari"] --> H["URL handoff"]
  H --> ADD["Ajout"]
  ADD --> C
  C --> D["Téléchargement direct"]
  C --> M["Médias"]
  C --> T["Torrents"]
```

## Trying it
```sh
brew tap thsnkhn/harbor
brew install --cask harbor
open 'harbor://download?url=https%3A%2F%2Fexample.com%2Ffile.zip'
```

## Cost and gotchas
macOS only, free, GPL-3.0.
Torrents expose your address to peers; respect content rights.

## What it is not
It is not a cloud service nor a cross-platform tool.
It is not an automated data ingestion tool.

## Alternatives
No alternative named in the README.

## For you
Skip it: personal convenience on Mac, adding nothing to pipelines.
