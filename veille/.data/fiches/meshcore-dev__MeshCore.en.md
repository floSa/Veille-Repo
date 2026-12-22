# meshcore-dev/MeshCore

> C++ library for multi-hop mesh routing over LoRa, for off-grid embedded projects.

## The problem
Communicating without internet or mobile network beyond the range of a single radio.

## What it actually does
Relays packets from node to node with a limited number of hops.
Fixed roles: Companion (does not repeat), Repeater, Room Server; chat and sensor examples.
Precompiled firmware to flash, and web, mobile, Node and Python clients.

## How it is wired
```mermaid
flowchart TD
  client(("Mesh client")) -.-> serial["Serial / BLE / Wi-Fi"]
  mesh["Mesh.cpp"] --> disp["Dispatcher.cpp"]
  mesh --> pool["Packet queues"]
  mesh --> tables["SimpleMeshTables.h"]
  mesh --> routing["RoutingPolicy.h"]
  bridges["BridgeBase.cpp"] -.-> lora["Radio drivers"]
```

## Trying it
```bash
pio test --environment native --verbose
```
To use it, flash a device from https://meshcore.io/flasher.

## Cost and gotchas
Free, MIT, but you need LoRa hardware (Heltec, RAK). Development via PlatformIO; 939 open issues.

## What it is not
Not a high-bandwidth network nor an equivalent of the internet.
Features of the V2 protocol, including the new encryption, are still under discussion.

## Alternatives
Meshtastic and Reticulum are mentioned, without a repository given.

## For you
Worth watching only for field IoT: collecting sensor data without a network, otherwise off topic.
