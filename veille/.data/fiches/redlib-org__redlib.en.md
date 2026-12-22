# redlib-org/redlib

> Private web front end to read Reddit without JavaScript, ads or tracking, self-hosted.

## The problem
Reading Reddit exposes your IP address, device and history to the service. The official site is also heavy and full of ads.

## What it actually does
A Rust server queries Reddit with an OAuth token imitating the Android client, then renders HTML pages. All requests, media included, go through the server. Reading is that of a logged-out visitor. Settings via environment variables, optional RSS.

## How it is wired
```mermaid
flowchart TD
  M["src/main.rs"] --> S["src/server.rs"]
  S --> SR["src/subreddit.rs"]
  S --> P["src/post.rs"]
  SR --> C["src/client.rs"]
  P --> C
  C --> O["src/oauth.rs"]
  P --> T["templates/post.html"]
```

## Trying it
```bash
docker pull quay.io/redlib/redlib:latest
docker run -d --name redlib -p 8080:8080 quay.io/redlib/redlib:latest
```

## Cost and gotchas
Free, you host it. Imitating the official client to avoid limits may break as soon as Reddit changes its rules.

## What it is not
It is neither a client for posting nor a data collection API. The AGPL license requires sharing modifications of an exposed service.

## Alternatives
- Teddit: closer to Reddit's old design.

## For you
Skip it: private reading comfort, fragile against Reddit, and not a data source you can cleanly exploit.
