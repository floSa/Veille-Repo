# eugeniosegala/MAKO

> **Frame generation, upscaling and shaders** for games on SteamOS and Linux.

## The problem
On Steam Deck or Linux, some games lack smoothness or sharpness.

## What it actually does
A Vulkan layer generates intermediate frames, upscales and applies vkBasalt shaders.
A Decky plugin provides per-game settings; the engine can also be installed on its own.
MAKO FG and MAKO Scaler are the defaults; the Lossless Scaling models are optional and come from your licence.

## How it is wired
```mermaid
flowchart TD
  SRCP["src/index.tsx"] --> MPY["main.py"]
  MPY --> PYM["py_modules"]
  MPY --> REND["mako-render couche Vulkan"]
  REND --> BACK["mako-backend"]
  REND --> COM["mako-common"]
  EUI["mako-ui"] --> COM
```

## Trying it
Install the ZIP via Decky, then add as a Steam launch option:
```bash
/home/deck/.local/bin/mako-run %command%
```

## Cost and gotchas
Tested mostly on AMD GPUs; NVIDIA and Intel are checked by the community. x86_64 packages only.
Results vary by game.

## What it is not
It is not an official version of Lossless Scaling, Decky or vkBasalt.
It distributes no proprietary file. HDR is experimental.

## Alternatives
None offered as a replacement; lsfg-vk and vkBasalt are the bases it derives from.

## For you
Skip, as it is a gaming comfort tool, even though an image generation model is part of it.
