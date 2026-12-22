# Predidit/Kazumi

> **Cross-platform anime player** in Flutter, which looks for video sources using XPath rules.

## The problem
Watching series scattered across several sites means navigating between pages and ads.

## What it actually does
Search and playback through customizable rules based on XPath selectors.
Scrolling comments, Anime4K super-resolution, downloading, DLNA and watch-together.
Metadata drawn from the Bangumi API.

## How it is wired
```mermaid
flowchart TD
  UI["lib/pages"] --> C["Controllers"]
  C --> M["lib/modules"]
  C --> N["lib/request"]
  N --> P["lib/plugins"]
  UI --> B["lib/bbcode"]
```

## Trying it
```bash
[yay/paru] -S kazumi # 从源码构建
[yay/paru] -S kazumi-bin # 二进制包
```

## Cost and gotchas
Super-resolution needs a good GPU and caching consumes memory. Videos come from third-party sources, with their ads and rights to be checked.

## What it is not
Not a licensed streaming service. The README requires deleting data and cache within 24 hours unless authorized. Linux is experimental.

## Alternatives
None named in the README.

## For you
Skip: a leisure player with uncertain legal status, with nothing to offer data work.
