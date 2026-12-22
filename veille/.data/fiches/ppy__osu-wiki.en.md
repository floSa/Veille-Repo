# ppy/osu-wiki

> Sources of the wiki for the rhythm game osu!, written and maintained for its players and creators.

## The problem
Rules, game modes, creation guides and news must stay up to date and accessible in one place.

## What it actually does
Hosts articles on beatmaps, gameplay, the client, the community and help.
Also contains news, contests and release notes.
The content is published on the wiki site; the rendering code was not examined.

## How it is wired
Simplified diagram based on the repository structure.
```mermaid
flowchart TD
  BM["wiki/Beatmap"] --> SITE["osu! Wiki Site"]
  GP["wiki/Gameplay"] --> SITE
  CL["wiki/Client"] --> SITE
  GU["wiki/Guides"] --> SITE
  NEWS["news"] --> SITE
  LECT["Lecteur"] --> SITE
```

## Trying it
No documented command.

## Cost and gotchas
Nothing to install to read. Check the license before reusing text or images.

## What it is not
It is neither the game nor its code, and it is not a prepared dataset.

## Alternatives
No alternative named in the README.

## For you
Skip it: a game's documentation, worth noting only if you are after a multilingual Markdown corpus, license permitting.
