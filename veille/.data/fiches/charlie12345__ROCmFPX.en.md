# charlie12345/ROCmFPX

> **Fork of llama.cpp** adding 2 to 8 bit quantization formats for AMD GPUs.

## The problem
Common GGUF quantizations aim for a general compromise. On AMD hardware, you may want formats and kernels tailored to it.

## What it actually does
It adds ROCmFP2 to FP8 weight formats, with CPU references and HIP/ROCm and Vulkan kernels, and MTP speculative decoding. Only FP2 and FP4 are announced as optimized and validated, on Strix Halo. The published measurements are the author's.

## How it is wired
```mermaid
flowchart TD
  conv["convert_hf_to_gguf.py"] --> gguf["gguf-py"]
  gguf --> src["src/models"]
  fp["ggml/rocmfpx"] --> backend["ggml/src : HIP et Vulkan"]
  backend --> src
  src --> server["tools/server"]
```

## Trying it
```bash
git clone https://github.com/charlie12345/ROCmFPX.git
cd ROCmFPX && git checkout main
env JOBS=16 scripts/build-strix-rocmfp4-mtp.sh
build-strix-rocmfp4/bin/llama-quantize model-BF16.gguf model-ROCMFP4_FAST.gguf Q4_0_ROCMFP4_FAST
```

## Cost and gotchas
AMD GPU required and local compilation. The formats are lossy: compare against the BF16 or F16 model. AMD provided the development hardware.

## What it is not
It is not official llama.cpp, and the files produced use formats specific to the fork. It is not useful on NVIDIA GPUs.

## Alternatives
No alternative repository named; the README compares with Q4_K_M quantization.

## For you
Worth watching if you run local inference on AMD; the experimental status and single maintainer advise against production.
