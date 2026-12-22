# SerenityOS/serenity

> Graphical Unix-like operating **system**, written from scratch, with a 90s aesthetic.

## The problem
Modern systems are too big to be understood end to end.
Here the kernel, libraries, interface and browser live in a single repo.

## What it actually does
A preemptive 64-bit kernel for x86, Arm and RISC-V, with an ext2 file system and a network stack.
System services, a browser with JavaScript and WebAssembly, applications and games.
No external dependency for the system itself; more than three hundred ports of free software.
Cross-compilation launches a QEMU instance.

## How it is wired
```mermaid
flowchart TD
  U["Applications GUI"] --> C["LibC"]
  U --> S["Services système"]
  B["Browser"] --> W["LibWeb"]
  C --> K["Kernel API"]
  K --> N["Noyau"]
  N --> D["Pilotes"]
```

## Trying it
No command documented in the README: it points to the SerenityOS and Ladybird build instructions.

## Cost and gotchas
Free. Heavy compilation from Linux, macOS or Windows with WSL2, run in QEMU.
C++ language (outside the list of prerequisites) and a cross-compilation toolchain to plan for.

## What it is not
Not a system for daily work nor a Linux derivative.
The README presents it as a system made by its authors, for them.

## Alternatives
- Ladybird: the browser that came out of the project, which also runs on the build hosts.

## For you
A good ground for studying systems, but with no effect on data or AI work: keep it for curiosity.
