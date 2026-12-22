# Notsfsssf/pixez-flutter

> **Unofficial Flutter client for pixiv, on mobile and desktop.**

## The problem
Accessing pixiv from a third-party client, including by direct connection in mainland China.

## What it actually does
Dart application with local native plugins, including an HTTP client. A dedicated interface serves the desktop. Distributed on Android, iOS and Windows (nightly).

## How it is wired
```mermaid
flowchart TD
  F["lib/fluent"] --> P["lib/page"]
  P --> C["lib/component"]
  P --> M["lib/models"]
  M --> H["plugins/rhttp"]
  P --> D["plugins/pixez_document"]
```

## Trying it
No documented command; download through app stores or the Releases.

## Cost and gotchas
Free. A pixiv account is needed in practice; the dependency on a third-party service can break the application.

## What it is not
Not an official pixiv application, nor a data collection tool.

## Alternatives
None named in the README.

## For you
Leisure use, of no data or MLOps interest.
