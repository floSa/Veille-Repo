# SunshineStream/Sunshine

> **Self-hosted** game streaming server for Moonlight clients, with hardware encoding.

## The problem
Playing remotely on the powerful machine at home without depending on a cloud gaming service.

## What it actually does
Captures the screen, encodes the video (AMD, Intel, Nvidia or software) and streams to Moonlight.
Relays inputs, including several emulated controllers.
A web interface handles configuration and pairing.

## How it is wired
```mermaid
flowchart TD
  M["src/main.cpp"] --> NV["src/nvhttp.cpp"]
  M --> CF["src/confighttp.cpp"]
  NV --> R["src/rtsp.cpp"]
  R --> S["src/stream.cpp"]
  S --> V["src/video.cpp"]
  S --> I["src/input.cpp"]
  V --> ENC["src/nvenc"]
```

## Trying it
No command documented in the README: downloads and documentation are on the project website.

## Cost and gotchas
A compatible GPU and a good network (Ethernet or 5 GHz Wi-Fi) are required. Some controllers need a virtual driver installed and licensed separately.

## What it is not
It is not the client: you need Moonlight on the other end. Support varies by system and capture method, and the hardware tables are in progress.

## Alternatives
None named in the README.

## For you
Skip: a remote gaming tool, outside the data and MLOps field.
