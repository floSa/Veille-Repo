# limboemu/limbo

> QEMU emulator for Android covering the x86, ARM, PowerPC and Sparc architectures.

## The problem
Running a system designed for another architecture from an Android device requires an emulator.

## What it actually does
Ports QEMU to Android for x86, ARM, PowerPC and Sparc, in 32 and 64 bits for the first two.
A shared library contains most of the code.
Each architecture has its own folder with its build configuration.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle"] --> BG["build.gradle"]
  BG --> LIB["limbo-android-lib"]
  LIB --> X86["limbo-android-x86"]
  LIB --> ARM["limbo-android-arm"]
  LIB --> PPC["limbo-android-ppc"]
  LIB --> SPA["limbo-android-sparc"]
```

## Trying it
No documented command: the README points to `README.developers` and to a website for the APKs.

## Cost and gotchas
Free. APKs and guides are on an external site.
Last update in 2024.

## What it is not
Not a guaranteed accelerated virtual machine: the README says nothing about performance.
It does not provide a guest system.

## Alternatives
No alternative named in the README.

## For you
Skip it: mobile emulation, not very active and with no data or AI use.
