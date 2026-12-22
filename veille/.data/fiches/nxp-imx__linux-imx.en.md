# nxp-imx/linux-imx

> **Linux kernel maintained by NXP** for its i.MX processors, aimed at embedded developers.

## The problem
The mainline kernel does not always cover all the peripherals of an embedded processor in time.

## What it actually does
Provides the kernel branch adapted to i.MX, with drivers, hardware descriptions and embedded audio.
Configuration drives the build for the targeted ARM or ARM64 architecture.
The rest is the usual Linux kernel: scheduler, filesystems, networking, security.

## How it is wired
```mermaid
flowchart TD
  kc["Kconfig"] --> mk["Makefile et Kbuild"]
  mk --> arch["arch/arm et arch/arm64"]
  dt["include/dt-bindings"] --> arch
  arch --> kern["kernel/"]
  kern --> drv["drivers/"]
  drv --> snd["sound/soc"]
```

## Trying it
```bash
make htmldocs
make pdfdocs
```

## Cost and gotchas
Cross-compilation toolchain and i.MX hardware needed; see `Documentation/process/changes.rst`.
The README is the generic kernel one: nothing NXP-specific is documented in it.

## What it is not
Not the mainline Linux kernel, nor a distribution.
Not installation documentation for NXP boards.

## Alternatives
None named in the README.

## For you
Skip: only of interest if you deploy inference on a specific NXP i.MX board.
