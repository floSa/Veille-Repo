# hrvach/deskhop

> **Device with two Raspberry Pi Picos to share keyboard and mouse between two computers.**

## The problem
USB switch boxes are slow and impractical when you alternate between two machines.

## What it actually does
Sits between keyboard, mouse and the two computers, with no software to install.
Switches by keyboard shortcut or by dragging the mouse from one screen to the other.
Galvanically isolates the two outputs and transmits no data between them.

## How it is wired
```mermaid
flowchart TD
  main["main.c"] --> tasks["tasks.c"]
  tasks --> kb["keyboard.c"]
  tasks --> mouse["mouse.c"]
  kb --> proto["protocol.c"]
  mouse --> proto
  main --> usb["usb.c"]
  usb --> hid["hid_parser.c"]
```

## Trying it
```bash
cmake -S . -B build
cmake --build build
docker-compose -f misc/docker.yml run --rm build_container
```
Prebuilt `.uf2` images are also provided.

## Cost and gotchas
Hardware to buy (under 15 € of components), soldering and 3D printing of the case.
Both computers must power their board; web configuration under Chromium only.

## What it is not
No copy-paste between machines, a security choice.
Multiple screens per output remain experimental on Windows and macOS.

## Alternatives
input-leap, Barrier: free software solutions if you do not want hardware.

## For you
Interesting if you juggle a laptop and a GPU workstation without being able to install software; otherwise a software solution is enough.
