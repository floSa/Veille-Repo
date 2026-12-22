# gfx-rs/wgpu

> **Graphics and compute API** in Rust, based on WebGPU, for engine developers.

## The problem
Targeting Vulkan, Metal, D3D12, OpenGL and the web means writing several backends.

## What it actually does
Exposes a single, safe API, run natively or in WebAssembly. Naga translates WGSL shaders to the platform. It is at the heart of WebGPU in Firefox, Servo and Deno.

## How it is wired
```mermaid
flowchart TD
  A["wgpu"] --> C["wgpu-core"]
  N["naga"] --> C
  TY["wgpu-types"] --> C
  C --> H["wgpu-hal"]
  H --> V["Vulkan"]
  H --> M["Metal"]
  H --> D["DX12"]
  H --> G["OpenGL"]
```

## Trying it
```bash
cargo run --bin wgpu-examples
```

## Cost and gotchas
Free under Apache-2.0. Rust 1.87 minimum (1.95 for tests); a breaking release comes out every three months and the specifications remain in draft.

## What it is not
Not a game engine nor a replacement for CUDA for model training.

## Alternatives
- wgpu-native: C bindings for other languages.

## For you
Keep an eye on it as a portable GPU compute path to the browser, without adopting it for your training runs.
