# RT-Thread/rt-thread

> Open source **real-time operating system** for microcontrollers and connected devices, written in C.

## The problem
On a microcontroller, managing tasks, synchronization and drivers by hand quickly becomes unmanageable.

## What it actually does
A kernel with scheduling, semaphores, message queues, memory and timers.
Optional components: file system, FinSH console, networking, peripherals.
A Nano version fits in 3 KB of Flash and 1.2 KB of RAM.
BSPs cover nearly 200 boards, and a QEMU BSP lets you try it without hardware.

## How it is wired
```mermaid
flowchart TD
  APP["Applications"] --> K["Noyau src/"]
  CMP["components"] --> K
  PKG["Paquets logiciels"] --> K
  BSP["bsp"] --> K
  CPU["libcpu"] --> BSP
  BSP --> DRV["Pilotes"]
```

## Trying it
No command documented in the README: see the QEMU getting started guide with the Env tool.

## Cost and gotchas
Free. You need a GCC, Keil or IAR toolchain (the last two commercial) and often a board.

## What it is not
Not an embedded Linux. The minimum size applies to the kernel alone, without components.

## Alternatives
No alternative named in the README.

## For you
Skip, since real-time embedded falls outside the data and MLOps field, apart from a microcontroller AI project.
