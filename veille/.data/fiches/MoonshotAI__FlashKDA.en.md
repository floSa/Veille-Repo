# MoonshotAI/FlashKDA

> **CUDA kernels for computing Kimi Delta Attention, aimed at model engineers.**

## The problem
Without a dedicated kernel, the KDA layer goes through flash-linear-attention's Triton path, which is less specialized.
Recurrent attention then costs GPU time.

## What it actually does
Provides `flash_kda.fwd`, backed by two CUDA kernels built on CUTLASS.
Activates automatically as the `chunk_kda` backend in flash-linear-attention 0.5.0 or later.
Handles recurrent states and batches with variable lengths (`cu_seqlens`).
The tests compare the result against a torch reference.

## How it is wired
```mermaid
flowchart TD
  P1["flash_kda/__init__.py"] --> C1["csrc/flash_kda.cpp"]
  P2["setup.py"] --> C1
  C1 --> C3["smxx/fwd_launch.cu"]
  C3 --> C4["smxx/fwd_kernel1.cuh"]
  C3 --> C5["smxx/fwd_kernel2.cuh"]
  T1["tests/test_fwd.py"] --> P1
  T1 --> T2["tests/torch_ref.py"]
```

## Trying it
```bash
git clone https://github.com/MoonshotAI/FlashKDA.git flash-kda
cd flash-kda
git submodule update --init --recursive
pip install -v --no-build-isolation .
pip install -U flash-linear-attention
bash tests/test.sh
```

## Cost and gotchas
SM90 or later GPU, CUDA 12.9+, PyTorch 2.4+ and local compilation.
For now `K = V = 128` is mandatory, and the call is made under `torch.inference_mode()`.

## What it is not
It is not a training kernel: only the forward pass is documented.
It does not run on GPUs older than SM90; `FLA_FLASH_KDA=0` falls back to Triton.

## Alternatives
- fla-org/flash-linear-attention: Triton path, without compiling a CUDA kernel.

## For you
Watch it if you serve KDA models on H100 or newer, otherwise the hardware makes it unusable for you.
