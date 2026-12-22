# Mikubill/sd-webui-controlnet

> **ControlNet extension** for AUTOMATIC1111's Stable Diffusion interface, aimed at image creators.

## The problem
With a simple prompt, you have poor control over the composition, pose or outlines of a generated image.

## What it actually does
Extracts a control map (depth, edges, pose) from an image and injects it at generation time, without model merging.
Offers several weighting modes, a "reference-only" mode and several simultaneous ControlNets.
Accepts T2I-Adapter models and exposes an API.

## How it is wired
```mermaid
flowchart TD
  UI["scripts/controlnet_ui"] --> PP["scripts/preprocessor"]
  PP --> ANN["annotator"]
  PP --> CLD["scripts/cldm.py"]
  MOD["models"] --> CLD
  IPA["scripts/ipadapter"] --> CLD
  API["scripts/api.py"] --> EXT["external_code.py"]
  EXT --> CLD
```

## Trying it
Install from the WebUI's "Extensions" tab, then "Install from URL" with the repository address; no shell command. The API requires launching with `--api`.

## Cost and gotchas
NVIDIA GPU: 4 GB with `--xformers` and Low VRAM mode. Models to be downloaded separately. No commit since August 2024.

## What it is not
Not standalone: you need AUTOMATIC1111's WebUI.
Not a model: the weights are not included.

## Alternatives
No alternative named in the README.

## For you
Skip it for a new project, as the repository has been stagnant for over a year and remains tied to one specific interface.
