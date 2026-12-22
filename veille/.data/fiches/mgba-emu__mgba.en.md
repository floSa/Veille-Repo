# mgba-emu/mgba

> **Game Boy Advance, Game Boy and Game Boy Color emulator, scriptable in Lua.**

## The problem
Playing or debugging Game Boy programs without the console requires an accurate emulator.

## What it actually does
Emulates all three consoles with save states, rewind and video recording.
Offers Qt and SDL interfaces, a command-line debugger and a GDB stub.
Supports Lua scripting and exists as a RetroArch core.

## How it is wired
```mermaid
flowchart TD
  Qt["platform/qt"] --> Core["src/core"]
  SDL["platform/sdl"] --> Core
  Core --> GBA["src/gba"]
  Core --> GB["src/gb"]
  GBA --> ARM["src/arm"]
  Core --> Lua["src/script"]
  Dbg["src/debugger"] --> Core
```

## Trying it
```bash
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ..
make
sudo make install
```

## Cost and gotchas
Free under MPL-2.0. Qt, SDL, FFmpeg or Lua are optional and disable features if missing.

## What it is not
Does not provide games.
Networked multiplayer is only planned.

## Alternatives
No alternative named in the README.

## For you
Ignore for work, unless you want a scriptable environment for a reinforcement learning experiment.
