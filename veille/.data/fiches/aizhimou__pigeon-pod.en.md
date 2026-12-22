# aizhimou/pigeon-pod

> **Self-hosted server** that turns YouTube or Bilibili channels into podcast RSS feeds.

## The problem
Listening to videos like podcasts means staying on the platform or downloading by hand.
Podcast apps only read RSS feeds.

## What it actually does
You subscribe to channels or playlists, the server downloads audio or video with yt-dlp and publishes a protected RSS feed.
It offers keyword and duration filters, retention, history backfill, multiple accounts and failure alerts.
Storage is local or S3-compatible.

## How it is wired
```mermaid
flowchart TD
  DC["docker-compose.yml"] --> DF["Dockerfile"]
  DF --> BE["backend/src Spring Boot"]
  DF --> FE["frontend/src/App.jsx"]
  FE --> BE
  BE --> DB["SQLite"]
  BE --> YT["yt-dlp"]
```

## Trying it
```bash
docker compose up -d
```
Then open `http://localhost:8834`.

## Cost and gotchas
You need a YouTube Data API v3 key, subject to quota, and disk space. Change the default password `root` / `Root@123` and never expose an instance without authentication. Without Docker, Java 17 and yt-dlp are required.

## What it is not
Not a full podcast player. Changing storage mode does not migrate the files.
Downloading depends on yt-dlp and sometimes on cookies or a proxy.

## Alternatives
None cited in the README.

## For you
Watch if you follow technical talks as audio, with no direct link to data or MLOps.
