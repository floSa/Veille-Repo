# saber-notes/saber

> Cross-platform handwritten **notes app** with encrypted sync, for students and professionals.

## The problem
Handwriting apps are often closed-source and don't say what they do with your notes.

## What it actually does
Handwriting on Android, iOS, macOS, Windows and Linux, with sync.
Inverts notes, images and PDFs in dark mode.
Highlighter without colour stacking and unlimited nested folders.
Two-password protection, official or self-hosted server.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> PAGES["lib/pages"]
  PAGES --> COMP["lib/components"]
  COMP --> DATA["lib/data"]
  COMP --> SBN["packages/sbn"]
  COMP --> ONYX["onyxsdk_pen"]
  PAT["patches F-Droid"] --> AND["android"]
```

## Trying it
No command documented: installation and build are described on the wiki.

## Cost and gotchas
Free, under GPL-3.0. Sync requires a Saber server, Nextcloud or your own. Some translations are machine-made pending better ones.

## What it is not
It is not a documented handwriting recognition tool, nor a collaborative text editor.

## Alternatives
No alternative named in the README.

## For you
Skip for data work: a personal note-taking tool, with no documented API or export for processing.
