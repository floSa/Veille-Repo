# xoureldeen/Vectras-VM-Android

> An **Android app** for running QEMU virtual machines on a phone.

## The problem
Running a desktop operating system on Android requires assembling QEMU and a Linux environment by hand.

## What it actually does
Creates and configures virtual machines (memory, disks, boot).
Embeds an Alpine Linux via PROOT with a terminal.
Imports and exports ROM packages, and offers download stores.
3dfx acceleration on ARM64 and x86_64.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> SL["shell-loader/src"]
  A --> TV["terminal-view"]
  TV --> TE["terminal-emulator"]
  A --> Q["qemu/ scripts de build"]
  Q --> FX["3dfx/ wrappers"]
```

## Trying it
```bash
./gradlew :app:assembleRelease
```
Or install the APK from Releases.

## Cost and gotchas
Free; the Play Store edition is paid and different. 3 GB of RAM minimum, 8 GB recommended.
Building requires Java 21, the Android SDK and NDK.

## What it is not
It is not virtualization at native performance.
The stores grant no rights to the third-party systems and software downloaded.

## Alternatives
None named in the README.

## For you
Skip, since emulating a PC on a phone has no use in data or MLOps.
