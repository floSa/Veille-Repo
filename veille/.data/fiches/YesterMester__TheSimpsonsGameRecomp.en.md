# YesterMester/TheSimpsonsGameRecomp

> **Native PC port** of The Simpsons Game, obtained by static recompilation of the Xbox 360 version.

## The problem
This 2007 game exists only on consoles: on PC or Steam Deck, it had to be emulated.

## What it actually does
The PowerPC code is translated ahead of time into C++ then compiled for x86-64, with the ReXGlue runtime derived from Xenia. A launcher installs the game from the ISO and manages settings and saves. Frame rates above 30 frames per second are possible.

## How it is wired
```mermaid
flowchart TD
  iso["xdvdfs_extract.py"] --> recomp["XenonRecomp"]
  recomp --> gen["simpsons/generated"]
  gen --> build["simpsons/CMakeLists.txt"]
  sdk["rexglue-sdk"] --> build
  src["simpsons/src"] --> build
  launcher["launcher.py"] --> build
```

## Trying it
```sh
git clone https://github.com/YesterMester/TheSimpsonsGameRecomp.git
cd TheSimpsonsGameRecomp/simpsons
cmake --preset linux-amd64-relwithdebinfo \
      -DREXSDK_DIR="$PWD/../tools/rexglue-sdk"
```

## Cost and gotchas
You need your own ISO, about 5 GB and an AVX2 processor. Some scenes may behave badly above 30 frames per second.

## What it is not
It is not an official product and no game content is provided; the recompiled code derives from a protected executable.

## Alternatives
None named in the README.

## For you
Skip it: a game port for leisure, with an uncertain legal area and nothing for data.
