# UnigramDev/Unigram

> **Telegram client for Windows**, for users who want a native app.

## The problem
Having a Telegram client on Windows that is integrated with the system, with calls and media.

## What it actually does
XAML interface built on TDLib, media rendering and calls in C++, 28 built-in languages, keyboard shortcuts and beta versions as `.msixbundle`.

## How it is wired
```mermaid
flowchart TD
  views["Telegram/Views"] --> vm["ViewModels"]
  vm --> svc["Services"]
  svc --> td["Libraries/tdjson"]
  views --> nat["Telegram.Native"]
  svc --> calls["Telegram.Native.Calls"]
  views --> msix["Telegram.Msix"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, a Telegram account is required. Windows 10 N requires the Media Feature Pack.

## What it is not
Not a library for bots nor for automating Telegram. Data collection follows Telegram's policy.

## Alternatives
None named in the README.

## For you
Skip: desktop messaging, with no direct technical interest for data.
