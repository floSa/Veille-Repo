# tinygo-org/stm32-svd

> **Patched SVD files** for STM32 microcontrollers, to generate register accessors.

## The problem
The original SVDs from STMicroelectronics contain errors and gaps.

## What it actually does
Publishes SVDs derived from stm32-rs. `patch.go` preserves certain 32-bit accesses, then the Makefile calls svdtools. The files are used to generate register access in various languages, notably TinyGo.

## How it is wired
```mermaid
flowchart TD
  SUB["stm32-rs"] --> PATCH["patch.go"]
  PATCH --> MK["Makefile"]
  MK --> TOOL["svdtools"]
  TOOL --> F4["svd/stm32f407.svd"]
  TOOL --> H7["svd/stm32h743.svd"]
```

## Trying it
```bash
cargo install svdtools --version 0.5.0
git submodule update --init
go run patch.go
make
```
These commands are for regenerating; the files are used as they are.

## Cost and gotchas
Regenerating requires Rust, Go and Git. Do not edit the SVDs by hand.

## What it is not
It is neither a driver nor an embedded library: only register descriptions.

## Alternatives
- stm32-rs: the upstream source, to prefer if you work in Rust.

## For you
Skip: specialized microcontroller data, of no use in data, AI or MLOps.
