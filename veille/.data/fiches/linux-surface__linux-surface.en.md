# linux-surface/linux-surface

> **Patched Linux kernel and related packages to make Microsoft Surface devices work.**

## The problem
Some Surface components (keyboard, touch, pen, camera) are not supported by the standard kernel.

## What it actually does
Maintains patches and configurations per kernel version.
Provides package repositories for Arch, Debian and Fedora.
Also serves to test patches before submitting them upstream.

## How it is wired
```mermaid
flowchart TD
  U["Upstream Kernel"] --> config["configs"]
  config --> patches["patches"]
  patches --> custom["Custom Kernel Build"]
  custom --> arch["pkg/arch"]
  custom --> debian["pkg/debian"]
  custom --> fedora["pkg/fedora"]
  ghw["GitHub Workflows"] --> config
```

## Trying it
No documented command in the README: installation is described in the project wiki.

## Cost and gotchas
Free; no licence declared in the catalogue.
The README advises trying your distribution's kernel first; testing mainly covers the Surface Book 2.

## What it is not
Not a Linux distribution.
The camera is not supported on every device and encrypted disks require care.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you work on a Surface: it is a hardware repository, not a tool of your trade.
