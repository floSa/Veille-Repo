# quickemu-project/quickemu

> **QEMU wrapper** for quickly creating Linux, Windows or macOS virtual machines.

## The problem
Configuring QEMU by hand requires knowing dozens of options.

## What it actually does
`quickget` downloads a system image and writes the configuration.
`quickemu` detects the hardware and launches the machine with suitable settings.
File sharing, SPICE, port and SSH forwarding, USB passthrough, TPM for Windows.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> QG["quickget"]
  QG --> IMG["Image de l'OS"]
  QG --> CFG["Fichier .conf"]
  U --> QE["quickemu"]
  CFG --> QE
  QE --> Q["QEMU"]
  Q --> VM["Machine virtuelle"]
```

## Trying it
```bash
quickget nixos unstable minimal
quickemu --vm nixos-unstable-minimal.conf
```

## Cost and gotchas
Free, MIT. Linux and macOS hosts; Windows and macOS licenses remain your responsibility.

## What it is not
Not a hypervisor: it relies on QEMU.
Not a container tool, nor a fleet management tool.

## Alternatives
Third-party interfaces are mentioned in the documentation, with no repo named other than Quickgui.

## For you
Keep an eye on it, because it is handy for testing a deployment on a clean distribution, where a container is not enough.
