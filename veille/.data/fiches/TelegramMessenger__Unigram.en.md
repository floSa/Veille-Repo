# TelegramMessenger/Unigram

> Native Telegram client for Windows 10 and 11, for those who want a real desktop application.

## The problem
Use Telegram on Windows without going through a browser or a packaged web application.

## What it actually does
A Telegram client written for Windows: chats, channels, stories, folders, secret chats, polls, voice and video calls, live video streams. Handles several accounts, keyboard shortcuts, more than 30 languages. The README claims it collects no user data; Telegram's privacy policy applies.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  U["Utilisateur Windows 10/11"] --> A["Unigram"]
  A --> T["Compte Telegram"]
  A --> M["Plusieurs comptes"]
  A --> L["Packs de langues Telegram"]
  W["Windows 10 N : Media Feature Pack"] --> A
```

## Trying it
No documented command. The only instruction: on Windows 10 N, install the Media Feature Pack via `Settings > Apps and Features > Add a feature`, then restart.

## Cost and gotchas
Free. Windows only. The README does not describe the installation method. GPL-3.0 license (copyleft).

## What it is not
Neither a library nor a Telegram API: it is an application to use. It does not run on Linux or macOS.

## Alternatives
No alternative named in the README.

## For you
Ignore: it is a Windows messaging client, unrelated to data, AI or MLOps work.
