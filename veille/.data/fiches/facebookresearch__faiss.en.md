# facebookresearch/faiss

> **Library for similarity search** and clustering over dense vectors, up to billions of them.

## The problem
Exhaustively comparing a query against millions of vectors becomes too slow and too memory-hungry.

## What it actually does
Exact or approximate indexes, with L2, dot product or cosine distance.
Compact or binary codes, and HNSW and NSG structures.
A C++ core with Python/numpy bindings and a C API.
An optional GPU (CUDA, ROCm, cuVS), usable as a drop-in replacement for CPU indexes.

## How it is wired
```mermaid
flowchart TD
  PY["faiss/python"] --> A["faiss/"]
  C["c_api"] --> A
  A <--> G["faiss/gpu"]
  CT["contrib"] --> A
  B["benchs"] --> A
  CM["CMakeLists.txt"] --> A
```

## Trying it
No command in the README: precompiled Anaconda packages (faiss-cpu, faiss-gpu, faiss-gpu-cuvs) are mentioned, details in INSTALL.md.

## Cost and gotchas
Free. Depends on a BLAS library; the GPU requires CUDA or ROCm. Approximate indexes need tuning between quality, speed and memory.

## What it is not
Not a vector database: no server, no metadata, no filtering of described documents. Precision drops with compression.

## Alternatives
None named in the README.

## For you
Adopt it: the reference building block for vector search in a RAG or deduplication, with no server to operate.
