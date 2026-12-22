# Xilinx/embeddedsw

> **The standalone embedded software for Xilinx chips: drivers, BSP and boot.**

## The problem
Programming a SoC or FPGA without drivers or boot code means writing everything at register level.

## What it actually does
Gathers the IP drivers, the board support packages and services (file systems, security).
Contains the boot applications: FSBL, PMUFW, PLM.
Includes third parties such as FreeRTOS and lwIP.
Offers an MCAP tool on Linux to load a second bitstream.

## How it is wired
```mermaid
flowchart TD
  PY["scripts/pyesw"] --> BSP["lib/bsp"]
  CM["cmake/toolchainfiles"] --> BSP
  DRV["XilinxProcessorIPLib/drivers"] --> BSP
  BSP --> SRV["lib/sw_services"]
  SRV --> APP["lib/sw_apps"]
  TP["ThirdParty"] --> SRV
```

## Trying it
No command documented in the README; the build is described in the `Readme.txt` of each application.

## Cost and gotchas
You need Xilinx hardware and the Vitis tools.
Several licences depending on the folder: read `license.txt`.

## What it is not
It is neither a Linux distribution nor an FPGA synthesis tool.
It is not an inference library.

## Alternatives
None named in the README.

## For you
Skip it unless you deploy on a Zynq or Versal board, as this is low-level firmware.
