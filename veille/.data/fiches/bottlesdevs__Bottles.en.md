# bottlesdevs/Bottles

> **Wine environment manager for running Windows software on Linux.**

## The problem
Configuring Wine by hand (versions, DLLs, dependencies) for each program is tedious.
One change often breaks the other programs.

## What it actually does
Manages isolated "bottles", each with its own configuration.
Installs dependencies and DLLs, including DXVK, then launches programs via Wine or umu.
GTK interface and command line; distributed primarily as a Flatpak.

## How it is wired
```mermaid
flowchart TD
  GUI["views/bottle_details.py"] --> MGR["managers/manager.py"]
  CLI["cli/cli.py"] --> MGR
  MGR --> CFG["models/config.py"]
  MGR --> DEP["managers/dependency.py"]
  MGR --> EX["wine/executor.py"]
  EX --> WC["wine/winecommand.py"]
  EX --> UMU["umu/executor.py"]
```

## Trying it
```bash
flatpak run org.flatpak.Builder --install --install-deps-from=flathub --default-branch=master --force-clean build-dir build-aux/com.usebottles.bottles.Devel.json
flatpak run com.usebottles.bottles.Devel
```

## Cost and gotchas
Flatpak needed; back up your data before an experimental version.
The local version and the Flathub one share the same data folder.

## What it is not
Not a virtual machine nor a guarantee of Windows compatibility.
Not a tool for macOS or Windows.

## Alternatives
None cited in the README.

## For you
Useful if your Linux workstation has to run Windows business software; no role in a data pipeline.
