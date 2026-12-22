# ucb-bar/testchipip

> **Chisel hardware components** for test chips, from Berkeley and used with Chipyard.

## The problem
Booting, simulating and communicating with a test chip requires blocks that every project would otherwise rebuild.

## What it actually does
Boot and reset registers, clocks, TileLink serialization, chip-to-chip links.
Simulated memories (DRAMSim), a storage block for FireSim, TSI, UART and SPI interfaces.
A bootrom and the host tool `uart_tsi` talk to an FPGA or a chip.

## How it is wired
```mermaid
flowchart TD
A1["scala/boot"] --> C1["bootrom"]
A2["scala/serdes"] --> A4["scala/soc"]
A3["scala/tsi"] --> A4
A5["scala/ctc"] --> A2
B3["scala/dram"] --> B2["resources/csrc"]
C2["uart_tsi"] --> A3
```

## Trying it
No shell command documented; in `build.sbt`:
```bash
# libraryDependencies += "edu.berkeley.cs" %% "testchipip" % "1.0-020719-SNAPSHOT"
```

## Cost and gotchas
Scala and sbt toolchain with rocket-chip.
The cited version is an old snapshot: check the latest on Sonatype. Dromajo and TLNetwork are deprecated.

## What it is not
Not a processor or a complete SoC.
Not an AI accelerator.

## Alternatives
- Constellation NoC: recommended by the README instead of `TLNetwork` for a network-on-chip.

## For you
Skip unless you design chips with Chipyard, because this is pure hardware.
