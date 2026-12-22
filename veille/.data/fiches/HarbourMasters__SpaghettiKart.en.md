# HarbourMasters/SpaghettiKart

> **A PC port** of Mario Kart 64 derived from a decompilation, for players who own the ROM.

## The problem
The original game does not run natively on current machines.

## What it actually does
Extracts the assets from your US ROM into an O2R file, then runs the game on Windows, Linux, macOS or Switch.
DirectX 11, OpenGL or Metal rendering, keyboard and gamepad controls, mods in `.o2r` or `.zip` format.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> PORT["src/port"]
  EX["extract_assets.py"] --> YM["yamls/us"]
  YM --> MD["models/tracks"]
  MD --> ENG["src/engine"]
  ENG --> ACT["src/actors"]
  ENG --> PORT
  PORT --> AUD["src/audio"]
```

## Trying it
No documented commands. Check the ROM (SHA-1 given in the README), download a release, run `Spaghettify.exe` or `spaghetti.appimage` and pick the ROM.

## Cost and gotchas
Free, but you must supply your own copy of the game in `.z64` format. No license declared.
On Linux, install `zenity` or `kdialog`. `.otr` archives are not accepted.

## What it is not
Not a game delivered with its content, nor a Nintendo product.
Nightly builds may crash.

## Alternatives
None named in the README.

## For you
Skip it: it is a game port, with nothing for data / AI, and the legal status remains unclear.
