# openSUSE/obs-build

> **Build tool** for Linux packages and images, in an isolated and reproducible way.

## The problem
Building packages on your own machine depends on what is installed on it.
The result is not reproducible.

## What it actually does
Prepares a clean system from a configuration, then builds in an isolated environment.
Produces rpm, deb, Arch packages, kiwi images, containers, AppImage, Flatpak.
Works standalone or inside Open Build Service.

## How it is wired
```mermaid
flowchart TD
  PB["pbuild"] --> B["build"]
  B --> INIT["init_buildsystem"]
  CONF["configs/tumbleweed.conf"] --> INIT
  B --> REC["build-recipe"]
  B --> PKG["build-pkg"]
  B --> VM["build-vm"]
  VM --> KVM["build-vm-kvm"]
```

## Trying it
No command documented; `--help` lists the options.

## Cost and gotchas
`chroot` and LXC are not secure; full reproducibility requires KVM or Xen.
GPL-2.0.

## What it is not
Not a package manager nor a CI service.
Not a tool for Python-only packages.

## Alternatives
- mock: builds `rpm` from spec files, also usable as an engine.

## For you
Watch: useful if you have to ship system packages for several distributions, rarely needed when a container is enough.
