# cfenollosa/os-tutorial

> Abandoned **tutorial** that builds an operating system step by step, from boot to a C kernel.

## The problem
Reading an existing kernel is not enough to understand how a system boots.

## What it actually does
Numbered folders take the previous code and add a step.
Boot sector in assembly, switch to 32 bits, C kernel, screen, interrupts, keyboard, mini libc, shell, malloc.
Short lessons, little theory, commented code.

## How it is wired
```mermaid
flowchart TD
  A["01 bootsector"] --> B["09 32bit-gdt"]
  B --> C["10 32bit-enter"]
  C --> D["13 kernel.c"]
  D --> E["16 screen.c"]
  E --> F["18 idt.c"]
  F --> G["22 mem.c"]
```

## Trying it
No command documented in the README: you follow the folders in order.

## Cost and gotchas
Free, BSD-3-Clause. Comfort with low-level programming required.

## What it is not
The author declares it old and abandoned, with technical and design flaws.
No advanced memory management or file system.

## Alternatives
- OSDev wiki: the reference source cited by the author.

## For you
A systems curiosity with no data payoff; pick a more recent source if the subject interests you.
