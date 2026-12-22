# PortsMaster/PortMaster-New

> **Repository of the ports** of games installable on Linux handheld consoles with PortMaster.

## The problem
Installing a ported game on a handheld console requires scripts and libraries adapted to each firmware.

## What it actually does
It gathers one folder per port, with metadata, screenshot and launch script. The tools check each port and produce the modified zips. Port-specific libraries stay in the port's folder.

## How it is wired
```mermaid
flowchart TD
  ports["ports/"] --> rel["releases/"]
  data["tools/build_data.py"] --> ports
  info["tools/build_gameinfo.py"] --> ports
  util["tools/libs/util.py"] --> data
  runtimes["runtimes/"] --> rel
```

## Trying it
```bash
tools/prepare_repo.sh
python3 tools/build_release.py --do-check
python3 tools/build_release.py
```

## Cost and gotchas
The repository is large, a sparse checkout is advised. Each port keeps its own licenses.

## What it is not
It is not the PortMaster application you install on the console, but the content and tooling of the ports.

## Alternatives
None named in the README.

## For you
Skip: games on handheld consoles, unrelated to your work.
