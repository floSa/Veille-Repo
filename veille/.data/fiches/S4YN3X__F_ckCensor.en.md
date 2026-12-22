# S4YN3X/F_ckCensor

> **Client modifier** for Yandex Music that replaces censored or removed tracks, in Russian.

## The problem
Tracks are bleeped or removed from the Yandex Music catalogue.

## What it actually does
Injects a script into the client and substitutes audio, titles and covers from remote lists updated every ten minutes.
Lets you drop in your own files and create uncensored playlists.
A system tray application enables the patch and keeps the history.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> A["app.go"]
  A --> R["remote.go listes"]
  A --> P["asarpatch.go"]
  P --> L["launch.go"]
  A --> T["tray.go"]
  A --> S["store.go"]
```

## Trying it
No command in the README. Installation follows a per-platform guide.

## Cost and gotchas
Yandex Plus subscription required. Modifying the client may breach the service's terms, and an update can break the patch. Rights questions about the restored tracks.

## What it is not
Not a way to listen without a subscription. No Linux or iOS version. Presented by the author as educational, at your own risk.

## Alternatives
- FckCensor by Hazzz895: replacement database and original idea.

## For you
Skip: specific to a Russian service, with a risk to your account and no professional value.
