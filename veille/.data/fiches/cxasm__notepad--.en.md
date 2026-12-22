# cxasm/notepad--

> **Lightweight cross-platform Qt text editor**, aimed notably at Chinese Linux systems and macOS.

## The problem
Notepad++-style editors do not run natively on Linux and macOS.

## What it actually does
A Qt editor whose core rests on `src/qscint` (Scintilla), with file comparison and encoding handling.
Themes and qss sheets define the appearance.
CMake and scripts produce the deb and Windows packages.

## How it is wired
```mermaid
flowchart TD
  CMP["src/CmpareMode.cpp"] --> QS["src/qscint"]
  ENC["src/Encode.cpp"] --> QS
  PLG["src/plugin"] --> CMP
  CMK["CMakeLists.txt"] --> QS
  NSI["installer.nsi"] --> CMK
  QSS["src/qss"] --> CMP
```

## Trying it
No command documented in the README, which points to the downloads on Gitee.

## Cost and gotchas
Free. The GitHub repository is a copy of the Gitee repository and may lag behind.
Documentation in Chinese.

## What it is not
It is not an IDE.
The README mixes the product with a polemic against a competing program, which teaches nothing about the tool.

## Alternatives
The README cites vscode, notepad3 and sublime without an associated repository.

## For you
Skip: VS Code already covers editing and comparison in a data environment.
