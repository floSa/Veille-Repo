# DGFiP/Test-Compta-Demat

> **FEC file checker** published by the French tax administration, for computerised accounting.

## The problem
An accounting entries file that does not comply with article A.47 A-1 of the French tax procedure code causes trouble during an audit.

## What it actually does
Checks compliance with the standards for accounting entry files. Distributed as Windows 32-bit and 64-bit executables, with sources in `src/` and PDF documentation in `doc/`.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart TD
  FEC["fichier FEC"] --> EXE["programme"]
  SRC["src/"] --> EXE
  EXE --> RES["contrôle de conformité"]
  DOC["doc/"] --> RES
```

## Trying it
No documented command: download the executable from the releases.

## Cost and gotchas
Free. The README announces the CeCILL 2.1 license, which GitHub does not detect; last push in 2022, check validity against current rules.

## What it is not
It is not accounting software: it checks the format, without guaranteeing that the entries are correct.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have an assignment involving FEC files: in that case its checking rules serve as the reference for validating an accounting pipeline.
