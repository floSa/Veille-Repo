# AlexandreRouma/SDRPlusPlus

> A cross-platform, modular **software-defined radio application** for SDR receivers.

## The problem
SDR software is often heavy or tied to a single system or piece of hardware.

## What it actually does
Displays the waterfall spectrum and manages several VFOs.
SIMD-accelerated DSP.
Hardware sources, decoders, audio outputs and recorder as modules.
Runs on Windows, Linux, macOS and BSD.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.cpp"] --> CORE["core/src"]
  SRC["source_modules"] --> CORE
  CORE --> DEC["decoder_modules"]
  DEC --> SINK["sink_modules"]
  MISC["misc_modules"] --> CORE
  CM["CMakeLists.txt"] --> CORE
```

## Trying it
```bash
sudo apt install path/to/the/sdrpp_debian_amd64.deb
mkdir build
cd build
cmake ..
make -j<N>
sudo make install
```

## Cost and gotchas
Free (GPL-3.0). An SDR receiver and drivers required. Do not use the distributions' `sdrpp` package.

## What it is not
It is not a hardware driver.
Several decoders are unfinished.

## Alternatives
None named in the README.

## For you
Skip it unless radio is your hobby: no use for everyday data or MLOps work.
