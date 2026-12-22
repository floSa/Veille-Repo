# aonez/Keka

> **File archiver for macOS; this repository serves issues, translations and wiki.**

## The problem
Compressing and encrypting files in various formats on macOS requires a dedicated tool.

## What it actually does
The application compresses into many formats and encrypts archives.
The repository does not contain its code: translations, compression binaries and wiki.
A `convert` script transforms the translation files.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> TM["Translations-macOS"]
  TM --> CONV["convert"]
  CONV --> TST["test_convert.py"]
  TM --> TI["Translations-iOS"]
  RD --> BIN["Bin lzip, unar"]
```

## Trying it
No command documented in the README: download from keka.io.

## Cost and gotchas
No license declared in the catalogue; macOS only.

## What it is not
Not an open source project to modify: the archiver's code is not published here.

## Alternatives
No alternative named in the README.

## For you
Skip: a desktop utility whose repository brings nothing to data work.
