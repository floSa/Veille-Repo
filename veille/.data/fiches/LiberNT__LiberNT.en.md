# LiberNT/LiberNT

> **Open source operating system** with an NT architecture aiming at Windows 11 compatibility, in development.

## The problem
There is no free and modern implementation of the NT architecture for current platforms.

## What it actually does
Kernel, drivers and DLLs for amd64, arm64 and riscv64, UEFI boot, installer, preinstalled disk image. Menu-configurable build.

## How it is wired
```mermaid
flowchart TD
  CF["configure.sh"] --> SDK["sdk/"]
  SDK --> N["ntos/"]
  B["bootloader/"] --> N
  N --> H["hal/"]
  N --> DR["drivers/"]
  S["subsystems/"] --> DLL["dll/"]
  DLL --> BA["base/"]
```

## Trying it
```sh
git clone https://github.com/LiberNT/LiberNT.git
cd LiberNT
./configure.sh
cd output-Clang-amd64-debug
ninja liberntimg
```

## Cost and gotchas
You need the RosBE toolchain, CMake and Ninja. The published builds are debug pre-releases: use a virtual machine. Writing the image or installing erases disks.

## What it is not
Not a Windows replacement usable day to day. The code is written with AI assistance and reviewed by humans, according to the project.

## Alternatives
No alternative named in the README.

## For you
Skip: a long-term systems project; only its method for validating AI-assisted code deserves a look.
