# orailnoor/DroidDesk

> **Full Linux desktop on Android**, via Termux, to turn a phone into a PC.

## The problem
Without it, a phone offers only a terminal or a limited environment for desktop applications.

## What it actually does
A script installs XFCE4, LXQt, MATE or KDE in Termux, with a Proot container for missing packages.
A Flutter application automates the whole thing with an embedded X11 server (chroot if the phone is rooted).
A script for the Raspberry Pi Zero 2W displays the desktop on a monitor.

## How it is wired
```mermaid
flowchart TD
  MD["app/lib/main.dart"] --> AND["app/android (X11)"]
  FD["fetch_deps.sh"] --> AND
  AND --> TL["termux-linux-setup.sh"]
  TL --> DESK["Bureau Linux"]
  PI["pi-launch_phone.sh"] --> DESK
```

## Trying it
```bash
curl -sL https://raw.githubusercontent.com/orailnoor/DroidDesk/main/termux-linux-setup.sh -o setup.sh
bash setup.sh
bash ~/start-x11.sh
```

## Cost and gotchas
Android ARM64, Termux and Termux-X11 from F-Droid. Android may kill processes: disable the restriction in developer options.
Graphics acceleration is only good on Adreno GPUs.

## What it is not
Not a powerful workstation: Blender is described as slow.
The advertised local inference barely exceeds 5 tokens per second.

## Alternatives
None named in the README.

## For you
A tinkering curiosity: too limited to train or serve models.
