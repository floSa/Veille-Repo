# moonlight-stream/moonlight-qt

> **PC streaming client** for NVIDIA GameStream and Sunshine, on desktop and embedded devices.

## The problem
Using a machine with a powerful GPU remotely and smoothly is hard with a classic remote desktop.

## What it actually does
Receives and hardware-decodes H.264, HEVC and AV1 streams, handles HDR, 7.1 audio, gamepads, multitouch, mouse capture and system shortcuts. Available on Windows, macOS, Linux, Raspberry Pi and Steam Link.

## How it is wired
```mermaid
flowchart TD
  UI["app/gui"] --> CM["computermanager.cpp"]
  CM --> AU["nvpairingmanager.cpp"]
  UI --> S["session.cpp"]
  S --> V["streaming/video"]
  S --> A["streaming/audio"]
  S --> I["streaming/input"]
  V --> R["ffmpeg-renderers"]
```

## Trying it
```bash
git submodule update --init --recursive
qmake6 moonlight-qt.pro
make release
```
Ready-to-use binaries are also offered.

## Cost and gotchas
Free. You need a Sunshine or GameStream host; AV1 requires Sunshine and a compatible GPU. Compiling requires Qt and FFmpeg.

## What it is not
It is not the server: without a host, there is nothing to display. Some features (YUV 4:4:4, multitouch) exist only with Sunshine.

## Alternatives
Not documented.

## For you
Watch if you remotely drive a GPU workstation with a graphical interface; for training over SSH, useless.
