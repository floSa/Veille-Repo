# InfinityLoop1308/PipePipe

> **An Android media player** derived from NewPipe, for watching YouTube and BiliBili.

## The problem
The official app imposes ads, embedded sponsors and little control over the feed.
NewPipe does not offer all of these features.

## What it actually does
Integrates SponsorBlock and Return YouTube Dislike, with filters by keywords or channels.
Handles AV1 and VP9, background playback, overlay chat and playlist downloads.
A login cookie can be configured for specific uses.
An independent fork: it no longer follows NewPipe's changes.

## How it is wired
Simplified diagram based on the card: the diagram provided stays at the level of features.
```mermaid
flowchart TD
  user["Utilisateur"] --> app["PipePipeClient"]
  app --> ext["PipePipeExtractor"]
  ext --> yt["YouTube"]
  ext --> bili["BiliBili"]
  app --> sb["SponsorBlock"]
  app --> ryd["Return YouTube Dislike"]
```

## Trying it
No documented commands in the README.

## Cost and gotchas
Free, under GPL-3.0. Cookie login exposes your account, and extraction may break when the services change.

## What it is not
It is neither NewPipe nor an official client.
Using it may violate the platforms' terms.

## Alternatives
- NewPipe: the original project, if you prefer its philosophy.
- Tubular: a fork that follows the latest NewPipe version.

## For you
Skip it: an Android leisure app, unrelated to data or AI.
