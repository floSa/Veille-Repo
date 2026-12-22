# TGX-Android/Telegram-X

> Alternative and official **Telegram Android client**, built on the TDLib library.

## The problem
Wanting a different Telegram client, with verifiable code and reproducible APKs.

## What it actually does
Provides the full application code: chats, media, calls, notifications, accounts and themes, on top of TDLib and MTProto. Documents how to reproduce the public builds on Ubuntu and how to verify an APK by SHA-256 fingerprint.

## How it is wired
```mermaid
flowchart TD
  ACT["BaseActivity.java"] --> CHAT["MessagesController.java"]
  CHAT --> SEND["SendHelper.java"]
  SEND --> TD["Tdlib.java"]
  ACC["TdlibManager.java"] --> TD
  TD --> TG["Service Telegram"]
  PUSH["Notifications push"] --> ACT
```

## Trying it
```bash
git clone --recursive https://github.com/TGX-Android/Telegram-X tgx
./gradlew assembleLatestDebug
```

## Cost and gotchas
Free. JDK, 8 GB of RAM and more than 7 GB of disk. Publishing requires Telegram API credentials and a Firebase configuration.

## What it is not
It is not a bot library nor a self-hosted client: everything goes through Telegram's servers.

## Alternatives
None named in the README.

## For you
A consumer mobile app, with no reuse for data; for a Telegram bot, it is not the right entry point.
