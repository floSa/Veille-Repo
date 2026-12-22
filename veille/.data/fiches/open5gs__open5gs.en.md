# open5gs/open5gs

> **Free implementation** of a 4G and 5G core network, for telecom engineers and labs.

## The problem
Building a private or test mobile network normally requires a proprietary core network.

## What it actually does
Based on the code, each network function (AMF, SMF, PCF, MME, SGW-C) is a daemon in `src/`.
The libraries in `lib/` handle the 5G HTTP, NAS and GTP interfaces.
Each daemon reads its YAML configuration, and a web interface manages subscribers.

## How it is wired
```mermaid
flowchart TD
  CFG["configs/open5gs"] --> AMF["src/amf"]
  SBI["lib/sbi"] --> AMF
  SBI --> SMF["src/smf"]
  NAS["lib/nas"] --> AMF
  NAS --> MME["src/mme"]
  GTP["lib/gtp"] --> SMF
  WUI["webui/"] --> CFG
```

## Trying it
No command in the README, which points to the documentation on open5gs.org.

## Cost and gotchas
Free, but you need radio hardware or a simulator for a real trial, and telecom skills.

## What it is not
It is not a radio base station.
The README is almost empty: this sheet relies on the architecture drawn from the code. The licence is AGPL.

## Alternatives
None named in the README.

## For you
Skip, unless you have a data project on a private mobile network, as the field is purely telecom.
