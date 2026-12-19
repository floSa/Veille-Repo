# storytold/photocraft

> Photoshop-style layered image editor written in Rust, for those who want a free alternative that an agent can drive.

## The problem
Photoshop is paid and closed; its PSD files are hard to handle outside the Adobe tool, and it is hardly scriptable.

## What it actually does
Native editor with layers, masks, adjustment layers, styles, text, vectors, brushes, PSD reading and writing. Rendering goes through a GPU compositor (wgpu) with a reference CPU compositor. All actions are commands of a single registry (500+), callable from the interface, the CLI, a JSON control channel or an MCP server. The README declares itself alpha.

## How it is wired
Simplified diagram based on the fiche, no diagram supplied.

```mermaid
flowchart TD
  UI["Interface egui"] --> CMD["Registre de commandes 500+"]
  CLI["photocraft-cli"] --> CMD
  MCP["Serveur MCP"] --> CMD
  CTRL["Canal de contrôle JSON"] --> CMD
  CMD --> DOC["Modèle de document"]
  DOC --> GPU["Compositeur wgpu"]
  DOC --> PSD["Crate PSD"]
```

## Trying it
```bash
git clone https://github.com/storytold/photocraft
cd photocraft
cargo run --release -p photocraft -- image.psd
photocraft-cli mcp
```

## Cost and gotchas
Free, offline, no account. Installers are on the GitHub releases; building requires Rust (not listed in the standard prerequisites). No drag and drop under native Wayland.

## What it is not
Not a Photoshop replacement for daily professional work, according to the README itself: no AI/generative features, limited typography and plug-ins. "Wired" does not mean "equivalent in behaviour".

## Alternatives
No alternative named in the README apart from Photoshop (the target); see the other Crafting Apps (VectorCraft, LightCraft) for other uses.

## For you
Watch: useful if you want to drive an image editor through MCP or CLI, but still alpha and outside the data/AI core.
