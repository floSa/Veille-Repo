# nomi-san/parsec-vdd

> **Windows virtual displays** through the Parsec driver, without the Parsec application, for streaming and headless machines.

## The problem
A Windows machine with no screen, cloud GPU VMs included, offers no usable desktop to capture and graphics tools.

## What it actually does
The ParsecDisplay application adds and removes displays from the system tray and sets resolution, refresh rate and orientation, up to 4K 240 Hz. A single C/C++ header lets you drive the driver by IOCTL.

## How it is wired
```mermaid
flowchart TD
  prog["app/Program.cs"] --> win["app/MainWindow.xaml.cs"]
  prog --> cli["app/CLI.cs"]
  win --> ctl["app/Vdd/Controller.cs"]
  cli --> ctl
  ctl --> core["app/Vdd/Core.cs"]
  core --> dev["app/Device.cs"]
  demo["core/vdd-demo.cc"] --> hdr["core/parsec-vdd.h"]
```

## Trying it
```bash
.\parsec-vdd-0.45.0.0.exe /S
start /wait .\nefconw.exe --install-driver --inf-path ".\driver\mm.inf"
```

## Cost and gotchas
Free, administrator rights for the driver. Incompatible with Parsec's privacy mode; nothing runs before session login.

## What it is not
Not a driver written by this project: it is supplied by Parsec. No HDR.

## Alternatives
- itsmikethetech/Virtual-Display-Driver: supports HDR.
- MolotovCherry/virtual-display-rs: highly adjustable, but unsigned.

## For you
Skip it, unless you drive headless Windows GPU VMs that require an active desktop.
