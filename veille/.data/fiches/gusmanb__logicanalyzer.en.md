# gusmanb/logicanalyzer

> Inexpensive **logic analyzer** based on a Raspberry Pi Pico, with desktop software.

## The problem
Commercial logic analyzers are expensive for debugging hobbyist digital signals.

## What it actually does
The firmware on Pico or Pico 2 samples 24 channels, chainable up to 120.
The software displays captures, with burst mode and Wi-Fi connection on Pico W.
The sigrok protocol decoders are supported.
The board and enclosure files are provided.

## How it is wired
```mermaid
flowchart TD
  PCB["Electronics PCB"] --> FW["Firmware Pico"]
  PCB --> FW2["Firmware Pico2"]
  BOI["Enclosure"] --> PCB
  FW --> APP["Software/LogicAnalyzer"]
  FW2 --> APP
  DEC["Software/decoders sigrok"] --> APP
```

## Trying it
No documented installation command: download the compiled files from the published releases.

## Cost and gotchas
You must manufacture or order the board and have a Pico. Direct orders are not always accepted. The author acknowledges somewhat outdated documentation and long pauses.

## What it is not
It is not an oscilloscope: only logic levels are read. It is not a product with guaranteed support.

## Alternatives
No alternative named in the README.

## For you
Skip: an electronics tool, useful only if you debug sensors on an embedded project.
