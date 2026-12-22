# OpenXiangShan/YunSuan

> **Arithmetic functional units** in Chisel for the XiangShan processor, for hardware designers.

## The problem
A processor's compute units must be verified over a large number of operations.
Testing them without a dedicated bench is slow and unreliable.

## What it actually does
Gathers XiangShan's functional units.
make emu builds a test emulator with Mill and Verilator.
emu_parallel.py runs several emulations in parallel, then log_analyse.py summarises the errors.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> BSC["build.sc et build.sbt"]
  BSC --> SM["src/main unites Chisel"]
  SM --> ST["src/test emulateur"]
  ST --> EP["scripts/emu_parallel.py"]
  EP --> LOG["log/"]
  LOG --> LA["scripts/log_analyse.py"]
```

## Trying it
```bash
make emu
./build/emu
cd scripts
python3 emu_parallel.py 10 100
python3 log_analyse.py
```

## Cost and gotchas
Verilator and Mill to install. MulanPSL-2.0 licence.

## What it is not
It is not a complete processor, only compute units.
It is not a numerical computing software library.

## Alternatives
No alternative named in the README.

## For you
Skip: this is circuit design, with no use in software-side machine learning.
