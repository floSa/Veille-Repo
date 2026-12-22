# Xilinx/linux-xlnx

> **Linux kernel** maintained by Xilinx for its embedded hardware platforms.

## The problem
Specific hardware needs drivers and descriptions that the general kernel does not always provide.

## What it actually does
Judging from the code, it is a kernel branch with ARM and ARM64 support and the associated drivers.
The Kconfig configuration and hardware descriptions drive the build.
The README is the kernel's own and does not describe the Xilinx additions.

## How it is wired
```mermaid
flowchart TD
  K["Kconfig"] --> M["Makefile et Kbuild"]
  M --> A["arch/arm et arm64"]
  DT["include/dt-bindings"] --> D["drivers"]
  A --> C["kernel"]
  C --> D
  D --> S["sound/soc"]
```

## Trying it
```bash
make htmldocs
```
Generates the documentation; no build command is documented in the README.

## Cost and gotchas
Free, but you need the target hardware and a cross-compilation toolchain. See Documentation/process/changes.rst.

## What it is not
Not a ready-to-use Linux distribution nor the upstream kernel.

## Alternatives
No alternative repository is named in the README.

## For you
Skip it unless you deploy inference on Xilinx boards.
