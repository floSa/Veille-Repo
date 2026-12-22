# f4exb/sdrangel

> Qt interface for software-defined radio and signal analysis for various SDR hardware.

## The problem
Receiving, demodulating or transmitting with several radio devices requires common software.

## What it actually does
Source plugins read the device streams, `sdrbase/dsp` processes them and distributes them to demodulators.
A Qt interface or a web API drives the core, including in headless server mode.
`modem*` modules provide the digital decoders.

## How it is wired
```mermaid
flowchart TD
  DEV["devices"] --> SS["plugins/samplesource"]
  SS --> BASE["sdrbase/dsp"]
  BASE --> CRX["plugins/channelrx"]
  CTX["plugins/channeltx"] --> BASE
  BASE --> SK["plugins/samplesink"]
  GUI["sdrgui/gui"] --> BASE
  HTTP["httpserver"] --> BASE
```

## Trying it
No documented command in the README, which points to the wiki and the releases.

## Cost and gotchas
Free, GPL-3.0. You need SDR hardware; OpenGL 3.0 or later for the interface.

## What it is not
Not a simple radio player: getting started assumes some signal processing knowledge.
Transmission is subject to local regulations.

## Alternatives
- SDRangelcli: to control an instance remotely, as a complement.
- SDRangel-Docker: to build and run in a container.

## For you
Skip: radio field, outside data and AI unless you have a specific signal project.
