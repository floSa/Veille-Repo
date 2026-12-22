# ish-app/ish

> **Linux shell on iOS** through user-mode x86 emulation, for iPhone and iPad users.

## The problem
iOS offers no Linux terminal. iSH simulates one without unlocking the device.

## What it actually does
Emulates an x86 processor with an interpreter made of gadgets written in assembly, translates system calls and simulates a file system for an Alpine distribution. A command-line version allows testing outside iOS.

## How it is wired
```mermaid
flowchart TD
  T["app/Terminal.m"] --> TTY["fs/tty.c"]
  R["app/Roots.m"] --> F["fs/fake.c"]
  C["kernel/calls.c"] --> A["asbestos/asbestos.c"]
  A --> G["gadgets-aarch64/entry.S"]
  C --> M["kernel/memory.c"]
  C --> F
```

## Trying it
```bash
meson build
cd build
ninja
./ish -f alpine /bin/sh
```

## Cost and gotchas
The application exists on the App Store and TestFlight. Building requires Python 3, Meson, Ninja, Clang, LLD, sqlite3 and libarchive, plus Xcode for iOS. The Alpine system is prepared with `tools/fakefsify`.

## What it is not
Not a virtual machine nor native Linux: emulation is slow by nature. The author warns that the assembly code is hard to maintain.

## Alternatives
Not documented.

## For you
Skip for data and AI, since x86 emulation on a phone handles no serious load.
