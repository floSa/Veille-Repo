# pichenettes/eurorack

> **Firmware and schematics for Mutable Instruments' Eurorack synthesizer modules.**

## The problem
Building or modifying a synth module without its code or its plans means redoing everything.

## What it actually does
Each folder is the firmware of one module: Braids, Plaits, Rings, Clouds, Marbles and others.
The common structure separates signal processing, hardware drivers, Python-generated tables and the bootloader.
The shared libraries are git submodules.

## How it is wired
```mermaid
flowchart TD
  P1["plaits/plaits.cc"] --> P2["plaits/dsp"]
  P1 --> P3["plaits/drivers"]
  P4["plaits/resources"] --> P2
  P5["plaits/bootloader"] --> P1
  GM[".gitmodules"] --> P1
```

## Trying it
No documented command.

## Cost and gotchas
You need hardware (AVR or STM32 modules) to run the code. Beads compiles on a computer but is not verified on the module.
The README announces GPL3 (AVR), MIT (STM32F) and cc-by-sa (hardware), with no license recognized by GitHub.

## What it is not
Not a ready-to-play software synthesizer. The Mutable Instruments brand must not appear on derivatives.

## Alternatives
No alternative named in the README.

## For you
Unrelated to data or AI; interesting only if you do embedded audio DSP.
