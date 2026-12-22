# mgth/LittleBigMouse

> **Utility that fixes mouse crossing** between screens of different densities.

## The problem
Between a 4K screen and a Full HD one, the cursor jumps or gets stuck when crossing.

## What it actually does
Places the screens according to their physical sizes and recalculates the cursor's exit position.
Edge resistance, screen wrap-around, brightness and colour adjustment.
Emergency shortcut on Windows.
Experimental Linux port via evdev/uinput.

## How it is wired
The README states that the Rust daemon has replaced the C++ hook; the code analysis predates this on that point.
```mermaid
flowchart TD
  MON["MonitorsService"] --> LAY["DisplayLayout"]
  UI["Ui.Avalonia"] --> LAY
  LAY --> ZON["Zones"]
  UI --> REM["Remote"]
  REM --> DMN["daemon de hook"]
  DMN --> ZON
```

## Trying it
```bash
paru -S littlebigmouse
git clone --recursive https://github.com/mgth/LittleBigMouse.git
./run-lbm.sh
```

## Cost and gotchas
Free (GPL-3.0). .NET 10 required. On Linux, membership in the `input` group lets any program read the keyboard and mouse. littlebigmouse.com is not official and distributes malware.

## What it is not
It is not mouse sharing between several machines.
On Linux, it is still experimental.

## Alternatives
None named in the README.

## For you
Ignore unless mixed screens bother you: a workstation utility, unrelated to data.
