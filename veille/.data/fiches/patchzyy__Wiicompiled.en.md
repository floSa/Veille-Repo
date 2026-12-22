# patchzyy/Wiicompiled

> **Native PC port** of Mario Kart Wii by static recompilation, without an emulator.

## The problem
Playing the title on PC usually goes through an emulator, limited to 60 frames per second.

## What it actually does
Translates the PowerPC code of your disc image into C++, compiled on your machine.
Interpolated frames, free aspect ratio, high resolution and configurable controllers.
Separate profile for the Retro Rewind mod.

## How it is wired
```mermaid
flowchart TD
  PROJ["projects/ recomp.yml"] --> TR["translator/src"]
  TR --> RT["runtime/src"]
  INC["runtime/include"] --> RT
  COM["Launcher Setup.Common"] --> TR
  COM --> WIN["Launcher Windows"]
```

## Trying it
```bash
dotnet build translator/Translator.sln -c Release
```

## Cost and gotchas
You need a PAL, NTSC-U or NTSC-J copy dumped by you, about 20 GB of disk and a long compilation.
Interpolation still experimental.

## What it is not
It is not an emulator and no Nintendo content is supplied.
The NTSC-K version is rejected.

## Alternatives
None cited as a replacement; Wheel Wizard is the recommended graphical wrapper.

## For you
Skip, as this is a game port, interesting as engineering but with no data or AI use.
