# manga-download/hakuneko

> A **desktop application** for downloading manga and anime from websites to read offline.

## The problem
Reading without a connection means fetching chapters one by one from very different sites.

## What it actually does
An application shell loads a web interface that contains one connector per site. The application downloads chapters and videos, with a portable version on Windows and installers per system. The project is meant for on-demand consumption, not mass scraping.

## How it is wired
```mermaid
flowchart TD
  CLA["CommandlineArgumentExtractor.js"] --> APJ["src/app/App.js"]
  CAC["CacheDirectoryManager.js"] --> APJ
  APJ --> IDX["src/web/index.html"]
  IDX --> CON["connecteurs de sites"]
  BAP["build-app.js"] --> RED["redist/"]
  TES["Connectors.e2e.js"] --> CON
```

## Trying it
No documented command: download the installer or archive from the releases.

## Cost and gotchas
Free. Connectors break when a site changes. The legality of downloading depends on the source sites and your local law.

## What it is not
It is not a content library nor a service authorised by publishers. Neither an API nor bulk use is provided for.

## Alternatives
None named in the README.

## For you
A leisure tool unrelated to data or AI, with a copyright risk.
