# ARM-software/CMSIS_6

> Arm's **standard software layer** for developing on Cortex-M microcontrollers, with driver and RTOS interfaces.

## The problem
Each chip maker exposes the hardware its own way, which makes embedded code hardly portable.

## What it actually does
Provides the CMSIS-Core headers, the driver (Driver) and real-time kernel (RTOS2) APIs, with their validation.
It is all packaged as a CMSIS Pack with Doxygen documentation.

## How it is wired
```mermaid
flowchart TD
  core["CMSIS/Core"] --> cv["CMSIS/CoreValidation"]
  rtos["CMSIS/RTOS2"] --> cv
  drv["CMSIS/Driver"] --> pdsc["ARM.CMSIS.pdsc"]
  core --> pdsc
  pdsc --> gen["gen_pack.sh"]
  doc["CMSIS/Documentation"] --> gen
```

## Trying it
No copy-paste command: the README cites the `gen_doc.sh` and `gen_pack.sh` scripts, run on Windows.

## Cost and gotchas
Free. The main branch is under development: use tagged releases. The full pack requires doxygen 1.9.6, mscgen and 7-Zip.

## What it is not
Not a real-time system or a compute library.
The neural network kernels are in CMSIS-NN, another repository.

## Alternatives
- CMSIS-NN: prefer it for inference on Cortex-M.
- CMSIS-DSP: prefer it for signal processing.

## For you
Skip it: a low-level embedded base; look at CMSIS-NN instead if you do inference on a microcontroller.
