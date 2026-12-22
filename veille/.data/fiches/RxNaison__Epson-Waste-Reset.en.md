# RxNaison/Epson-Waste-Reset

> **C++ utility** that resets the ink pad counter of Epson printers.

## The problem
When the waste ink counter fills up, the printer stops, and reset keys are paid or dubious.

## What it actually does
Detects the printer over USB or network, reads the counters, asks for confirmation, writes to EEPROM then reads back to verify.
Database of about 1450 models, `--dry-run` mode, `--json` output and a C API.

## How it is wired
```mermaid
flowchart TD
  MN["cli/main.cpp"] --> RS["cli/reset.cpp"]
  RS --> SE["src/session.cpp"]
  SE --> DB["database.json"]
  SE --> D4["d4session.cpp"]
  D4 --> EX["executor.cpp"]
  EX --> US["usb_libusb.cpp"]
  EX --> SN["snmp.cpp"]
```

## Trying it
```bash
cmake -B build
cmake --build build --config Release
ewr --status
```

## Cost and gotchas
Free; `sudo` required on Linux and macOS. A bad write can upset the printer, and the physical pad stays saturated with ink.

## What it is not
Not an ink refill nor a replacement for a chipped maintenance box.
`--force-yes` bypasses the safeguards: avoid it.

## Alternatives
- reinkpy: source project of the database, covers the same protocol.
- reink: original work for the old Stylus models.

## For you
Skip: a useful hardware fix if your Epson locks up, but unrelated to data or AI.
