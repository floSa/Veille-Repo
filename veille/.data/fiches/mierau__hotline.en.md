# mierau/hotline

> **Modern macOS client for the communities of the 1997 Hotline protocol.**

## The problem
The Hotline servers still active can only be joined with old Mac software.

## What it actually does
Lists trackers, connects to several servers, handles chat, private messages and news.
Browses, downloads and uploads files.
iOS only has part of the features.

## How it is wired
```mermaid
flowchart TD
  mac["MacApp.swift"] --> state["Hotline/State"]
  mac --> macv["Hotline/macOS"]
  macv --> state
  state --> models["Hotline/Models"]
  state --> lib["Hotline/Library"]
  tests["HotlineTests"] --> state
```

## Trying it
No documented command: download the latest published release.

## Cost and gotchas
Free, macOS Sequoia 15.7 minimum, with a policy of supporting two major versions.

## What it is not
It is not a server. The iPadOS and visionOS versions are still under construction, and file management is missing.

## Alternatives
- jhalter/mobius: server software, a complement for hosting your own.

## For you
Ignore, since it is a nostalgia project with no data or AI use.
