# JeoJay127/RapidEFI-Tool

> **A graphical generator** of OpenCore configurations to install macOS on a standard PC.

## The problem
Configuring `config.plist` and the SSDTs by hand is long and error-prone.

## What it actually does
It reads the hardware, suggests drivers, boot parameters and SSDTs, then exports an EFI folder.
An already generated EFI can be reworked via `configModel`.
Works offline; the Flutter interface is in Chinese.

## How it is wired
```mermaid
flowchart TD
  M["main.dart"] --> A["application/app.dart"]
  A --> P["pages"]
  P --> U["utils"]
  P --> W["widgets"]
  T["test"] --> U
```

## Trying it
No documented commands: download the version for your system, run the automatic configuration and test on a spare USB stick.

## Cost and gotchas
A bad EFI can prevent booting: back up first.
Installing macOS on non-Apple hardware falls under Apple's license.

## What it is not
It is not a magic button: the result is a base to debug.
Recent Intel laptop processors have an unsupported iGPU.

## Alternatives
None named in the README; it relies on OpenCore and the Dortania guide.

## For you
Skip it: system tinkering, with nothing for data or AI work.
