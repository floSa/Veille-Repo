# Helium314/HeliBoard

> **A free, offline Android keyboard**, customizable, for those who want to protect their privacy.

## The problem
Proprietary keyboards ask for network access and see everything you type.

## What it actually does
Works without internet permission, based on AOSP and OpenBoard.
Dictionaries, multilingual typing, customizable themes and layouts.
Clipboard history, one-handed mode, split keyboard.
Settings backup and restore.

## How it is wired
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> APP["app/build.gradle.kts"]
  APP --> SRC["app/src"]
  EMO["tools/make-emoji-keys"] --> SRC
  DIA["tools/diacritics.py"] --> SRC
  REL["tools/release.py"] --> APP
```

## Trying it
No documented commands in the README.

## Cost and gotchas
Free (GPL-3.0). Glide typing requires a proprietary library that you add yourself.

## What it is not
It is not an AI keyboard or one with cloud sync.
LLM-written issues are rejected.

## Alternatives
- OpenBoard: the project it derives from.
- FlorisBoard: another keyboard cited.

## For you
Skip it for work: a good personal privacy choice, with nothing for data.
