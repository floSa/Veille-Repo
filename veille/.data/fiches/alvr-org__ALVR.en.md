# alvr-org/ALVR

> **Wi-Fi streaming of SteamVR games from a PC to a standalone headset.**

## The problem
Playing PC virtual reality titles with a standalone headset otherwise requires a cable.

## What it actually does
The server on the PC captures and encodes SteamVR frames, sends them over the network to the headset's OpenXR client, which decodes them and sends back motion tracking. A dashboard and a launcher control the whole thing.

## How it is wired
```mermaid
flowchart TD
  cxr["client_openxr"] --> core["client_core"]
  core --> sock["sockets/udp.rs"]
  sock --> srv["server_core"]
  srv --> drv["server_openvr"]
  drv --> enc["EncodePipeline.cpp"]
  dash["dashboard"] --> srv
```

## Trying it
No documented command: follow the installation guide or download the launcher.

## Cost and gotchas
Compatible headset, SteamVR, a gaming PC with a recent NVIDIA, AMD or Intel GPU and 5 GHz Wi-Fi. macOS not supported.

## What it is not
Not a standalone player: without a powerful PC, nothing works. Not all headsets.

## Alternatives
No alternative named in the README.

## For you
Skip: leisure virtual reality, unrelated to data or AI.
