# ammaarreshi/Generals-Mac-iOS-iPad

> **Native port** of Command & Conquer Generals Zero Hour to macOS, iPhone and iPad.

## The problem
A DirectX 8 engine from 2003 runs on neither Metal nor iOS without emulation.

## What it actually does
The engine compiled for ARM64 renders DirectX 8 through patched DXVK then MoltenVK to Metal.
It adds touch controls for a strategy game and fixes. The porting log documents every bug, the engineering having been carried out by Claude Code under human direction.

## How it is wired
```mermaid
flowchart TD
  CLIB["Core/Libraries"] --> CORE["Core/GameEngine"]
  CORE --> ZH["GeneralsMD : Zero Hour"]
  DX["dxvk-ios.patch"] --> DEV["GameEngineDevice"]
  CORE --> DEV
  SCR["scripts"] --> IOS["ios/project.yml"]
  IOS --> ZH
```

## Trying it
```bash
git clone https://github.com/ammaarreshi/Generals-Mac-iOS-iPad.git GeneralsX
cd GeneralsX
./scripts/build/macos/build-macos-zh.sh
./scripts/build/macos/deploy-macos-zh.sh
```

## Cost and gotchas
Game data is not supplied (Steam purchase). Apple Silicon Mac, Xcode, Vulkan SDK and an Apple developer account for the iPad.

## What it is not
It is not a free or stable game: iOS may kill the app over memory and a background crash remains.
The last push dates from July 2026, two days after creation.

## Alternatives
- fbraz3/GeneralsX: macOS and Linux base this fork derives from.
- TheSuperHackers/GeneralsGameCode: community mainline of the code.

## For you
Watch for the method: the log shows how a coding agent runs a heavy C++ port with a human testing, which is instructive in AI.
