# jean-voila/FeurStagram

> **Android patch** that removes the feed, Reels, Explore and ads from Instagram.

## The problem
Instagram mixes useful messaging with feeds designed to hold your attention.
The latter cannot be turned off in the official application.

## What it actually does
Morphe patches modify the official APK and filter the service's responses.
Each block is a switch, with an unlock timer, a permanent lock and discretion options.
Messages, stories, search and profiles remain accessible.

## How it is wired
```mermaid
flowchart TD
  BS["build.sh"] --> SG["settings.gradle.kts"]
  SG --> PB["patches/build.gradle.kts"]
  PB --> PS["patches/src"]
  PS --> EXT["extensions/extension"]
  TST["tests/test_response_filter.py"] --> PS
```

## Trying it
No command in the excerpt: APK ready to install from the Releases, or compile following the Build from source guide.

## Cost and gotchas
Free. Modified APK installed outside the Play Store, which may violate Instagram's terms and expose your account; the project's former account was banned.

## What it is not
Not a product affiliated with Meta. It is not a web client nor an accessibility-based blocker.
Each Instagram update may require a new version of the patch.

## Alternatives
No maintained alternative cited; DFInstagram is mentioned as abandoned.

## For you
Skip on the professional level, since it is a personal use with a risk to your account and no data value.
