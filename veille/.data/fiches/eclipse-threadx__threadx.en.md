# eclipse-threadx/threadx

> Real-time operating system for deeply embedded applications, ported to many processors.

## The problem
On a microcontroller, scheduling tasks and interrupts by hand becomes unmanageable.
You need a portable real-time kernel.

## What it actually does
Provides scheduling, message passing, interrupt management and preemption threshold.
The generic kernel is in `common`, the multicore variant in `common_smp`, the adaptations in `ports`.
Offers compatibility layers with other RTOS APIs (FreeRTOS, POSIX, OSEK).
Allows dynamically loading separately compiled modules.

## How it is wired
```mermaid
flowchart TD
  C["common"] --> P["ports"]
  CS["common_smp"] --> PS["ports_smp"]
  CM["common_modules"] --> PM["ports_module"]
  CMK["cmake"] --> C
  U["utility"] --> C
  S["demo_threadx.c"] --> C
```

## Trying it
```bash
git clone https://github.com/eclipse-threadx/threadx.git
cmake -Bbuild -GNinja -DCMAKE_TOOLCHAIN_FILE=cmake/cortex_m4.cmake .
cmake --build ./build
```

## Cost and gotchas
Free. You need CMake, the Arm GNU toolchain and Ninja, or a chip vendor's environment.
The `master` branch contains unreleased code: prefer tagged versions.

## What it is not
Not an embedded Linux nor a complete network stack: the other components live in separate repositories.
Security of the final product remains the manufacturer's responsibility.

## Alternatives
No alternative repository named in the README.

## For you
Skip it unless you have a microcontroller inference project: it is low-level embedded infrastructure.
