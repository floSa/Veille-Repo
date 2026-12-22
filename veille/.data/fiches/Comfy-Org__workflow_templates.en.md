# Comfy-Org/workflow_templates

> **Official ComfyUI workflow templates**, and reusable subgraphs, packaged in Python.

## The problem
Building an image or video generation workflow from scratch takes a long time, and the required models are hard to track down.

## What it actually does
Hosts JSON workflows with thumbnails and blueprints, distributed as PyPI packages by media type. Workflows declare their models with URL and hash. CI validates schemas and manifests. An Astro site presents them.

## How it is wired
```mermaid
flowchart TD
  T["templates/"] --> B["bundles.json"]
  BP["blueprints/"] --> B
  B --> C["packages/core"]
  C --> P["pyproject.toml"]
  V["scripts/validate"] --> T
  T --> S["site/ Astro"]
```

## Trying it
```bash
python scripts/sync/sync_bundles.py
python scripts/sync/sync_blueprints.py
npm run validate:comfyui-nodes
```

## Cost and gotchas
The workflows run in ComfyUI, with heavy models to download and, in practice, a GPU. Each model has its own license. Forgetting to synchronize the manifest makes CI fail.

## What it is not
Not ComfyUI nor the model weights. The repository generates nothing on its own.

## Alternatives
No alternative named in the README.

## For you
Watch it if you do image or video generation: these are official, reproducible starting points, otherwise irrelevant.
