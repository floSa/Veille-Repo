# XKaguya/LenovoLegionToolkit

> **Windows utility** replacing Lenovo Vantage on Legion and similar laptops.

## The problem
Lenovo software adds background services to tune power, battery and lighting.

## What it actually does
Changes power and charging modes, drives the RGB, monitors the NVIDIA GPU, shows an OSD and runs automated actions. An `llt.exe` CLI talks to the application over IPC. No service or telemetry, according to the README.

## How it is wired
```mermaid
flowchart TD
  WPF["WPF"] --> LIB["Lib (Features)"]
  WPF --> AUT["Lib.Automation"]
  AUT --> LIB
  MAC["Lib.Macro"] --> LIB
  CLI["CLI"] --> CLIL["CLI.Lib IpcRequest"]
  CLIL --> WPF
  INS["make_installer.iss"] --> WPF
```

## Trying it
No install command documented in the excerpt: download from the releases. CLI example:
```bash
llt feature --list
```

## Cost and gotchas
Windows, administrator rights and .NET 9. Gen 6 to 11 supported; disable Vantage. Some antivirus software may flag it wrongly.

## What it is not
It is not a Lenovo product and does not support other brands. Fork of the archived original project.

## Alternatives
- BartoszCichecki/LenovoLegionToolkit: the original, archived.
- LenovoLegionLinux: preferable on Linux.

## For you
Skip unless you have a Legion laptop on Windows: then useful for managing GPU and power during local computations.
