# metasequoiaime/MetasequoiaImeTsf

> **Free Chinese input method for Windows 10 and 11, built on TSF.**

## The problem
Typing Chinese on Windows often goes through closed software.

## What it actually does
A TSF DLL talks to a separate server process.
The engine converts keystrokes into candidates with an n-gram model.
The ui folder draws the candidate window according to skins.
Scripts build the dictionary and the installer package.

## How it is wired
```mermaid
flowchart TD
  WIN["windows/src"] --> SRV["server/src"]
  SRV --> ENG["engine/contracts"]
  SRV --> UI["ui/src"]
  UI --> SK["skins"]
  ENG --> NG["engine/ngram"]
  SCR["scripts/build-dictionary.py"] --> LM["language-model"]
  LM --> NG
```

## Trying it
No command in the README. Install via the Releases or the official website.

## Cost and gotchas
Requires the Visual C++ 2015-2022 x64 redistributable, otherwise the server closes in a loop.
The engine and lexicons live in another repository, msime.

## What it is not
Not a cross-platform keyboard: macOS, iOS and Linux have separate projects.

## Alternatives
- weasel: another open-source Windows input method.
- PIME: another Windows reference mentioned.

## For you
Ignore, unless you need to type Chinese, as it brings nothing to data or AI work.
