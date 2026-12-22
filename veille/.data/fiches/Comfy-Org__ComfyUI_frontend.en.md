# Comfy-Org/ComfyUI_frontend

> Official web **interface** of ComfyUI, the graph editor for image generation.

## The problem
Assembling a diffusion pipeline requires a usable and extensible node editor.

## What it actually does
Provides the interface in Vue: graph, sidebars, node search, shortcuts, translation into 14 languages.
Exposes an extension API: commands, menus, tabs, settings, notifications.
Ships a minor version after two weeks of development and two of freeze, plus nightly builds.

## How it is wired
```mermaid
flowchart TD
  AV["src/App.vue"] --> WB["src/workbench"]
  WB --> RD["src/renderer"]
  WB --> CP["src/components"]
  CP --> PL["src/platform"]
  CP --> DS["packages/design-system"]
  BT["browser_tests"] --> AV
```

## Trying it
Argument to add when launching ComfyUI for the nightly version:
```bash
--front-end-version Comfy-Org/ComfyUI_frontend@latest
```

## Cost and gotchas
Free. You need a ComfyUI, whose GPU is not covered here.
Some extension APIs have been deprecated or removed (toasts in v1.58): check your extensions.

## What it is not
Not the generation engine, which remains ComfyUI.
The nightly version is not stabilized.

## Alternatives
None named in the README.

## For you
Worth watching if you industrialize ComfyUI workflows: breaks in the extension API have a direct effect.
