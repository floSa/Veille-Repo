# opnsense/core

> **GUI and system management** of the OPNsense firewall, based on FreeBSD.

## The problem
Administering a firewall from the command line is slow and risky.

## What it actually does
Code of the PHP MVC web interface, services and configuration templates, with Python scripts and Makefile targets to package, upgrade and check style.

## How it is wired
```mermaid
flowchart TD
  GUI["src/opnsense/mvc"] --> LIB["mvc/app/library"]
  LIB --> SV["src/opnsense/service"]
  CF["service/conf"] --> SV
  TP["service/templates"] --> SV
  T["mvc/tests"] --> GUI
```

## Trying it
```bash
make package
make lint
make style
```

## Cost and gotchas
The full build goes through the opnsense/tools repository. An OPNsense virtual machine is recommended for development.

## What it is not
Not the installation image nor a standalone application: it is the core of a dedicated system.

## Alternatives
No alternative named in the README.

## For you
Skip: network administration; only useful for securing a personal infrastructure.
