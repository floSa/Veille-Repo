# hyphae/APIS

> **Energy sharing platform** between microgrid batteries, for communities and researchers.

## The problem
One house's solar surplus does not directly benefit a neighbor who is short.

## What it actually does
The same software on each battery decides on exchanges, using constant current control.
Modules (dashboard, web, emulator) are assembled by scripts.
This repository is only the entry point, which starts MongoDB and then the remote components.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> R["runner.sh"]
  R --> M["mongodb/start.sh"]
  M --> DB["mongodb/db"]
  MK --> S["mongodb/stop.sh"]
  D["docs/INSTALL_DOCKER.md"] --> MK
```

## Trying it
```bash
git clone https://github.com/hyphae/APIS.git
cd APIS
make build
make run
make stop
```

## Cost and gotchas
The sample admin interface uses `admin/admin`: change it before any exposure.
Real-world use requires batteries and compatible DC/DC converters.

## What it is not
Not a system for selling to the power grid.
AI optimization is announced, not delivered.

## Alternatives
Not documented.

## For you
Skip unless you have an energy project: the emulator can provide data, but it is not a data tool.
