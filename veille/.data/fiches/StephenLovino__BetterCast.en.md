# StephenLovino/BetterCast

> **Wireless extra display** for Mac or PC, on almost any device.

## The problem
Screen extension solutions are often limited to one brand, paid or tied to hardware.

## What it actually does
The Mac creates a virtual display, captures it, encodes it in H.264 and sends it over TCP.
The iOS, Android, Windows and Linux receivers decode and send back mouse and keyboard.
Optional AAC audio and several devices at once; the Windows sender is in beta.

## How it is wired
```mermaid
flowchart TD
  A["VirtualDisplayManager.swift"] --> B["ScreenRecorder.swift"]
  B --> C["VideoEncoder.swift"]
  C --> D["VideoDecoder.swift"]
  C --> E["TcpClient.kt"]
  C --> F["NetworkListener.cpp"]
  G["ServiceDiscovery.kt"] --> E
  E --> H["InputHandler.swift"]
```

## Trying it
```bash
chmod +x BetterCast*.AppImage
```
No other command documented: binaries on bettercast.online.

## Cost and gotchas
Outside Apple to Apple, both devices must share the same network. Screen and accessibility permissions on Mac.
The iOS receiver is not yet available in the EU.

## What it is not
It is not guaranteed: the README states that you use it at your own risk.

## Alternatives
- OpenDisplay: an open source solution if everything is Apple.
- spacedesk: Windows to mobile.

## For you
Skip for professional monitoring, unless you need a cheap second screen.
