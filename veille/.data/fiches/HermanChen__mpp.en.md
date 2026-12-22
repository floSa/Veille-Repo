# HermanChen/mpp

> **Hardware video decoding and encoding library for Rockchip chips.**

## The problem
Using the video hardware of a Rockchip chip requires generating the registers and managing the buffers yourself.

## What it actually does
Exposes the MPI API, parses streams with per-codec parsers, then the HAL layer programs the hardware. Covers chips RK29 to RK3588 and the RV11xx, all hardware formats except VC1. Three memory management modes for the decoder.

## How it is wired
```mermaid
flowchart TD
  TEST["test/ mpi_dec"] --> MPI["mpp/mpi.c"]
  MPI --> COD["mpp/codec/"]
  COD --> HAL["mpp/hal/"]
  COD --> VP["mpp/vproc/"]
  HAL --> OSAL["osal/"]
```

## Trying it
No documented command: the README indicates an out-of-source CMake build, without detailing it.

## Cost and gotchas
Rockchip hardware is essential. Windows support is no longer maintained. The official repository is `rockchip-linux/mpp`, this one is the development repository.

## What it is not
It is neither a software codec nor a complete multimedia framework: OpenMax, GStreamer or libva sit on top.

## Alternatives
- rockchip-linux/mpp: the official repository.

## For you
Skip, unless you have a video pipeline on a Rockchip board at the edge, since it is only of interest on this hardware.
