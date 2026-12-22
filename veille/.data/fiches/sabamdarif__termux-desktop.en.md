# sabamdarif/termux-desktop

> Script that installs a graphical Linux desktop in Termux on Android.

## The problem
Getting an accelerated graphical interface in Termux takes many manual settings.

## What it actually does
Installs Xfce, LXQt or Openbox with themes and acceleration drivers (Adreno, Mali).
Displays via Termux:X11 or VNC.
Offers an app store, a proot/chroot container and reuse of a configuration file.

## How it is wired
```mermaid
flowchart TD
  ST["setup-termux-desktop"] --> GEN["generic.conf"]
  GEN --> HWA["enable-hw-acceleration"]
  HWA --> ADR["adreno.conf"]
  HWA --> MAL["mali.conf"]
  ST --> DC["distro-container-setup"]
  ST --> AM["add2menu.py"]
```

## Trying it
```bash
bash <(curl -Lf https://raw.githubusercontent.com/sabamdarif/termux-desktop/main/setup-termux-desktop)
tx11start
tx11stop
```

## Cost and gotchas
Android 8 or later, 3 GB of RAM, 3 to 4 GB of storage, Termux from GitHub or F-Droid. Disable the Phantom Process Killer on Android 12 and later.
Installation runs a remote script.

## What it is not
Not a real native Linux system: it lives inside Termux. PACMAN is flagged as little tested.

## Alternatives
- LinuxDroidMaster/Termux-Desktops: cited as a source of inspiration.
- phoenixbyrd/Termux_XFCE: a variant focused on Xfce.

## For you
Skip: mobile convenience, with no use for serious data or MLOps work.
