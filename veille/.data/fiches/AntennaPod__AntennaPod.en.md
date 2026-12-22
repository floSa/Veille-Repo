# AntennaPod/AntennaPod

> **Free podcast manager for Android, distributed on Google Play and F-Droid.**

## The problem
Following podcasts without depending on a closed platform requires a player able to manage subscriptions and downloads.

## What it actually does
Multi-module Android application: RSS feed parsing, podcast search, downloads, background-service playback with Chromecast streaming, gpodder.net or Nextcloud synchronization, OPML import and export.

## How it is wired
```mermaid
flowchart TD
  app["app"] --> ui["ui/common"]
  ui --> bus["event"]
  net["net/download/service"] --> bus
  feed["parser/feed"] --> model["model"]
  model --> db["storage/database"]
  play["playback/service"] --> model
  sync["net/sync/service"] --> db
```

## Trying it
No command documented: install through Google Play or F-Droid, build like any Android project.

## Cost and gotchas
Free. GPL-3.0: any derived redistribution must remain open.

## What it is not
Not a podcast hosting service nor an iOS application. Not a library to integrate.

## Alternatives
No alternative named in the README.

## For you
A good application for personal use, but skip it for tech watch: nothing to reuse for a data project.
