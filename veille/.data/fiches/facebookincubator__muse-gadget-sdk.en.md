# facebookincubator/muse-gadget-sdk

> **SDK and firmware to build connected objects for the Muse assistant.**

## The problem
Connecting a circuit board to an assistant requires writing your own firmware, audio, pairing and protocol.

## What it actually does
SDK for ESP32, Raspberry Pi or Linux, Zephyr (XIAO nRF54L15 Sense) and Beken BK7258. Shared C code in `xplat/`, documented protocols in `protocols/`, mobile test applications and a web flasher for ESP32.

## How it is wired
```mermaid
flowchart TD
  XP["xplat/"] --> ESP["esp32/main"]
  XP --> BEK["beken/projects"]
  XP --> ZEP["zephyr/src"]
  PRO["protocols/"] --> ESP
  PRO --> LIN["linux/src"]
  FL["web-flasher/flasher-core.js"] --> ESP
```

## Trying it
No command documented in the root README. Each SDK has its own `README.md`, and the Web Flasher is used in Chrome or Edge.

## Cost and gotchas
Hardware to buy, a mandatory SDK token with terms to accept, and the Muse app with community devices enabled. The README warns of bricked board and voided warranty risks.

## What it is not
Not a local assistant: the gadgets depend on Muse. The README header mentions Apache 2.0, but the catalog finds no license.

## Alternatives
None named in the README.

## For you
Skip it unless you use Muse and tinker with embedded hardware, since nothing is useful outside this ecosystem.
