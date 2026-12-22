# SatDump/SatDump

> **Software** for receiving and processing satellite data, for radio amateurs and the remote-sensing curious.

## The problem
Going from a raw radio signal to satellite images requires chaining demodulation, decoding and projection.

## What it actually does
Processes recordings (baseband, frames, symbols) or a live stream from an SDR, following per-satellite pipelines.
Graphical or CLI interface; available on Windows, macOS, Linux, Android and Docker.
Plugins add SDR sources and satellite support.

## How it is wired
```mermaid
flowchart TD
  cli["src-cli/main.cpp"] --> init["src-core/init.cpp"]
  ui["src-ui/backend.cpp"] --> iface["main_ui.cpp"]
  iface --> init
  pipes["resources/pipelines"] --> init
  init --> dsp["src-core/dsp"]
  init --> img["src-core/image"]
  init --> plug["plugins"]
```

## Trying it
```bash
git clone https://github.com/SatDump/SatDump.git
docker compose build --build-arg CMAKE_BUILD_PARALLEL_LEVEL=8
docker compose run --rm -it satdump
```
From the CLI: `satdump pipeline metop_ahrpt baseband <fichier> <sortie> --samplerate 6e6 --baseband_format cs16`.

## Cost and gotchas
Free, GPL-3.0. Live reception requires an SDR radio (RTL-SDR, Airspy, HackRF) and an antenna.
Compiling on Linux requires many dependencies; on Raspberry Pi 3, limit to a single thread.

## What it is not
Not an online satellite imagery service: you capture or provide the signal yourself.
MinGW builds are not supported.

## Alternatives
None named in the README.

## For you
Worth following if you want to produce your own remote-sensing data; otherwise the hardware investment outweighs the interest for ML work.
