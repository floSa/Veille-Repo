# Livinglist/Hacki

> **Hacker News client** in Flutter, for reading and commenting from a phone or tablet.

## The problem
The Hacker News site is not very comfortable on mobile: context lost in threads and replies easy to miss.

## What it actually does
Account login, favourites, global and in-thread search.
Jumping up to parent comments, notification of new comments and replies, offline mode.
Voting, replying, filtering, polls, dark theme; widgets and synchronisation on iOS only.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> R["config/router.dart"]
  R --> S["lib/screens"]
  S --> B["stories_bloc.dart"]
  B --> REP["hacker_news_repository.dart"]
  S --> C["lib/cubits"]
  C --> DB["sembast_repository.dart"]
  REP --> D["cache_interceptor.dart"]
  W["StoryWidget.swift"] --> REP
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; a Hacker News account is only needed to vote and reply. Several features are reserved for iOS.

## What it is not
Not a multi-source aggregator nor an automated monitoring tool: a reader for a single site.

## Alternatives
No alternative repository named in the README.

## For you
Reading comfort for your tech watch on mobile if you follow Hacker News, but nothing to integrate into a data project.
