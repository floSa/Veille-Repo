# CYQawa/YunX

> **Android app** that downloads from links to Chinese cloud drives and video services.

## The problem
Chinese sharing services force you to use their apps to download.

## What it actually does
Recognizes Quark, Baidu, Xunlei, 115 and other links, and extracts their code.
Also parses Douyin, Bilibili or Pixiv videos.
Downloads in segments with resume, up to 32 in parallel.
Encrypted backup of cookies and tokens.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  AB --> SRC["app/src"]
  LIB["gopeed-classes.jar"] --> SRC
  PATCH["patch-gopeed-classes.py"] --> LIB
```

## Trying it
```bash
git clone https://github.com/CYQawa/YunX.git
```
Then build with Android Studio.

## Cost and gotchas
Free (AGPL-3.0). Requires logging in to your accounts; the README advises against Baidu, which may restrict the account.

## What it is not
It is not an official service of these platforms.
The README limits use to study, with no commercial use.

## Alternatives
- YunX-Desktop: official PC version, maintained by a collaborator.

## For you
Skip: it targets Chinese platforms, with a risk to your accounts and no professional value.
