# AbrahamPaulJ/nightmare-mobile

> AI image, video and music generation on an Android phone, on the Snapdragon NPU, with no cloud.

## The problem
Generating images or videos with Stable Diffusion or FLUX requires a PC with a GPU or a cloud service.

## What it actually does
Android app with a ComfyUI-style touch node graph. Runs FLUX.2, Z-Image, Qwen Image, SDXL, Wan 2.2 for video and ACE-Step for music on the Hexagon NPU, offline. Inpainting, ControlNet, LoRA, CivitAI checkpoint import. Local AUTOMATIC1111-compatible API, disabled by default.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    G["Graphe de nœuds"] --> B["backend/ serveur C++"]
    B --> N["NPU Hexagon QNN"]
    B --> S["stable-diffusion.cpp"]
    M["Modèles téléchargés"] --> B
    B --> R["Image vidéo musique"]
```

## Trying it
```bash
bash backend/build.sh
```
Simple installation: download the APK from the releases; no shell command is documented for it.

## Cost and gotchas
Requires a Snapdragon with Hexagon NPU and Android 12; 12 GB of RAM for large models; several GB to download per model. License present but not identified. Outside Snapdragon: degraded mode on CPU or GPU.

## What it is not
Not a tool portable to every Android phone. The announced timings come from a Galaxy S25 Ultra. Not an inference server for PC.

## Alternatives
local-dream (xororz), from which it is derived, is cited for Stable Diffusion on NPU.

## For you
Worth watching: a concrete reference for generative AI on a mobile NPU, useful for edge, but limited to Snapdragon.
