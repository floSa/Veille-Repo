# freriadoc/Avalon

> llama.cpp fork for running large MoE models on a single consumer GPU with experts in RAM.

## The problem
An 89 GB model does not fit in the VRAM of a consumer GPU; llama.cpp slows down or crashes when RAM runs short.

## What it actually does
Places the dense weights and an expert cache on the GPU, computes the missing experts on the CPU, with an expert RAM cache managed by Avalon (O_DIRECT reads). MTP speculative decoding, sparse attention for long context. Claims 98 t/s on an RX 7900 XT with Qwen3.8-Flash-Next and a head-to-head test against Strata. Measurements are published, not verified by a third party apart from a "reported by users" section.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    D["Disque NVMe"] --> R["Cache RAM d'experts"]
    R --> G["Cache d'experts GPU"]
    R --> C["Experts sur CPU"]
    G --> S["llama-server"]
    C --> S
    S --> A["API compatible OpenAI"]
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/freriadoc/Avalon/main/install.sh | bash
avalon-server
hf download freriadoc/Qwen3.8-Flash-Next-Avalon-GGUF --local-dir Qwen3.8-Flash-Next-Avalon-GGUF
```

## Cost and gotchas
About 98 GB of disk, 16 GB of RAM minimum, AMD RDNA3 GPU as the reference, sudo for some kernel settings. The installer only handles ROCm. The README provided is truncated: the rest (options, two GPUs) was not read.

## What it is not
Not a new model: an inference engine. The figures come from a single machine of the maintainer. Kernel code written by AI, by the author's own admission.

## Alternatives
Strata (compared in the README): faster at prefill on CUDA; upstream llama.cpp.

## For you
Worth watching: very useful if you run large MoEs on a consumer AMD GPU; fragile, a single maintainer.
