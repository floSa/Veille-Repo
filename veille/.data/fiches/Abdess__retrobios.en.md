# Abdess/retrobios

> **A collection of BIOS and firmware files for emulation platforms, with installer and verification.**

## The problem
Emulators require specific BIOS files, hard to gather and verify.

## What it actually does
Python scripts link files to emulators by reading their source code.
Builds per-platform packs with hashes and gap analysis.
An installer detects the configuration and downloads the missing files.

## How it is wired
```mermaid
flowchart TD
  SCR["scripts/scraper"] --> EMU["emulators"]
  EMU --> RES["scripts/resolve"]
  BIOS["bios"] --> RES
  RES --> PCK["scripts/packs"]
  PCK --> INST["install.py"]
  SITE["scripts/sitegen"] --> WEB["website"]
```

## Trying it
```bash
git clone --depth 1 https://github.com/Abdess/retrobios.git
python scripts/verify.py --all
python scripts/generate_pack.py --platform retroarch --output-dir dist/
```

## Cost and gotchas
A clone of over 7.7 GB; Python 3.9 and `pyyaml`. Licence to check.
The README does not document the right to redistribute these BIOS files, and offers a `curl | sh` to review before use.

## What it is not
Not an emulator, and the collection is not complete.
Hashes do not prove the provenance of the dumps.

## Alternatives
No alternative named in the README.

## For you
Skip it: copyright risk on the files; only the hash verification chain may inspire a dataset check.
