# NVIDIA/cuda-quantum

> Hybrid quantum-classical **programming platform** in C++ and Python, for quantum computing researchers.

## The problem
Coordinating quantum processors, GPUs and CPUs in a single program is complex.
Simulating circuits on CPU alone quickly becomes slow.

## What it actually does
You write kernels in C++ or Python, compiled by `nvq++`.
The runtime executes them on CPU or GPU simulators, or on hardware backends.
A pulse-level programming package exists as a research preview, without product support.

## How it is wired
```mermaid
flowchart TD
  PY["python/cudaq"] --> RT["runtime/cudaq"]
  NVQ["cudaq/tools nvq++"] --> LIB["cudaq/lib"]
  LIB --> RT
  RT --> SIM["runtime/nvqir"]
  RT --> COM["runtime/common"]
  TT["targettests"] --> NVQ
```

## Trying it
No command in the README: installation is described in the CUDA-Q documentation, development packages are on GitHub Container Registry, and `Building.md` covers compilation.

## Cost and gotchas
Free software. GPU backends assume an NVIDIA GPU, and access to a QPU goes through a provider.

## What it is not
Not a quantum computer: without hardware, you simulate.
The pulse part may change or disappear without notice.

## Alternatives
None mentioned in the README.

## For you
Watch it if quantum computing or quantum machine learning interests you, otherwise of no use in an ordinary ML pipeline.
