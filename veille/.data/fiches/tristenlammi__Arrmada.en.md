# tristenlammi/Arrmada

> **Unified media server** replacing the *arr stack for self-hosting individuals.

## The problem
Managing films, series, books and requests with half a dozen applications multiplies databases and settings.

## What it actually does
A Go application with a web interface searches, downloads, imports and renames media, handles requests, subtitles and video conversion, and connects to Plex or Jellyfin. qBittorrent is bundled. The version is v0.x.

## How it is wired
```mermaid
flowchart TD
  web["web/src"] --> api["internal/httpapi"]
  api --> auto["internal/automation"]
  api --> store["internal/store"]
  auto --> conv["internal/convert"]
  auto --> subs["internal/subtitles"]
  docker["docker/entrypoint.sh"] --> api
```

## Trying it
```sh
curl -fsSL https://raw.githubusercontent.com/tristenlammi/Arrmada/main/install.sh | sh
```

## Cost and gotchas
Linux server, Docker Compose and a free TMDB key. The code is mostly written by AI and reviewed without a human security audit; read the script before piping it to `sh`.

## What it is not
It is neither a video player nor a content source: indexers and a Usenet subscription are still yours to provide, and the legality of downloads is the user's responsibility.

## Alternatives
No repository named; the README cites Radarr, Sonarr and Overseerr as the models being replaced.

## For you
Skip: a self-hosted hobby with no professional interest, apart from the idea of tested architecture rules.
