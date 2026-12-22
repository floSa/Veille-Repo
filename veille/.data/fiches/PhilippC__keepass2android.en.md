# PhilippC/keepass2android

> **Android password manager** compatible with KeePass 2.x, with vault synchronisation.

## The problem
A KeePass vault created on a PC remains unusable on the phone, or must be copied by hand.

## What it actually does
Stores passwords and sensitive data in a file protected by a strong key, compatible with KeePass 2.x and KeePassXC. Synchronises through the built-in cloud options or third-party applications. An "Offline" variant exists and plugins extend the application.

## How it is wired
```mermaid
flowchart TD
  APP["src/keepass2android-app"] --> BL["src/Kp2aBusinessLogic"]
  BL --> LIB["src/KeePassLib2Android"]
  BL --> JFS["src/JavaFileStorageBindings"]
  JFS --> JAVA["src/java stockage cloud"]
  SLN["src/KeePass.sln"] --> APP
  MK["Makefile"] --> SLN
```

## Trying it
No documented command: install from Google Play, beta versions through the testing channel.

## Cost and gotchas
Free, optional donations. Without the master key, the vault is lost. More than 1,000 open issues.

## What it is not
It is not a hosted service: you manage the file and its synchronisation yourself. No warranty, use at your own risk.

## Alternatives
None named as a replacement; KeePassXC is cited as compatible on PC.

## For you
Relevant if you already use KeePass: it is personal secrets hygiene, not a project tool.
