# nix-community/nix-vscode-extensions

> **Nix expressions for VS Code extensions, refreshed every day.**

## The problem
nixpkgs offers only a small fraction of VS Code extensions, often in old versions.

## What it actually does
Exposes Marketplace and Open VSX extensions, stable and pre-release versions, through a flake and an overlay. A GitHub Action updates them daily. Lets you filter by VS Code version.

## How it is wired
```mermaid
flowchart TD
  CY["config.yaml"] --> MH["haskell/app/Main.hs"]
  MH --> VC["data/cache/*.json"]
  VC --> NE["nix/extensions.nix"]
  NE --> MX["nix/mkExtension.nix"]
  MX --> OL["nix/overlay.nix"]
  OL --> FL["flake.nix"]
```

## Trying it
```bash
nix flake new vscodium-project -t github:nix-community/nix-vscode-extensions
cd vscodium-project
git init && git add .
nix run .# .
```

## Cost and gotchas
You need Nix, ideally with flakes. Some extensions remain non-free and extension packs are not deployed automatically.

## What it is not
It is not an in-editor extension manager. Extensions that have disappeared may remain cached. The authors ask that the API access they were granted not be abused.

## Alternatives
- nix4vscode: to get more than the latest versions.

## For you
Watch it if you reproduce your development environments with Nix; otherwise useless.
