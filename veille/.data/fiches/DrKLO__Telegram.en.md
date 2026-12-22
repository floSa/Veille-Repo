# DrKLO/Telegram

> Source **code** of the Telegram Android client, same content as the official repository.

## The problem
Building a compatible client without the reference code takes a very long time.

## What it actually does
Messaging client with the MTProto protocol, group calls via WebRTC and a built-in wallet.
Native C++ code handles networking, media and the wallet engine.
The README repeats that of the TelegramMessenger repository.

## How it is wired
```mermaid
flowchart TD
  L["LaunchActivity.java"] --> M["MessagesController.java"]
  M --> P["TLRPC.java"]
  G["GroupCallMessagesController"] --> P
  G --> V["VoIPService.java"]
  W["WalletEngineBridge.cpp"] --> E["wallet_engine.cpp"]
```

## Trying it
```bash
git clone --recursive --shallow-submodules https://github.com/DrKLO/Telegram.git Telegram
git submodule init && git submodule update --init --recursive --depth=1
```

## Cost and gotchas
`api_id`, signing key and Firebase to be created. Android Studio 2025.1.4, NDK and SDK 36.

## What it is not
Not the server, and not a client you can customise without publishing your code.
Duplicate of TelegramMessenger/Telegram-Android.

## Alternatives
None named in the README.

## For you
Only one of the two repositories is worth following, and neither serves a data project.
