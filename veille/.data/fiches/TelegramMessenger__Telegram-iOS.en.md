# TelegramMessenger/Telegram-iOS

> **Source code** of Telegram's iOS client, with its build guide.

## The problem
Building a Telegram client or verifying the distributed one requires having its code.

## What it actually does
Compiles the Postbox, TelegramCore and TelegramUI modules into an application with Bazel.
Includes Siri extensions, widgets and Watch.
A Python script generates the Xcode project or the IPA.

## How it is wired
```mermaid
flowchart TD
  MK["build-system/Make/Make.py"] --> TG["Telegram/Telegram-iOS"]
  PB["Postbox"] --> CORE["TelegramCore"]
  CORE --> UI["TelegramUI"]
  UI --> TG
  TP["third-party"] --> CORE
  TG --> EXT["Siri, Widget, Watch"]
```

## Trying it
```bash
git clone --recursive -j8 https://github.com/TelegramMessenger/Telegram-iOS.git
openssl rand -hex 8
```
Then `python3 build-system/Make/Make.py ... generateProject`.

## Cost and gotchas
macOS, Xcode at the exact version in versions.json, your own api_id.
Apple signing required outside the simulator.

## What it is not
Not the Telegram server. Name and logo forbidden for your application; no license declared here.

## Alternatives
None named in the README.

## For you
Skip: a large mobile Swift codebase, off topic for a data profile.
