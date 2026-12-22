# 86Box/86Box

> A low-level **x86 emulator** to run old PC systems from 1981 onwards.

## The problem
Old software depends on specific hardware that modern hypervisors do not imitate.

## What it actually does
Emulates processors from the 8086 to the Celeron Mendocino generation, prioritising accuracy.
Imitates many motherboards, video, sound, network cards and disks.
Runs MS-DOS, old Windows, OS/2, Linux or BeOS.
Includes a virtual machine manager.

## How it is wired
```mermaid
flowchart TD
  QT["src/qt interface"] --> MAIN["src/86box.c"]
  MAIN --> CPU["src/cpu"]
  MAIN --> VID["src/video"]
  MAIN --> SND["src/sound"]
  CMAKE["CMakeLists.txt"] --> MAIN
  TEST["tests"] --> VID
```

## Trying it
No installation command documented; the `--vmpath` option is used to manage several machines by hand.

## Cost and gotchas
At least 4 GB of RAM and a 64-bit processor. Most of the emulation is single-threaded, so a fast per-core processor matters.

## What it is not
It is not a fast hypervisor for modern systems. The README provides neither operating systems nor software.

## Alternatives
No other emulator named in the README, only third-party machine managers.

## For you
Skip it: retrocomputing with no link to data or AI.
