# mw00/project-maya

> Runs very large MoE models (GLM, DeepSeek, MiniMax) locally on consumer GPUs, with experts moved between VRAM, RAM and SSD.

## The problem
Models with several hundred billion parameters require a datacenter. Generic quantizations do not fit on a PC.

## What it actually does
One engine per model that keeps the experts most used by the conversation on the GPU, the rest in RAM and then on NVMe. It measures your machine and tunes itself. OpenAI- and Anthropic-compatible API with tool calls, up to eight simultaneous requests on some models, chat and monitor in the browser. In-house quantizations measured against the original (97.7 to 99.2% accuracy claimed for GLM-5.3-Flash). Throughputs reported by users, from 16 to 149 tokens/s depending on hardware.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[setup.sh] --> B[Téléchargement du modèle]
  A --> C[Compilation du moteur]
  C --> D[Moteur par modèle]
  D --> E[VRAM RAM NVMe]
  D --> F[API OpenAI Anthropic]
  D --> G[Chat et monitoring web]
```

## Trying it
```bash
git clone https://github.com/mw00/project-maya.git && cd project-maya
./setup.sh
./maya.sh --bench
```

## Cost and gotchas
Free, but 40 to 340 GB of weights per model and 56 to 192 GB of memory (VRAM + RAM) depending on the choice. Compilation on first launch. The Qwen4 and Mistral 5 Nano engines are under a custom attribution licence, and each model keeps its own licence. 421 open issues.

## What it is not
Not a hosted service nor a model trainer. The speed figures come from users, not from a single official benchmark. A "Derisked" variant reduces refusals by modifying weights, marked experimental.

## Alternatives
unsloth's GGUFs are offered within the tool itself; no other competing repository is cited.

## For you
Worth watching: very relevant for local inference of large models, but it requires a serious GPU fleet and depends on a single author and a licence to read closely.
