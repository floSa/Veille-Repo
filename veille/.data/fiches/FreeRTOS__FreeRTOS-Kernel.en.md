# FreeRTOS/FreeRTOS-Kernel

> **Embedded real-time kernel** with its ports, for microcontroller developers.

## The problem
Coordinating several tasks on a microcontroller without a kernel means writing scheduling and synchronisation yourself.

## What it actually does
The kernel fits in `tasks.c`, `queue.c` and `list.c`, with optional coroutines.
Provides queues, semaphores, event groups, timers and stream buffers.
The `portable` folders adapt the code to the processor and compiler; several heap managers are supplied.

## How it is wired
```mermaid
flowchart TD
  APP["Application"] --> TASK["tasks.c"]
  TASK --> LIST["list.c"]
  APP --> Q["queue.c"]
  APP --> TIM["timers.c"]
  TIM --> Q
  TASK --> PORT["portable/"]
  TASK --> HEAP["portable/MemMang"]
```

## Trying it
```bash
git submodule add https://github.com/FreeRTOS/FreeRTOS-Kernel.git
git submodule update --init
```

## Cost and gotchas
Free (MIT). A `FreeRTOSConfig.h` suited to the target is mandatory.
You need the matching hardware and cross-compilation toolchain.

## What it is not
Not a full operating system or an application.
The demos are in the FreeRTOS/FreeRTOS repository.

## Alternatives
None named in the README.

## For you
Relevant only for embedded AI on a microcontroller; otherwise out of scope.
