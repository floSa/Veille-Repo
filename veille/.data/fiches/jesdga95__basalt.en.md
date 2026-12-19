# jesdga95/basalt

> Local LLM inference engine for NVIDIA Blackwell GPUs, with an OpenAI- and Anthropic-compatible API.

## The problem
Running large mixture-of-experts (MoE) models locally requires splitting the weights between VRAM and system RAM with kernels suited to recent hardware.

## What it actually does
Serves about a dozen models (Qwen, DeepSeek, Gemma, Mistral, etc.) in `.basalt` format via `basalt serve`, with the experts that do not fit in VRAM placed in RAM. Supports images, sometimes video, draft decoding and multiple GPUs. Exposes `/v1/chat/completions`, `/docs` and `/health`.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  C["Client OpenAI / Anthropic"] --> S["basalt serve"]
  CFG["basalt_config.json"] --> S
  P["Pack .basalt (Hugging Face)"] --> S
  S --> G["GPU Blackwell (VRAM)"]
  S --> R["RAM système (experts)"]
```

## Trying it
```bash
cd basalt-vX.Y.Z-linux-x64
uv sync
bin/basalt doctor
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
bin/basalt serve --config basalt_config.json
```

## Cost and gotchas
Requires a Blackwell card (sm_120 or GB10), an R580 driver and CUDA 13, plus plenty of RAM for the experts. The Linux archives require glibc 2.38 (not Ubuntu 22.04). 557 open issues.

## What it is not
It is not a general replacement for llama.cpp or vLLM: it only runs on Blackwell. Model names are those from the README, not verified here.

## Alternatives
llama.cpp: credited in the README, works on other hardware, preferable without a Blackwell card.

## For you
Watch: interesting if you own an RTX Blackwell or a DGX Spark, useless otherwise.
