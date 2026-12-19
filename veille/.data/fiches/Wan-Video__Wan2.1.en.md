# Wan-Video/Wan2.1

> Open suite of video generation models (text, image, VACE), with a 1.3B model for consumer GPUs.

## The problem
High-performing video generation models are closed or demand out-of-reach hardware.

## What it actually does
Text to video (14B and 1.3B), image to video, first-last frame to video, VACE (video creation and editing) and text to image. The 1.3B needs 8.19 GB of VRAM and produces 5 seconds at 480p on an RTX 4090 in about 4 minutes. Gradio demos, ComfyUI and Diffusers integrations. The README provided is truncated at the efficiency section.

## How it is wired
```mermaid
flowchart TD
  G["generate.py"] --> T2V["wan/text2video.py"]
  G --> I2V["wan/image2video.py"]
  G --> VC["wan/vace.py"]
  T2V --> DIT["wan/modules/model.py"]
  T2V --> T5["wan/modules/t5.py"]
  DIT --> FS["wan/distributed/fsdp.py"]
```

## Trying it
```bash
git clone https://github.com/Wan-Video/Wan2.1.git
cd Wan2.1
pip install -r requirements.txt
huggingface-cli download Wan-AI/Wan2.1-T2V-14B --local-dir ./Wan2.1-T2V-14B
python generate.py --task t2v-1.3B --size 832*480 --ckpt_dir ./Wan2.1-T2V-1.3B --offload_model True --t5_cpu --sample_shift 8 --sample_guide_scale 6 --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."
```

## Cost and gotchas
Torch 2.4+, weights to download. The 14B needs a heavy GPU. Chinese prompts recommended for first-last frame. Prompt extension through DashScope requires an API key.

## What it is not
Not the latest model: Wan2.2 is its upgrade. The 1.3B at 720p is less stable than at 480p.

## Alternatives
Wan2.2, successor from the same project, with a mixture-of-experts architecture.

## For you
Ignore in favor of Wan2.2, unless you only have a small GPU and aim for the 1.3B at 480p.
