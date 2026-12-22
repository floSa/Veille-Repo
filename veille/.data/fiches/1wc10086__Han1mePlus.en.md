# 1wc10086/Han1mePlus

> **An unofficial Flutter client** for the adult video site Hanime1.

## The problem
The site is browsed in a web browser, with no native app offering downloads or sync.

## What it actually does
A Material 3 app for Android, iOS, Windows, macOS and Linux. The pages call a data repository that queries the site through a Cloudflare session and a native HTTP client, with local downloads and WebDAV sync.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> RT["app_router.dart"]
  RT --> VP["video_page.dart"]
  VP --> REPO["han1me_repository.dart"]
  REPO --> API["han1me_api.dart"]
  API --> CF["cloudflare_session.dart"]
  REPO --> DL["download_repository.dart"]
  DL --> WD["webdav_sync_service.dart"]
```

## Trying it
No command documented: download the latest version from the releases.

## Cost and gotchas
Free. Adults only; compliance with the site's terms and the law is the user's responsibility. No guarantee of continuity. Whether an account is needed is not detailed in the README.

## What it is not
It is not an official app. Any change to the site may make it unusable, and a single author maintains it.

## Alternatives
None compared; the README cites Han1meViewer as a source of inspiration.

## For you
Skip it: a client for an adult service, with no professional interest in data or AI.
