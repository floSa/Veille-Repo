# copy/v86

> **x86 emulator in the browser**, translating machine code into WebAssembly, for demos and sandboxes.

## The problem
Running an old system or a Linux in a web page requires a complete client-side emulator.

## What it actually does
It emulates a Pentium 4 level processor and its peripherals: disks, VGA, network, sound, virtio.
It runs Linux, FreeDOS, old Windows, ReactOS, BSD.
A JavaScript API (`V86`) configures BIOS, images and screen, with state saving.

## How it is wired
```mermaid
flowchart TD
  H["index.html"] --> S["browser/starter.js"]
  S --> C["cpu.js"]
  C --> R["Rust paging.rs et regs.rs"]
  C --> B["bus.js"]
  B --> V["vga.js"]
  B --> N["browser/network.js"]
  S --> I["ide.js"]
```

## Trying it
```bash
npm install v86
docker build -f tools/docker/exec/Dockerfile -t v86:alpine-3.19 .
docker run -it -p 8000:8000 v86:alpine-3.19
```

## Cost and gotchas
No 64-bit kernels or multicore. Building it yourself requires make, Rust wasm32, clang, Java and Node.
Disk images to supply; PRs written with generative AI are refused.

## What it is not
Not native virtualisation or an environment for heavy workloads.
Plan 9 and OS/2 do not work.

## Alternatives
- humphd/browser-vm: scripts for building a Buildroot image.

## For you
Watch: handy for a 32-bit Linux sandbox in a web demo, not for computing.
