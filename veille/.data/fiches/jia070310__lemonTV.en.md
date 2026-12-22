# jia070310/lemonTV

> **IPTV application for Android TV, driven by remote control, in Chinese.**

## The problem
General-purpose IPTV players are uncomfortable to use on a television.

## What it actually does
Plays M3U and TvBox sources, displays the program guide with fallback addresses.
Handles favorites, channel numbers and adding a source from a phone over the local network.
Decoding via Media3 and FFmpeg.

## How it is wired
```mermaid
flowchart TD
  b1["settings.gradle.kts"] --> b2["build.gradle.kts"]
  b3["libs.versions.toml"] --> a2["app/build.gradle.kts"]
  b2 --> a2
  a2 --> a1["app/src"]
  o1["iptv-fe.m3u"] --> a1
  o2["generate_icons.py"] --> a1
```

## Trying it
No command documented. Install the APK from the Releases.

## Cost and gotchas
Android 5 minimum; the default sources are third-party and their legality is not stated.
Program guide served partly over HTTP.

## What it is not
Not a guaranteed channel provider.
Development derived from an existing, unnamed project.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a television application, of no interest for data or AI.
