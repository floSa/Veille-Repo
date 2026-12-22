# microsoft/wslg

> **Display of graphical Linux applications** on Windows via WSL 2, integrated into the desktop.

## The problem
Using Linux tools with a graphical interface on Windows required a VM or an X server to configure.

## What it actually does
A system distro launches Weston, XWayland and PulseAudio, supervised by WSLGd.
Windows are sent over RDP to the Windows desktop, with Start menu, copy-paste and audio.
OpenGL rendering can be GPU-accelerated via Mesa d3d12.

## How it is wired
```mermaid
flowchart TD
  D["WSLGd/main.cpp"] --> W["Weston"]
  D --> PA["PulseAudio"]
  D --> CFG["config/weston.ini"]
  W --> R["rdpapplist"]
  R --> DVC["WSLDVCPlugin.cpp"]
  DVC --> WIN["Bureau Windows"]
```

## Trying it
```bash
wsl --install -d Ubuntu
wsl --update
wsl --list -v
sudo apt install x11-apps -y
```
The `wsl` commands run on the Windows side, the last one in Linux.

## Cost and gotchas
Up-to-date Windows 10 or Windows 11, WSL 2 mandatory, recent GPU driver recommended.
At high frame rates on a dedicated GPU, memory copying can cost up to 50 %.

## What it is not
Not a full Linux desktop, and nothing for WSL 1.
Probably already included in your recent WSL installation.

## Alternatives
An XServer on Windows, mentioned without a repository name: less integrated.

## For you
Adopt it if you develop under WSL, since it displays your graphical Linux tools without configuration.
