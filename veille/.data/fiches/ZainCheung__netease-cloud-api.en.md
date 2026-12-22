# ZainCheung/netease-cloud-api

> **PHP API** that automates login, check-in and plays on NetEase Cloud Music.

## The problem
Levelling up on NetEase Cloud Music requires listening to hundreds of tracks a day. Doing it by hand is tedious.

## What it actually does
Calls the service's official interfaces to log in, check in, read the profile, report up to 300 daily plays and inflate a track's counter. Everything fits in `index.php`.

## How it is wired
Simplified diagram based on the diagram provided.
```mermaid
flowchart TD
  G["glitch.json"] --> I["index.php"]
  H["help.html"] --> I
  R["README.md"] --> I
  I --> N["NetEase Cloud Music"]
  L["LICENSE"] --> I
```

## Trying it
No documented command. The README points to external deployment and API documentation pages.

## Cost and gotchas
You have to entrust your NetEase credentials to the server hosting the script. PHP is required. Artificial plays may breach the terms of the service.

## What it is not
Not a music client nor a maintained project: last push in February 2023. The author reserves it for learning and excludes commercial use.

## Alternatives
- Binaryify/NeteaseCloudMusicApi: cited source of inspiration.
- ZainCheung/netease-cloud: automated Python script by the same author, recommended as a complement.

## For you
Skip it: a counter-inflating script, old and of no interest for data or MLOps work.
