# turboderp-org/exllamav3

> Local LLM inference library for consumer GPUs, with EXL3 quantization.

## The problem
Running large models on one or several desktop graphics cards requires fine-grained quantization and good parallelism.

## What it actually does
Quantizes an HF model to EXL3 (a QTIP variant) at a chosen bitrate, with a 2 to 8-bit quantized cache. Generates with continuous batching, speculative decoding, multimodal support, tensor and expert parallelism, and CPU offloading for MoE models. TabbyAPI provides an OpenAI-compatible API.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Modèle HF"] --> B["convert.py (EXL3)"]
  B --> C["Modèle quantifié"]
  C --> D["exllamav3 (générateur)"]
  D --> E["examples/chat.py"]
  D --> F["TabbyAPI (API OpenAI)"]
```

## Trying it
```bash
pip install https://github.com/turboderp-org/exllamav3/releases/download/v1.7.0/exllamav3-1.7.0+cu132.torch2.13.0-cp313-cp313-linux_x86_64.whl
python convert.py -i <input_dir> -o <output_dir> -w <working_dir> -b <bitrate>
python examples/chat.py -m <input_dir> -mode <prompt_mode>
```

## Cost and gotchas
NVIDIA Turing (sm_75) or newer GPU, or AMD RDNA under ROCm; Instinct cards are not supported. PyTorch is not managed by pip: you must pick the wheel matching your Python, torch and CUDA/ROCm versions. The PyPI package compiles and requires the CUDA toolchain. The conversion working directory must contain a copy of the model.

## What it is not
Not a server: TabbyAPI plays that role. Not a training tool.

## Alternatives
No alternative named in the README (it builds on QTIP and QuIP#).

## For you
Adopt it if you serve LLMs on consumer GPUs: proven quantization, OpenAI integration via TabbyAPI, 152 open issues to keep an eye on.
