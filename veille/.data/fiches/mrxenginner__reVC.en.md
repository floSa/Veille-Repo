# mrxenginner/reVC

> **GTA Vice City code** reconstructed by reverse engineering, portable to several systems.

## The problem
The original game runs poorly on current systems and screens, and its code is closed.

## What it actually does
Compiles for Windows, Linux, macOS, FreeBSD and Android, with librw or RenderWare rendering.
Fixes bugs, adds widescreen, XInput gamepads and a debug menu.

## How it is wired
```mermaid
flowchart TD
  core["src/core"] --> ctrl["src/control"]
  core --> rend["src/renderer"]
  core --> aud["src/audio"]
  prem["premake5.lua"] --> core
  gf["gamefiles"] --> core
```

## Trying it
```bash
git clone --recursive -b miami https://github.com/mrxenginner/reVC.git reVC
```

## Cost and gotchas
You must own GTA Vice City. Mods based on dll, asi or CLEO do not work.

## What it is not
Not the complete game nor a product authorized by the publisher: the legal status needs to be checked.

## Alternatives
- None cited as a replacement in the README.

## For you
Ignore: a reverse-engineering curiosity, with a legal risk and no data use.
