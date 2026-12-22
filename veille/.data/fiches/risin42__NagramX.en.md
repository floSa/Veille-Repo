# risin42/NagramX

> **Modified Telegram client for Android**, archived, kept for reference or for a fork.

## The problem
The official client does not offer the settings some users expect.

## What it actually does
Derived Telegram client, whose code is in TMessagesProj with a native layer.
The README does not detail its own features.
Past versions remain on GitHub Releases and Telegram.

## How it is wired
```mermaid
flowchart TD
  B1["build.gradle"] --> A1["TMessagesProj/build.gradle"]
  B2["buildSrc"] --> A1
  A1 --> A2["TMessagesProj/src"]
  A1 --> A3["TMessagesProj/jni"]
  A2 --> A3
  T2["upload.py"] --> A1
```

## Trying it
```bash
git clone --recursive --shallow-submodules https://github.com/risin42/NagramX.git NagramX
git submodule update --init --recursive --depth=1
```

## Cost and gotchas
Telegram API credentials, signing key and Firebase and Maps files must be supplied to compile.

## What it is not
No longer maintained: no fixes and no support.
Not an official Telegram client.

## Alternatives
No recommended alternative; the README cites Nekogram and AyuGram in its acknowledgements.

## For you
Skip it: an archived project, hence without security fixes, and with no data use.
