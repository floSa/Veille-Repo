# OpenEPaperLink/OpenEPaperLink

> Alternative **firmware** for reusing e-paper electronic shelf labels, for tinkerers.

## The problem
Salvaged e-paper labels depend on a proprietary system.

## What it actually does
An ESP32-based access point with a web interface sends content to the labels over radio. The labels poll the access point about every 40 seconds and receive the data in verified blocks.

## How it is wired
```mermaid
flowchart TD
  WEB["ESP32_AP-Flasher/data"] --> AP["ESP32_AP-Flasher/src"]
  AP --> PR["oepl-proto.h"]
  TAG["ARM_Tag_FW TLSR"] --> PR
  PR --> RA["oepl-radio-v2.h"]
  TF["Tag_Flasher"] --> BIN["binaries/Tag"]
  TAG --> BIN
```

## Trying it
```bash
make clean
```
The only command cited; the installation procedure is in the Wiki.

## Cost and gotchas
Hardware to buy (labels, ESP32, programmer). Fragile boards, and the README is largely outdated according to its authors.

## What it is not
Not a turnkey or guaranteed product. Only works with supported labels.

## Alternatives
not documented

## For you
Watch for a very low-power home-made metrics display; otherwise of no MLOps interest.
