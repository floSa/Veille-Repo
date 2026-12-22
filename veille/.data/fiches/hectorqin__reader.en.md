# hectorqin/reader

> **Self-hosted library** of books, movies, series, music and audiobooks.

## The problem
Personal collections are scattered across applications, with no shared progress between devices.

## What it actually does
Serves EPUB, TXT, manga and media from folders, OPDS or OpenList.
Completes metadata via TMDB and MusicBrainz, with confirmation.
Syncs shelves, notes and progress between accounts; web and Android client.
Media files are read without being modified.

## How it is wired
```mermaid
flowchart TD
  android["android/app"] --> web["web/src"]
  web --> server["server/src/main.ts"]
  compose["docker-compose.yml"] --> docker["server/Dockerfile"]
  docker --> server
  tests["server/test"] --> server
```

## Trying it
No command in the README: prepare Docker Compose, a books folder and a data folder, then open port 5888.

## Cost and gotchas
Free, AGPL-3.0. The first registered account becomes administrator: create it before exposing the service.
README in Chinese. Image published as `hectorqin/reader-pro`.

## What it is not
No audio or video transcoding, PDF for simple viewing only, no `.cbr` or `.rar`.
No iOS or desktop client.

## Alternatives
None cited in the README.

## For you
Ignore: a leisure media library, unrelated to data or AI.
