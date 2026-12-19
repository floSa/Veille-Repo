# arduino/arduino-ide

> Arduino 2.x development environment, to program and upload to Arduino boards.

## The problem
Writing, compiling and uploading code to Arduino boards requires a suitable editor.

## What it actually does
A complete rewrite of the 1.x IDE, based on the Theia framework and Electron. Compilation and upload are delegated to an instance of `arduino-cli` in daemon mode. The interface follows that of version 1.x to ease migration.

## How it is wired
```mermaid
flowchart LR
  U["Développeur"] --> I["Arduino IDE 2.x"]
  I --> T["Theia + Electron"]
  I --> C["arduino-cli en démon"]
  C --> K["Compilation"]
  C --> V["Téléversement vers la carte"]
```

## Trying it
No command: download the release from the download page of the Arduino site.

## Cost and gotchas
Free. AGPL-3.0 license. 650 open issues. Download from the Arduino site and not from GitHub.

## What it is not
No code shared with the 1.x IDE. Not an embedded machine learning tool: it is an editor and an upload toolchain.

## Alternatives
No alternative named in the README (the old 1.x IDE has its own repository).

## For you
Ignore: only useful for programming Arduino boards, no direct link with data / AI / MLOps work.
