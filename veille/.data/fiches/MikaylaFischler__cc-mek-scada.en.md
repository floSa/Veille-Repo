# MikaylaFischler/cc-mek-scada

> **SCADA system** inside Minecraft to control Mekanism reactors with ComputerCraft.

## The problem
Monitoring several fission reactors in the game by hand is risky.
An incident can destroy them.

## What it actually does
PLCs and RTUs report state over a Modbus-inspired protocol to a supervisor.
The PLC shuts down the reactor in case of danger; the coordinator and pocket terminals display and control.
HMAC authentication of messages is optional.

## How it is wired
```mermaid
flowchart TD
  PLC["reactor-plc/plc.lua"] --> CM["comms.lua"]
  RTU["rtu/rtu.lua"] --> MB["modbus.lua"]
  MB --> CM
  CM --> SV["supervisor.lua"]
  SV --> CO["coordinator.lua"]
  CO --> PK["pocket.lua"]
```

## Trying it
```bash
wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua
pastebin get sqUN6VUb ccmsi.lua
```

## Cost and gotchas
CC: Tweaked and Mekanism 10.1 or later mods.
Code is minified on release for lack of space on the 1 MB computers.

## What it is not
It is not a real industrial SCADA.
Only one supervisor is supported per installation.

## Alternatives
No alternative named in the README.

## For you
Skip it: a game project, even though its split into sensors, supervision and interface illustrates a SCADA well.
