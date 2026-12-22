---
schema: 1
depot: Automattic/harper
source_readme_sha: e78ead31a4394661
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# Automattic/harper

> **Correcteur grammatical anglais** local et léger, intégré aux éditeurs de texte et de code.

## Le problème
Les correcteurs en ligne envoient le texte à leurs serveurs, et les solutions locales consomment beaucoup de mémoire.

## Ce que ça fait vraiment
Analyse un document en quelques millisecondes, sur la machine, sans envoi réseau.
Un cœur en Rust sert un serveur de langage, une CLI et un module WebAssembly.
S'intègre à VS Code, Neovim, Helix, Emacs, Zed et Obsidian.

## Comment c'est branché
```mermaid
flowchart TD
  LS["harper-ls"] --> CORE["harper-core"]
  CLI["harper-cli"] --> CORE
  WASM["harper-wasm"] --> CORE
  CORE --> COM["harper-comments"]
  JS["packages/harper.js"] --> WASM
  VS["packages/vscode-plugin"] --> LS
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation par éditeur.

## Coût et pièges
Gratuit, Apache-2.0, sans compte. Anglais seulement.

## Ce que ce n'est pas
Pas un correcteur pour le français.
Pas un réécrivain par LLM : il signale des fautes.

## Alternatives
- LanguageTool : préférable avec beaucoup de mémoire et le jeu de n-grammes, selon le README.
- Grammarly : service en ligne, payant et peu respectueux de la vie privée d'après l'auteur.

## Pour toi
À surveiller, car il est utile pour relire docstrings et README en anglais sans fuite de données, mais il ne couvre pas tes textes en français.

