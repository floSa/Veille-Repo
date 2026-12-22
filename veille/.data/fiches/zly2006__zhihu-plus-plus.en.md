# zly2006/zhihu-plus-plus

> **Ad-free Zhihu client** for Android and desktop, with local content filtering.

## The problem
The official app imposes ads, paid content and a recommendation algorithm you do not control.

## What it actually does
Recommendation run locally, blocking by keywords, users and topics.
The Full version ships ONNX for on-device semantic filtering with embeddings.
Shared code in Kotlin Multiplatform, request signing in Rust, export to PDF and Markdown.

## How it is wired
```mermaid
flowchart TD
  APP["app/ Android"] --> SH["shared/src"]
  DESK["desktopApp/"] --> SH
  SH --> DB["shared-local-db"]
  SH --> EMB["sentence_embeddings"]
  SH --> ZSE["rs-zse-sign"]
  EMB --> TOK["rs-hf-tokenizer"]
```

## Trying it
No command documented; APKs, an MSI, an AppImage and a macOS version are offered.

## Cost and gotchas
Zhihu account required. Telemetry (IP, hashed identifier) can be disabled.
It imitates the official API and relies on data collection: risk of being blocked or breaching the terms.

## What it is not
Not an official client; the desktop version is experimental.

## Alternatives
Hydrogen and Zhihu--, third-party clients cited by the README.

## For you
Only the on-device embedding filtering is worth a look; the targeted service probably does not concern you.
