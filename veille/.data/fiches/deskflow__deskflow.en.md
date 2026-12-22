# deskflow/deskflow

> **Sharing** one keyboard and mouse between several computers, for multi-machine users.

## The problem
Two or three machines on a desk mean as many keyboards, or a hardware KVM box.

## What it actually does
A server captures the keyboard and mouse of the main machine, the clients replay them.
The clipboard is shared, TLS encryption is on by default and Wayland is supported.
Compatible with Input Leap, Barrier and Synergy 1.
A Qt interface drives a core process and a background service.

## How it is wired
```mermaid
flowchart TD
  G["deskflow-gui"] --> I["CoreIpcServer.cpp"]
  I --> A["App.cpp"]
  A --> S["Server.cpp"]
  A --> C["Client.cpp"]
  S --> T["Transport TCP TLS"]
  C --> T
  C --> P["Plateforme d'entrée"]
```

## Trying it
```bash
brew tap deskflow/tap
brew install deskflow
xattr -c /Applications/Deskflow.app
```
On other systems: packages from the Releases, package repository or building from source (see wiki).

## Cost and gotchas
Free. On macOS, grant accessibility; the apps are not notarised.
Linux requires libei 1.3, libportal 0.8 and Qt 6.7, otherwise go through flatpak.

## What it is not
Not a full KVM: no video is transmitted.
Synergy 3 is not yet compatible.

## Alternatives
- Lan Mouse: Rust implementation with native interfaces.
- Synergy: downstream commercial fork that funds Deskflow.
- Input Leap: inactive derivative, to avoid.

## For you
Useful if you juggle a laptop and a GPU workstation under Linux: a single keyboard, no hardware.
