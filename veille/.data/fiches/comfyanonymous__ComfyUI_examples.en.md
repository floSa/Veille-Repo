# comfyanonymous/ComfyUI_examples

> **Collection of ComfyUI workflows**, by technique and by model, for generating images and videos.

## The problem
Assembling a node graph for a new model by trial and error wastes time.

## What it actually does
One folder per topic: img2img, inpainting, LoRA, ControlNet, SDXL, Flux, Wan, audio, 3D.
The images and videos contain the workflow in their metadata: you load them into ComfyUI to get the graph back.
The root README serves as the index.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> B1["2_pass_txt2img/"]
  R --> I1["sdxl/"]
  R --> V1["wan22/"]
  B1 --> B2["img2img/"]
  B2 --> B3["inpaint/"]
  I1 --> I3["flux/"]
  V1 --> V2["ltxv/"]
```

## Trying it
No command documented. You drag an example image into the ComfyUI window or use the "Load" button.

## Cost and gotchas
ComfyUI and the model weights are installed separately; a GPU is needed in practice.
Last push more than a year old in the catalogue: recent models may be missing.

## What it is not
Neither software nor a complete tutorial: the basic guide is flagged as unfinished.
The node documentation is old.

## Alternatives
wyrde/wyrde-comfyui-workflows: other workflows and general information.
atlasunified/Templates-ComfyUI-: workflow templates.

## For you
A handy reference if you build an image generation pipeline, to consult while checking the date of the target model.
