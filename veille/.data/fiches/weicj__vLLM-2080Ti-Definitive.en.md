# weicj/vLLM-2080Ti-Definitive

> vLLM fork with patches to serve large models on Turing (SM75) GPUs such as the 2080 Ti.

## The problem
Older Turing GPUs (2080 Ti, T10, T4, TITAN RTX) are no longer a vLLM target, which blocks inference of recent models on this hardware.

## What it actually does
Docker image based on a vLLM nightly, with SM75 patches, the FlashQLA extension, per-hardware launch profiles and an interactive launcher. Profiles for Qwen4-35B-A3B, Qwen3.8-27B, Inkling 2 Mini and others, on 2, 4 or 8 GPUs. Prefill and decode throughputs are published per profile.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[launcher.sh] --> B[profiles/ matériel + modèle]
  B --> C[Image Docker vLLM nightly]
  C --> D[Correctifs SM75 + FlashQLA]
  D --> E[GPU Turing TP/PP]
```

## Trying it
```bash
git clone https://github.com/weicj/vLLM-2080Ti-Definitive.git
cd vLLM-2080Ti-Definitive
export VLLM_DOCKER_IMAGE="ghcr.io/weicj/vllm-2080ti-definitive:v$(cat VERSION)"
docker pull "$VLLM_DOCKER_IMAGE"
./launcher.sh
```

## Cost and gotchas
Docker, NVIDIA Container Toolkit and a CUDA 13.2-compatible driver. Dedicated hardware: two to eight cards. The measured decoding assumes high speculative acceptance on synthetic continuation; real gains vary.

## What it is not
Not a generic vLLM: useful only on Turing. The figures are the author's own measurements, and some profiles are experimental. 11 GB and 22 GB cards cannot be mixed for the documented routes.

## Alternatives
No alternative named in the README, apart from upstream vLLM, of which this is a fork.

## For you
Ignore unless you own Turing GPUs: the fork is precise and documented, but it only serves that hardware.
