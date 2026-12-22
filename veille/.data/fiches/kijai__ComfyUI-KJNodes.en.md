# kijai/ComfyUI-KJNodes

> Collection of utility and optimisation nodes for ComfyUI users.

## The problem
ComfyUI graphs become unreadable and some image or mask manipulations are missing.

## What it actually does
Adds nodes for images, masks and video, plus quality-of-life functions.
Set/Get pairs avoid long wires, including across subgraphs.
JavaScript extensions bring shortcuts, an image comparer and a curve editor.

## How it is wired
```mermaid
flowchart TD
  INIT["__init__.py"] --> NODES["nodes.py"]
  INIT --> IMG["image_nodes.py"]
  INIT --> MASK["mask_nodes.py"]
  IMG --> UTIL["utility.py"]
  NODES --> SG["setgetnodes.js"]
  MASK --> SPL["spline_editor_canvas.js"]
```

## Trying it
```bash
pip install -r requirements.txt
```

## Cost and gotchas
Free, to be cloned into `custom_nodes` of an existing ComfyUI.
Documentation is mostly limited to node tooltips.

## What it is not
Not a standalone application nor a model.
The author describes a rather disparate assemblage, with no announced overall coherence.

## Alternatives
No alternative named in the README.

## For you
Install it if you build image generation pipelines with ComfyUI; useless otherwise.
