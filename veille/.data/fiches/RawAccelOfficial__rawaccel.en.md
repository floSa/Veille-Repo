# RawAccelOfficial/rawaccel

> **Windows driver** that applies acceleration curves to the mouse, for demanding gamers.

## The problem
Windows' native acceleration offers little control over the curve.

## What it actually does
A signed driver filters movements according to formulas defined in `common/`.
A C# interface plots the curves and applies the settings, with a one-second delay to limit abuse.

## How it is wired
```mermaid
flowchart TD
  C["common/rawaccel.hpp"] --> K["driver/driver.cpp"]
  C --> W["wrapper/wrapper.cpp"]
  W --> G["grapher/Form1.cs"]
  G --> A["AccelCalculator.cs"]
  R["writer/Program.cs"] --> W
```

## Trying it
No command documented: download the version from the GitHub releases and follow the guide.

## Cost and gotchas
Kernel driver, Windows 10/11 x86-64 only.
Beware of the rawaccel.net and rawaccel.com sites, unaffiliated according to the README.

## What it is not
It is not aim assist software.
Anti-cheat compatibility is asserted by the author, with no per-game guarantee.

## Alternatives
InterAccel, cited as the tool Raw Accel replaces.

## For you
Skip: mouse tuning, unrelated to data or MLOps.
