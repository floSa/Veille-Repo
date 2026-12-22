# davidmonterocrespo24/velxio

> **Board and circuit simulator in the browser**, to prototype embedded projects without hardware.

## The problem
Testing an Arduino or ESP32 program means buying, wiring and flashing the hardware.

## What it actually does
Editor, compilation and processor emulation with virtual components, instruments and simulated WiFi.
Arduino C++, MicroPython, ESP-IDF.
Self-hosting covers AVR, Pico and ESP32; STM32 and Raspberry Pi remain online.

## How it is wired
```mermaid
flowchart TD
  FS["frontend/src/"] --> MA["backend/app/main.py"]
  MCP["mcp_server.py"] --> MA
  VSC["vscode-extension"] --> MA
  DK["Dockerfile.standalone"] --> FS
  DK --> MA
  MA --> BI["board-indexes/"]
```

## Trying it
```bash
git clone https://github.com/davidmonterocrespo24/velxio.git
cd velxio
docker compose up -d --build
```

## Cost and gotchas
Free when self-hosted; some desktop boards require a paid plan. The README announces an AGPL licence, to be verified. Remote news can be disabled with `VELXIO_NEWS=off`.

## What it is not
Not a substitute for tests on real hardware, and the local image does not offer the whole catalogue.

## Alternatives
- Wokwi: the simulator that inspired it.

## For you
Keep it if you touch embedded work or data-collecting IoT; without that need, nothing to get from it.
