# mvp/uhubctl

> **Utility for switching power off and on for USB ports on compatible hubs.**

## The problem
A frozen USB device forces you to unplug it by hand.
Remotely, that is impossible.

## What it actually does
It lists hubs with per-port switching and drives each one: `off`, `on`, `cycle`, `toggle`.
On Linux 6.0 and later, it uses the kernel interface.
The README keeps a list of compatible hardware.

## How it is wired
```mermaid
flowchart TD
  mk["Makefile"] --> c["uhubctl.c"]
  ver["VERSION"] --> c
  udev["52-usb.rules"] --> c
  c --> hub["Hub USB intelligent"]
  rd["README.md"] --> hub
```

## Trying it
```bash
sudo apt install uhubctl
sudo uhubctl
sudo uhubctl -a off -p 2
```

## Cost and gotchas
Few hubs actually cut power per port; check the list before buying.
Switching off a built-in port can disable keyboard or mouse.

## What it is not
Switching does not work on Windows.
Some hubs cut data but not voltage.

## Alternatives
No alternative named in the README.

## For you
Watch: useful for remotely restarting a probe or a Raspberry Pi on a test bench, otherwise irrelevant.
