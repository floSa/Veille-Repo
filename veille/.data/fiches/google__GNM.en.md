# google/GNM

> Parametric 3D human head model and a suite that fits this model to images or videos.

## The problem
Reconstructing a 3D face with controllable identity, expressions and pose from a single image or video.

## What it actually does
GNM Head is a statistical head model (eyes, teeth, tongue included) with NumPy, JAX, PyTorch and TensorFlow backends. GNM Prediction detects landmarks, then a "fitter" optimizes the model parameters through loss functions. Rendering via Mitsuba.

## How it is wired
```mermaid
flowchart TD
  A["models/model_loader.py"] --> B["predictors/landmarks.py, gmr.py"]
  B --> C["fitter/processors/pipeline.py"]
  C --> D["fitter/first_order_fitter.py"]
  D --> E["fitter/losses/"]
  D --> F["gnm_base.py"]
  F --> G["gnm_numpy / jax / pytorch"]
```

## Trying it
```bash
mamba create -n gnm python=3.12
mamba activate gnm
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```

## Cost and gotchas
Python 3.12+, LLVM 15+ for CPU rendering (or CUDA GPU), ffmpeg for video, kagglehub optional for checkpoints. Apache-2.0 license for the code; weights license: not documented in the excerpt.

## What it is not
Not an image generator: it is a parametric model and a fitting tool. Only the head and the prediction are published; the rest of the body is on the roadmap.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a serious base (Google, Apache-2.0) for 3D vision or face tracking, to test if you have that precise need.
