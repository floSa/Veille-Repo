# MrPowerGamerBR/Butterscotch

> **Open source reimplementation of the GameMaker: Studio runner to play on many platforms.**

## The problem
A GameMaker: Studio game only runs where its publisher ported it. Old consoles and rare architectures are left out.

## What it actually does
Runs the bytecode of games compiled for the VM (WAD 8 to 17). Builds exist for Windows, macOS, Linux, BSD, Haiku, PS2, PS3, Vita, Switch, Web, Android and webOS. Command-line options trace, profile and disassemble the GML. You supply your own game files.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> BR["src/binary_reader.c"]
  BR --> PH["src/physics - Box2D"]
  BR --> AU["src/audio_system.h"]
  AU --> FM["src/fmod"]
  CM --> P2["src/ps2"]
  CM --> AD["src/android"]
  TE["tests/tests.conf"] --> BR
```

## Trying it
```bash
mkdir build && cd build
cmake -DBACKEND=glfw3 -DCMAKE_BUILD_TYPE=Debug ..
make
./butterscotch /path/to/data.win
```

## Cost and gotchas
Free. Bytecode support is in progress: a game in a compatible format can still fail. Very poor performance on PS2 when many instances are on screen.

## What it is not
Does not launch games compiled with YYC or GMRT (native code), nor those older than GameMaker 1.0.198. Provides no games. The only external extension supported: FMOD.

## Alternatives
- UndertaleModTool: for modifying game data rather than running it.
- OpenGM: similar project cited by the README.
- reGML: another related project cited.

## For you
Skip for data or AI use: it is a game retro-compatibility project, mainly interesting as an example of a bytecode interpreter in C.
