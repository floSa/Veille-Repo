# qaul/qaul.net

> **Mesh messenger** that works without the Internet, hopping between nearby devices.

## The problem
Without a network (outage, disaster, shutdown), usual messengers stop working.

## What it actually does
From the code: a Rust core, libqaul, handles peer-to-peer via libp2p and Bluetooth; a Flutter interface and an iOS module talk to it through protobuf messages. The README details nothing.

## How it is wired
```mermaid
flowchart TD
  UI["qaul_ui - Flutter"] --> GEN["protobuf/generated"]
  GEN --> LIB["rust/libqaul"]
  LIB --> P2P["libp2p_modules"]
  LIB --> BLE["ble_module"]
  CLI["rust/clients"] --> LIB
  SIM["qaul-sim"] --> LIB
```

## Trying it
No command documented; the README points to the documentation.

## Cost and gotchas
Free, AGPL-3.0. Range depends on the density of nearby devices. 131 open issues.

## What it is not
It is not a VPN or Internet access. Security guarantees and supported platforms are not described in the README.

## Alternatives
None cited in the README.

## For you
Keep an eye on it out of curiosity for peer-to-peer in Rust; no direct data use.
