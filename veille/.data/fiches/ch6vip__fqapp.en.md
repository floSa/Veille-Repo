# ch6vip/fqapp

> **An Android application for reading novels, short series and comics.**

## The problem
Reading and watching this Chinese content without an account or payment in a single application.

## What it actually does
Fetches content live from third-party interfaces, with no server of its own.
Reading, listening, video and offline download.
Remembers progress and backs up favorites and history.
A precompiled native core is used for decryption.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> P["lib/pages"]
  P --> W["lib/widgets"]
  P --> S["lib/services"]
  S --> C["prebuilt/core"]
  C --> K["native/crypto_core"]
  S --> T["native/audio_tempo"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, no account. The rights to the content are doubtful: study use according to the README, risks are yours.
Everything depends on upstream services that can change.

## What it is not
It is not a guaranteed legal source of content, and there is no published iOS version.

## Alternatives
None named in the README.

## For you
Skip, because of the legal risk on the content and an opaque precompiled core.
