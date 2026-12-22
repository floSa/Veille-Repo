---
schema: 1
depot: nix-community/nix-vscode-extensions
source_readme_sha: f7f2976d3e6c0164
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nix-community/nix-vscode-extensions

> **Expressions Nix pour les extensions VS Code, actualisées chaque jour.**

## Le problème
nixpkgs ne propose qu'une petite fraction des extensions VS Code, souvent dans des versions anciennes.

## Ce que ça fait vraiment
Expose les extensions du Marketplace et d'Open VSX, versions stables et préversions, via un flake et un overlay. Une GitHub Action les met à jour quotidiennement. Permet de filtrer selon la version de VS Code.

## Comment c'est branché
```mermaid
flowchart TD
  CY["config.yaml"] --> MH["haskell/app/Main.hs"]
  MH --> VC["data/cache/*.json"]
  VC --> NE["nix/extensions.nix"]
  NE --> MX["nix/mkExtension.nix"]
  MX --> OL["nix/overlay.nix"]
  OL --> FL["flake.nix"]
```

## Essayer
```bash
nix flake new vscodium-project -t github:nix-community/nix-vscode-extensions
cd vscodium-project
git init && git add .
nix run .# .
```

## Coût et pièges
Il faut Nix, idéalement avec les flakes. Certaines extensions restent non libres et les packs d'extensions ne sont pas déployés automatiquement.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire d'extensions dans l'éditeur. Des extensions disparues peuvent rester en cache. Les auteurs demandent de ne pas abuser de l'accès à l'API accordé.

## Alternatives
- nix4vscode : pour obtenir plus que les dernières versions.

## Pour toi
À surveiller si tu reproduis tes environnements de développement avec Nix ; sinon inutile.

