# emilk/egui

> **Immediate-mode GUI library** for Rust, on the web and natively.

## The problem
Retained-state interfaces require callbacks and synchronisation between application state and display.

## What it actually does
The code describes the interface on every frame: buttons, sliders, windows, layout, text.
`eframe` provides the framework for web, Linux, Mac, Windows and Android; `egui` integrates into an existing engine.
Drawing goes through triangle meshes rendered by glow or wgpu.
Accessibility relies on AccessKit.

## How it is wired
```mermaid
flowchart TD
  F["eframe"] --> E["egui"]
  E --> P["epaint"]
  E --> M["emath"]
  E --> C["ecolor"]
  F --> G["egui_glow"]
  F --> W["egui-wgpu"]
  F --> I["egui-winit"]
```

## Trying it
```bash
cargo run --release -p egui_demo_app
```
On Linux, the README asks you to install development packages first.

## Cost and gotchas
Free, MIT or Apache-2.0. Requires Rust (not in the prerequisites list).
New versions break the API; a very large scroll area costs CPU.

## What it is not
Not a native-looking interface nor an application framework.
Layout is harder than in retained mode. 1,171 open issues.

## Alternatives
- Dear ImGui: same principle for C++, with many backends.

## For you
Worth keeping if you build a real-time visualiser in Rust (Rerun uses it); in Python, Streamlit or equivalent remains more direct.
