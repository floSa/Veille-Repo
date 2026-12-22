# ltdrdata/ComfyUI-Impact-Pack

> **ComfyUI node pack for detecting and retouching areas of generated images.**

## The problem
In a generated image, faces and small details often come out degraded.

## What it actually does
Detectors (SAM, SAM2, ONNX, CLIPSeg) produce segments from an image or video.
The Detailer nodes reprocess each segment then paste it back.
Mask operations, iterative upscaling, pipes and prompt wildcards are added.

## How it is wired
```mermaid
flowchart TD
  INIT["__init__.py"] --> PACK["impact_pack.py"]
  PACK --> CORE["core.py"]
  CORE --> DET["detectors.py"]
  DET --> SEGS["segs_nodes.py"]
  SEGS --> SAMP["impact_sampling.py"]
  PACK --> WILD["wildcards.py"]
  JS["js/impact-pack.js"] --> PACK
```

## Trying it
```bash
git clone https://github.com/ltdrdata/ComfyUI-Impact-Pack comfyui-impact-pack
cd comfyui-impact-pack
pip install -r requirements.txt
```

## Cost and gotchas
Requires a recent ComfyUI (0.3.63 or later) and in practice a GPU.
Some nodes require other packs, including Impact Subpack for the Ultralytics detectors; updates sometimes break old workflows.

## What it is not
Not a standalone application or a model. Automatic installation is no longer supported.

## Alternatives
- ComfyUI-Impact-Subpack: a complement, not a replacement, for YOLO detectors.

## For you
Relevant if you do image generation with ComfyUI; otherwise, nothing to get from it.
