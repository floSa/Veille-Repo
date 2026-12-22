# Crementif/BotW-BetterVR

> **VR mod** of Zelda Breath of the Wild for the Cemu emulator on Windows PC.

## The problem
The game has no VR mode on PC with a headset and motion controllers.

## What it actually does
It adds six-degrees-of-freedom stereo rendering, hands and gesture-driven weapons.
A Vulkan layer intercepts Cemu's image and hands it to D3D12 for OpenXR.
PowerPC assembly patches modify the game without touching its data.

## How it is wired
```mermaid
flowchart TD
  H["cemu_host.cpp"] --> V["vulkan_device.cpp"]
  V --> R["renderer.cpp"]
  R --> X["openxr.cpp"]
  P["patch asm"] --> G["game.cpp"]
  G --> S["stereo_view.cpp"]
  S --> R
  T["tracking.cpp"] --> C["controls.cpp"]
```

## Trying it
Installation without commands: place `BetterVR_Launcher.exe` next to `Cemu.exe`. To build:
```bash
vcpkg install openxr-loader:x64-windows-static-md glm:x64-windows-static-md vulkan-headers:x64-windows-static-md imgui:x64-windows-static-md
```

## Cost and gotchas
A legal copy of the Wii U game, an OpenXR headset, a processor with fast single-thread performance and Cemu 2.6 at 60 FPS. Windows only; FPS++ is mandatory or it crashes.

## What it is not
Provides neither game nor emulator. Flaws remain (black screen after menus, scaling) and it does not run on Linux.

## Alternatives
No alternative repository named in the README.

## For you
VR leisure; only the technical interest of the graphics hook might draw you in, nothing for data or AI.
