# Wan-Video/Wan2.2

> Open video generation models (text, image, speech, animation), for those who have GPUs.

## The problem
Generating quality video with open models requires weights, inference code and distributed compute.

## What it actually does
Inference code and weights for text to video (A14B), image to video, text-image to video (5B), speech to video (S2V-14B) and character animation (Animate-14B). Mixture-of-experts architecture with two experts (high noise, low noise). The 5B model produces 720p at 24 frames per second on a 4090 card. ComfyUI and Diffusers integrations.

## How it is wired
```mermaid
flowchart TD
  G["generate.py"] --> CF["wan/configs"]
  CF --> T2V["wan/text2video.py"]
  CF --> I2V["wan/image2video.py"]
  T2V --> M["wan/modules/model.py"]
  T2V --> T5["wan/modules/t5.py"]
  M --> VAE["wan/modules/vae2_2.py"]
```

## Trying it
```bash
git clone https://github.com/Wan-Video/Wan2.2.git
cd Wan2.2
pip install -r requirements.txt
huggingface-cli download Wan-AI/Wan2.2-T2V-A14B --local-dir ./Wan2.2-T2V-A14B
python generate.py --task t2v-A14B --size 1280*720 --ckpt_dir ./Wan2.2-T2V-A14B --offload_model True --convert_model_dtype --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."
```

## Cost and gotchas
The 14B models need at least 80 GB of VRAM on a single GPU; the 5B fits in 24 GB (RTX 4090). Torch 2.4+; `flash_attn` is installed last. Prompt extension through DashScope requires an API key.

## What it is not
Not a ready-to-use service: you must download the weights and manage the hardware. The "superior to closed models" comparisons come from the authors.

## Alternatives
Wan2.1, previous version of the same project, lighter (1.3B model).

## For you
Keep an eye on it: an open reference for video generation, but the GPU cost reserves its use for a dedicated machine.
