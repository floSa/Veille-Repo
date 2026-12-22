# jniebuhr/gaggimate

> Electronics and firmware **kit** adding connected controls to a Gaggia espresso machine.

## The problem
A stock Gaggia does not display the real temperature and does not finely control duration or pump.

## What it actually does
ESP32 firmware that regulates the boiler with PID, drives pump and valve, and times the extraction.
LVGL screen, web interface linked by WebSocket, automatic shutoff in case of overheating.
A simulation allows testing without hardware.

## How it is wired
```mermaid
flowchart TD
  CTL["src/controller/main.cpp"] --> GMC["lib/GaggiMateController"]
  GMC --> PID["lib/NayrodPID"]
  CTL --> DSP["src/display"]
  CTL --> COM["lib/NanoPbComm"]
  COM --> WEB["web/src"]
  SIM["sim/main.cpp"] --> DSP
```

## Trying it
No command in the README: kit in the shop, assembly guide on gaggimate.eu.

## Cost and gotchas
You need a Gaggia machine and must buy the kit. The work touches an appliance on mains power and under pressure.

## What it is not
Not standalone software: without the hardware it does nothing useful.
No declared license, so reuse not permitted by default.

## Alternatives
Not documented in the README.

## For you
Skip for your job: it is embedded work for a coffee machine, unrelated to data.
